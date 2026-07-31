CONTRIBUTING

Thanks for contributing! This document describes the contribution flow and team expectations.

1) Before you start
- Search for existing issues and, if relevant, open a new issue describing your proposal.
- Create a branch with a descriptive name following the team convention (e.g., feature/ISSUE-123-short-description).

2) Development and TDD
- Follow TDD: write a failing test first, implement the minimal code to pass, then refactor.
- Write unit tests for domain logic and integration tests for adapters/ports.
- Run tests locally using the project's build tool (Maven or Gradle):
  - Maven: mvn test
  - Gradle: ./gradlew test

3) Commit messages
- Use clear and descriptive commit messages. Reference the issue in the commit body when applicable.
- Keep commits focused and easy to review.

4) Pull request
- Fill the PR using the template at .github/pull_request_template.md
- Ensure all tests pass and CI is green before requesting review.
- Assign at least one reviewer. High-risk changes should have two reviewers.

5) Code style and review
- Follow Clean Code and SOLID principles.
- Keep separation between domain, application, infrastructure, and presentation.
- Use interfaces to communicate between packages and reduce coupling.
- Reviewer checks:
  - Tests cover new behaviors
  - Scope of changes is correct
  - Security and handling of sensitive data
  - Naming and documentation are appropriate

6) Security and secrets
- Do not commit secrets. Use secure secret management tools.
- Scan dependencies for vulnerabilities and address critical/high findings.

7) Diagrams and documentation
- Place diagrams in docs/diagrams/ (e.g., docs/diagrams/hexagonal-architecture.svg)
- Update docs/architecture.md when making significant structural changes.

8) Additional resources
- Policies and checklists: .github/prompts/speckit.constitution.detailed.prompt.md

Thank you for improving the project!