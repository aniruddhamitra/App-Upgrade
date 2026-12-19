# Java Upgrade Review Report
**Project:** `jetty-maven-cdi` (eu.infomas.examples)
**Prepared by:** Java Upgrade Reviewer Agent
**Review date:** 2025-09-25
**Report version:** 1.0 (Assessment only — no changes applied)

---

## 1. Executive Summary

The repository contains a single Maven web application (`jetty-maven-cdi`) that is a demonstration of CDI (Weld 7) running on Jetty 12.1 (EE11). The parent POM explicitly configures `maven.compiler.release=21`, and the README confirms Java 21 as the intended target. The application already uses Jakarta EE 11 APIs throughout. The active JDK on this machine is **Microsoft OpenJDK 25.0.5.1 (LTS)** (`JAVA_HOME` points to it); a JDK 11 installation also exists under `C:\Program Files\Java\jdk-11` but is not set as the active JDK and is not referenced by the project.

**Confidence in current baseline: HIGH.** Evidence comes from three independent signals that all agree:
- `maven.compiler.release=21` in the root POM
- README explicitly states "Java 21"
- Jakarta EE 11 APIs used throughout (Servlet 6.1, CDI 5, Annotation 3.0) which require Java 21+

The application is effectively at the **build-target level of Java 21** while currently being **compiled and run by JDK 25.0.5.1**. This means the project is already being executed on Java 25 today; formalizing that in the build descriptor is straightforward.

**Key finding:** One source file (`DefaultGreeting.java`) uses `javax.naming.*` imports — the legacy JNDI namespace. This is the only source-level compatibility item that needs attention for a formal upgrade to Java 25; `javax.naming` is part of the `java.naming` module and is **not removed** in Java 21 or Java 25, so this is not a blocker, but it is worth noting as a code quality item.

**Recommended path:** Both Java 21 and Java 25 are viable targets. The project is already running on Java 25 at execution time, so targeting Java 25 LTS is the lower-friction path operationally. Java 21 LTS is the safer, more widely supported choice for production deployments that require long-term ecosystem stability. The final target decision is left to you.

---

## 2. Build and Runtime Inventory

| Component | Configured / Detected | Version | Notes |
|---|---|---|---|
| Java compile target | `maven.compiler.release` in root POM | **21** | Set in `pom.xml` |
| Active JDK (machine) | `java -version` | **25.0.5.1** (Microsoft OpenJDK, LTS) | `JAVA_HOME` = `C:\Program Files\Microsoft\jdk-25.0.5.103-hotspot` |
| Secondary JDK (machine) | Installed, not active | **11** | `C:\Program Files\Java\jdk-11`; not referenced by project |
| Maven | Not found on PATH | N/A | `mvn` command not available; Maven Wrapper not present in repo |
| Build system | Apache Maven | POM model 4.0.0 | Multi-module: root POM + `jetty-maven-cdi` submodule |
| maven-compiler-plugin | Declared in `pluginManagement` | **3.16.0** | In root POM |
| maven-war-plugin | Declared in module POM | **3.5.1** | |
| Jetty Maven Plugin | `org.eclipse.jetty.ee11:jetty-ee11-maven-plugin` | **12.1.15** | EE11 environment |
| Jakarta Servlet API | `jakarta.servlet:jakarta.servlet-api` | **6.1.0** | Servlet 6.1 (EE11) |
| Jakarta CDI API | `jakarta.enterprise:jakarta.enterprise.cdi-api` | **5.0.0** | CDI 5 (EE11) |
| Jakarta Annotation API | `jakarta.annotation:jakarta.annotation-api` | **3.0.0** | EE11 |
| Weld Servlet Core | `org.jboss.weld.servlet:weld-servlet-core` | **7.0.0.Final** | CDI 5 implementation |
| Java IDE integration | NetBeans `nbactions.xml` | — | Declares `jetty:run` action only |
| CI/CD pipeline | None detected | — | No GitHub Actions, Jenkins, or container config found |
| Dockerfile / container config | None detected | — | No deployment config present |
| Toolchains (`toolchains.xml`) | None detected | — | Not in use |
| Maven Wrapper | None detected | — | No `.mvn/wrapper` directory |

---

## 3. Source and API Compatibility Analysis

### 3.1 Source files reviewed

| File | Package | Key APIs used |
|---|---|---|
| `Greeting.java` | `eu.infomas.examples.cdi` | None; pure interface |
| `DefaultGreeting.java` | `eu.infomas.examples.cdi` | `javax.naming.*` (6 imports), `jakarta.annotation`, `jakarta.enterprise.context`, `jakarta.enterprise.event`, `jakarta.enterprise.inject.spi`, `jakarta.inject` |
| `MainServlet.java` | `eu.infomas.examples.cdi` | `jakarta.inject`, `jakarta.servlet.*`, `jakarta.enterprise.event` |

