# Java Upgrade Assessment Report

**Assessment date:** 2026-11-14  
**Scope:** Repository review and the user-approved Java 21 upgrade. Application/build changes are complete; validation is limited by the locally available JDK and Maven.

## Executive summary

This repository is a small Java EE-era Maven example application. Before implementation, the parent POM targeted Java 8; it now targets Java 21. The local terminal currently resolves Java/Javac 11.0.19. The Maven version used to build the repository cannot be verified because Maven is not installed/on `PATH`, and there is no Maven Wrapper. Before the upgrade, the README documented Java 8 / Maven 3.2.2 from 2014; the README has since been updated.

The principal upgrade risk is not Java syntax: the inspected Java code uses basic Java language features. The project is coupled to **Jetty 9.2.5.v20141112**, **Weld 2.2.7.Final**, Servlet 3.1, and CDI 1.2—all from the 2014 Java EE generation. Jetty lists the 9.2 series as deprecated and its current supported Jetty 12 line requires Java 17 or later, so Jetty 12 can run on either Java 21 or Java 25. But a Java upgrade alone would leave the project's obsolete server/CDI stack and old Jetty XML configuration in place. The server, CDI integration, and deployment configuration need a compatibility-led migration and runtime verification as part of the upgrade.

Both targets were feasible in principle. The user selected Java 21 and approved the reported migration scope. Implementation moved the source/build target to Java 21 and migrated the sample runtime to Jetty 12.1.15 / Jakarta EE 11 / Weld 7.0.0.Final. The selected Java 21 target is not yet build- or runtime-verified because this environment has only JDK 11.0.19 and no Maven installation.

## Implementation outcome

- Set the inherited Maven compiler release to Java 21 and pinned Maven Compiler Plugin 3.16.0.
- Migrated the WAR to Jakarta Servlet 6.1 and CDI 5 APIs, Weld Servlet 7.0.0.Final, Jetty 12.1.15 EE11, and Maven WAR Plugin 3.5.1. The Jetty Maven Plugin now uses the EE11 external deployment with HTTP, deployment, JNDI, and CDI modules.
- Migrated application imports to `jakarta.*`, updated the web descriptors to Servlet 6.1, and replaced the Jetty 9 environment binding with `WEB-INF/jetty-ee11-env.xml`.
- Removed the obsolete Jetty 9 context and environment descriptors and updated root and subproject run/build documentation.
- Latest stable Java 21 update checked at implementation time: Oracle JDK 21.0.13.0.3 (2026-11-14). No JDK was installed and no machine/global environment setting was changed.
- XML well-formedness checks passed for all seven remaining POM/web XML files. Workspace diagnostics reported no issues in the parent and child POMs or the two Java source files. `git diff --check` passed. Maven build, dependency resolution, class-file inspection, and runtime/smoke tests were not performed: `mvn` is unavailable and the local JDK/Javac are 11.0.19.
- No CI, deployment, container, or automated regression-test files were added because none existed and the deployment target is unknown.

## Detected pre-upgrade baseline and confidence

| Finding | Evidence | Confidence |
|---|---|---|
| Configured source and bytecode target: Java 8 (before implementation) | The parent POM was inspected before the upgrade and set `maven.compiler.source` and `.target` to `1.8`; those settings have since been replaced with `maven.compiler.release=21`. | High |
| Local Java runtime/compiler: Java 11.0.19 | Read-only terminal checks returned `java version "11.0.19"` and `javac 11.0.19`; resolved executable is under `C:\Program Files\Java\jdk-11`. | High for this terminal, not necessarily IDE/CI/deployment |
| Maven build runtime/version: unknown | `mvn -version` could not run because `mvn` is not recognized. No `mvnw`/`mvnw.cmd` or Maven wrapper files were found. | High |
| Historical documented baseline: Java 8u25 / Maven 3.2.2 | Before implementation, the root and subproject READMEs documented the original 2014 setup; those instructions have since been replaced. | High that the prior documentation said this; not evidence of present runtime |
| Actual production deployment JDK/server: unknown | No container, deployment, runtime, or CI files were found in the repository. | High |

## Pre-upgrade build, application, and runtime inventory

