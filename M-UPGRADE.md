# M-UPGRADE: Java 11 to Java 25

## Job
- Application: Java-3, component: Java-3, stack: Java, build tool: Maven
- Current version: Java 11, target version: Java 25

## Analysis summary
- totalIssues 0 (critical 0, high 0, medium 0, low 0)
- estimatedEffort 0-1 hours, upgradeComplexity Simple, deprecatedApisFound 0, breakingChanges 0, compatibilityScore 95
- Recommendations: move CI to JDK 25; check Payara Micro / GlassFish / Open Liberty for Java 25; optionally name a charset in two FileWriter calls.

## Analysis issues
None.

## Dependencies
- Incompatible: none.
- Upgradeable: fish.payara.extras:payara-micro 6.2025.3 (check Java 25 support), org.glassfish.main.distributions:glassfish 7.0.22 (check Java 25 support), Payara Docker base image 6.2023.12 (refresh when the server is updated).
- Build tool: Maven, wrapper 3.9.9, recommended 3.9.9; no compatibility issues listed.

## Transformation summary
- updatesCompleted 4, updatesFailed 3, filesModified 5, successRate 57
- Raised the compiler release to 25 with maven-compiler-plugin 3.13.0, moved the CI workflows to JDK 25, and updated Payara Micro to 6.2025.11 because 6.2025.3 does not start on Java 25.

## Changes made
1. Raise compiler release to Java 25 - pom.xml (Line 31), Medium, Build configuration. Impact: classes target Java 25. `<maven.compiler.release>11</...>` -> `25`.
2. Pin maven-compiler-plugin 3.13.0 - pom.xml (Line 125), High, Build configuration. Impact: the default 3.1 failed with "Source option 5 is no longer supported". Added the plugin with `<version>3.13.0</version>`.
3. Update Payara Micro - pom.xml (Line 36), High, Dependency. Impact: with 6.2025.3 BookingServiceTest failed ("No applications were found deployed to Payara Micro"); with 6.2025.11 it passes. `6.2025.3` -> `6.2025.11`.
4. Run CI on JDK 25 - .github/workflows/main.yml (Line 32), .github/workflows/nightly.yml, nightly.yml, Medium, Build configuration. `java: [11]` / `'11'` -> `25`.
(No change has an analysis issue id; the analysis had no issues.)

## Changes not made
- GlassFish 7.0.22 for the glassfish profile (pom.xml), Low, Dependency. Not needed: no failure known; profile not run here. Approach: run -Pglassfish / -Popenliberty on JDK 25 in CI.
- Dockerfile base image payara/server-full 6.2023.12, Low, Container. Not needed: the image has its own JDK; not built here. Approach: refresh with the server.
- FileWriter without charset (EventItemWriter, LineParseExceptionListener), Low, Code. Not needed: UTF-8 default on 18+, ASCII data. Approach: optionally pass StandardCharsets.UTF_8.

## Files changed
- pom.xml
- .github/workflows/main.yml
- .github/workflows/nightly.yml
- nightly.yml
- M-UPGRADE.md

## Build, tests and target
- compile_code (mvn clean test-compile): the code and tests compile with release 25.
- ./mvnw -B -fae verify: 29 tests run, 0 failures (24 unit tests plus 5 Arquillian tests on Payara Micro 6.2025.11).
- check_target: 124 classes read, none older than Java 25.
- Not run here: the glassfish, openliberty and cloud profiles, and the Docker image build.
- target/ removed after the builds.

## After the upgrade
- Build with JDK 25 using ./mvnw (Maven 3.9.9); Maven 3.8.4 defaults to surefire 2.12.4, which does not run JUnit 5 tests.
- Run the glassfish and openliberty profiles on JDK 25 in CI.
- No javax to jakarta or test-framework change was needed.
- Optionally refresh the Dockerfile base image and name the charset in the two FileWriter calls.
