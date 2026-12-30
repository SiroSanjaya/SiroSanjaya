<!-- Profile README for github.com/SiroSanjaya -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,100:2c7a9b&height=180&section=header&text=Muhamad%20Sirojudin&fontColor=ffffff&fontSize=42&fontAlignY=35" alt="Muhamad Sirojudin" width="100%" />
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2C7A9B&center=true&vCenter=true&width=600&lines=Full-Stack+Software+Engineer;Backend-leaning+%E2%80%A2+UTC%2B7;Factory+apps%2C+HR+systems%2C+integrations" alt="Full-Stack Software Engineer, backend-leaning, UTC+7" />
  <p>
    <a href="https://sirosanjaya.lovable.app"><img src="https://img.shields.io/badge/Portfolio-2C7A9B?style=for-the-badge" alt="Portfolio" /></a>
    <a href="https://www.linkedin.com/in/muhamad-sirojudin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
    <a href="mailto:m.sirojudin220@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>

| 4+ years | 17 mobile apps | 600+ employees | 40+ internal apps |
| :---: | :---: | :---: | :---: |
| software development | factory floor | on the HR platform | using shared services |

</div>

---

## Professional Summary

I build and maintain business applications across frontend, backend, databases, and integrations. My experience includes factory-floor applications, HR systems, workflow automation, document generation, API integrations, and production support.

I have 4+ years of software development experience across full-time and freelance work. I am based in Indonesia (UTC+7) and open to remote opportunities that can hire in Indonesia.

## Engineering Experience

- **Factory operations:** Owned the lifecycle of 17 factory-floor mobile applications using React Native/Expo and Java Android, including RFID/barcode scanning and real-time synchronization.
- **HR technology:** Designed and deployed an HRMS/LMS/payroll platform supporting 600+ employees, using CodeIgniter 4 and PostgreSQL.
- **Reusable services:** Built a configurable approval workflow engine and a centralized PDF generation service adopted across 40+ internal applications.
- **Process automation:** Developed a General Affairs automation system associated with a reported 90% reduction in administrative overhead.
- **Data and reliability:** Migrated a Fixed Asset module from SQL Server to PostgreSQL and optimized stored procedures that caused cross-application blocking and timeouts.
- **Quality engineering:** At eFishery, worked on pre-release quality checks, API testing, and release reliability.

*Work examples describe professional experience. Employer-owned source code, data, and internal architecture are not published here.*

## Core Technologies

<div align="center">
  <p>
    <img src="https://skillicons.dev/icons?i=ts,js,nodejs,express,php,laravel,react,nextjs,tailwind&perline=9" alt="TypeScript, JavaScript, Node.js, Express, PHP, Laravel, React, Next.js, Tailwind CSS" />
  </p>
  <p>
    <img src="https://skillicons.dev/icons?i=java,androidstudio,postgres,mysql,redis,docker,githubactions,gitlab,gcp&perline=9" alt="Java, Android Studio, PostgreSQL, MySQL, Redis, Docker, GitHub Actions, GitLab, GCP" />
  </p>
</div>

| Area | Technologies |
| --- | --- |
| Backend | Node.js, Express, TypeScript, PHP, Laravel, CodeIgniter |
| Frontend | React, Next.js, JavaScript, TypeScript, Tailwind CSS |
| Mobile | React Native/Expo, Java Android |
| Data | PostgreSQL, MySQL, SQL Server, Firebird, Redis |
| APIs & integrations | REST APIs, webhooks, ERP/WMS, RFID/barcode |
| Delivery | Docker, GitHub Actions, GitLab CI/CD, GCP |
| Applied AI | OpenAI, Gemini, Claude APIs, local LLM integration, SSE streaming |

## How I Typically Build

A generic reference view combining patterns from my work and projects. It does not depict any single production system.

```mermaid
flowchart TB
  subgraph C[Client Layer]
    W[Web Apps<br/>React / Next.js]
    M[Mobile Apps<br/>React Native / Java Android]
    H[RFID / Barcode<br/>Scanners]
  end

  subgraph API[API Layer]
    G[REST APIs<br/>Node.js / PHP]
  end

  subgraph S[Domain and Shared Services]
    B[Business Modules<br/>HR / Operations]
    WF[Approval Workflow<br/>Engine]
    PDF[Centralized PDF<br/>Service]
    AI[AI Integration<br/>LLM APIs / Local LLM]
  end

  subgraph ASYNC[Async Processing]
    Q[[Job Queue<br/>Redis / BullMQ]]
    WK[Workers]
  end

  subgraph DATA[Data Layer]
    DB[(PostgreSQL / MySQL<br/>SQL Server / Firebird)]
  end

  EXT[External Systems<br/>ERP / WMS / Webhooks]

  H --> M
  W -->|HTTPS| G
  M -->|HTTPS and sync| G
  G --> B
  B --> WF
  B --> PDF
  B --> AI
  B -->|long-running jobs| Q
  Q --> WK
  B <--> EXT
  B --> DB
  WF --> DB
  WK --> DB

  subgraph DEL[Delivery]
    direction LR
    GIT[Git] --> CI[CI/CD<br/>GitHub Actions / GitLab] --> DK[Docker] --> ENV[Staging / Production]
  end

  DATA ~~~ DEL
```

## Selected Projects

### 1. CV Optimizer — AI-assisted job-search workspace
[Repository](https://github.com/SiroSanjaya/cv-optimizer) · [Live application](https://cv-optimizer-jet.vercel.app)

A role-specific CV and interview preparation workspace with application tracking.

- React, TypeScript, Vite, Node.js, Express
- PostgreSQL, Prisma, Redis, BullMQ
- Gemini integration
- Docker Compose, automated backend tests, frontend lint/build checks

**Status:** Portfolio project. The repository documents deployment and production-readiness limitations; review the README before using it as a production service.

### 2. CareMatch — Caregiver matching and booking prototype
[Repository](https://github.com/SiroSanjaya/caregiversproject)

A backend-focused prototype for caregiver availability, matching, and booking workflows.

- Node.js, MongoDB
- AWS Lambda, SQS, EventBridge architecture
- Matching and scheduling tests

**Status:** Prototype. AWS resources and production event-source configuration must be provisioned and verified before production use.

### 3. Airline Voucher Seat Assignment
[Repository](https://github.com/SiroSanjaya/TS-Go-Assessment-Test)

A full-stack application that validates aircraft seat layouts and generates unique voucher seat assignments.

- React, TypeScript, Tailwind CSS
- Node.js, Express
- SQLite, Docker Compose

### Additional Product Work

- [Framefolk](https://github.com/SiroSanjaya/Framefolk) — React/Remotion video-editing prototype with AI-assisted story, voice, and asset workflows. The README documents current local middleware and production limitations.

## Engineering Focus

- Designing maintainable APIs and database-backed services
- Building reliable asynchronous and workflow-driven systems
- Improving testing, deployment, and operational visibility
- Integrating AI capabilities into existing software products
- Owning features from requirements through delivery and maintenance

## GitHub Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=SiroSanjaya&theme=github-compact&hide_border=true" alt="GitHub contribution graph" width="100%" />
  <img src="https://streak-stats.demolab.com?user=SiroSanjaya&hide_border=true" alt="GitHub streak" />
</div>

## Contact

- Email: m.sirojudin220@gmail.com
- LinkedIn: https://www.linkedin.com/in/muhamad-sirojudin/
- Portfolio: https://sirosanjaya.lovable.app

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,100:2c7a9b&height=100&section=footer" alt="" width="100%" />
