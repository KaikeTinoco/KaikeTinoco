<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

# Kaike Tinoco (`kaikdev`)

**Backend & Local AI Developer · Web Engineering on Cloudflare Edge**

[![Portfolio](https://img.shields.io/badge/Portfolio-kaikdev.pages.dev-111827?style=flat-square&logo=cloudflarepages&logoColor=white)](https://kaikdev.pages.dev/en/)
![Location](https://img.shields.io/badge/Campo%20Grande%2C%20Brazil-Remote-1f2937?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-Portuguese%20%7C%20English%20(Fluent)-1f2937?style=flat-square)

---

## About

**Systems Analysis & Development (ADS)** undergraduate at **Faculdade Insted** (Brazil) and self-taught developer focused on **Java/Spring Boot**, **Python/FastAPI**, **PostgreSQL**, and **Local AI (Ollama/RAG)**.

I bring backend engineering rigor — clean data modeling, security, automated testing, and lean operational costs — both to APIs and automation pipelines and to custom web products deployed on Cloudflare Edge.

---

## Featured Projects

### Grillby (`MyJarvis`) — Modular Local AI Personal Assistant
> `Private repository` · `Active development` · **FastAPI · Python · Ollama · SQLModel · React 19 · TypeScript · Tailwind CSS v4 · ReportLab**

Modular personal assistant running 100% locally, built around an agent orchestrator with an extensible `SkillDispatcher` and local LLM inference via **Ollama**.
- **Backend & Agents:** Async FastAPI service with SQLite/SQLModel persistence, a background `SchedulerService` for reminders and tasks, AI-assisted job discovery/analysis, and OAuth/email integration.
- **Career Automation:** Programmatic monochrome PDF resume generation via ReportLab backed by a structured master profile.
- **Frontend:** Modern React 19 + TypeScript + Tailwind CSS v4 dashboard served alongside the API.

---

### Camelódromo Digital — University Capstone Project (Faculdade Insted)
> [Case Study & Screens](https://kaikdev.pages.dev/en/projects/camelodromo-digital) · `Field Research + Functional Prototype` · **React 19 · TypeScript 5.8 · Vite 6 · Recharts**

Platform designed by a 4-student ADS team to modernize vendor discovery and private inventory tracking for **473 vendor stalls** at Campo Grande's traditional popular market (~5,000 daily visitors).
- **On-site Field Validation:** Interviews with **33 merchants** showed that **78.8%** still tracked inventory on paper notebooks and **27%** dealt with weak indoor cellular signal. The proposal achieved **67% adoption approval** (**3.94/5** average score) and was presented in person to the market's presidency.
- **Prototype & Engineering:** Three isolated role flows (**Buyer** storefront without mandatory login, **Merchant** dual-access workspace with LGPD-aligned private inventory and 60-day sales analytics, and **Admin** anti-fraud console issuing individual verification codes per stall), plus built-in accessibility controls (font scaling, live SVG color-blindness filters, and Portuguese audio description).
- **Planned Architecture:** Evolving into a **Java / Spring Boot** + **PostgreSQL** backend and **Flutter** mobile app in upcoming semesters.

---

### LaiLumi — Custom Digital Storefront & Admin Panel at $0/mo
> [Live Site](https://lailumi.pages.dev/) · [Case Study](https://kaikdev.pages.dev/en/projects/lailumi) · `Private code (real client)` · **React 18 · Vite 6 · Cloudflare Pages Functions · Workers KV**

Live pilot built for a real jewelry & accessories store, pairing a fast mobile-first storefront and structured WhatsApp ordering with a self-managed admin panel at zero monthly hosting cost.
- **Zero Hosting Fees:** Catalog JSON and compressed product photos stored serverlessly on **Cloudflare Workers KV** via Pages Functions.
- **Security & Performance:** Constant-time (*timing-safe*) admin authentication, strict MIME/payload validation, and a client-side HTML5 `<canvas>` compression pipeline resizing to 1080px and encoding **WebP** (~60–140 KB, with automatic JPEG fallback).
- **Reliability:** Core API logic and WhatsApp order formatting isolated into pure modules covered by native Node unit tests (`node --test`).

---

## Backend Core & AI Labs

Public repositories focused on API architecture, business-rule modeling in Java/Spring Boot, microservices, and local AI/RAG pipelines:

| Project | Stack | Highlights | Link |
| :--- | :--- | :--- | :--- |
| **Hotel Management API** | `Java 17` · `Spring Boot 3` · `PostgreSQL` | Layered REST API for hotel operations: guest registration, check-in/checkout, stay calculation, and booking rules. | [Repository](https://github.com/KaikeTinoco/hotel) |
| **RPG Campaign Microservices** | `Java` · `Spring Boot` · `Python` · `AI` | Central campaign management API integrated with generative [story](https://github.com/KaikeTinoco/Bot-Gerador-de-Hist-ria) and [character](https://github.com/KaikeTinoco/Bot-Gerador-de-Personagens) bots. | [Repository](https://github.com/KaikeTinoco/API-controle-campanhas-rpg) |
| **Java Backend Challenges** | `Java` · `Spring Boot` | Technical backend challenges focused on business rules, input validation, and clean architecture. | [PicPay](https://github.com/KaikeTinoco/Desafio-PicPay) · [Tools](https://github.com/KaikeTinoco/Tools-Java-Challenge) |
| **Industrial RAG Pipeline** | `Python` · `ChromaDB` · `Ollama` · `Streamlit` | 100% local RAG pipeline built at a Hackathon for industrial machinery data analysis with an interactive dashboard. | *Hackathon* |

---

## Education & Practical Experience

- **Faculdade Insted (Campo Grande, MS)** — *Associate Degree in Systems Analysis & Development (ADS)* · In progress (Capstone Phase 1 completed).
- **Automation & AI in Production Workflows** — Built Python automation pipelines for high-volume data reconciliation across internal systems with dynamic header detection and business-rule matching, alongside iterative Portuguese prompt engineering for compliance triage *(sensitive details omitted in compliance with Brazilian LGPD)*.

---

## Tech Stack

| Domain | Technologies & Tools |
| :--- | :--- |
| **Backend Core** | `Java 17/21` · `Spring Boot 3` · `Spring Data JPA` · `Hibernate` · `Spring Security` · `JWT` · `JUnit` · `Swagger/OpenAPI` |
| **Python, Automation & AI** | `Python` · `FastAPI` · `SQLModel` · `Ollama` · `RAG` · `ChromaDB` · `Playwright` · `pandas` · `ReportLab` · `pytest` |
| **Data & Infrastructure** | `PostgreSQL` · `SQLite` · `SQL (Normalized up to 4NF)` · `Docker` · `Cloudflare Pages / Functions / KV` · `Linux (Fedora/Bash)` · `Git` |
| **Web & Frontend** | `TypeScript` · `React 18/19` · `Astro` · `Vite` · `Tailwind CSS` · `Recharts` |

---

## Contact

Full case studies, engineering breakdowns, and direct contact for projects or opportunities are centralized on my portfolio:

**[kaikdev.pages.dev →](https://kaikdev.pages.dev/en/)**
