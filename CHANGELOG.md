# Changelog

User-visible changes are recorded here. Unreleased entries describe changes on the default branch; they do not claim a published version tag. Future version tags will use semantic versioning.

## Unreleased

### Fixed

- Distinguish unauthenticated AWS Events REST listings from MCP tools, which all require sign-in.
- Defer Agent Toolkit Region selection for users without an AWS account until the new project's home Region is known; keep account creation separately authorized.
- Distinguish Kiro CLI connection startup timeout from IDE configuration and tool-call timeout.
- Point the Japanese aws-mcp-setup guide to the current login helper skill URL; the old `aws-agent-skills-ja` repository link returned 404.
- Enforce AWS CLI version and existing console-login profile prerequisites before any helper authentication or MCP startup.
- Reject SSO, other/mixed authentication, and shared-credentials profile conflicts without changing configuration.
- Add focused onboarding and troubleshooting guidance in both language editions.

### Added

- aws-events-auth skill for AWS Builder ID event authentication, with a macOS Keychain fallback, read-only bearer requests, bounded refresh/retry, and mocked tests.

- English aws-backend-tdd skill with a compact core and on-demand testing, IAM/IaC, and real-AWS references.
- README routing example, portability and safety caveats, and contribution guidance.

### Changed

- Consolidate Japanese and English editions into six bilingual skills with one implementation and CI suite, linked READMEs, Japanese guides, and migration guidance.


- Development policy selects aws-backend-tdd for AWS infrastructure and backend behavior.
- The consolidated package contains six discoverable skills.

### Removed

- Previous external TDD recommendation from the README; ponytail and caveman remain links only.

