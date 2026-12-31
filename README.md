<div align="center">
  <img src="github_cover.png" alt="mayankSystems Profile Banner" width="100%" />

  <h1>Hi, I'm Mayank Gupta 👋</h1>
  <h3>Backend Software Engineer &nbsp;·&nbsp; Payments, 3DS2 & Distributed Systems</h3>

  <p>
    <a href="https://linkedin.com/in/mayankSystems"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://mayankgupta-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
    <a href="mailto:ce.mayank8@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
    <a href="https://leetcode.com/u/mayankSystems"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
    <a href="https://www.hackerrank.com/profile/dev_mayank8"><img src="https://img.shields.io/badge/HackerRank-00EA64?style=flat-square&logo=hackerrank&logoColor=black" alt="HackerRank" /></a>
    <a href="https://www.geeksforgeeks.org/profile/mayanksystems"><img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=flat-square&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
  </p>

  <p>
    <code>Java</code> &nbsp;·&nbsp; <code>Spring Boot</code> &nbsp;·&nbsp; <code>EMV 3DS2</code> &nbsp;·&nbsp; <code>Apache Kafka</code> &nbsp;·&nbsp; <code>PCI-DSS</code> &nbsp;·&nbsp; <code>ClickHouse</code> &nbsp;·&nbsp; <code>AWS / K8s</code>
  </p>
</div>

---

> Backend Software Engineer with **4+ years** building high-availability, PCI-DSS-compliant distributed systems across fintech and enterprise automation. Currently at **PayU**, working on a multi-tenant **EMV 3-D Secure (3DS2)** platform processing **7–10M authentications/month** across **10 partner banks**.

📍 Bengaluru, India &nbsp;·&nbsp; `System Design (HLD/LLD)` &nbsp;·&nbsp; `Payments & Card Authentication` &nbsp;·&nbsp; `High-Throughput APIs`

---

## 🏗️ What I Build

Systems that handle real load with real consequences:

- **EMV 3-D Secure (3DS2) Platform** @ PayU — multi-tenant card authentication server handling **7–10M authentications/month** across 10 partner bank estates (peak **182 TPS**), featuring **Visa Payment Passkey (FIDO)** and **FlashPay** tokenized-payment flows
- **Payment Success-Rate Analytics Pipeline** @ PayU — automated reporting over 3DS and PG transaction data in **ClickHouse & Metabase**, baselining estate SR (~85% fully-authenticated) and isolating network error codes impacting bank SR by **+3–10 pp**
- **PCI-DSS Security & Operations Hardening** @ PayU — remediated **132 vulnerabilities to zero** in a Spring Boot user-admin service (+61 in HDFC 3DSS), fixed a critical account-takeover flaw, and deployed multi-tier rate limiting (Nginx/Cloudflare) with centralized **SIEM** auditing
- **Enterprise Job Orchestration** @ HCLSoftware — Kafka-driven event infrastructure processing **150K+ events/day** with zero message loss and peak consumer lag cut from **~3,000 → <200 messages**
- **HDFC Bank EOD Reporting** — SQL optimization reducing report generation **25 min → < 5 min (80% faster)** via parallel execution and resource-aware job sequencing
- **CI/CD Overhaul** — Jenkins + Docker pipeline shrinking deployment time **120 min → 20 min (6×)**; enforced TDD with JUnit 5/Mockito (**85%+ coverage**)

---

## 💻 Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Payments & Auth** | EMV 3-D Secure (3DS2), 3DS Server, ACS / Directory Server, Visa Payment Passkey (FIDO), Card-on-File & Network Tokenization (CoFT), Visa / Mastercard / RuPay, EMVCo |
| **Security & Compliance** | PCI-DSS, OAuth2 / JWT, Spring Security, JWE / JOSE, Message-Level Encryption (MLE), SAST / DAST, SBOM, Rate Limiting, Key & Cert Management, SIEM |
| **Languages & Data** | **Java** (Primary), C++, Python, SQL, Bash · MySQL, PostgreSQL, Oracle SQL, MongoDB, Redis, ClickHouse, Metabase |
| **Frameworks & Arch** | Spring Boot, Spring Cloud, Spring Data JPA, Spring MVC, Hibernate, Vert.x, Resilience4j, Apache Kafka, Microservices, Event-Driven Architecture, REST APIs, HLD/LLD |
| **Cloud & DevOps** | AWS (EC2, RDS, S3), Docker, Kubernetes (K8s), Nginx, Cloudflare, Jenkins, CI/CD, Linux, Prometheus, Grafana, Kibana / ELK, JUnit 5, Mockito |

---

## 🎯 Career Highlights

