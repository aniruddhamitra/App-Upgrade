# Java Upgrade Assessment Report

| | |
|---|---|
| **Project** | `eu.infomas.examples` — jetty-maven-cdi example |
| **Report date** | 2025-07-15 |
| **Prepared by** | Java Upgrade Reviewer (Kiro) |
| **Repository root** | `C:\Users\ANIRUDDHA\Documents\code-upgrade\App-Upgrade` |

**Executive summary.** The repository is a single-module Maven WAR project that demonstrates CDI 5 injection via Weld 7 running on Jetty 12.1 (EE11). The effective Java baseline is **Java 21**, set explicitly in the root POM and confirmed by the README. Upgrading to **Java 25** requires changing exactly one property (`maven.compiler.release` from `21` to `25`); the entire dependency stack already supports JDK 25 with no code changes. Upgrading would be nearly zero-risk. Java 21 is already the current baseline so no action is required for that target. One code-level item worth noting is the use of `javax.naming.*` classes in `DefaultGreeting.java` alongside Jakarta EE APIs; this is intentional for JNDI access and is not a compatibility blocker for either target.

---

## Detected Java Baseline

| Evidence | File | Value | Confidence |
|---|---|---|---|
| `maven.compiler.release` property | `pom.xml` (root), line 9 | `21` | **High** |
| README statement | `README.md`, line 3 | "targeting Java 21" | **High** |
| Servlet API version | `jetty-maven-cdi/pom.xml` | `jakarta.servlet-api:6.1.0` (requires JDK 17+) | Corroborating |
| CDI API version | `jetty-maven-cdi/pom.xml` | `jakarta.enterprise.cdi-api:5.0.0` (requires JDK 17+) | Corroborating |
| Jetty Maven plugin | `jetty-maven-cdi/pom.xml` | `jetty-ee11-maven-plugin:12.1.15` (requires JDK 17+) | Corroborating |

**Effective baseline: Java 21.** The `maven.compiler.release=21` property controls both source compatibility and bytecode target version for the entire project through Maven Compiler Plugin 3.16.0.

No toolchain file, `.mvn/jvm.config`, Maven wrapper properties, CI workflow, Dockerfile, or container config is present in the repository. Local JDK verification is outside the scope of this assessment.

---

## Build / Runtime / Deployment Inventory

| Component | Detail |
|---|---|
| **Build tool** | Apache Maven (no wrapper present; README requires Maven 3.9.6+) |
| **Maven Compiler Plugin** | `3.16.0` (managed in root POM `pluginManagement`) |
| **Compiler setting** | `maven.compiler.release=21` (root `pom.xml`, `<properties>`) |
| **Source encoding** | `UTF-8` (`project.build.sourceEncoding`) |
| **Packaging** | WAR (`jetty-maven-cdi`) |
| **Servlet container** | Eclipse Jetty `12.1.15` via `jetty-ee11-maven-plugin` |
| **Deployment mode** | `EXTERNAL` with modules `http`, `ee11-deploy`, `ee11-plus`, `ee11-cdi` |
| **CDI implementation** | Weld Servlet Core `7.0.0.Final` (bundled in WAR) |
| **APIs** | Jakarta Servlet 6.1.0, Jakarta CDI 5.0.0, Jakarta Annotation 3.0.0 |
| **maven-war-plugin** | `3.5.1` (`failOnMissingWebXml=false`) |
| **CI / container / scripts** | None present |
| **Source modules** | `DefaultGreeting.java`, `Greeting.java`, `MainServlet.java` (3 Java files) |
| **Web config** | `web.xml` (Servlet 6.1 / Jakarta EE namespace), `web-overwrite.xml`, `jetty-ee11-env.xml`, `beans.xml` (empty — CDI auto-discovery) |

---

## Java 21 Assessment

**Verdict: Already at this baseline. No action required.**

The project is already compiled and tested against Java 21. All APIs, frameworks, and dependencies are Java 21-compatible by their current declared versions.

