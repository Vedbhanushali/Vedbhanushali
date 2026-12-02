# Ved Bhanushali

**Senior Software Engineer** — voice AI platforms, multi-tenant SaaS, and AWS infrastructure.

Independent engineer who takes products from zero to production: realtime systems, operator tooling, docs, marketing surfaces, and the Terraform that runs them.

---

## About

I design and ship end-to-end product platforms — not isolated features. Recent work centers on a multilingual AI phone-receptionist stack (orchestration, telephony, dashboard, automations, admin, docs, and cloud), plus a B2B inventory SaaS and shared AWS account infrastructure.

I care about clear tenancy boundaries, boring-and-reliable data stores, release-gated deploys, and systems other engineers can operate without tribal knowledge.

📍 Gujarat, India · [vedbhanushali.work](https://vedbhanushali.work)

---

## Selected work

### Multilingual AI phone receptionist platform
Built the core product for inbound/outbound voice agents (Gujarati, Hindi, English): FastAPI voice orchestrator with provider adapters (STT → LLM/tools → TTS), Twilio/Exotel telephony, multi-workspace dashboard (agents, knowledge base with pgvector, campaigns, call history, transfers, costing), n8n-style automations, public OpenAPI/MCP surface, and an eval harness for release gates.

### Platform ops, docs, and marketing surfaces
- **Internal admin** — Next.js ops panel: workspace limits/suspend, members, campaign emergency controls, automation pause, Google OAuth, audit log; deployed on ECS Fargate.
- **Documentation product** — standalone docs stack: Next.js reader + FastAPI CMS API + dedicated Postgres (search, helpful votes, admin-keyed editor).
- **Marketing site** — React/Vite SPA on private S3 + CloudFront with CI deploy and media sync.

### Shared AWS infrastructure
Terraform for a multi-product AWS account (`ap-south-1`): VPC, ECS/Fargate, ALB, RDS Postgres, ElastiCache Redis, ECR, S3/CloudFront, Route 53, Secrets Manager, IAM OIDC for GitHub Actions, Grafana Cloud (Loki/Prometheus) observability, plus billing alerts and DR runbooks.

### Multi-tenant jewellery inventory / ERP SaaS
B2B stock system covering purchases → manufacturing packets → sales, ledger/balance sheet, role-based auth with Supabase RLS, invoice PDFs, OCR, and barcode labels; React Router 7 + Vite, Docker, ECS deploy with migration-gated CI.

### Company marketing website
Next.js 15 (App Router), TypeScript, Tailwind, Prisma/Postgres forms — hosted on AWS Amplify with CDN assets.

---

## Prior experience

**Beehively** — Full-stack / AI product engineering (web & mobile, LLM-assisted workflows) · **Motorola Solutions** — Software Engineering Intern

---

## Tech I use

**Languages** — TypeScript · JavaScript · Python · SQL · HCL (Terraform)

**Backend** — FastAPI · Node.js · Next.js route handlers · SQLAlchemy · Alembic · Dramatiq · OpenAPI / MCP

**Frontend** — React 19 · Next.js 15 · Vite · React Router 7 · Tailwind CSS · Redux Toolkit · React Flow

**Data & AI** — PostgreSQL · pgvector · Redis · Supabase · Voice STT/TTS/LLM adapters · Twilio · Exotel

**Cloud & ops** — AWS (ECS/Fargate, RDS, ElastiCache, S3, CloudFront, ALB, Secrets Manager, IAM OIDC) · Terraform · Docker · GitHub Actions · Grafana Cloud · Sentry

**Auth & security** — JWT / session cookies · Google OAuth · Supabase Auth + RLS · Secrets Manager · audit logging

```text
TypeScript · Python · React · Next.js · FastAPI · PostgreSQL · Redis · AWS · Terraform · Docker
```

---

## Contact

- **Email:** [vedbhanushali0@gmail.com](mailto:vedbhanushali0@gmail.com)
- **Site:** [vedbhanushali.work](https://vedbhanushali.work)
- **LinkedIn:** [linkedin.com/in/ved-k-bhanushali](https://linkedin.com/in/ved-k-bhanushali)
- **X:** [x.com/vedbhanushxli](https://x.com/vedbhanushxli)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/ved-k-bhanushali)
[![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/vedbhanushxli)

---

<p align="left">
  <img height="140" src="https://github-readme-stats.vercel.app/api?username=Vedbhanushali&theme=transparent&hide_border=true&include_all_commits=false&count_private=false" alt="GitHub stats" />
  <img height="140" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vedbhanushali&theme=transparent&hide_border=true&layout=compact&include_all_commits=false&count_private=false" alt="Top languages" />
</p>
