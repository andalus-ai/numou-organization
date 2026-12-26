# Maven build and package access

Numou Organization is an independently versioned capability repository. It inherits build conventions from the shared `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` published by `andalus-ai/numu` and consumes shared artifacts from Numou Core, Identity, and Security.

## Local setup

GitHub Packages authentication must be available before Maven reads the root POM because the shared parent is resolved during project-model construction. Add the following to `~/.m2/settings.xml`; never commit credentials.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">
  <servers>
    <server><id>numou-core</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
    <server><id>numou-identity</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
    <server><id>numou-security</id><username>${env.GITHUB_ACTOR}</username><password>${env.NUMOU_PACKAGES_READ_TOKEN}</password></server>
    <server><id>github</id><username>${env.GITHUB_ACTOR}</username><password>${env.GITHUB_TOKEN}</password></server>
  </servers>
  <profiles>
    <profile><id>numou-packages</id><repositories>
      <repository><id>numou-core</id><url>https://maven.pkg.github.com/andalus-ai/numu</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
      <repository><id>numou-identity</id><url>https://maven.pkg.github.com/andalus-ai/numou-identity</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
      <repository><id>numou-security</id><url>https://maven.pkg.github.com/andalus-ai/numou-security</url><releases><enabled>true</enabled></releases><snapshots><enabled>true</enabled></snapshots></repository>
    </repositories></profile>
  </profiles>
  <activeProfiles><activeProfile>numou-packages</activeProfile></activeProfiles>
</settings>
```

Use a GitHub token that can read packages and has access to the Numou Core, Identity, and Security repositories. Export `GITHUB_ACTOR`, `NUMOU_PACKAGES_READ_TOKEN`, and (for publishing only) `GITHUB_TOKEN` in your shell.

## Build commands

```bash
mvn -B -ntp -f pom.xml -DskipTests validate
mvn -B -ntp -f pom.xml test
mvn -B -ntp -f pom.xml verify
```

`verify` runs the full reactor, including PostgreSQL/Testcontainers tests. Docker must be available for those integration tests.

## Artifact ownership and publication

- Shared parent and foundation/ecosystem artifacts are published from `andalus-ai/numu`.
- Identity artifacts are published from `andalus-ai/numou-identity`.
- Security and vault SPI artifacts are published from `andalus-ai/numou-security`.
- Organization artifacts are published to `https://maven.pkg.github.com/andalus-ai/numou-organization`.
- The capability BOM artifact is `tech.kayys.numou:numou-organization-bom`; it is deliberately distinct from the platform `tech.kayys.numou:numou-bom`.

The package repository IDs in Maven settings must match the IDs in the POMs. Package visibility and token access must be granted in GitHub repository/package settings.

## Current verification status

The standalone parent/reactor wiring and publication target are now defined in this branch. Package credentials and cross-repository package access are environment-specific; no successful Maven build or package publication is claimed until CI has run with the required secret and repository permissions.