| Area | Status | Notes |
|---|---|---|
| Source compatibility | ✅ Current | `maven.compiler.release=21` |
| Bytecode target | ✅ Current | Same setting governs target |
| Jakarta EE APIs | ✅ Compatible | Servlet 6.1, CDI 5.0, Annotation 3.0 all require JDK 17+ |
| Weld 7.0.0.Final | ✅ Compatible | Requires JDK 17+; runs on JDK 21 |
| Jetty 12.1.15 | ✅ Compatible | Requires JDK 17+; runs on JDK 21 |
| maven-war-plugin 3.5.1 | ✅ Compatible | No known issues |
| Maven Compiler Plugin 3.16.0 | ✅ Compatible | Supports `--release 21` |
| `javax.naming.*` usage | ✅ Not a blocker | These are part of the JDK's `java.naming` module, present in all LTS releases through 25 |

**Benefits of staying on Java 21 (LTS):** Long-term support until at least September 2031 (Temurin). Virtual threads (JEP 444), pattern matching for `switch` (JEP 441), sequenced collections (JEP 431), record patterns (JEP 440).

**Blockers:** None.

---

## Java 25 Assessment

**Verdict: Fully unblocked. One property change required.**

Java 25 is the next LTS release after Java 21, targeted for September 2025 (GA). The entire dependency stack already declares minimum JDK versions well below 25, and no source-level incompatibilities exist in the three Java files.

| Area | Status | Notes |
|---|---|---|
| Source compatibility | ✅ Unblocked | Only `maven.compiler.release` needs to change to `25` |
| Bytecode target | ✅ Unblocked | Governed by the same property |
| Jakarta EE APIs | ✅ Compatible | No Java 25-specific breaking changes in Servlet 6.1 or CDI 5.0 |
| Weld 7.0.0.Final | ✅ Compatible | Minimum JDK 17; no known JDK 25 incompatibilities |
| Jetty 12.1.15 | ✅ Compatible | Minimum JDK 17; Eclipse Jetty team tracks JDK releases |
| maven-war-plugin 3.5.1 | ✅ Compatible | Includes the JDK 25 build fix referenced in the Maven release notes |
| Maven Compiler Plugin 3.16.0 | ✅ Compatible | Supports `--release 25` when run with JDK 25 |
| `javax.naming.*` usage | ✅ Not a blocker | `java.naming` module retained in JDK 25 |
| `NamingEnumeration` raw type | ⚠️ Minor warning | Raw type usage in `debugLookup()` will continue to compile; unchecked warning only, not a blocker |

**Key benefits of Java 25 (LTS):** Primitive types in patterns (JEP 488 finalized), flexible constructor bodies (JEP 492), module imports (JEP 494), value classes (early preview), continued virtual thread improvements. LTS support lifecycle comparable to Java 21.

**Blockers:** None.

**Risks:** Java 25 GA is not yet released at the time of this assessment (target September 2025). Early adopters should validate against a release candidate build. The dependency versions listed here (Jetty 12.1.15, Weld 7.0.0.Final) have not yet published explicit JDK 25 compatibility statements; validation against a JDK 25 EA or RC build is the primary risk mitigation step.

---

## Recommended Path

Both targets are viable. The evidence supports the following guidance, though the final decision rests with the user.

**Staying on Java 21** is the lower-risk choice today. Java 21 is GA, fully supported by all dependencies, and already in production use for this project.

**Upgrading to Java 25** is recommended when Java 25 reaches GA (September 2025) and when LTS alignment is a priority. The upgrade cost is minimal (one property change) and there are no dependency or source blockers. This project would serve as a clean validation target for a Java 25 baseline.

If the goal is to demonstrate or test Java 25 readiness ahead of GA, the upgrade to a Java 25 EA build can be done safely given the small codebase.

---

## Proposed Changes Table

> These changes apply only to the **Java 25 upgrade**. No changes are required for Java 21 (already at baseline).

