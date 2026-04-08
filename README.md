# johanna-agent-skills

This project contains a collection of skills for the Johanna agent.

- **design-auditor**: Audits a web page against a design by comparing screenshots and CSS properties.
- **enzyme-to-rtl**: Provides a guide to migrate tests from Enzyme to React Testing Library.
- **grape-endpoint**: A guideline for creating Grape API endpoints, including commands, queries, entities and testing.
- **login**: A skill to log in to the application, either by entering a customer ID or selecting one from a list.
- **mock-endpoint-in-fub**: A guide to mocking endpoints in the `fub/` application for local development.

## Usage

To use these skills, copy the directories of the skills you need into your repository's `.github/skills` directory.

### Prevent skills to be commited into your repo

Add the following line to your global gitignore file (e.g., `~/.gitignore_global`):

```
.github/skills/**/*.*
```
