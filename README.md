# Awesome-Software-Development-Kit-Java

<div align="center">
  <img src="assets/banner.svg" alt="Awesome Java SDK Banner" width="100%">
</div>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Software-Development-Kit-Java?style=flat-square&logo=github&color=gold" alt="Stars"/>
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Software-Development-Kit-Java?style=flat-square&logo=github&color=blue" alt="Forks"/>
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Software-Development-Kit-Java?style=flat-square&logo=github&color=red" alt="Issues"/>
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Software-Development-Kit-Java?style=flat-square&logo=github&color=green" alt="Last Commit"/>
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Software-Development-Kit-Java?style=flat-square&logo=opensourceinitiative&color=orange" alt="License"/>

</div>

## 🎯 Top Software Development Kit (Java) Ecosystem

**Curated List of Commercial/Enterprise Distributions & Open-Source GitHub Projects**  

*Focused on OpenJDK Distributions, High-Performance JVMs, Ahead-of-Time (AOT) Native Compilers, JDK Version Managers & JVM Developer Tooling*  

**Last updated: December 2026**

---

This repository tracks notable **commercial/enterprise distributions** and **open-source projects** for **Java Software Development Kits (JDKs)**. These runtimes and toolkits provide TCK-certified Java SE compilers, HotSpot and OpenJ9 virtual machines, GraalVM native-image compilation, garbage collectors (ZGC, Shenandoah, G1), and cross-platform SDK management utilities.

