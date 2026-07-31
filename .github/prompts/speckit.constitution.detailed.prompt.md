---
agent: speckit.constitution
---

Detailed guidelines, checklists, and policies to enforce the concise constitution for Java projects using hexagonal architecture.

1) TDD policy
- Write tests first: create a failing unit test for each new behavior in the domain layer.
- Minimal implementation: implement the smallest amount of production code to make the test pass.
- Refactor: after tests pass, refactor for readability and maintainability without changing behavior.
- Tests scope: unit tests for domain and application logic; integration tests for adapters and ports; end-to-end tests only when required.
- Test quality: tests must be deterministic, fast, and isolated. Use test doubles for external systems.
- CI: all tests must run and pass on the CI pipeline before merge.

2) Code review policy
- At least one approving reviewer is required for every PR (two reviewers recommended for high-risk changes).
- Reviewer checklist:
  - Does code follow Clean Code and SOLID principles?
  - Are responsibilities correctly separated across domain, application, infrastructure, presentation?
  - Are interfaces used to enforce package boundaries?
  - Are new behaviors covered by tests, and do tests pass locally and in CI?
  - Are naming and comments clear? Is documentation updated if behavior changed?
  - Are there security considerations (input validation, auth, data exposure)?
  - Are performance implications acceptable?
  - Are secrets/configuration handled appropriately (not in repo)?

3) PR checklist (to include in PR template)
- [ ] Branch name follows team convention
- [ ] Jira/issue referenced in PR description
- [ ] Summary of changes and rationale
- [ ] Tests added/updated
- [ ] All tests pass locally
- [ ] CI green (tests, lint, security scans)
- [ ] Documentation updated (if applicable)
- [ ] At least one approver assigned

4) Security checklist
- Validate and sanitize all external inputs at the boundary (ports/adapters)
- Use prepared statements / parameterized queries for DB access
- Enforce least privilege for credentials used by adapters
- Do dependency vulnerability scanning and address critical/high findings
- Do not log sensitive data; mask or redact where necessary
- Rotate secrets and use secure secret management solutions

5) Package layout example and conventions
- domain/: core business models, domain services, domain-specific exceptions
- application/: use case orchestrations, application services, DTOs
- infrastructure/: adapters (DB, HTTP clients, messaging), ports (interfaces for external systems), configuration
- presentation/: controllers, REST mappings, request/response mappers

6) Diagram and documentation
- Keep a canonical architecture diagram in docs/diagrams/hexagonal-architecture.svg (or png). Update it when major structural changes occur.
- Maintain an architecture.md explaining the high-level module interactions, data flows, and key design decisions.

7) CI and automation recommendations
- Run unit and integration tests in CI; fail fast on test failures
- Run static analysis (linters) and style checks
- Include dependency scanning (e.g., OWASP dependency-check or Snyk) in CI
- Publish test reports and code coverage artifacts (for team inspection, not necessarily as a gating metric)

8) Onboarding and process
- Include a short CONTRIBUTING.md referencing these prompts and the PR template
- Periodically review and update these policies during retrospectives

Placeholders:
- docs/diagrams/hexagonal-architecture.svg  (placeholder for visual diagram)
- docs/architecture.md  (detailed architecture explanation)

Use this detailed file as the canonical policy for reviews and CI configuration. Link to it from the concise prompt and team documentation.