- **Build:** Maven POMs. The root POM is a `pom`-packaged parent and has no `<modules>` declaration. The WAR subproject is [jetty-maven-cdi/pom.xml](jetty-maven-cdi/pom.xml). As currently structured, root `mvn clean install` installs the parent POM but does not itself build the child reactor module; the subproject must then be built separately unless module aggregation is intentionally added.
- **Java compiler configuration:** before implementation, only Java 8 `source`/`target` properties were declared at the parent, with no explicit compiler plugin version or Maven toolchain. The parent now declares the Java 21 `release` target and pins Maven Compiler Plugin 3.16.0.
- **Maven plugins:** before implementation, Maven WAR Plugin 2.5 and Jetty Maven Plugin 9.2.5.v20141112 were pinned in the child POM. The child now uses Maven WAR Plugin 3.5.1 and Jetty EE11 Maven Plugin 12.1.15.
- **Application stack:** before implementation, the app used Servlet 3.1, CDI 1.2, Weld 2.2.7.Final, and `javax.*` application APIs. It now targets Servlet 6.1/CDI 5 with Weld Servlet 7.0.0.Final and `jakarta.*` APIs; JNDI remains `javax.naming` from the JDK.
- **Jetty configuration:** the Jetty 9 context and env descriptors were removed; a Servlet 6.1 override descriptor and EE11 `jetty-ee11-env.xml` now carry the web override and BeanManager JNDI configuration.
- **Tests/CI/deployment:** no test sources, CI workflows, Dockerfiles, deployment descriptors outside the sample webapp, or server runtime configuration were found. No automated regression test currently verifies CDI injection, CDI event observation, the JNDI greeting value, or the web endpoint.
- **Documentation:** the pre-upgrade READMEs described Java 8, Maven 3.2.2, and old Jetty/Weld versions; they have been replaced with Java 21 guidance.

## Java 21 assessment (basis for the approved implementation)

This compatibility assessment was performed before implementation. The runtime dependencies and namespace risks identified here were addressed in the chosen Jetty 12.1 / EE11 / Weld 7 migration, but they still require runtime tests on Java 21.

**Compatibility:** Java 21 is an LTS release. The current supported Jetty 12 lines require Java 17+, so the JDK floor is compatible. The existing application's Java source is simple and does not appear to use removed Java SE APIs, but this is only a source inspection—not a verified dependency/runtime compatibility result. The currently configured Jetty 9.2/Weld 2.2 combination is too old to assume compatible with a Java 21 runtime.

**Benefits:** moves the runtime and compiler target to an LTS release, offers a smaller version jump than Java 25, and allows modern supported server infrastructure. Java 21 can be a lower-risk step if its support and licensing terms fit the user's deployment.

**Blockers/risks:**
- Upgrade the old Jetty/Weld runtime and establish a supported CDI-compatible configuration before claiming Java 21 runtime compatibility.
- Resolve whether to retain the Java EE 8 `javax.*` namespace on Jetty 12's EE8 environment or migrate the application and CDI APIs to Jakarta. Jetty documentation confirms EE8/Servlet 4.0 (`javax.*`) deployment exists, but does not establish that this project's Weld 2.2.7 configuration works with Jetty 12. A supported Weld/Jetty combination remains to be verified.
- Update Jetty 9 XML DTDs, context and JNDI configuration, plugin configuration, and web descriptor as needed. Validate actual application startup, CDI injection/event handling, and HTTP behavior.
- The current terminal JDK 11 cannot compile/run a Java 21-target build; Maven and JDK 21 are also unavailable in this environment.
- Oracle's downloads page reports that Oracle JDK 21 updates at 21.0.13 and later moved to the OTN license in October 2026. Runtime/distribution vendor and licensing terms should be confirmed; Java version numbers alone do not determine license obligations.

**Implementation:** compiler target, plugin versions, servlet/CDI stack, Jetty configuration, and documentation were updated as recorded above. Runtime compatibility and smoke tests remain unverified.

## Java 25 assessment

**Compatibility:** Java 25 is an LTS release. The supported Jetty 12 lines require Java 17+, so the JDK floor is compatible. As with Java 21, the code itself uses basic features, but the project's old Jetty/Weld versions are the significant unknown and must not be presumed compatible.

