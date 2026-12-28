# M-UPGRADE: cargotrackerr / cargotracker

## Job
- Application: cargotrackerr; component: cargotracker; stack: Java; build tool: Maven
- Current version: Java 11; target version: Java 25

## Analysis summary
- totalIssues 0 (critical 0, high 0, medium 0, low 0); estimatedEffort 0-1 hours; upgradeComplexity Simple
- deprecatedApisFound 0; breakingChanges 0; compatibilityScore 95
- Recommendations: raise maven.compiler.release 11 -> 25 and the CI JDK to 25; project already on Jakarta EE 10 (no javax->jakarta move needed); Arquillian tests need an application server that supports Java 25; keep the Docker image in step with the server.

## Analysis issues
None (the issues list is empty).

## Dependencies
- Incompatible: none.
- Upgradeable (analysis): fish.payara.extras:payara-micro 6.2025.3 (use a release that supports Java 25); org.glassfish.main.distributions:glassfish 7.0.22; payara/server-full Docker 6.2023.12; org.primefaces:primefaces 14.0.5 (old but working).
- Build-tool analysis: Maven 3.9.9 wrapper; maven.compiler.release 11 accepted by Java 25; surefire 3.5.2 pinned in glassfish and openliberty profiles.

## Transformation summary
- updatesCompleted: 7; updatesFailed: 3; filesModified: 5; successRate: 70
- Raised the compiler level to Java 25 (maven-compiler-plugin 3.14.1), pinned surefire 3.5.2 for the default build, moved Payara to 6.2025.11 so the Arquillian tests start on JDK 25, and moved the CI JDK to 25.

## Changes made
1. Compiler level to 25 - pom.xml (Line 27), High, build configuration. `<maven.compiler.release>11` -> `25`.
2. maven-compiler-plugin 3.14.1 - pom.xml (Line 104), High, build configuration. Maven 3.8.4's default plugin 3.1 failed with "Source option 5 is no longer supported". Added the plugin with version 3.14.1.
3. maven-surefire-plugin pinned to ${surefire.version} (3.5.2) in the default build - pom.xml (Line 114), Medium. The default surefire 2.12.4 did not run the JUnit 5 tests (12 failures, `this.bookingService is null`); with 3.5.2 they run.
4. payara.version 6.2025.3 -> 6.2025.11 - pom.xml (Line 33), High, dependency. With 6.2025.3 on JDK 25 Payara Micro did not start (`UnsatisfiedDependencyException ... AuthorizationService`, "No applications were found deployed to Payara Micro"); with 6.2025.11 all Arquillian tests pass.
5. CI JDK 11 -> 25 - .github/workflows/main.yml (Line 31), Medium.
6. CI JDK 11 -> 25 - .github/workflows/nightly.yml (Line 18), Medium.
7. CI JDK 11 -> 25 - nightly.yml (Line 49), Medium.

## Changes not made
- glassfish 7.0.22 (glassfish profile): Not needed / not run here. The profile was not built or tested here; no failure was seen. Suggested: check GlassFish release notes for Java 25 before running that profile.
- Dockerfile base image payara/server-full:6.2023.12: Not needed. It compiles and runs on its own JDK; Docker Hub has only 6.2025.11, -jdk17 and -jdk21 tags (no jdk25 tag). Not built here.
- primefaces 14.0.5: Not needed. Old but works on Jakarta EE 10; no failure.

## Files changed
- pom.xml
- .github/workflows/main.yml
- .github/workflows/nightly.yml
- nightly.yml
- M-UPGRADE.md

## Build, tests and target
- `mvn -B -U clean test-compile` compiles main (104 files) and test (10 files) code with release 25.
- `mvn -B -fae verify`: 29 tests, 0 failures, including the Arquillian tests on Payara Micro 6.2025.11 (project's own H2 setup).
- check_target: no class older than Java 25. Build output (target/) removed.
- Not built or tested here: glassfish, openliberty and cloud profiles, Docker image.

## After the upgrade
- Use Maven 3.9.9 (wrapper) or later; the Maven 3.8.4 default plugins are too old for Java 25.
- Check the GlassFish, Open Liberty and Docker image versions you deploy to for Java 25 support.
- Consider updating PrimeFaces at the next maintenance.
