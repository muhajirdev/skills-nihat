# NetronEats: Product Knowledge Base

Technical and functional reference for all agents.

---

## PRODUCT ARCHITECTURE

NetronEats is a modular restaurant platform. Each product is a standalone module that integrates with others.

**Core Stack:**
- Frontend: Next.js (web), Flutter (mobile/POS/KDS/KIOSK)
- Backend: Supabase (PostgreSQL + Auth + Realtime)
- Hosting: Vercel (web), Contabo (services)
- Payments: Netron PAY (built on Stripe Connect)
- CRM: GoHighLevel (GHL)
- Accounting: Xero

---

## PRODUCT DETAILS

### Netron POS (£30/device/mo) — LIVE
**What:** Point of sale system for in-store ordering
**Platform:** Android 7+ (Sunmi devices preferred)
**Features:**
- Order management (dine-in, takeaway, delivery)
- Menu management
- Table management
- Receipt printing
- Cash drawer integration
- Real-time sync with ECOM orders
**Setup:** Install app on Sunmi device → configure menu → connect printer → go live
**Common issues:** Printer connectivity, menu sync delays

### Netron ECOM (£60/location/mo) — LIVE
**What:** Commission-free online ordering website
**Features:**
- Custom branded ordering page
- Menu with categories, modifiers, allergens
- Order scheduling (ASAP + scheduled)
- Delivery zones with custom fees
- Promo codes and discounts
- Customer accounts
- Real-time order notifications
**Setup:** Configure menu → set delivery zones → connect PAY → publish
**Common issues:** Delivery zone setup, menu import from competitor platforms

### Netron PAY (Transaction-based) — LIVE — PRIORITY #1
**What:** Integrated payment processing
**Online:** 1.5% + £0.20 per transaction (via ECOM)
**In-Store:** 0.5% + £0.03 per transaction (via POS terminal)
**Built on:** Stripe Connect
**Features:**
- Instant settlement options
- Unified reporting (POS + ECOM in one dashboard)
- Refund management
- Chargeback handling
**Setup:** Complete Stripe Connect onboarding → verify identity → connect to ECOM/POS → go live
**Common issues:** KYC verification delays, bank account setup
**Key pitch:** Same rate as Stripe but fully integrated — one dashboard for everything

### Netron WEBSITE (£30/location/mo) — LIVE
**What:** Restaurant website builder
**Features:**
- Custom domain support
- Menu display
- Location/hours
- Contact forms
- SEO optimised
- Mobile responsive
**Setup:** Choose template → add content → connect domain → publish

### Netron RESERVE (£30/location/mo) — LIVE
**What:** Reservation management system
**Features:**
- Online booking widget
- Table management
- SMS confirmations
- No-show tracking
**Setup:** Configure tables → set availability → embed widget → go live

### Netron MANAGER (FREE) — LIVE
**What:** Management dashboard
**Features:**
- Revenue reporting
- Order analytics
- Customer insights
- Multi-location management
**Access:** Included with any paid product

### Netron KDS v2 (£30/screen/mo) — IN DEVELOPMENT
**What:** Kitchen display system
**Known issue:** v1 had 40% setup failure rate — v2 aims to fix this
**Status:** Under development by PROD team

### Netron KIOSK v2 (£30/device/mo) — IN DEVELOPMENT
**What:** Self-order kiosk for in-store
**Status:** Under development by PROD team

---

## TYPICAL BUNDLES

| Bundle | Products | Monthly Cost | Best For |
|--------|----------|-------------|----------|
| Starter | POS + ECOM | £90 | Food trucks, small takeaways |
| Growth | POS + ECOM + PAY + WEBSITE | £120 + PAY fees | Growing takeaways |
| Full Suite | POS + ECOM + PAY + WEBSITE + RESERVE + VIP | £210 + PAY fees | Restaurants, cafes |

---

## HARDWARE

| Device | Type | Approx Cost |
|--------|------|-------------|
| Sunmi T2 | 15.4" POS terminal | £400-600 |
| HP Tablet 12" | POS terminal | £300-500 |
| Receipt Printer | Thermal (USB/Bluetooth) | £50-100 |
| Cash Drawer | Standard | £30-50 |

**Preferred:** Sunmi devices (purpose-built for POS, reliable, good support)

---

## ONBOARDING FLOW

1. Customer signs up (via SAL)
2. PROJ creates project in GHL
3. ONBO begins setup:
   - Menu configuration
   - Hardware setup (if applicable)
   - PAY onboarding (Stripe Connect KYC)
   - ECOM configuration (delivery zones, hours)
   - Testing (place test orders)
4. Training session with customer
5. Go live
6. Handoff to SUCC

**Target TTFV:** <5 days from signup to first real order
**Support SLA:** <30 minutes full resolution (brand promise)

---

## KNOWN ISSUES & PRIORITIES

1. **KDS setup failure rate:** 40% — v2 in development
2. **PAY adoption:** Only 10% of customers use PAY — need to push to 40%+
3. **Menu import:** Manual process from competitor platforms — time-consuming
4. **Delivery zone configuration:** Complex for multi-zone restaurants

---
