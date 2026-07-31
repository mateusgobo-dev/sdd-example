---
agent: speckit.constitution
---

Require adherence to Clean Code and SOLID principles. Use hexagonal architecture with packages: domain, application, infrastructure (ports and adapters), and presentation. Adapters communicate with the core; ports are the external gateways.

Write code in English and documentation in Brazilian Portuguese. Use Java. Develop and test code using TDD; all production code must have tests.

Enforce package boundaries via interfaces to ensure low coupling and high cohesion. Prefer simplicity and appropriate libraries/frameworks. Keep the architecture modular so modules can be developed, tested, and deployed independently.

Document architecture, data flows, and usage examples. Require a code review by at least one other developer before merging. Version with Git and use clear, descriptive commit messages.

Prioritize security (input validation, protection against common attacks) and monitor/optimize performance for scalability. Maintain a culture of continuous improvement.

Short checklist:
- TDD: write a failing test first, implement the minimal code to pass, then refactor. Prefer unit tests for domain logic and integration tests for adapters. Ensure tests run in CI.
- Code review: require at least one approver; confirm tests pass, coding standards, SOLID principles, and that documentation and changelogs are updated.
- Security: validate and sanitize inputs, follow least privilege, scan dependencies for vulnerabilities, avoid committing secrets.
- CI/Deployment: include automated test, lint, and security scans in CI pipelines before merge.

Package layout example:
- domain/
  - model/
  - service/
  - repository_interfaces/
- application/
  - usecases/
  - dtos/
- infrastructure/
  - adapters/
  - ports/
  - config/
- presentation/
  - controllers/
  - dto/
  - mappers/

Diagram placeholder: Add an architecture diagram at docs/diagrams/hexagonal-architecture.png or .svg and reference it from README.

Related: Portuguese concise translation available at .github/prompts/speckit.constitution.pt-BR.prompt.md
Related (detailed): Full policies and checklists at .github/prompts/speckit.constitution.detailed.prompt.md
