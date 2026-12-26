# Numou Organization

Numou Organization is the reusable organization capability: organization aggregates, organizational units, memberships, invitations, and organization-to-party associations. It is intended to be reusable by commerce, projects, workforce, construction, and other products without importing product-specific business rules.

## Module ownership

| Module | Responsibility |
|---|---|
| `organization-domain` | Organization, organization unit, membership, invitation, party-association aggregates and domain events. |
| `organization-spi` | Repository and outbound ports owned by the organization capability. |
| `organization-application` | Organization commands, membership/invitation use cases, and application policies. |
| `organization-adapter` | JDBC/in-memory persistence and adapters to Identity, Ecosystem, and Security contracts. |
| `bom` | `numou-organization-bom`, version alignment for the four Organization modules only. |

## Ownership boundaries

- Organization owns organization structure, membership lifecycle, invitations, and party associations.
- Identity owns users, credentials, authentication, and identity lifecycle. Organization consumes Identity contracts; it must not duplicate identity aggregates.
- Security owns vault, secret storage, authorization, and security audit. Organization consumes the vault SPI; it must not own a vault implementation.
- Ecosystem owns participants, capabilities, and ecosystem relationships. Organization may adapt those contracts but must not duplicate Ecosystem entities.
- Foundation owns shared domain primitives. Organization must not create parallel versions of shared value objects.
- Customer/party master data and CRM remain owned by their respective capabilities; organization party associations are references/relationships, not a replacement party master.

## Maven and publication

This repository is a standalone Maven reactor and inherits from the shared `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` in `andalus-ai/numu`. The platform `numou-bom` is imported for shared artifact versions. The Organization BOM is named `numou-organization-bom` and contains only Organization-owned modules; it does not duplicate the platform-wide BOM.

Published dependencies are resolved from:
- Numou Core: `https://maven.pkg.github.com/andalus-ai/numu`
- Numou Identity: `https://maven.pkg.github.com/andalus-ai/numou-identity`
- Numou Security: `https://maven.pkg.github.com/andalus-ai/numou-security`

Organization artifacts are published to `https://maven.pkg.github.com/andalus-ai/numou-organization`.

See [docs/maven-build.md](docs/maven-build.md) for authenticated local setup and build commands. CI uses the `NUMOU_PACKAGES_READ_TOKEN` repository secret to resolve private dependencies.

## Build status

The standalone reactor, dependency repositories, publication target, capability-scoped BOM, and Maven verification workflow are defined on the current build PR branch. A successful Maven build or publication is not claimed until the workflow has run with package-read access and all upstream snapshot artifacts are available.
