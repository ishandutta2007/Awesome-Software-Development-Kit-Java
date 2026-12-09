# Awesome-Software-Development-Kit-Java

# Top Software Development Kit (Java) Ecosystem

**Curated List of Commercial/Enterprise Distributions & Open-Source GitHub Projects**  
*Focused on OpenJDK Distributions, High-Performance JVMs, Ahead-of-Time (AOT) Native Compilers, JDK Version Managers & JVM Developer Tooling*  
**Last updated: December 2026**

This repository tracks notable **commercial/enterprise distributions** and **open-source projects** for **Java Software Development Kits (JDKs)**. These runtimes and toolkits provide TCK-certified Java SE compilers, HotSpot and OpenJ9 virtual machines, GraalVM native-image compilation, garbage collectors (ZGC, Shenandoah, G1), and cross-platform SDK management utilities.

**Examples** include Oracle Java Development Kit (JDK), Eclipse Temurin, Amazon Corretto, Azul Zulu, Red Hat OpenJDK, Microsoft Build of OpenJDK, BellSoft Liberica, SapMachine, IBM Semeru, and JetBrains Runtime (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active open-source OpenJDK build, alternative JVM implementation, ahead-of-time native compiler, JDK version manager, and JVM diagnostic/build tool — ideal for Java architects, backend engineers, DevOps teams, and cloud-native developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Java SE & Oracle Cloud Java Management Service (JMS)](https://oracle.com)**  
  Official commercial Oracle JDK distribution paired with Oracle Cloud Infrastructure's Java Management Service for fleet-wide JVM inventory, security patching, and performance telemetry.

- **[Azul Platform Core & Azul Platform Prime](https://azul.com)**  
  Enterprise-supported Zulu OpenJDK builds and high-performance Zing JVM featuring the C4 pauseless garbage collector and Falcon LLVM-based JIT compiler.

- **[Red Hat build of OpenJDK (Enterprise Support)](https://redhat.com)**  
  Commercially supported, security-hardened OpenJDK distribution tightly integrated with Red Hat Enterprise Linux (RHEL) and OpenShift workloads.

- **[BellSoft Liberica JDK (Enterprise & NIK)](https://bell-sw.com)**  
  Enterprise-supported, TCK-verified OpenJDK distribution featuring Liberica Native Image Kit (GraalVM-based) and lightweight Alpaquita Linux containers.

- **[IBM Semeru Runtime Certified Edition](https://ibm.com)**  
  Enterprise-supported Java runtime powered by the Eclipse OpenJ9 JVM, engineered for low memory footprint, fast startup, and IBM Cloud/WebSphere compatibility.

- **[GraalVM Enterprise (Oracle GraalVM)](https://graalvm.org)**  
  High-performance polyglot JDK and Ahead-of-Time (AOT) Native Image compiler delivering instant startup and minimal memory overhead for cloud microservices.

- **[Amazon Corretto (AWS Managed Runtimes)](https://amazon.com)**  
  No-cost, multi-platform, production-ready distribution of OpenJDK backed by AWS long-term support and native integration with AWS Lambda and ECS.

- **[Microsoft Build of OpenJDK (Azure Managed Java)](https://microsoft.com)**  
  No-cost, long-term supported OpenJDK distribution optimized for cloud and enterprise workloads across Azure App Service, AKS, and Windows/Linux.

- **[New Relic / Datadog JVM Cloud APM](https://datadoghq.com)**  
  Cloud-hosted JVM runtime observability platforms providing continuous Java Flight Recorder (JFR) profiling, GC telemetry, and heap diagnostics.

- **[Gradle Enterprise / Develocity Cloud](https://gradle.com)**  
  Cloud-hosted developer productivity and build acceleration platform offering distributed build caching, test distribution, and failure analytics for JVM teams.

## Open-Source GitHub Projects

- **[OpenJDK (`openjdk/jdk`)](https://github.com)**  
  The official, reference open-source implementation of the Java Platform, Standard Edition (Java SE), maintained under the GPLv2+Classpath Exception.

- **[Eclipse Temurin (Adoptium)](https://github.com)**  
  Vendor-neutral, TCK-certified, community-driven open-source OpenJDK binaries produced by the Eclipse Adoptium Working Group across all major platforms.

- **[Amazon Corretto (`corretto/corretto-21` / `corretto-jdk`)](https://github.com)**  
  Open-source, TCK-certified OpenJDK distribution maintained by Amazon with upstream backports, cryptographic enhancements, and long-term security patches.

- **[Eclipse OpenJ9](https://github.com)**  
  Independent, enterprise-grade open-source Java Virtual Machine implementation engineered for low memory footprint, fast startup, and cloud elasticity.

- **[IBM Semeru Runtime Open Edition](https://github.com)**  
  Open-source OpenJDK class libraries paired with the Eclipse OpenJ9 JVM, offering small container footprints and shared class cache optimizations.

- **[GraalVM Community Edition (`oracle/graal`)](https://github.com)**  
  Open-source high-performance JDK and Native Image compiler converting Java bytecode into standalone native executables with sub-second startup.

- **[Mandrel (Red Hat)](https://github.com)**  
  Downstream open-source distribution of GraalVM Community Edition maintained by Red Hat specifically for compiling Quarkus and cloud-native Java apps to native binaries.

- **[SapMachine (SAP)](https://github.com)**  
  Open-source, TCK-certified OpenJDK distribution maintained and supported by SAP for enterprise cloud and on-premise Java workloads.

- **[JetBrains Runtime (`JetBrains/JetBrainsRuntime`)](https://github.com)**  
  Open-source OpenJDK fork enhanced by JetBrains with improved HiDPI rendering, Wayland/macOS support, font ligatures, and DCEVM hot-swapping for desktop Java IDEs.

- **[Alibaba Dragonwell](https://github.com)**  
  Downstream open-source OpenJDK distribution developed by Alibaba featuring Wisp lightweight coroutines, JWarmUp JIT preheating, and elastic heap optimizations.

- **[Tencent Kona JDK](https://github.com)**  
  Open-source, TCK-certified OpenJDK distribution maintained by Tencent optimized for large-scale cloud data centers, big data, and microservice workloads.

- **[Gluon GraalVM / JavaFX (`openjdk/jfx`)](https://github.com)**  
  Open-source client application platform and media/UI toolkit for building cross-platform desktop and mobile Java applications.

- **[SDKMAN! (`sdkman/sdkman-cli`)](https://github.com)**  
  Ubiquitous open-source CLI tool for managing parallel versions of multiple JDK distributions (Temurin, Corretto, GraalVM, Zulu, Semeru) and JVM build tools.

- **[jEnv](https://github.com)**  
  Lightweight open-source command-line utility for switching and managing `JAVA_HOME` across multiple installed JDK versions per shell or project directory.

- **[Jabba](https://github.com)**  
  Cross-platform open-source Java Version Manager written in Go (inspired by nvm) supporting macOS, Linux, and Windows without external dependencies.

- **[Foojay Disco API (`foojayio/discoapi`)](https://github.com)**  
  Open-source discovery service and REST API indexing metadata, download links, and vulnerability status across all major OpenJDK distributions.

- **[Eclipse Mission Control (JMC)](https://github.com)**  
  Open-source profiling, diagnostics, and flight-recording analysis tool built into OpenJDK for low-overhead production JVM performance troubleshooting.

- **[async-profiler](https://github.com)**  
  Low-overhead open-source sampling CPU and heap allocation profiler for Java that avoids the Safepoint bias problem using `perf_events` and AsyncGetCallTrace.

- **[Apache Maven](https://github.com)**  
  Industry-standard open-source software project management, dependency resolution, and build automation tool for the Java ecosystem.

- **[Gradle Build Tool](https://github.com)**  
  High-performance, extensible open-source build automation system featuring incremental builds, Kotlin/Groovy DSLs, and JVM toolchain auto-provisioning.

### Additional Strong Open-Source Options

- **[OpenRewrite](https://github.com)** for automated open-source source-code refactoring and seamless JDK version migrations (e.g., Java 8/11 to 21/25).
- **[CRaC (Coordinated Restore at Checkpoint)](https://github.com)** for OpenJDK checkpoint/restore APIs enabling microsecond Java application startup on Linux containers.
- **[JBang](https://github.com)** for running self-contained Java source files as scripts with automatic JDK downloading and dependency resolution.
- **[VisualVM](https://github.com)** for an all-in-one open-source visual troubleshooting tool integrating heap dumps, thread analyzers, and JMX monitoring.
- **[Testcontainers for Java](https://github.com)** for lightweight, throwaway Docker containers powering integration tests across JDK builds.

**Frameworks for building custom systems**: Combine **Eclipse Temurin** or **Amazon Corretto** (production OpenJDK runtime), **GraalVM CE / Mandrel** (AOT native compilation), **SDKMAN!** (developer & CI JDK version management), **Apache Maven** or **Gradle** (build & toolchain provisioning), and **Eclipse Mission Control + async-profiler** (production JVM diagnostics) for a complete open-source Java SDK & Runtime stack.

## How to Contribute

1. Fork the repo.