**PayU Digital Labs** — Software Engineer *(Mar 2026 – Present)*
- Designed and implemented **Visa Payment Passkey (FIDO)** authentication end-to-end across the 3DS Server and wrapper services, covering seamless and non-seamless registration and recurring payment flows
- Delivered **FlashPay** tokenized-payment integration to production across 3 services (`3ds-server-api-boot`, `3ds-entity`, `pg-data-reader`) and co-authored the **EMV 3DS Express Pay V3** API spec for partner-bank integration
- Built an automated **ClickHouse/Metabase** payment success-rate analytics pipeline replacing manual reporting across **10 partner banks**, surfacing merchant-, aggregator-, and error-code-level failure breakdowns at **182 TPS** peak throughput
- Drove a PCI-DSS-regulated user-admin service to a **zero-vulnerability state** (132 closed, plus 61 across the HDFC 3DSS codebase), remediated a critical production account-takeover vulnerability, and rolled out centralized **SIEM logging & Grafana alerting** across 6 bank environments
- Led production rollouts across **6 infrastructure estates** spanning 10 partner banks (primary & DR data centres), owning change governance and root-causing critical downstream authorization incidents

**HCLSoftware** — Senior Software Engineer *(Aug 2022 – Mar 2026)*
- Delivered 10+ production REST APIs serving **50,000+ daily transactions at 99.95% uptime**; reduced defect rate by **30%** via SOLID, OOP, and GoF design patterns
- Led a 5-engineer team to re-architect HDFC Bank's EOD reporting pipeline — **80% faster** generation using Oracle SQL optimization and parallel execution, eliminating overnight SLA breaches
- Built Kafka event-driven orchestration (HCL UnO) automating 100% of manual job triggers — **3× throughput (150K+ events/day), zero message loss**, and consumer lag reduced from **~3,000 → <200 messages**
- Established Jenkins + Docker CI/CD compressing release cycles **6×** (2 hrs → 20 min); enforced TDD via JUnit 5 / Mockito achieving **85%+ coverage**; resolved **350+ defects** sustaining 99.9% stability

---

## 🚀 Featured Projects

### [Finvista Nexus](https://github.com/mayankSystems/finvista-nexus) — Cloud-Native Banking Platform
`Spring Boot` `Spring Cloud` `MySQL` `Docker` `OAuth2` `Spring Security` `JUnit 5`

Full microservices banking platform with three domain services (Accounts, Loans, Cards), API Gateway, and Config Server.
- **OAuth2 Authorization Code** flow for user authentication; **Client Credentials** for service-to-service calls — no user credentials ever touch downstream services
- JWT validation at the gateway layer; method-level `@PreAuthorize` per endpoint
- Containerized via Docker Compose; images on Docker Hub; full Swagger/OpenAPI documentation
- **95%+ test coverage** via JUnit 5 + Mockito + Testcontainers

> Key engineering decision: used Spring Cloud Gateway as the single entry point — all inter-service OAuth2 token exchange is internal, keeping the surface area for auth vulnerabilities minimal.

---

### [Project Chess](https://github.com/mayankSystems/projectchess) — Chess Engine in Java
`Java` `Swing/AWT` `OOP` `Strategy / Factory / Observer` `SOLID`

Complete chess engine with GUI, full rule enforcement, and clean domain design.
- **Strategy pattern** per piece type — each piece implements its own `canMoveTo()` rule; the board calls the piece's strategy, no switch/case in game logic
- Check detection: tests all possible moves post-move to verify king safety
- Full coverage: check, checkmate, stalemate, castling, en passant, pawn promotion
- Clean separation between game domain logic and Swing presentation layer

---

## 🎓 Education & Certifications

| Degree / Credential | Institution / Issuer | Period | Score / Details |
| :--- | :--- | :---: | :--- |
| 🎓 **M.Tech**, Construction Tech & Management | National Institute of Technology, Warangal (NIT-W) | 2020 – 2022 | **8.07 / 10.0** |
| 🎓 **B.Tech**, Civil Engineering | NSUT West Campus (formerly G.E.C. Delhi), GGSIPU | 2016 – 2020 | **8.40 / 10.0** |

**Certifications & Achievements**
- 📜 **Master Microservices with Spring Boot, Docker & Kubernetes** — Udemy *(Mar 2026)*
- 📜 **Spring Boot 3, Spring 6 & Hibernate** — Udemy *(Jun 2024)*
- 🏆 **GATE CE 2020** — All India Rank **3770** · **97th Percentile** · Score **586**
- 🥇 **Gold Medal** — Geotechnical Engineering Lab, IIT Bombay 2018 *(Top 5%)*

---

## 👨🏻‍💻 Engineering Focus

- **Card Authentication & Payment Security** — EMV 3DS2 (ACS / DS / 3DS Server), Visa Payment Passkey (FIDO), CoFT/network tokenization, PCI-DSS compliance, and JWE/MLE
- **Payment Analytics at Scale** — ClickHouse & Metabase pipelines, real-time success-rate (SR) telemetry, and error-code attribution across multi-tenant bank estates
- **High-Availability Distributed Systems** — Kafka idempotency and lag management, rate limiting (Nginx/Cloudflare), disaster recovery (DR), and resilient microservices architecture

---

<div align="center">
  <a href="https://github.com/mayankSystems">
    <img src="https://github-stats-extended.vercel.app/api?username=mayankSystems&show_icons=true&count_private=true&theme=github_dark&hide_border=true&hide=stars" alt="GitHub Stats" />
  </a>
  &nbsp;
  <a href="https://github.com/mayankSystems">
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=mayankSystems&langs_count=6&layout=compact&theme=github_dark&hide_border=true" alt="Top Languages" />
  </a>
</div>
