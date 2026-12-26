# Agent guidance

Start with [README.md](README.md) for capability scope and module ownership, then consult [docs/maven-build.md](docs/maven-build.md) before changing Maven configuration.

## Ownership rules

- Keep Organization neutral and reusable across products.
- Organization owns organization structure, units, memberships, invitations, and party associations only.
- Consume Identity, Security, Ecosystem, Foundation, and CRM/party capabilities through their public contracts; do not copy their aggregates, persistence, or business rules.
- Keep domain logic framework- and persistence-independent. Put external-system integration in adapters.
- Preserve tenant scoping, authorization, idempotency, audit history, and transactional outbox behavior.

## Build rules

- Use the shared `tech.kayys.numou:numou-parent`; do not fork or copy its POM.
- Use `numou-bom` for platform artifact alignment and `numou-organization-bom` only for Organization-owned artifacts.
- Keep repository IDs aligned with Maven settings and CI.
- Do not invent artifact coordinates, versions, or package endpoints.
- Do not claim builds or tests pass unless the corresponding CI job or local command has actually completed successfully.