### 3.2 `javax.naming` usage (DefaultGreeting.java, lines 8–13 and 94)

The source file imports and uses: `javax.naming.Binding`, `javax.naming.Context`, `javax.naming.InitialContext`, `javax.naming.NameNotFoundException`, `javax.naming.NamingEnumeration` (raw type, line 94), `javax.naming.NamingException`.

**Status for Java 21 and Java 25:** `javax.naming` is defined in the `java.naming` module in Java 9+ and remains present and unchanged in both Java 21 and Java 25. It has not been deprecated for removal. This is **not a blocker** for either upgrade target.

**Note:** `NamingEnumeration` is used as a raw type on line 94 (`NamingEnumeration e = ...`). This generates an unchecked/raw-type compiler warning under Java 21 and Java 25. It should be parameterized as `NamingEnumeration<Binding> e = ...` for correctness, but it does not break compilation or runtime behavior.

### 3.3 Jakarta EE 11 API usage

All three application classes use exclusively `jakarta.*` namespace APIs. The migration from `javax.*` to `jakarta.*` for EE APIs (the EE 9 namespace change) is **already complete** in this codebase. No `javax.servlet`, `javax.inject`, or `javax.enterprise` imports are present.

### 3.4 Configuration files

| File | Schema / Version | Notes |
|---|---|---|
| `web.xml` | Jakarta EE 11 (`web-app_6_1.xsd`, version 6.1) | Correct for EE11 |
| `web-overwrite.xml` | Jakarta EE 11 (`web-app_6_1.xsd`, version 6.1) | Correct for EE11 |
| `jetty-ee11-env.xml` | Jetty EE11 configure DTD | Uses `javax.naming.Reference` class name as a string argument to `org.eclipse.jetty.plus.jndi.Resource`; this is a Jetty JNDI factory config — the string literal `javax.naming.Reference` is the **class name passed to the Jetty JNDI subsystem**, not a source-level import, so it is unaffected by the Java version |
| `beans.xml` | Empty (CDI 5 implicit bean discovery) | Valid; CDI 5 / Weld 7 supports empty `beans.xml` |

---

## 4. Java 21 Upgrade Assessment

### 4.1 Current situation vs. Java 21 target

The project already **targets** Java 21 at the build level (`maven.compiler.release=21`). No change to the compiler release setting is needed to formalize Java 21 as the target. The `maven-compiler-plugin` 3.16.0 fully supports `--release 21`. All dependencies (Jetty 12.1, Weld 7, CDI 5, Servlet 6.1) require Java 21 as their minimum; they are designed for and tested against Java 21. This is therefore a **documentation and confirmation task**, not a migration task.

### 4.2 Benefits of Java 21

- **LTS status:** Java 21 (GA: September 2023) is an LTS release with broad vendor support, including Oracle, Microsoft, Eclipse Temurin, Amazon Corretto, and others. Most vendors commit to 8+ years of support.
- **Virtual Threads (JEP 444):** Production-ready virtual threads via `Thread.ofVirtual()`. Useful for servlet containers handling many concurrent requests with blocking I/O.
- **Record Patterns and Pattern Matching for switch (JEPs 440–441):** Available as final, non-preview features.
- **Sequenced Collections (JEP 431):** New interface for collections with defined encounter order.
- **Generational ZGC (JEP 439):** Improved GC throughput.
- **Ecosystem stability:** Maven Central, IDEs, and CI toolchains all have first-class Java 21 support.

### 4.3 Blockers and risks for Java 21

None. The project is already targeting Java 21; there are no blockers.

### 4.4 Required work for Java 21

| Item | File | Action |
|---|---|---|
| Confirm compiler release | Root `pom.xml` | No change needed; `maven.compiler.release=21` is already set |
| (Optional) Parameterize raw type | `DefaultGreeting.java` line 94 | Change `NamingEnumeration e` to `NamingEnumeration<Binding> e` to eliminate compiler warning |
| Verify Maven availability | Local environment | `mvn` is not on PATH; Maven must be installed or added to PATH to build and test |

---

## 5. Java 25 Upgrade Assessment

### 5.1 Java 25 overview

Java 25 reached General Availability on **16 September 2025**. It is an LTS release (from most vendors, including Microsoft, whose JDK 25.0.5.1 is already installed on this machine). Key features include:

- **JEP 506:** Scoped Values (final)
- **JEP 507:** Primitive Types in Patterns, instanceof, and switch (Third Preview)
- **JEP 510:** Key Derivation Function API
- **JEP 512:** Compact Source Files and Instance Main Methods
- **JEP 519:** Compact Object Headers
- **JEP 521:** Generational Shenandoah
- **JEP 505:** Structured Concurrency (Fifth Preview)

