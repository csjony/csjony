# Md. Jamshedul Hoque (Jony)

**Linux and server engineer: VPS, security, crypto and payments.** I set up, secure and run Linux servers for clients and for my own products: key-only SSH, firewalls, fail2ban, automatic updates and backups, and the backend, payments and wallets that run on them. I've been building for the web since 2018.

📄 **[Download my CV](Md-Jamshedul-Hoque-CV.pdf)** · 💼 [LinkedIn](https://www.linkedin.com/in/mdjamshedulhoque) · 🌐 [jamshedul.com](https://jamshedul.com) · ✉️ csjony1@gmail.com

🌍 Open to **remote roles worldwide** in Linux and server engineering, security, crypto and payment platforms, backend development and DevOps.

---

## Start here: five projects

Each one proves its claims in its own CI: a real run, recorded and published as the demo. The README of each has a short guide for reviewers pointing at the code worth reading.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://csjony.github.io/self-hosting-stack/"><img src="assets/self-hosting-stack.jpg" alt="Self-hosting stack: the results of a fresh server run, A+ TLS, Lynis 61 to 86, an SSH attacker banned, a backup restored"></a>
<b><a href="https://github.com/csjony/self-hosting-stack">Self-hosting stack</a></b> · Ansible, Terraform, Nginx, Ubuntu<br>
A fresh Ubuntu server per push, hardened by Ansible, attacked over SSH, backed up, wiped and restored, and TLS-scanned to A+. Each control shows its proof.<br>
<a href="https://csjony.github.io/self-hosting-stack/">Evidence page</a>
</td>
<td width="50%" valign="top">
<a href="https://csjony.github.io/patchwatch/"><img src="assets/patchwatch.jpg" alt="Patchwatch: findings with filters, a file tree and the flagged code"></a>
<b><a href="https://github.com/csjony/patchwatch">Patchwatch</a></b> · Python, Semgrep, FastAPI, OIDC<br>
Security review for AI-written code: SQL injection, secrets, invented packages and vulnerable dependencies, tracked to a fix and enforced as a pull request gate.<br>
<a href="https://csjony.github.io/patchwatch/">Dashboard demo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://csjony.github.io/riskdesk/"><img src="assets/riskdesk.jpg" alt="Riskdesk: the alert queue with the selected alert's evidence beside the list"></a>
<b><a href="https://github.com/csjony/riskdesk">Riskdesk</a></b> · TypeScript, Fastify, PostgreSQL, OpenTelemetry<br>
Fraud and AML review: rules that explain each alert, cases with a second-person sign-off, sanctions screening and a tamper-evident audit log.<br>
<a href="https://csjony.github.io/riskdesk/">Console demo</a>
</td>
<td width="50%" valign="top">
<a href="https://csjony.github.io/go-ledger/"><img src="assets/go-ledger.jpg" alt="Ledger: the operator console with transfer volume and recent transfers"></a>
<b><a href="https://github.com/csjony/go-ledger">Ledger</a></b> · Go, PostgreSQL, Prometheus<br>
A payments ledger: exactly-once transfers under concurrency, refunds, signed webhooks and bank reconciliation.<br>
<a href="https://csjony.github.io/go-ledger/app/">Open the console</a> · <a href="https://ledger-demo-hk31.onrender.com/">Live server</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://csjony.github.io/vaultline/"><img src="assets/vaultline.jpg" alt="Vaultline: the market replay with the ether price, the oracle's source and liquidations"></a>
<b><a href="https://github.com/csjony/vaultline">Vaultline</a></b> · Solidity, Hardhat, Chainlink, Solana, Rust<br>
A lending pool with an oracle that refuses to guess, fuzz and invariant tested, replayed over 120 days of a made-up market; plus a Solana program.<br>
<a href="https://csjony.github.io/vaultline/">Market replay</a>
</td>
<td width="50%" valign="top">
<b>More below</b><br>
25 more projects across backend, full-stack, AI and cloud. <b>Open the app</b> opens at once from data recorded from the real server; a <b>Live server</b> runs on a free host that sleeps when idle, so its first visit can take about a minute.
</td>
</tr>
</table>

## All projects, by area

**Servers, cloud and security**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [Self-hosting stack](https://github.com/csjony/self-hosting-stack) | Servers hardened and audited in CI, TLS A+ | Ansible, Terraform, Proxmox, Nginx | [Demo](https://csjony.github.io/self-hosting-stack/) |
| [Patchwatch](https://github.com/csjony/patchwatch) | Security review for AI-written code, as a PR gate | Python, Semgrep, FastAPI, OIDC, SARIF | [Demo](https://csjony.github.io/patchwatch/) |
| [AWS deploy](https://github.com/csjony/aws-deploy) | Production AWS, tested and security-scanned | Terraform, ECS Fargate, RDS | [Demo](https://csjony.github.io/aws-deploy/) |
| [Auth server](https://github.com/csjony/auth-server) | OAuth 2.1 and OpenID Connect with MFA | NestJS, Prisma, PostgreSQL | [Open the app](https://csjony.github.io/auth-server/) · [Live server](https://auth-server-demo.onrender.com/) |
| [Logsift](https://github.com/csjony/logsift) | Log search and summaries | Rust, WebAssembly | [Try it](https://csjony.github.io/logsift/) |

**Payments and crypto**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [Ledger](https://github.com/csjony/go-ledger) | Payments ledger with an operator console | Go, PostgreSQL, Prometheus | [Open the app](https://csjony.github.io/go-ledger/app/) · [Live server](https://ledger-demo-hk31.onrender.com/) |
| [Riskdesk](https://github.com/csjony/riskdesk) | Fraud and AML review with reasons and an audit trail | TypeScript, Fastify, PostgreSQL, OpenTelemetry | [Demo](https://csjony.github.io/riskdesk/) |
| [Vaultline](https://github.com/csjony/vaultline) | Lending pool and Solana vault, fuzz and invariant tested | Solidity, Hardhat, Chainlink, Solana, Rust | [Demo](https://csjony.github.io/vaultline/) |
| [Billing portal](https://github.com/csjony/laravel-billing) | Subscriptions, proration, dunning and MRR | Laravel, PostgreSQL, Stripe | [Open the app](https://csjony.github.io/laravel-billing/app/) · [Live server](https://billing-demo-65fx.onrender.com/) |
| [Stockroom](https://github.com/csjony/gin-inventory-api) | Inventory and orders that never oversell | Go, Gin, MongoDB | [Open the app](https://csjony.github.io/gin-inventory-api/app/) · [Live server](https://stockroom-demo-9arw.onrender.com/) |

**Backend and APIs**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [Pulsewire](https://github.com/csjony/pulsewire) | Event ingestion, every event counted once | Go, gRPC, Kafka, ClickHouse, Kubernetes | [Demo](https://csjony.github.io/pulsewire/) |

**Full-stack web apps**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [Spendwise](https://github.com/csjony/expense-api) | Household money, budgets and insights | FastAPI, PostgreSQL | [Open the app](https://csjony.github.io/expense-api/app/) · [Live server](https://spendwise-demo-4cq2.onrender.com/) |
| [Helpdesk](https://github.com/csjony/django-helpdesk) | Support desk with SLA clocks | Django, MySQL | [Open the app](https://csjony.github.io/django-helpdesk/) · [Live server](https://helpdesk-demo-eykj.onrender.com/) |
| [Bookable](https://github.com/csjony/bookable) | Room and desk booking, no double bookings | Symfony, PostgreSQL | [Open the app](https://csjony.github.io/bookable/app/) · [Live server](https://bookable-demo.onrender.com/) |
| [Rosterly](https://github.com/csjony/rosterly) | Shift and leave planning | Spring Boot, Angular, Azure | [Open the app](https://csjony.github.io/rosterly/app/) · [Live server](https://rosterly-demo.onrender.com/) |
| [Fieldbook](https://github.com/csjony/fieldbook) | Field service scheduling | Vue 3, GraphQL, Temporal, PostgreSQL RLS | [Try it](https://csjony.github.io/fieldbook/) |
| [Livepoll](https://github.com/csjony/livepoll) | Live polls, word clouds and Q&A | Elixir, Phoenix LiveView | [Open the app](https://csjony.github.io/livepoll/) · [Live server](https://livepoll-demo.onrender.com/) |
| [LendLoop](https://github.com/csjony/lendloop) | Neighbourhood tool lending | Next.js, Convex, Clerk, n8n | [Demo](https://csjony.github.io/lendloop/) |
| [Event RSVP](https://github.com/csjony/wp-event-rsvp) | WordPress plugin with a waiting list | PHP, WordPress | [Try it](https://csjony.github.io/wp-event-rsvp/) |
| [Waitwell](https://github.com/csjony/waitwell) | Live walk-in waitlist, staff board and phone widget | NestJS, tRPC, Nuxt, Svelte, PostgreSQL | [Try it](https://csjony.github.io/waitwell/demo/) |
| [Wayfind](https://github.com/csjony/wayfind) | What's open within a walk, on a map | Supabase, PostGIS, Next.js, Vercel | [Try it](https://csjony.github.io/wayfind/) |

**AI and data**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [AI support assistant](https://github.com/csjony/ai-support-assistant) | Support chat with guardrails and a spending cap | Claude API, Next.js | [Try it](https://csjony.github.io/ai-support-assistant/) |
| [Docwise](https://github.com/csjony/docwise) | Cited answers from team docs, with evals | LangGraph, LlamaIndex, RAGAS, Cloud Run | [Try it](https://csjony.github.io/docwise/) |
| [Document search](https://github.com/csjony/semantic-search-express) | Search by meaning, answers with sources | Express, ChromaDB, RAG | [Try it](https://csjony.github.io/semantic-search-express/) |
| [Tunewright](https://github.com/csjony/tunewright) | Ticket classifier from raw data to an API | Spark, LoRA, Flask, ONNX | [Try it](https://csjony.github.io/tunewright/) |
| [Tallybox](https://github.com/csjony/tallybox) | Receipt photos to expense records | AWS Lambda, DynamoDB, Bedrock | [Demo](https://csjony.github.io/tallybox/) |
| [Kitebase](https://github.com/csjony/kitebase) | MCP server: team docs for AI assistants, with evals in CI | MCP, pgvector, PostgreSQL, Python | [Try it](https://csjony.github.io/kitebase/) |
| [Etaline](https://github.com/csjony/etaline) | Delivery-time model shipped behind a gate and SLOs | MLflow, int8 ONNX, BigQuery, Pulumi, GCP | [Try it](https://csjony.github.io/etaline/) |

**Tools**

| Project | What it is | Stack | |
| --- | --- | --- | --- |
| [SEO audit CLI](https://github.com/csjony/seo-audit-cli) | Site audits with an HTML report | Python | [Demo](https://csjony.github.io/seo-audit-cli/) |
| [Video pipeline](https://github.com/csjony/video-assembly-pipeline) | Videos from a JSON storyboard | Python, FFmpeg | [Demo](https://csjony.github.io/video-assembly-pipeline/) |

## What I work with

| Area | Tools |
| --- | --- |
| Linux, servers and cloud | AWS, Terraform, Ansible, Linux, Docker, Docker Compose, Nginx, Cloudflare, Proxmox VE |
| Auth and security | OAuth, OIDC, SSO, Clerk, JWT, OWASP practices, AES-256-GCM, server hardening, vulnerability scanning (Checkov, Trivy, Lynis, testssl.sh) |
| Blockchain | XRP Ledger (XRPL), Solidity, Solana, crypto payments |
| Languages | TypeScript, JavaScript, Python, Go, PHP, SQL |
| Front end | React, Next.js, Tailwind CSS, Vite, WordPress |
| Backend | Node.js, Express, FastAPI, Django, Gin, Laravel, REST APIs |
| Data | PostgreSQL, MySQL, MongoDB, SQLite, Convex, ChromaDB |
| AI and automation | LLM integration, RAG, LiteLLM, OpenRouter, n8n, Claude Code, Cursor |
| Observability and tooling | Git, GitHub Actions, Sentry, Datadog |

## Beyond these repos

Most of my client and product work lives in private repositories. Highlights:

- A **technical SEO audit tool** in PHP with a REST API, a multi-provider AI layer and encrypted API keys.
- An **AI assistant with long-term memory**: React and Node.js, ChromaDB vector memory and an LLM fallback chain.

I'm happy to walk through any of them in an interview.
