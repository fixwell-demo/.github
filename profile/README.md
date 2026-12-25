# Fixwell demo lab

Fixwell Home Services is a **fictional company**. This organization holds a set of
working demos built around it by Andrei Hurjui: each repository is a real, running
piece of the company's systems, on made-up data, with tests.

| Repository | What it is | Live |
|---|---|---|
| [infra](https://github.com/fixwell-demo/infra) | The server behind the Fixwell demo lab as code: Terraform, Ansible, Docker Compose, Traefik, Cloudflare, backups. | |
| [hub](https://github.com/fixwell-demo/hub) | The index of the Fixwell demo lab: one page per demonstrated skill, with the live link, how to try it, recent runs and the source. Next.js App Router, static generation. | [fixwelldemo.com](https://fixwelldemo.com/) |
| [website](https://github.com/fixwell-demo/website) | The public website of the fictional Fixwell Home Services: WordPress reproducible from code, a custom child theme and Elementor pages. The custom plugin, the WooCommerce shop, the webhooks and the hardening checklist are planned. | [site.fixwelldemo.com](https://site.fixwelldemo.com/) |
| [ops-app](https://github.com/fixwell-demo/ops-app) | The back-office app of the fictional Fixwell Home Services: inquiries, jobs, a live job board and an approval queue. Next.js and Supabase, with row-level security per company. Deposits and payouts (Stripe Connect) run against Stripe's mock server; no Stripe account is connected. | [app.fixwelldemo.com](https://app.fixwelldemo.com/) |
| [dispatch-api](https://github.com/fixwell-demo/dispatch-api) | Scheduling and live technician tracking for the fictional Fixwell Home Services: NestJS, Prisma, PostgreSQL, Socket.io. | [api.fixwelldemo.com/demo](https://api.fixwelldemo.com/demo/), [/docs](https://api.fixwelldemo.com/docs) |
| [automation](https://github.com/fixwell-demo/automation) | Workflow automation for the fictional Fixwell Home Services on self-hosted n8n, with workflows kept as code. It runs locally and is not deployed yet; inquiry intake, CRM, chat alerts, email and spreadsheets are planned. | |
| [ai-desk](https://github.com/fixwell-demo/ai-desk) | AI features for the fictional Fixwell Home Services: inquiry triage with human approval, an evaluation suite, an MCP server, prompt-injection tests and document extraction, with spend caps on the live runs. A voice receptionist is planned. | [ai.fixwelldemo.com](https://ai.fixwelldemo.com/) |
| [shopify-theme](https://github.com/fixwell-demo/shopify-theme) | A custom Shopify theme (Liquid, Online Store 2.0) for the fictional Fixwell parts store. It runs on a Shopify development store, which is always behind a storefront password. | [fixwell-demo.myshopify.com](https://fixwell-demo.myshopify.com/) |
| [escrow-contracts](https://github.com/fixwell-demo/escrow-contracts) | A job-deposit escrow as Solidity smart contracts with Foundry tests and a small web front end. It runs against a local chain; the testnet deployment is planned. Testnet only. | |

Every site shows the notice "Fictional company, demo data". The server and the way each project is deployed are described in the [infra](https://github.com/fixwell-demo/infra) repository.
