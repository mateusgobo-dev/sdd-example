Prompts for project standards (speckit.constitution)

Location:
- English concise: .github/prompts/speckit.constitution.prompt.md
- Portuguese concise: .github/prompts/speckit.constitution.pt-BR.prompt.md
- Detailed policies: .github/prompts/speckit.constitution.detailed.prompt.md

Purpose:
These prompt files codify team conventions for code quality, architecture, testing, code review, security, and CI. Use them as a quick reference when authoring code, creating pull requests, or configuring CI pipelines.

How to use:
- Read the concise English or Portuguese prompt for quick rules.
- Consult the detailed prompt for exact checklists and PR/CI policies.
- Add or update the architecture diagram at docs/diagrams/hexagonal-architecture.svg and reference it from the detailed prompt.
- Include items from the PR checklist into your repository's PR template (.github/pull_request_template.md) and CONTRIBUTING.md.
- Use the provided CI workflow (.github/workflows/ci.yml) to run tests (Maven/Gradle), dependency checks, and basic CI validation on push and pull_request.

Files created by automation:
- .github/pull_request_template.md
- CONTRIBUTING.md
- .github/workflows/ci.yml
- docs/diagrams/hexagonal-architecture.svg (placeholder/initial diagram)

Recommendation:
- Enforce checks via CI (test and security scans) and require code review approvals before merging.
- Keep documentation updated when architectural changes occur.

Contact:
If you want changes to these prompts or policies, propose them via a pull request and reference the related issue or discussion.
