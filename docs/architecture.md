# Project Architecture Notes

These diagrams are high-level views based on the current repository documentation and manifests. They describe the documented components, not a verified production deployment topology.

## 1. CV Optimizer

```mermaid
flowchart LR
    U[Candidate] --> FE[React + TypeScript + Vite]
    FE --> API[Express + Node.js API]
    API --> DB[(PostgreSQL)]
    API --> ORM[Prisma]
    ORM --> DB
    API --> Q[BullMQ Queue]
    Q <--> R[(Redis)]
    Q --> W[AI Worker]
    W --> AI[Google Gemini]
    API --> JOBS[External Job Listing APIs]
    API --> FE
```

**Responsibilities**
- The React application handles CV workflows, interview practice, job discovery, and application tracking.
- The Express API validates requests and coordinates persistence and integrations.
- Prisma connects the API to PostgreSQL.
- Redis and BullMQ coordinate asynchronous AI jobs processed by a separate worker.
- The worker integrates with Google Gemini.

**Repository:** [cv-optimizer](https://github.com/SiroSanjaya/cv-optimizer)

## 2. Airline Voucher Seat Assignment

```mermaid
flowchart LR
    USER[Campaign Operator] --> UI[React + Vite Frontend]
    UI --> API[Express + Node.js API]
    API --> ROUTES[Voucher API Routes]
    ROUTES --> LOGIC[Seat Assignment and Validation]
    LOGIC --> DB[(SQLite: vouchers.db)]
    DOCKER[Docker Compose] -. runs .-> UI
    DOCKER -. runs .-> API
```

**Responsibilities**
- The React frontend accepts flight, date, passenger, and aircraft details.
- The Express API exposes voucher checking and generation endpoints.
- Seat assignment logic applies aircraft-specific layout constraints and avoids duplicate assignments for a flight/date.
- SQLite persists voucher records.

**Repository:** [TS-Go-Assessment-Test](https://github.com/SiroSanjaya/TS-Go-Assessment-Test)

## 3. SolDev Labs

```mermaid
flowchart LR
    LEARNER[Learner] --> APP[React + TypeScript Application]
    APP --> EDITOR[Monaco Code Editor]
    APP --> AUTH[Supabase Auth and Data]
    APP --> CMS[Sanity CMS]
    APP --> WALLET[Solana Wallet Adapter]
    WALLET --> DEVNET[Solana Devnet]
    DEVNET --> PROGRAM[Anchor Program / On-chain Credentials]
```

**Responsibilities**
- The React application delivers learning paths, course content, challenges, and progress UI.
- Supabase and Sanity provide the documented authentication/data and content-management integrations.
- The wallet adapter connects learners to Solana Devnet features.
- Anchor supports on-chain program interactions.

**Repository:** [soldevlabs](https://github.com/SiroSanjaya/soldevlabs)

## 4. SolKey

```mermaid
flowchart LR
    USER[Developer] --> UI[React Application]
    UI --> WALLET[Solana Wallet Adapter]
    WALLET --> NET[Solana Devnet]
    NET --> ANCHOR[Anchor Program: SolKey]
    ANCHOR --> STATE[(Program Derived Accounts)]
    UI --> DEMO[Interactive Demo]
```

**Responsibilities**
- The web application provides a UI for interacting with the key-management workflow.
- Wallet connections authorize interactions with the Solana program.
- The Anchor program manages on-chain key state, permissions, usage tracking, and revocation.

**Repository:** [key-guardian-guard](https://github.com/SiroSanjaya/key-guardian-guard)

---

## Screenshot capture checklist

Real product screenshots should be captured from the running applications rather than generated from mockups. Suggested files:

| Project | Suggested screenshot files |
| --- | --- |
| CV Optimizer | `cv-optimizer-dashboard.png`, `cv-optimizer-analysis.png` |
| Airline Voucher | `airline-voucher-form.png`, `airline-voucher-results.png` |
| SolDev Labs | `soldevlabs-course-dashboard.png`, `soldevlabs-editor.png` |
| SolKey | `solkey-dashboard.png`, `solkey-key-details.png` |

Recommended capture format: PNG, 1440–1600 px wide, with sample data only. Remove names, email addresses, tokens, wallet secrets, and other personal or confidential data before committing screenshots.