**Benefits:** latest LTS line as of the assessment date, longer LTS horizon than Java 21, and support for running on current Jetty 12 releases. Oracle's downloads page listed JDK 25.0.5.0.3 as the current Oracle JDK 25 build on the assessment date. The page states Oracle JDK 25 updates are under the No-Fee Terms and Conditions through September 2028; check the chosen vendor's own update policy and license before distribution.

**Blockers/risks:**
- All Jetty/Weld, namespace, XML/JNDI, and build-tool risks described for Java 21 also apply.
- Java 25 introduces a further major-runtime step and additional behavioral/API changes versus Java 21. Review official JDK 25 release notes and test affected application/library behavior; don't enable preview features as part of a routine compatibility upgrade.
- Confirm Java 25 support in the selected Weld release and other dependency/plugin versions. This assessment did not establish that compatibility matrix.
- The current terminal JDK 11 cannot validate a Java 25 target, and Maven/JDK 25 are unavailable here.

**Required work (expected):** same coordinated framework/build migration as Java 21, setting Maven compiler `release` to 25 and validating the full app on a Java 25 runtime. A Java 21 compatibility build is not a substitute for running tests and smoke tests on Java 25.

## Planned file-level changes and implementation record

| File/area | Actual implementation |
|---|---|
| [pom.xml](pom.xml) | Set Java `release` to 21 and pin Maven Compiler Plugin 3.16.0. Parent/child structure preserved. |
| [jetty-maven-cdi/pom.xml](jetty-maven-cdi/pom.xml) | Upgrade to Jetty EE11 Maven Plugin 12.1.15, Weld Servlet 7.0.0.Final, Jakarta APIs, and Maven WAR Plugin 3.5.1. |
| [Java sources](jetty-maven-cdi/src/main/java/eu/infomas/examples/cdi/MainServlet.java) | Change Servlet, CDI, Inject, and PostConstruct imports from `javax.*` to `jakarta.*`; Java language changes were not needed. |
| [web.xml](jetty-maven-cdi/src/main/webapp/WEB-INF/web.xml), [web-overwrite.xml](jetty-maven-cdi/src/main/webapp/WEB-INF/web-overwrite.xml), and [jetty-ee11-env.xml](jetty-maven-cdi/src/main/webapp/WEB-INF/jetty-ee11-env.xml) | Update to Jakarta Servlet 6.1, retain the greeting override and BeanManager JNDI behavior, and use Jetty EE11 naming configuration. |
| `jetty-context.xml` and `jetty-env.xml` | Removed obsolete Jetty 9 descriptors; the Jetty EE11 env descriptor replaces the old env file. |
| Root and subproject README files | Replaced the historic Java 8/Maven 3.2.2 instructions with Java 21 and current run/build steps. |
| CI/deployment | Not changed: none existed, and no deployment target was provided. |

## Validation plan and results

1. Recheck the selected vendor's latest stable patch release for Java 21 before deployment. Oracle's official page listed JDK 21.0.13.0.3 on 2026-11-14; other vendors may use different update numbering.
2. Use the selected JDK locally without installing software or changing global machine configuration. Confirm `java -version`, `javac -version`, and Maven's actual runtime via `mvn -version` (or wrapper equivalent).
3. Run a clean Maven build for the parent and WAR module, and confirm the class-file target with `javap` or equivalent.
4. Add/run focused checks for servlet startup, CDI injection, CDI event observer, JNDI greeting resolution, and HTTP response. Run these on the selected runtime, not only on a compiler with the target setting.
5. Review Maven dependency/plugin resolution and deprecation/security advisories for the resulting runtime stack. Report any tests not possible because the target JDK, Maven, or deployment environment is unavailable.

**Validation performed:** read-only baseline review; `java -version` and `javac -version` (both 11.0.19); Maven availability check; XML parsing of all seven remaining POM/web XML files (all well-formed); workspace diagnostics on both POMs and both Java sources (no issues); `git diff --check` (passed). **Not performed:** Maven build, Java 21 compilation, class-file target verification, Jetty startup, CDI/JNDI/HTTP smoke tests, or dependency/security audit because Maven and Java 21 are unavailable here. No JDK was installed.

## Remaining assumptions and open questions

- Is this only a sample application, or does it represent a deployed application with a specific runtime/container and security/support requirements?
- Which JDK distribution/license is required for build, development, and production?
- Should CI, a Maven Wrapper, automated smoke tests, or deployment/container configuration be added in a follow-up?
- Weld documents Jetty 12+ support and the EE11 CDI module, but says Jetty integration is not regularly tested; actual startup/CDI/JNDI behavior remains to be verified on Java 21.

