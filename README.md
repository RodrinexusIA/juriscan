<p align="center">
  <img src="./assets/banner-white.svg" width="100%" alt="JURISCAN: explainable AI that finds, checks and delivers precatórios and RPVs from 60 public court data indices" />
</p>

<p align="center">
  <a href="https://www.juriscan.com.br"><img src="https://img.shields.io/badge/Website-juriscan.com.br-0B1426?style=for-the-badge&labelColor=B38D3A" alt="Website" /></a>
  <img src="https://img.shields.io/badge/Status-In%20production-0B1426?style=for-the-badge&labelColor=B38D3A" alt="In production" />
  <img src="https://img.shields.io/badge/Code-Private-0B1426?style=for-the-badge&labelColor=B38D3A" alt="Private code" />
  <a href="https://github.com/RodrinexusIA"><img src="https://img.shields.io/badge/Built%20by-Rodrigo%20Fabr%C3%ADcio%20Velozo-0B1426?style=for-the-badge&labelColor=B38D3A" alt="Built by Rodrigo Fabrício Velozo" /></a>
</p>

---

## Overview

**JURISCAN** is an intelligence platform for court-ordered government debts in Brazil (*precatórios* and RPVs). It reads **60 public DataJud/CNJ indices** (27 state, 6 federal, 24 labor and 3 superior courts), matches each case to a buyer's investment thesis, scores it with **explained factors** and delivers it through a CRM, exports and a B2B REST API.

In legal work, a number without a source is worthless. Every field JURISCAN delivers keeps its **origin**, can be **checked**, and has **history**.

> This is the public showcase. The product code is private to protect IP and personal data; no source code, proprietary integrations, credentials or real personal data live here.

<p align="center">
  <img src="./assets/stats.svg" width="100%" alt="60 court data indices, 2,200+ automated tests, 5 engine layers, 1 engineer from design to deploy" />
</p>

### O problema

Quem compra precatório perde tempo com lista fria: crédito já cedido, já pago, desatualizado ou fora da tese. A JURISCAN audita os processos que o cliente já fechou, levanta os critérios que mais negociam e entrega só crédito filtrado para aquela tese, com credor identificado, ofício conferido onde o tribunal publica, fonte e data. Nada de lista fria.

## The path of every credit

<p align="center">
  <img src="./assets/journey.svg" width="100%" alt="Six steps: capture, cross-match, AI reading, score, verification, delivery" />
</p>

## Platform architecture

<p align="center">
  <img src="./assets/architecture.svg" width="100%" alt="JURISCAN architecture: sources, ingestion, intelligence, agents and QA, delivery, with cross-cutting security, lineage, observability and billing" />
</p>

## Engineering highlights

<p align="center">
  <img src="./assets/highlights.svg" width="100%" alt="Explained score, predictive engine, opportunity engine, operator agent, independent auditor, golden set, JURIS IA, smart search" />
</p>

## Agentic operations

<p align="center">
  <img src="./assets/agentic.svg" width="100%" alt="Operator agent: request, read-only plan, human approval, budget-capped execution, independent audit, golden-set measurement" />
</p>

## Product

<p align="center">
  <img src="./assets/engineering.png" width="88%" alt="Engineering section of juriscan.com.br: how JURISCAN finds, cross-matches and delivers each credit" />
</p>

## Security, privacy and LGPD

| Principle | In practice |
|---|---|
| **Data minimization** | Only fields a buyer needs to decide; contact data revealed on delivery, not before |
| **Least privilege** | Separate roles for clients, staff and workers; API keys with plan quotas |
| **Audit trail** | Collection runs, approvals and deliveries are logged with author and date |
| **Lineage** | Every delivered field points to the public source it came from |
| **Secrets hygiene** | Credentials never versioned; demo and production environments kept apart |
| **Transport security** | HTTPS everywhere and hardened headers |

The published privacy policy, terms and security page are at [juriscan.com.br](https://www.juriscan.com.br).

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,nextjs,react,ts,tailwind,docker&theme=dark" alt="Python, FastAPI, PostgreSQL, Redis, Next.js, React, TypeScript, Tailwind, Docker" />
  <br/><br/>
  <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" alt="Celery" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white" alt="Sentry" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway" />
</p>

| Layer | Technology |
|---|---|
| API | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic |
| Workers | Celery with Redis broker, idempotent capture jobs |
| Data | PostgreSQL with source lineage on every field |
| AI | LLM APIs for case reading and drafting; rule-based, tested parsing for search |
| Frontend | Next.js, React, TypeScript, Tailwind |
| Ops | Docker, Railway, Sentry, 2,200+ automated backend tests |

## Recent engineering updates

<details open>
<summary><b>November 2026</b></summary>
<br/>

- **Golden set** for engine metrics, with client, official and staff claims (evaluation baseline)
- **Independent auditor** that blocks lot approval before any paid contact lookup
- **Opportunity engine** with conversion score and contact outcome tracking
- **Operator agent** in the admin: read-only planning, human approval, per-provider spend caps
- **New official sources** approved for TRF1, TRF3, TRF5, TJRJ, TJRS, TJBA and TJES lists
- **"Paid but not withdrawn"** triage from official payment data
- Direct links from every case to the court's own system
- New institutional site with an engineering section and published security page

</details>

## Author

**Rodrigo Fabrício Velozo**, founder and engineer of JURISCAN.
[GitHub](https://github.com/RodrinexusIA) · [LinkedIn](https://www.linkedin.com/in/rodrigo-fabricio-velozo-63256b37b) · [juriscan.com.br](https://www.juriscan.com.br)

> 🇧🇷 JURISCAN: inteligência sobre precatórios e RPVs com dados oficiais do CNJ. Este repositório é a vitrine pública; o código do produto é privado.

## License

The text and images in this repository are portfolio material. No right to use the JURISCAN name, brand or software is granted.

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="" />
</p>
