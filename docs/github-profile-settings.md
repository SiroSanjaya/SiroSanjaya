# GitHub Profile and Repository Metadata

Prepared for the `SiroSanjaya` account. This file records recommended account-level settings and repository metadata.

## Account profile

**Suggested bio**

`Full-Stack Engineer | React.js, Node.js & TypeScript | Building reliable web applications, APIs, and data-driven products.`

**Website and LinkedIn**

Not added to the public README because the exact URLs have not been confirmed. Add only verified profile and portfolio links in [GitHub profile settings](https://github.com/settings/profile).

## Suggested pinned repositories

Pin in this order:

1. [cv-optimizer](https://github.com/SiroSanjaya/cv-optimizer) — AI-assisted career platform.
2. [TS-Go-Assessment-Test](https://github.com/SiroSanjaya/TS-Go-Assessment-Test) — React and Node.js airline voucher application.
3. [soldevlabs](https://github.com/SiroSanjaya/soldevlabs) — Solana developer learning platform.
4. [key-guardian-guard](https://github.com/SiroSanjaya/key-guardian-guard) — on-chain API key management.
5. [Framefolk](https://github.com/SiroSanjaya/Framefolk) — React and Remotion video studio.
6. [caregiversproject](https://github.com/SiroSanjaya/caregiversproject) — full-stack care booking platform; consider pinning only if its public demo and data handling are presentation-ready.

## Repository descriptions and topics

| Repository | Description | Topics |
| --- | --- | --- |
| cv-optimizer | AI-assisted career platform built with React, Node.js, PostgreSQL, Redis, and Gemini. | `react`, `nodejs`, `typescript`, `express`, `postgresql`, `redis`, `bullmq`, `ai` |
| TS-Go-Assessment-Test | Full-stack airline voucher seat assignment app built with React, Express, TypeScript, SQLite, and Docker. | `react`, `nodejs`, `express`, `typescript`, `sqlite`, `docker` |
| soldevlabs | Interactive Solana developer education platform built with React, TypeScript, Anchor, and wallet adapters. | `react`, `typescript`, `solana`, `anchor`, `web3`, `monaco-editor` |
| key-guardian-guard | On-chain API key management prototype on Solana Devnet using Anchor and React. | `solana`, `anchor`, `rust`, `react`, `typescript`, `web3`, `smart-contracts` |
| Framefolk | Browser-based video creation studio built with React, Remotion, and Supabase. | `react`, `remotion`, `video`, `supabase`, `javascript`, `vite` |

## Account-level settings still requiring GitHub UI access

The GitHub file connection used for repository commits does not expose account profile edits, repository pinning, About descriptions/topics, or repository Security & analysis settings.

1. Update the account bio and add verified website/social URLs in [GitHub profile settings](https://github.com/settings/profile).
2. Pin the repositories above from the [profile repositories page](https://github.com/SiroSanjaya?tab=repositories).
3. Edit each featured repository's About section to set the description, project website (where applicable), and topics.
4. Open each repository's [Security & analysis settings](https://github.com/SiroSanjaya/cv-optimizer/settings/security_analysis) and verify Dependabot alerts, Dependabot security updates, and Secret Scanning are enabled where available.

## Automation

- `.github/dependabot.yml` configures weekly dependency version updates where a supported manifest is present.
- `.github/workflows/security.yml` runs Gitleaks on pushes, pull requests, manual runs, and a weekly schedule.
- `.github/workflows/ci.yml` runs project-specific checks on repositories with configured CI.

A Dependabot configuration file enables version-update scheduling. Dependabot alerts and security-update settings are configured separately in repository settings. See the [GitHub Dependabot documentation](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-the-dependabot-yml-file).

## Screenshot assets

Capture genuine screenshots from running applications and place them in `docs/screenshots/`. Use synthetic demo records and hide all personal data, credentials, API tokens, and private wallet information. Do not use AI-generated mock screens as evidence of actual application functionality.


## Security follow-up actions

These items require owner-side credential rotation or deliberate dependency upgrades; deleting files from the latest branch does not erase older Git commits.

- **datakaryawan:** rotate the Laravel application key and any live Google OAuth, mail, or Redis credentials that were previously stored in the tracked `.env`. Re-deploy the new values through the hosting environment.
- **JCup2026:** rotate the database password that was previously hardcoded in `config.php`. Configure `ADMIN_PASSWORD_HASH` in the hosting environment; admin login intentionally remains disabled until a valid password hash is supplied.
- **Web3-NFT:** the current production dependency audit reported 102 vulnerabilities, including several critical findings. The audit remains visible in CI as an advisory report. Resolve the dependency tree through a reviewed upgrade plan rather than applying an unreviewed forced major-version update.
- **History:** secret scanning passed on the latest verified commits for the repositories checked, but this does not prove historical credentials have been erased or rotated.

## CI verification snapshot

The active repositories have project-specific workflows for lint, tests, type checks, builds, PHP syntax, Solidity compilation, or Rust checks as applicable. Some legacy lint/format checks are currently advisory where existing technical debt is being tracked. A green CI result is not a security certification or a substitute for a production deployment review.
