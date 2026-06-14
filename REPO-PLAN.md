# Repo Plan

System: KD Customer Success

Layer: Operation

Suggested GitHub repo: kd-customer-success

Lifecycle status: planned

Current source state: placeholder-planned

Current note:

- Planning placeholder only. No source has been synced yet.

Split-out rules:

- keep app surfaces inside apps/
- keep APIs, jobs, and pipelines inside services/
- keep shared libraries inside packages/
- keep environment and deployment assets inside infra/
- keep onboarding, audit, and architecture notes inside docs/
- keep verification work inside tests/

GitHub readiness checklist:

- confirm ownership and product scope
- remove legacy junk and one-off local artifacts
- verify runtime commands
- verify environment variables
- add repo-specific README and run guide
- connect CI/CD after repo creation
