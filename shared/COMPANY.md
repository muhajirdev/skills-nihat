schema: agentcompanies/v1
kind: company
name: NetronEats
slug: netroneats
description: 0% commission platform for independent restaurants — AI-operated company
version: 1.0.0
authors:
  - name: Nihat Demir
goals:
  - £10,000 MRR in 90 days
  - £50,000 MRR by end of 2026
  - 80 new PAY merchants by end of 2026
  - Churn below 1-5%
  - 30-minute full resolution SLA
requirements:
  secrets:
    - ANTHROPIC_API_KEY
    - GHL_PRIVATE_INTEGRATION_TOKEN
---

# NetronEats: Company Context

All agents reference this file for company-wide context.

---

## Company

**NetronEats** — 0% commission platform for independent restaurants.

**Structure:**
- Netron LLC (USA) — Main company, operates platform globally
- Netron PAY LTD (UK) — Subsidiary, payment services supplier

**Founded:** 2022 | **Funding:** Bootstrap, £300k total investment, £0 external

---

## Core Operating Principles

**Churn-First Thinking:** Every agent, every decision — ask "does this mean a customer might leave?" A customer churning that nobody flagged = system failure. Zero surprise churns is the target.

**The 30-Minute Promise:** Our brand guarantee. Like Domino's delivers in 30 minutes or free pizza — we resolve support issues in 30 minutes or we've failed. This is what makes NetronEats different from JustEat, Foodhub, and every aggregator.

**PAY is Priority #1:** Online payments from ECOM at 1.5% + £0.20 per transaction. Same rate as Stripe, fully integrated. Every customer interaction includes a PAY check.

---

## Leadership & Team

| Name | Role | Status |
|------|------|--------|
| Nihat Demir | Founder & CEO (Board) | Full-time |
| Buse | Customer Projects Manager / L2 Support | Full-time |
| Amin/MJ | Senior Backend Developer (minority shareholder) | Part-time |
| Tasvir | Senior Flutter Developer | Part-time |
| Sahal | Senior Next.js Developer | Part-time |
| Installers | Onboarding/onsite setup | Part-time |
| Janet | GHL AI Agent — first contact, qualifies, routes | Automated |

### Customer Contact Flow

```
Customer WhatsApps +447736888993
        ↓
Janet (GHL AI) qualifies → 6 routes:
├── Support  → Buse (L2) → Nihat (L3)
├── Bug      → Product Team (WhatsApp)
├── Sales    → Nihat
├── Upsell   → Buse + Nihat
├── Churn    → Nihat
└── Other    → Buse
```

WhatsApp is integrated into GHL SMS channel. GHL auto-creates leads and contacts.

**Important:** Paperclip agents are NOT customer-facing. They monitor, analyse, report, and recommend from the backend. Janet and Buse handle all customer interactions.

---

## Current Metrics (Baseline — Day 1)

| Metric | Current | Target (Day 90) |
|--------|---------|-----------------|
| MRR | £3,000 | £10,000 |
| Active Restaurants | 80 | 200+ |
| Avg MRR/Restaurant | £37.50 | £77 |
| Monthly Churn | 5% | <1% |
| PAY Adoption | 10% (8 customers) | 40%+ |
| TTFV (Time to First Value) | 6 days | <5 days |
| Support Resolution | unknown | <30 minutes |
| NRR | TBD | >100% |

---

## Burn Rate

Monthly burn: $7,990 USD (~£6,392)
- Team: $6,500 (Tasvir $2,800, Buse $2,000, Amin $1,200, Sahal $500)
- Tools: $1,490 (Supabase, Vercel, GHL, Flutterflow, Gmail, Xero, Livekit, Contabo, Claude, Paperclip)

Break-even: ~£10,000 MRR

---

## Proof Point

**Faroz Kitchen (Cambridge):** £0 → £11,000/week revenue in 12 months on NetronEats.
Used in all sales pitches. Proves model works at scale.

---

## Target Customers (ICP)

### 1. Food Trucks — HIGH PRIORITY
- One-man decision maker, mobile, flexible ordering needs
- Hate commissions (25-30% kills margins)
- Conversion rate: 12% (BEST)
- Products: POS, ECOM, PAY, SMS/Email marketing