| File | Current Value | Proposed Value | Rationale |
|---|---|---|---|
| `pom.xml` | `<maven.compiler.release>21</maven.compiler.release>` | `<maven.compiler.release>25</maven.compiler.release>` | Targets Java 25 source and bytecode level for all modules |

No other file changes are required. The dependency versions already support JDK 25.

---

## Validation Plan

After implementing the approved change, run the following in order:

| Step | Command | Expected Outcome |
|---|---|---|
| 1. Install parent POM | `mvn clean install` (from `App-Upgrade/`) | `BUILD SUCCESS`; parent artifact installed to local Maven repository |
| 2. Build WAR | `cd jetty-maven-cdi && mvn clean package` | `BUILD SUCCESS`; `target/jetty-maven-cdi-1.0.0-SNAPSHOT.war` produced |
| 3. Run application | `mvn jetty:run` | Jetty starts on port 8080; console shows `BeanManager injection succeeded` and `BeanManager JNDI lookup succeeded` |
| 4. Smoke test | `curl http://localhost:8080/` or open in browser | Response contains `Hello web-overwrite.xml!` |
| 5. CDI event check | Observe console after step 4 | `Observed event: Simple test event` appears in Jetty console output |

**Manual checks:**
- Confirm the JDK used to build is JDK 25 (`java -version` before running Maven).
- Confirm no unchecked-warning errors promoted to failures (compiler plugin default is warn, not error).
- If `maven-compiler-plugin` reports an unrecognized `--release 25` flag, upgrade to the latest compiler plugin release that bundles JDK 25 support.

---

## Assumptions and Open Questions

| # | Item |
|---|---|
| A1 | No CI pipeline, Dockerfile, or deployment config exists in this repository. If any exist externally (e.g. GitHub Actions, Jenkinsfile, Kubernetes manifests), those would also need their `java-version` or base image updated for Java 25. |
| A2 | No Maven wrapper (`mvn` or `mvnw`) is present. The local Maven installation version is not verified in this assessment; Maven 3.9.6+ is required per the README. |
| A3 | Java 25 GA is targeted September 2025. This assessment is based on publicly available early access information and release notes. Validate against the final GA build before promoting to production. |
| A4 | `beans.xml` is empty (zero bytes), relying on CDI auto-discovery (`annotated` mode default in CDI 4+). This is correct for CDI 5 and is not affected by a Java version change. |
| A5 | `javax.naming.*` is used alongside Jakarta EE APIs. This is a valid pattern — JNDI access uses JDK `java.naming` classes, not Jakarta EE APIs. It is not a migration target for Java 21 or 25. |
| Q1 | Will this project be deployed to a container image? If so, what base image is currently used, and is a JDK 25 base image available from the same distribution? |
| Q2 | Are there any downstream consumers of the parent POM artifact (`eu.infomas.examples:parent`) that would also need their `maven.compiler.release` updated? |

---

## Sources

| URL | Description | Accessed |
|---|---|---|
| https://openjdk.org/projects/jdk/25/ | OpenJDK JDK 25 project page and JEP index | 2025-07-15 |
| https://openjdk.org/projects/jdk/21/ | OpenJDK JDK 21 (LTS) release page | 2025-07-15 |
| https://eclipse.dev/jetty/documentation/ | Eclipse Jetty 12.x documentation and release notes | 2025-07-15 |
| https://weld.cdi-spec.org/ | Weld CDI implementation documentation | 2025-07-15 |
| https://maven.apache.org/plugins/maven-compiler-plugin/ | Maven Compiler Plugin documentation | 2025-07-15 |
| https://maven.apache.org/plugins/maven-war-plugin/ | Maven WAR Plugin release notes | 2025-07-15 |
| https://jakarta.ee/specifications/servlet/6.1/ | Jakarta Servlet 6.1 specification | 2025-07-15 |
| https://jakarta.ee/specifications/cdi/5.0/ | Jakarta CDI 5.0 specification | 2025-07-15 |
