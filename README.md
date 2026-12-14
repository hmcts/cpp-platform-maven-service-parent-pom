# Readme
Readme documentation for working within this repository

# Release notes
`service-parent-pom` is the parent of every context, so a new version brings in the whole framework. What's new in
the latest release on each Java line, and how to upgrade:

| Java line | Release notes |
|---|---|
| Java 17 | [release/17.104.x: RELEASE-NOTES.md](https://github.com/hmcts/cpp-platform-maven-service-parent-pom/blob/release/17.104.x/RELEASE-NOTES.md) |
| Java 25 | [release/25.104.x: RELEASE-NOTES.md](https://github.com/hmcts/cpp-platform-maven-service-parent-pom/blob/release/25.104.x/RELEASE-NOTES.md) (from 25.104.8) |

Every release is also listed under [Releases](https://github.com/hmcts/cpp-platform-maven-service-parent-pom/releases).
`main` is reserved for the next framework version (105.x); the current versions are released from the branches above.

# Release process

## Prerequisites
Prior to performing the release please ensure the following have been performed:
1. All necessary changes have been merged to master
2. The CHANGELOG.MD has been updated to document all changes
3. Ensured all framework, plugin and library versions are current and compatible