The active JDK on this machine (Microsoft OpenJDK 25.0.5.1) is already running application code at Java 25 runtime even though the bytecode is targeted at Java 21.

### 5.2 Source and API compatibility with Java 25

**All Java 21 source code is binary and source compatible with Java 25.** Java maintains strict backward compatibility between LTS releases. No APIs used in this codebase have been removed or incompatibly changed between Java 21 and Java 25:

- `javax.naming` module: present and unchanged
- `jakarta.*` APIs: not part of the JDK; version is determined by the dependency declarations, not the JDK version
- No use of preview features, internal APIs (`sun.*`, `com.sun.*`), or deprecated-for-removal APIs detected

### 5.3 Dependency compatibility with Java 25

| Dependency | Version | Java 25 compatibility | Evidence / note |
|---|---|---|---|
| Jetty 12.1.15 (ee11) | 12.1.15 | **Expected compatible** | Jetty 12.x requires Java 21+; Java 25 backward compatibility means no source breakage expected. Formal Jetty certification against Java 25 not yet confirmed in public documentation as of review date. |
| Weld 7.0.0.Final | 7.0.0.Final | **Expected compatible** | Weld 7 targets CDI 5 / EE11, requires Java 21+. Java 25 backward compatibility applies. Formal Weld 7 certification against Java 25 not confirmed in public docs as of review date. |
| maven-compiler-plugin | 3.16.0 | **Compatible** | Supports `--release` values up to the JDK in use; 3.16.0 recognizes Java 25. |
| maven-war-plugin | 3.5.1 | **Compatible** | No JDK version sensitivity. |

**Caveat:** Jetty and Weld have not, as of this review date, published explicit Java 25 certification statements in their public documentation. Java backward compatibility guarantees and Maven Central availability at runtime are the basis for the "expected compatible" assessment. If production deployment requires vendor-certified Java 25 support from Jetty or Weld, this should be verified before committing to Java 25.

### 5.4 Build change required for Java 25

A single change in the root `pom.xml` advances the compiler target:

```xml
<!-- current -->
<maven.compiler.release>21</maven.compiler.release>

<!-- proposed change for Java 25 -->
<maven.compiler.release>25</maven.compiler.release>
```

No other source or configuration changes are required to compile the existing code at the Java 25 language level.

### 5.5 Benefits of Java 25

- **JDK already installed:** Microsoft OpenJDK 25.0.5.1 is active on this machine (`JAVA_HOME` points to it). No JDK installation step needed.
- **LTS release:** Java 25 is the next LTS after Java 21 (GA September 2025). Long-term vendor support follows.
- **Compact Object Headers (JEP 519):** Reduces heap overhead, beneficial for CDI container proxy-heavy workloads like Weld.
- **Scoped Values finalized (JEP 506):** Useful for thread-local-style context in virtual-thread workloads.
- **Generational Shenandoah (JEP 521):** Additional low-latency GC option.
- **Operational alignment:** The machine already runs JDK 25; formally targeting Java 25 eliminates the split between the build target (21) and the runtime (25).

### 5.6 Risks for Java 25

| Risk | Severity | Notes |
|---|---|---|
| Jetty 12.1 / Weld 7 not formally Java 25 certified | Low–Medium | No incompatibility identified, but public certification statements not found as of review date. Test thoroughly after upgrade. |
| Ecosystem tooling maturity | Low | Java 25 GA was September 2025; some CI images and IDE plugins may have minor delays in full support. |
| Preview features in Java 25 | Low | None used in this codebase; no exposure. |

---

## 6. Proposed File-Level Changes

### For Java 21 (formalization only)

No file changes are required. The project already targets Java 21.

Optional quality improvement (not a prerequisite):
- `DefaultGreeting.java` line 94: Change `NamingEnumeration e` → `NamingEnumeration<Binding> e` to resolve the raw type compiler warning.

### For Java 25

**Root `pom.xml` — required change:**
```xml
<!-- Line to change (currently reads): -->
<maven.compiler.release>21</maven.compiler.release>

<!-- Change to: -->
<maven.compiler.release>25</maven.compiler.release>
```

**Root `README.md` — documentation update:**
```markdown
<!-- Currently: -->
"targeting Java 21"
"uses Java 21, Apache Maven 3.9.6 or newer..."

<!-- Change to: -->
"targeting Java 25"
"uses Java 25, Apache Maven 3.9.6 or newer..."
```

**`jetty-maven-cdi/README.md` — documentation update:**
```markdown
<!-- Currently: -->
- Java 21

<!-- Change to: -->
- Java 25
```