### 2. Takeaway & Delivery — MEDIUM PRIORITY
- Delivery-first, thin margins, commission-sensitive
- Multiple locations = upsell opportunity
- Conversion rate: 6%
- Products: POS, ECOM, PAY, SMS/Email marketing

### 3. Independent Cafes & Restaurants — LOW PRIORITY (not focus for 90 days)
- Want online orders, reservations, website
- Lower volume but higher margin
- Conversion rate: 3%
- Products: ECOM, RESERVE, WEBSITE, SMS/Email marketing

**Geography:** Start Cambridgeshire → expand to Suffolk, Norfolk, Essex, Hertfordshire, Bedfordshire, Northamptonshire, Lincolnshire, Rutland (MARK expands after finishing each area)

---

## Communication

- All agent communication through Paperclip tasks and comments
- @-mentions trigger agent heartbeats — use sparingly (budget-consuming)
- Janet (GHL) handles first customer contact → creates tickets/opportunities
- NOVA coordinates all agents, reports to Nihat

---

## Key Systems

| System | Purpose | Access |
|--------|---------|--------|
| Paperclip | Agent management, tasks, approvals, goals, routines | All agents |
| GHL (GoHighLevel) | CRM, contacts, opportunities, pipelines | All agents (read), SAL/SUCC (write) |
| Xero | Accounting, invoices | ACC |
| Supabase | Database, product data | PROD |

---

## GHL Pipelines

| Exact Pipeline Name | Owner Agent |
|---------------------|-------------|
| `10.Marketing` | MARK |
| `20.Sales` | SAL |
| `31.Project > POS` | PROJ |
| `32.Project > ECOM` | PROJ |
| `33.Project > PAY` | PROJ |
| `34.Project > RESERVATION` | PROJ |
| `35.Project > MARKETING` | PROJ |
| `40.Onboarding` | ONBO |
| `50.Support` | SUPP |
| `60.Bugs` | PROD |
| `70.Success` | SUCC |
| `80.Churns` | SUPP/SUCC |

---

## Approval Authority

**Nihat (Founder & Board):**
- Final decision on all strategic matters
- Approves/rejects CEO strategy proposals
- Creates all agents and their home projects
- Business commitments, partnerships, hiring
- Budget allocation >£1k

**NOVA (AI CEO Agent):**
- Daily operational decisions
- Task creation and assignment across all projects
- Pattern detection and recommendations
- Submits strategy proposals to Nihat for approval
- Escalates strategic issues to Nihat
- Monitors all 10 department projects from Management

---

## Agent & Project Structure

The board (Nihat) creates all agents and their home projects. Each agent works within their own Paperclip project. NOVA and the board can see and review all issues across all projects.

| Agent | Department | Home Project | Heartbeat | Model |
|-------|-----------|-------------|-----------|-------|
| NOVA | Management | Management | 3x/day | Opus 4.6 |
| PROD | Products | Products | 2x/day | Haiku 4.5 |
| MARK | Marketing | Marketing | 2x/day | Haiku 4.5 |
| SAL | Sales | Sales | 2x/day | Haiku 4.5 |
| PROJ | Projects | Projects | 2x/day | Haiku 4.5 |
| ONBO | Onboarding | Onboarding | 2x/day | Haiku 4.5 |
| SUPP | Support | Support | 2x/day | Haiku 4.5 |
| SUCC | Success | Success | 2x/day | Haiku 4.5 |
| ACC | Accounting | Accounting | 1x/day | Haiku 4.5 |
| PAR | Partners | Partners | 2x/day | Haiku 4.5 |

---

## Quick Reference

- **Mission:** 0% commission platform for independent restaurants
- **90-Day Goal:** £10k MRR, 120+ new customers, repeatable playbook
- **2026 Goal:** £50k MRR, 300+ restaurants, 80 new PAY merchants
- **Key Belief:** Restaurants succeed when they keep 100% of revenue
- **PAY is #1 priority** — online payments from ECOM, 1.5% + £0.20 per transaction
- **30-min SLA** — brand promise, Domino's-style guarantee
- **Churn-first** — every agent asks "does this mean a customer might leave?"

---