## Sources checked (accessed 2026-11-14)

- [Oracle Java downloads](https://www.oracle.com/java/technologies/downloads/) — Oracle JDK 21.0.13.0.3 and JDK 25.0.5.0.3 builds; LTS status and license notes.
- [Oracle Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) — LTS status/support dates for Java 21 and 25; updated 2026-10-20.
- [Oracle JDK 25 Release Notes](https://www.oracle.com/java/technologies/javase/25-relnote-issues.html) and [JDK 25 update release notes index](https://www.oracle.com/java/technologies/javase/25u-relnotes.html) — Java 25 changes and compatibility review.
- [Eclipse Jetty downloads and version history](https://jetty.org/download.html) — Jetty 9.2/9.4 EOL/deprecated status, current Jetty 12 versions and JDK floors.
- [Jetty 12 documentation overview](https://jetty.org/docs/jetty/12/) — Jetty 12 Java requirements and supported EE environments.
- [Jetty 12 web application deployment guide](https://jetty.org/docs/jetty/12/operations-guide/deploy/index.html) — EE8 Servlet 4.0 `javax.*` support and deployment/configuration concepts.
- [Jetty 12 standard modules](https://jetty.org/docs/jetty/12/operations-guide/modules/standard.html) — current module support, including EE deployment modules.
- [Jetty 12.1.15 source tag](https://github.com/jetty/jetty.project/tree/jetty-12.1.15) and [EE11 Maven Plugin metadata](https://repo1.maven.org/maven2/org/eclipse/jetty/ee11/jetty-ee11-maven-plugin/maven-metadata.xml) — confirms the selected plugin release. The EE11 Maven plugin source documents `EXTERNAL` deployment and module configuration.
- [Weld 7.0.0.Final release announcement](https://weld.cdi-spec.org/posts/weld-7-0-0-final/) — CDI 5.0 and Java 17+ baseline.
- [Weld 7 servlet and Jetty integration guide](https://docs.jboss.org/weld/reference/7.0.0.Final/en-US/html/environments.html) — Weld Servlet coordinates and Jetty 12.1 `ee11-cdi` module guidance.
- [Maven Central Weld Servlet metadata](https://repo1.maven.org/maven2/org/jboss/weld/servlet/weld-servlet-core/maven-metadata.xml) — confirms Weld Servlet 7.0.0.Final availability.
- [Maven Central Jakarta Servlet API metadata](https://repo1.maven.org/maven2/jakarta/servlet/jakarta.servlet-api/maven-metadata.xml), [CDI API metadata](https://repo1.maven.org/maven2/jakarta/enterprise/jakarta.enterprise.cdi-api/maven-metadata.xml), and [Annotation API metadata](https://repo1.maven.org/maven2/jakarta/annotation/jakarta.annotation-api/maven-metadata.xml) — confirms the selected API versions.
- [Apache Maven Java target guide](https://maven.apache.org/guides/mini/guide-java-target.html) — why `--release` is preferred to only setting `source`/`target`.
- [Apache Maven Compiler Plugin](https://maven.apache.org/plugins/maven-compiler-plugin/) — compiler configuration and selected stable 3.16.0 release.
- [Apache Maven Toolchains guide](https://maven.apache.org/guides/mini/guide-using-toolchains.html) — separating Maven's runtime JDK from the compiler/toolchain JDK.
- [Apache Maven downloads](https://maven.apache.org/download.cgi) — Maven current stable version and JDK requirements.
- [Apache Maven WAR Plugin](https://maven.apache.org/plugins/maven-war-plugin/) — current WAR plugin documentation.

## Completion status and remaining risks

Java 21 was selected and implementation was explicitly approved. The code/build/runtime migration is applied, but **the upgrade is not yet validated on Java 21**. Run the stated Maven build and servlet/CDI/JNDI/HTTP smoke tests in an environment with Java 21 and Maven before treating it as production-ready. Weld documents Jetty 12 support but notes that Jetty integration is not regularly tested; this remains a runtime validation risk. Confirm production JDK vendor/licensing, deployment topology, and whether CI/build tests should be added.
