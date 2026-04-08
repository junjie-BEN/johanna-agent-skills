# Grape Endpoint Examples

## Example 1: Simple GET/POST feature (community_link pattern)

A feature with feature flag, queries, commands, and an entity.

### `api/app/features/community_link/api/resources.rb`

```ruby
module CommunityLink
  module API
    class Resources < Resource
      verify_feature_enabled :community_link

      desc "Get the current user's currently domiciled branch if they have one",
           success: [{ model: Entities::Branch, as: :branch }]
      get '/current_branch' do
        branch = Queries::CurrentDomiciledBranch.run(current_customer:)

        present :branch, branch, with: Entities::Branch
      rescue Queries::CurrentDomiciledBranch::NoDomiciledBranch,
             Queries::CurrentDomiciledBranch::MultipleDomiciledBranches,
             Queries::CurrentDomiciledBranch::DomiciledToVirtualBranch,
             Queries::CurrentDomiciledBranch::BranchNotFound
        { branch: nil }
      end

      desc 'Check if the current user is eligible to redomicile their accounts'
      get '/eligibility' do
        result = Queries::Eligibility.run(current_customer:)
        { eligible: result }
      end

      desc "Redomicile a customer's eligible accounts to a specified branch"
      params { requires :branchCode, as: :branch_code, type: Integer }
      post '/link_branch' do
        Commands::LinkBranch.run(current_customer:, branch_code: declared_params[:branch_code])
        status 200
        { success: true }
      end

      desc 'Look up nearby branches based on latitude and longitude'
      params do
        requires :latitude, type: BigDecimal
        requires :longitude, type: BigDecimal
      end
      get '/nearby_branches' do
        branches = Queries::NearbyBranches.run(
          latitude: params[:latitude],
          longitude: params[:longitude],
          current_customer:,
        )
        present :branches, branches, with: Entities::Branch
      end
    end
  end
end
```

### `api/app/features/community_link/entities/branch.rb`

```ruby
module CommunityLink
  module Entities
    class Branch < Grape::Entity
      class Address < Grape::Entity
        expose :line1, documentation: { type: 'String', required: true } do |address|
          titleize_address_component(address.line1)
        end
        expose :line2, expose_nil: false, documentation: { type: 'String', required: false } do |address|
          titleize_address_component(address.line2)
        end
        expose :city,     documentation: { type: 'String', required: true }
        expose :state,    documentation: { type: 'String', required: true }
        expose :postcode, documentation: { type: 'String', required: true }

        private

        def titleize_address_component(str)
          return str if str.nil? || str.empty?
          str.split(/ +/).map { |s| s =~ /\d/ ? s : s.capitalize }.join(' ')
        end
      end

      expose :name,    documentation: { type: 'String', required: true }
      expose :number,  documentation: { type: 'String', required: true }
      expose :type,    documentation: { type: 'String', required: true }
      expose :address, using: Address, documentation: { type: Address, required: true }
      expose :phone,   documentation: { type: 'String', required: true }
    end
  end
end
```

### `api/app/features/community_link/queries/current_domiciled_branch.rb`

```ruby
module CommunityLink
  module Queries
    class CurrentDomiciledBranch < T::Struct
      extend T::Sig
      extend Runnable

      const :current_customer, ::Interface::Customer

      NoDomiciledBranch        = Class.new(StandardError)
      MultipleDomiciledBranches = Class.new(StandardError)
      DomiciledToVirtualBranch  = Class.new(StandardError)
      BranchNotFound            = Class.new(StandardError)

      sig { returns(Interface::Branch) }
      def run
        # ... query logic
      rescue BenClient::ParseError, ::Integration::Error::NotFound => e
        raise BranchNotFound, e.message
      end
    end
  end
end
```

### `api/app/features/community_link/commands/link_branch.rb`

```ruby
module CommunityLink
  module Commands
    class LinkBranch < T::Struct
      extend T::Sig
      extend Runnable

      InvalidBranchType = Class.new(StandardError)

      const :current_customer, ::Interface::Customer
      const :branch_code, Integer

      sig { void }
      def run
        Integration::DomicileCustomerAccounts.perform(
          customer_number:,
          branch_code:,
          auditing:          Auditor::Null.new,
          tracking_metadata:,
        )
        invalidate_account_details_cache!
      end

      private

      def tracking_metadata
        DataPower::BffMetadata.from_customer(current_customer.integration)
      end
    end
  end
end
```

---

## Example 2: Polling pattern (202 Accepted while processing)

```ruby
desc 'Fetch the account statement status for the provided account :id and :statement_id.'
params do
  requires :id,           type: String, desc: 'Account ID'
  requires :statement_id, type: String, desc: 'PDF statement ID'
end
get ':id/statement/:statement_id/status' do
  error!('Not found', 404) unless Feature.active?(:lazy_load_statement_download_flow, brand: current_customer.brand)

  statement = Statements::Queries::StatementStatus.run(
    statement_id:      params.statement_id,
    tracking_metadata: datapower_metadata,
  )

  if statement.document.present?
    uuid = SecureRandom.uuid
    Statements::StatementCache.store(uuid, statement)
    status 200
    { url: BrandUrlHelper.new(brand: current_customer.brand).account_statement_url(uuid:) }
  else
    status 202  # Still processing
    {}
  end
end
```

---

## Example 3: Custom inline helper validation

```ruby
module RecurringPayments
  module API
    class Resources < Resource
      verify_feature_enabled :recurring_payment

      helpers do
        def validate_pagination_params!
          return unless params.nextEffectiveDate || params.nextPageSequence
          return if params.nextEffectiveDate.present? && params.nextPageSequence.present?

          raise JohannaAPI::APIError.new('Both nextEffectiveDate and nextPageSequence must appear simultaneously', 400)
        end
      end

      params do
        requires :account_id,        type: String,  desc: 'Account ID', allow_blank: false
        optional :nextEffectiveDate,  type: String
        optional :nextPageSequence,   type: Integer
      end
      get ':account_id/recurring_payments' do
        validate_pagination_params!

        query_args = {
          tracking_metadata: datapower_metadata,
          customer:          current_customer,
          account_id:        params.account_id,
        }
        query_args.merge!(next_effective_date: params.nextEffectiveDate, next_page_sequence: params.nextPageSequence) if params.nextEffectiveDate

        collection = Queries::All.run(**query_args)
        present collection, with: Presenter, current_customer: current_customer
      end
    end
  end
end
```

---

## Example 4: perform_command pattern (older command style)

Some older features use `perform_command` from `Resources::Helpers` rather than `.run`:

```ruby
desc 'Create a new favourite payment', entity: Entity
params { requires :payment_id, type: String }
post '/' do
  perform_command(
    FavouritePayments::Commands::CreateFavouritePayment.new(current_customer, params[:payment_id]),
    on_success: ->(command) { present :favouritePayment, command.favourite_payment, with: Entity },
  )
end

desc 'Delete the favourite payment with the given id'
params { requires :id, type: Integer }
delete ':id' do
  perform_command(FavouritePayments::Commands::DeleteFavouritePayment.new(current_customer, params[:id]))
  # No on_success → returns body false (204 No Content)
end
```

Prefer `CommandClass.run(...)` for new features (T::Struct + Runnable pattern).

---

## Mounting in johanna_api.rb

```ruby
# New top-level namespace:
namespace :my_feature do
  mount MyFeature::API::Resources
end

# Under existing namespace (e.g. accounts):
namespace :accounts do
  mount Accounts::API::Resources::Existing
  mount MyFeature::API::Resources  # add here
end
```