**Examples** include Oracle Java Development Kit (JDK), Eclipse Temurin, Amazon Corretto, Azul Zulu, Red Hat OpenJDK, Microsoft Build of OpenJDK, BellSoft Liberica, SapMachine, IBM Semeru, and JetBrains Runtime (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active open-source OpenJDK build, alternative JVM implementation, ahead-of-time native compiler, JDK version manager, and JVM diagnostic/build tool — ideal for Java architects, backend engineers, DevOps teams, and cloud-native developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📊 Sector Overview & Market Dynamics

The **Java SDK/JDK market** is estimated at **$8.2B+ annually** (2024) spanning commercial support subscriptions, cloud-managed runtimes, and JVM observability tooling. The sector is **moderately concentrated** — the top 5 vendors (Oracle, Azul, Red Hat/IBM, Amazon, Microsoft) control ~70% of enterprise production deployments, while a vibrant open-source ecosystem (Eclipse Temurin, GraalVM CE, OpenJ9) ensures zero vendor lock-in and drives innovation in AOT compilation, low-latency GCs, and container-native runtimes. Cloud providers (AWS, Azure, GCP) increasingly bundle "free" LTS JDKs as loss leaders to anchor workloads on their platforms.

---

## 📋 Table of Contents

- [🏢 SaaS/Hosted Platforms (Commercial)](#-saashosted-platforms-commercial)
- [⭐ Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)
- [❤️ Support](#-support)
- [📈 Star History](#-star-history)

---

## 🏢 SaaS/Hosted Platforms (Commercial)

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier for production use. Free tier limits specify perpetual free allowances or trial durations.*

| # | Product | Company Valuation/Revenue | Pricing (Starting Tier) | Free Tier / Trial Limit | Description |
|---|---------|---------------------------|-------------------------|------------------------|-------------|
| 1 | **Microsoft Build of OpenJDK** (Azure Managed Java) | **$3.1T** (Market Cap) | **Free** (included with Azure) | **Free forever** — Unlimited use on Azure & on-prem | No-cost, long-term supported OpenJDK optimized for cloud/enterprise workloads across Azure App Service, AKS, Windows/Linux |
| 2 | **Amazon Corretto** (AWS Managed Runtimes) | **$1.9T** (Market Cap) | **Free** (included with AWS) | **Free forever** — Unlimited use on AWS & on-prem | No-cost, multi-platform, production-ready OpenJDK backed by AWS long-term support, native Lambda/ECS integration |
| 3 | **Oracle Java SE & Oracle Cloud JMS** | **$480B** (Market Cap) | **$2.50/user/month** (Java SE Subscription) | **30-day trial** — Full features, then requires subscription | Official commercial Oracle JDK + Java Management Service for fleet-wide JVM inventory, security patching, performance telemetry |
| 4 | **IBM Semeru Runtime Certified Edition** | **$130B** (Market Cap) | **$150/core/year** (via IBM Support) | **Free trial** — 90 days, production use | Enterprise Java runtime on Eclipse OpenJ9 JVM, low memory footprint, fast startup, IBM Cloud/WebSphere compatibility |
| 5 | **Red Hat Build of OpenJDK** (Enterprise) | **$45B** (Market Cap) | **$300/core/year** (RHEL Subscription) | **Free for dev** — No-cost on RHEL Developer Subscription | Commercially supported, security-hardened OpenJDK tightly integrated with RHEL & OpenShift |
| 6 | **Azul Platform Core & Prime** | **$2.5B** (Valuation) | **$195/core/year** (Core) / **$395/core/year** (Prime) | **Free forever** — Azul Zulu Community (OpenJDK builds) | Enterprise Zulu OpenJDK + Zing JVM with C4 pauseless GC & Falcon JIT; Prime for ultra-low latency |
| 7 | **BellSoft Liberica JDK** (Enterprise & NIK) | **$150M** (Est. Revenue) | **$120/core/year** (Standard) / **$200/core/year** (NIK) | **Free forever** — Liberica JDK Community (full TCK) | TCK-verified OpenJDK with Liberica NIK (GraalVM-based) & Alpaquita Linux containers |
| 8 | **GraalVM Enterprise** (Oracle GraalVM) | Part of Oracle | **$300/core/year** (Enterprise) | **Free trial** — 30 days, full features | High-performance polyglot JDK & AOT Native Image compiler for instant startup, minimal memory |
| 9 | **New Relic / Datadog JVM Cloud APM** | **$3.5B** / **$45B** (Market Cap) | **$0.14/host/hour** (NR) / **$31/host/mo** (DD) | **Free tier** — NR: 100GB ingest/mo; DD: 5 hosts free forever | Cloud-hosted JVM observability: continuous JFR profiling, GC telemetry, heap diagnostics |
| 10 | **Gradle Enterprise / Develocity Cloud** | **$200M** (ARR) | **$15/user/mo** (Develocity) / **$30/user/mo** (GE) | **Free trial** — 30 days, up to 50 users | Cloud-hosted developer productivity: distributed build caching, test distribution, failure analytics |

> **Note**: "Core" pricing typically means per physical CPU core (hyper-threads not counted). Cloud-managed runtimes (Corretto, Microsoft JDK) are free when running on their respective clouds. On-prem enterprise support requires subscription.

---

## ⭐ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each entry includes a live Stars_Badge linking to the stargazers page.*

| GitHub_Stars | Project | Description |
|-------|---------|-------------|
| [![Apache Maven Stars](https://img.shields.io/github/stars/apache/maven?style=social&label=Stars&color=white)](https://github.com/apache/maven/stargazers) | **[Apache Maven](https://github.com/apache/maven)** | Industry-standard build automation, dependency resolution, and project management for Java ecosystem |
| [![Gradle Stars](https://img.shields.io/github/stars/gradle/gradle?style=social&label=Stars&color=white)](https://github.com/gradle/gradle/stargazers) | **[Gradle Build Tool](https://github.com/gradle/gradle)** | High-performance build system with incremental builds, Kotlin/Groovy DSLs, JVM toolchain auto-provisioning |
| [![OpenJDK Stars](https://img.shields.io/github/stars/openjdk/jdk?style=social&label=Stars&color=white)](https://github.com/openjdk/jdk/stargazers) | **[OpenJDK](https://github.com/openjdk/jdk)** | Official reference implementation of Java Platform SE, GPLv2+Classpath Exception |
| [![GraalVM Stars](https://img.shields.io/github/stars/oracle/graal?style=social&label=Stars&color=white)](https://github.com/oracle/graal/stargazers) | **[GraalVM Community Edition](https://github.com/oracle/graal)** | High-performance JDK & Native Image compiler for sub-second startup native executables |
| [![Eclipse Temurin Stars](https://img.shields.io/github/stars/adoptium/temurin-build?style=social&label=Stars&color=white)](https://github.com/adoptium/temurin-build/stargazers) | **[Eclipse Temurin (Adoptium)](https://github.com/adoptium/temurin-build)** | Vendor-neutral, TCK-certified, community-driven OpenJDK binaries across all major platforms |
| [![Amazon Corretto Stars](https://img.shields.io/github/stars/corretto/corretto-21?style=social&label=Stars&color=white)](https://github.com/corretto/corretto-21/stargazers) | **[Amazon Corretto](https://github.com/corretto/corretto-21)** | TCK-certified OpenJDK with upstream backports, crypto enhancements, long-term security patches |
| [![Eclipse OpenJ9 Stars](https://img.shields.io/github/stars/eclipse/openj9?style=social&label=Stars&color=white)](https://github.com/eclipse/openj9/stargazers) | **[Eclipse OpenJ9](https://github.com/eclipse/openj9)** | Enterprise-grade JVM for low memory footprint, fast startup, cloud elasticity |
| [![SDKMAN Stars](https://img.shields.io/github/stars/sdkman/sdkman-cli?style=social&label=Stars&color=white)](https://github.com/sdkman/sdkman-cli/stargazers) | **[SDKMAN!](https://github.com/sdkman/sdkman-cli)** | Ubiquitous CLI for managing parallel JDK distributions (Temurin, Corretto, GraalVM, Zulu, Semeru) |
| [![JetBrains Runtime Stars](https://img.shields.io/github/stars/JetBrains/JetBrainsRuntime?style=social&label=Stars&color=white)](https://github.com/JetBrains/JetBrainsRuntime/stargazers) | **[JetBrains Runtime](https://github.com/JetBrains/JetBrainsRuntime)** | OpenJDK fork with HiDPI rendering, Wayland/macOS support, font ligatures, DCEVM hot-swapping |
| [![async-profiler Stars](https://img.shields.io/github/stars/async-profiler/async-profiler?style=social&label=Stars&color=white)](https://github.com/async-profiler/async-profiler/stargazers) | **[async-profiler](https://github.com/async-profiler/async-profiler)** | Low-overhead sampling CPU/heap profiler avoiding Safepoint bias via `perf_events` & AsyncGetCallTrace |
| [![Eclipse Mission Control Stars](https://img.shields.io/github/stars/eclipse/jmc?style=social&label=Stars&color=white)](https://github.com/eclipse/jmc/stargazers) | **[Eclipse Mission Control (JMC)](https://github.com/eclipse/jmc)** | Profiling, diagnostics, flight-recording analysis for low-overhead production JVM troubleshooting |
| [![IBM Semeru Stars](https://img.shields.io/github/stars/ibmruntimes/semeru?style=social&label=Stars&color=white)](https://github.com/ibmruntimes/semeru/stargazers) | **[IBM Semeru Runtime Open Edition](https://github.com/ibmruntimes/semeru)** | OpenJDK class libraries + Eclipse OpenJ9 JVM, small containers, shared class cache |
| [![Mandrel Stars](https://img.shields.io/github/stars/graalvm/mandrel?style=social&label=Stars&color=white)](https://github.com/graalvm/mandrel/stargazers) | **[Mandrel (Red Hat)](https://github.com/graalvm/mandrel)** | Downstream GraalVM CE for compiling Quarkus/cloud-native Java to native binaries |
| [![SapMachine Stars](https://img.shields.io/github/stars/SAP/SapMachine?style=social&label=Stars&color=white)](https://github.com/SAP/SapMachine/stargazers) | **[SapMachine (SAP)](https://github.com/SAP/SapMachine)** | TCK-certified OpenJDK maintained by SAP for enterprise cloud/on-premise workloads |
| [![Alibaba Dragonwell Stars](https://img.shields.io/github/stars/alibaba/dragonwell8?style=social&label=Stars&color=white)](https://github.com/alibaba/dragonwell8/stargazers) | **[Alibaba Dragonwell](https://github.com/alibaba/dragonwell8)** | OpenJDK with Wisp coroutines, JWarmUp JIT preheating, elastic heap optimizations |
| [![Tencent Kona Stars](https://img.shields.io/github/stars/Tencent/Kona?style=social&label=Stars&color=white)](https://github.com/Tencent/Kona/stargazers) | **[Tencent Kona JDK](https://github.com/Tencent/Kona)** | TCK-certified OpenJDK optimized for large-scale cloud, big data, microservices |
| [![Gluon/JavaFX Stars](https://img.shields.io/github/stars/openjdk/jfx?style=social&label=Stars&color=white)](https://github.com/openjdk/jfx/stargazers) | **[Gluon GraalVM / JavaFX](https://github.com/openjdk/jfx)** | Client app platform & media/UI toolkit for cross-platform desktop/mobile Java apps |
| [![jEnv Stars](https://img.shields.io/github/stars/jenv/jenv?style=social&label=Stars&color=white)](https://github.com/jenv/jenv/stargazers) | **[jEnv](https://github.com/jenv/jenv)** | Lightweight CLI for switching `JAVA_HOME` across multiple JDK versions per shell/project |
| [![Jabba Stars](https://img.shields.io/github/stars/shyiko/jabba?style=social&label=Stars&color=white)](https://github.com/shyiko/jabba/stargazers) | **[Jabba](https://github.com/shyiko/jabba)** | Cross-platform Java Version Manager in Go (nvm-inspired), supports macOS/Linux/Windows |
| [![Foojay Disco API Stars](https://img.shields.io/github/stars/foojayio/discoapi?style=social&label=Stars&color=white)](https://github.com/foojayio/discoapi/stargazers) | **[Foojay Disco API](https://github.com/foojayio/discoapi)** | Discovery service & REST API indexing metadata, downloads, vulnerabilities across OpenJDK distros |
| [![OpenRewrite Stars](https://img.shields.io/github/stars/openrewrite/rewrite?style=social&label=Stars&color=white)](https://github.com/openrewrite/rewrite/stargazers) | **[OpenRewrite](https://github.com/openrewrite/rewrite)** | Automated source-code refactoring & seamless JDK migrations (Java 8/11 → 21/25) |
| [![CRaC Stars](https://img.shields.io/github/stars/CRaC/CRaC?style=social&label=Stars&color=white)](https://github.com/CRaC/CRaC/stargazers) | **[CRaC](https://github.com/CRaC/CRaC)** | Coordinated Restore at Checkpoint — microsecond Java startup on Linux containers |
| [![JBang Stars](https://img.shields.io/github/stars/jbangdev/jbang?style=social&label=Stars&color=white)](https://github.com/jbangdev/jbang/stargazers) | **[JBang](https://github.com/jbangdev/jbang)** | Run self-contained Java source files as scripts with auto JDK download & dependency resolution |
| [![VisualVM Stars](https://img.shields.io/github/stars/oracle/visualvm?style=social&label=Stars&color=white)](https://github.com/oracle/visualvm/stargazers) | **[VisualVM](https://github.com/oracle/visualvm)** | All-in-one visual troubleshooting: heap dumps, thread analyzers, JMX monitoring |
| [![Testcontainers Stars](https://img.shields.io/github/stars/testcontainers/testcontainers-java?style=social&label=Stars&color=white)](https://github.com/testcontainers/testcontainers-java/stargazers) | **[Testcontainers for Java](https://github.com/testcontainers/testcontainers-java)** | Lightweight throwaway Docker containers for integration tests across JDK builds |
| [![Quarkus Stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=social&label=Stars&color=white)](https://github.com/quarkusio/quarkus/stargazers) | **[Quarkus](https://github.com/quarkusio/quarkus)** | Supersonic Subatomic Java — cloud-native, Kubernetes-native, GraalVM-first framework |
| [![Spring Boot Stars](https://img.shields.io/github/stars/spring-projects/spring-boot?style=social&label=Stars&color=white)](https://github.com/spring-projects/spring-boot/stargazers) | **[Spring Boot](https://github.com/spring-projects/spring-boot)** | Opinionated convention-over-configuration framework for production-ready Spring apps |
| [![Micronaut Stars](https://img.shields.io/github/stars/micronaut-projects/micronaut-core?style=social&label=Stars&color=white)](https://github.com/micronaut-projects/micronaut-core/stargazers) | **[Micronaut](https://github.com/micronaut-projects/micronaut-core)** | Modern JVM framework with ahead-of-time compilation, low memory, fast startup |
| [![Helidon Stars](https://img.shields.io/github/stars/helidon-io/helidon?style=social&label=Stars&color=white)](https://github.com/helidon-io/helidon/stargazers) | **[Helidon](https://github.com/helidon-io/helidon)** | Cloud-native Java libraries for microservices — reactive, MP, SE implementations |
| [![Vert.x Stars](https://img.shields.io/github/stars/eclipse-vertx/vert.x?style=social&label=Stars&color=white)](https://github.com/eclipse-vertx/vert.x/stargazers) | **[Vert.x](https://github.com/eclipse-vertx/vert.x)** | Toolkit for reactive, event-driven, non-blocking applications on the JVM |
| [![Kotlin Stars](https://img.shields.io/github/stars/JetBrains/kotlin?style=social&label=Stars&color=white)](https://github.com/JetBrains/kotlin/stargazers) | **[Kotlin](https://github.com/JetBrains/kotlin)** | Modern statically-typed language targeting JVM, Android, JS, Native — 100% Java interop |
| [![Scala Stars](https://img.shields.io/github/stars/lampepfl/dotty?style=social&label=Stars&color=white)](https://github.com/lampepfl/dotty/stargazers) | **[Scala 3](https://github.com/lampepfl/dotty)** | High-level language fusing OOP & FP, runs on JVM with advanced type system |

### 📦 Additional Strong Open-Source Options

- **[Bazel](https://github.com/bazelbuild/bazel)** — Fast, scalable multi-language build system (Google) — [![Stars](https://img.shields.io/github/stars/bazelbuild/bazel?style=social&label=Stars&color=white)](https://github.com/bazelbuild/bazel/stargazers)
- **[Mill](https://github.com/com-lihaoyi/mill)** — Better Scala/Java build tool, principled & fast — [![Stars](https://img.shields.io/github/stars/com-lihaoyi/mill?style=social&label=Stars&color=white)](https://github.com/com-lihaoyi/mill/stargazers)
- **[sbt](https://github.com/sbt/sbt)** — Interactive build tool for Scala/Java — [![Stars](https://img.shields.io/github/stars/sbt/sbt?style=social&label=Stars&color=white)](https://github.com/sbt/sbt/stargazers)
- **[Dagger](https://github.com/google/dagger)** — Fast dependency injection for Java/Android — [![Stars](https://img.shields.io/github/stars/google/dagger?style=social&label=Stars&color=white)](https://github.com/google/dagger/stargazers)
- **[Error Prone](https://github.com/google/error-prone)** — Catch Java bugs at compile time — [![Stars](https://img.shields.io/github/stars/google/error-prone?style=social&label=Stars&color=white)](https://github.com/google/error-prone/stargazers)
- **[SpotBugs](https://github.com/spotbugs/spotbugs)** — Static analysis for bug patterns in Java bytecode — [![Stars](https://img.shields.io/github/stars/spotbugs/spotbugs?style=social&label=Stars&color=white)](https://github.com/spotbugs/spotbugs/stargazers)
- **[Checkstyle](https://github.com/checkstyle/checkstyle)** — Enforce coding standards & conventions — [![Stars](https://img.shields.io/github/stars/checkstyle/checkstyle?style=social&label=Stars&color=white)](https://github.com/checkstyle/checkstyle/stargazers)
- **[ArchUnit](https://github.com/ArchUnit/ArchUnit)** — Architecture test library for Java — [![Stars](https://img.shields.io/github/stars/ArchUnit/ArchUnit?style=social&label=Stars&color=white)](https://github.com/ArchUnit/ArchUnit/stargazers)

---

**🏗️ Frameworks for building custom systems**: Combine **Eclipse Temurin** or **Amazon Corretto** (production OpenJDK runtime), **GraalVM CE / Mandrel** (AOT native compilation), **SDKMAN!** (developer & CI JDK version management), **Apache Maven** or **Gradle** (build & toolchain provisioning), and **Eclipse Mission Control + async-profiler** (production JVM diagnostics) for a complete open-source Java SDK & Runtime stack.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Create** a feature branch (`git checkout -b feature/amazing-addition`)
3. **Commit** your changes (`git commit -m 'Add amazing JDK distribution'`)
4. **Push** to the branch (`git push origin feature/amazing-addition`)
5. **Open** a Pull Request

Please keep descriptions factual, link to official sites, and maintain alphabetical ordering within sections.

---

## ⚖️ Disclaimer

This list is curated for informational purposes only. Inclusion does not imply endorsement. Pricing, features, and free tier limits are subject to change by vendors. Always verify current terms on official websites before making procurement decisions. The maintainers are not affiliated with any listed vendor.

---

## ❤️ Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** for your own customizations  
- 📢 **Sharing** with your team and network
- ☕ **Buying a coffee** to support ongoing maintenance

[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

> **Thank you!** Your support keeps this list updated, accurate, and growing. Every star, share, and sponsorship matters! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Software-Development-Kit-Java&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Software-Development-Kit-Java&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Software-Development-Kit-Java&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Software-Development-Kit-Java&type=date&legend=top-left)

---

<div align="center">
  <sub>Made with ❤️ by <a href="https://github.com/ishandutta2007">ishandutta2007</a> • Part of the <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">Awesome-Awesome-Awesome</a> ecosystem</sub>
</div>