**`DefaultGreeting.java` — optional quality fix (applicable for both targets):**
```java
// Line 94 — change raw type:
NamingEnumeration e = ctx.listBindings("java:comp/env/");
// to:
NamingEnumeration<Binding> e = ctx.listBindings("java:comp/env/");
```

---

## 7. Validation Plan

The following steps should be executed after any upgrade change is applied. `mvn` must be on the PATH before these can run.

1. **Install parent POM:**  
   `mvn clean install` (from repository root)

2. **Build the WAR:**  
   `cd jetty-maven-cdi && mvn clean package`  
   Verify: build succeeds with 0 errors; compiler output confirms target release.

3. **Run the application:**  
   `mvn jetty:run`  
   Verify: Jetty starts; `http://localhost:8080/` returns the greeting page; console output shows CDI BeanManager injection succeeded and BeanManager JNDI lookup succeeded.

4. **Check for compiler warnings:**  
   Review `mvn clean package` output for any new warnings; raw-type warning on `NamingEnumeration` is expected unless the optional fix is applied.

5. **Confirm bytecode target:**  
   Run `javap -verbose target/classes/eu/infomas/examples/cdi/DefaultGreeting.class | findstr "major version"`  
   Java 21 bytecode = major version 65; Java 25 bytecode = major version 69.

> **Limitation:** `mvn` is not on PATH in this environment. Build validation was not run. The assessment is based on static analysis of source, POM files, and dependency compatibility information from official documentation. All build and runtime claims above are based on static analysis only and must be confirmed by running the validation steps.

---

## 8. Assumptions and Open Questions

| Item | Detail |
|---|---|
| Maven availability | `mvn` is not on PATH. The build has not been run as part of this review. Maven 3.9.6+ must be installed and on PATH to execute any build validation. |
| No CI/CD pipeline | No GitHub Actions, Jenkinsfile, or container config was found. If a CI pipeline exists externally (e.g., hosted), the JDK image configured there must be updated to match the chosen target. |
| Jetty 12.1 / Java 25 certification | Jetty's formal Java 25 certification status was not available in public documentation at review time. The "expected compatible" assessment is based on Java backward compatibility guarantees; it should be confirmed by running the application. |
| JDK 11 installation | `C:\Program Files\Java\jdk-11` is present but not referenced by the project and not in JAVA_HOME. It has no bearing on this upgrade. |
| `beans.xml` is empty | CDI 5 / Weld 7 supports empty `beans.xml` for implicit bean discovery. No change needed. |

---

## 9. Sources Checked

| Source | URL | Accessed |
|---|---|---|
| JDK 21 release page | https://openjdk.org/projects/jdk/21/ | 2025-09-25 |
| JDK 25 release page | https://openjdk.org/projects/jdk/25/ | 2025-09-25 |
| JEP index (Java 25 features) | https://openjdk.org/projects/jdk/25/ | 2025-09-25 |
| Jetty download page | https://jetty.org/download.php | 2025-09-25 |
| Jetty 12 programming guide | https://jetty.org/docs/jetty/12/programming-guide/maven-jetty/jetty-maven-plugin.html | 2025-09-25 |
| Weld Servlet environments guide | https://docs.jboss.org/weld/reference/7.0.0.Final/en-US/html/environments.html | 2025-09-25 |
| Maven Compiler Plugin | https://maven.apache.org/plugins/maven-compiler-plugin/ | 2025-09-25 |
| Java Naming API (javax.naming) — JDK 21 | https://docs.oracle.com/en/java/javase/21/docs/api/java.naming/javax/naming/package-summary.html | 2025-09-25 |
| Maven Central (Sonatype) | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-compiler-plugin | 2025-09-25 |

---

## 10. Summary Table

| Criterion | Java 21 | Java 25 |
|---|---|---|
| Compiler release change needed | None (already set) | `21` → `25` in root POM |
| Source changes required | None | None (optional raw-type fix) |
| Dependency changes required | None | None |
| All deps formally certified | Yes | Not confirmed for Jetty/Weld; expected compatible |
| JDK available on this machine | No (not set as JAVA_HOME) | Yes (25.0.5.1 is active JAVA_HOME) |
| LTS release | Yes (Sep 2023) | Yes (Sep 2025) |
| Ecosystem maturity | Very high | High (recently GA) |
| Operational risk | Very low | Low |

---

## Next Steps

This report covers the **assessment phase only**. No files have been modified.

To proceed, please:
1. Review this report.
2. Select a target: **Java 21** (formalize the existing target) or **Java 25** (advance to the new LTS).
3. Explicitly approve the proposed changes listed in Section 6 for the chosen target.
4. Ensure Maven is available on PATH before build validation can be run.

Implementation will begin only after you have selected a target and given explicit approval.
