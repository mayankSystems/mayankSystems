<p align="center">
    <img src="github_cover.png" alt="mayankSystems Profile Banner" width="100%"/>
    <h1 align="center">Hi, I'm Mayank Gupta 👋</h1>
    <h3 align="center">Senior Backend Engineer from India 🇮🇳</h3>
</p>

**Distributed Systems · Java · Spring Boot · Kafka · Microservices · Payments**

Backend engineer with 4+ years building high-availability, high-throughput systems in fintech and enterprise automation. I design for scale, own outcomes end-to-end, and ship with measurable impact.

📍 Bengaluru, India · [LinkedIn](https://linkedin.com/in/mayanksystems) · [Portfolio](https://mayankgupta-portfolio.vercel.app/) · [Email](mailto:ce.mayank8@gmail.com) · [LeetCode](https://leetcode.com/u/mayankSystems) · [HackerRank](https://www.hackerrank.com/profile/dev_mayank8) · [GfG](https://www.geeksforgeeks.org/profile/mayanksystems)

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

**Languages** · Java 17+ · Python · SQL · Bash

**Backend** · Spring Boot · Spring Cloud · Spring Security · Spring Data JPA · Hibernate · OAuth2 / JWT · REST APIs · Resilience4j

**Messaging** · Apache Kafka · Event-Driven Architecture · Dead Letter Topics · Kafka Streams

**Databases** · PostgreSQL · MySQL · Oracle SQL · MongoDB · Redis · H2

**Cloud & Infra** · AWS (EC2, RDS, S3, EKS) · Docker · Kubernetes · Jenkins · CI/CD · Prometheus · Grafana · Liquibase

**Practices** · Microservices · Distributed Systems · TDD · SOLID · System Design (HLD/LLD) · Agile/Scrum

---

## 🚀 Featured Projects

### [Finvista Nexus](https://github.com/mayankSystems/finvista-nexus) — Cloud-Native Banking Platform
🏷️ *Spring Boot · Spring Cloud · MySQL · Docker · OAuth2 · Spring Security · JUnit 5*

Full microservices banking platform with three domain services (Accounts, Loans, Cards), API Gateway, and Config Server.

- **OAuth2 Authorization Code** flow for user authentication; **Client Credentials** for service-to-service calls — no user credentials ever touch downstream services
- JWT validation at the gateway layer; method-level `@PreAuthorize` per endpoint
- Containerized via Docker Compose; images on Docker Hub; full Swagger/OpenAPI documentation
- **95%+ test coverage** via JUnit 5 + Mockito + Testcontainers

> Key engineering decision: used Spring Cloud Gateway as the single entry point — all inter-service OAuth2 token exchange is internal, keeping the surface area for auth vulnerabilities minimal.

---

### [Project Chess](https://github.com/mayankSystems/projectchess) — Chess Engine in Java
🏷️ *Java · Swing/AWT · OOP · Strategy / Factory / Observer Patterns · SOLID*

Complete chess engine with GUI, full rule enforcement, and clean domain design.

- **Strategy pattern** per piece type — each piece implements its own `canMoveTo()` rule; the board calls the piece's strategy, no switch/case in game logic
- Check detection: tests all possible moves post-move to verify king safety
- Full coverage: check, checkmate, stalemate, castling, en passant, pawn promotion
- Clean separation between game domain logic and Swing presentation layer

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

## 👨🏻‍💻 Engineering Focus

Currently deepening expertise in:
- **Card Authentication & Payment Security** — EMV 3DS2 (ACS / DS / 3DS Server), Visa Payment Passkey (FIDO), CoFT/network tokenization, PCI-DSS compliance, and JWE/MLE
- **Payment Analytics at Scale** — ClickHouse & Metabase pipelines, real-time success-rate (SR) telemetry, and error-code attribution across multi-tenant bank estates
- **High-Availability Distributed Systems** — Kafka idempotency and lag management, rate limiting (Nginx/Cloudflare), disaster recovery (DR), and resilient microservices architecture

---

## 🎓 Education & Credentials

🎓 **M.Tech** — NIT Warangal (GPA: 8.07/10)
🎓 **B.Tech** — NSUT West Campus, GGSIPU (GPA: 8.40/10)
🏆 **GATE CE 2020** — AIR 3770 · 97th Percentile · Score 586
🥇 **Gold Medal** — Geotechnical Engineering Lab, IIT Bombay 2018 (Top 5%)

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
