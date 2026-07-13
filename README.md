# SLU Alumni Connect

Alumni engagement platform for Saint Louis University. Designed to 
handle 12,000+ alumni records at institutional scale, deployed as a 
working prototype with synthetic data modeled on realistic engagement 
patterns.


**Live:** https://slu-alumni-connect-main.vercel.app  
**Case study:** https://www.harshaasapu.com/case-studies/slu-alumni-connect

---

## What this solves

Higher-ed alumni data lives across spreadsheets, emails, and legacy systems. 
The result: inconsistent records, low engagement visibility, missed 
mentorship opportunities, and administrative overhead.

SLU Alumni Connect centralizes alumni data into a single platform with 
self-service profiles, event RSVPs, engagement tracking, and dashboards 
for administrators.

---

## My role

Lead designer and implementer. End-to-end ownership across:

- **Research & discovery** — stakeholder mapping (alumni, students, 
  admins, donors), FERPA/GDPR considerations, market research 
  (Gartner, EDUCAUSE)
- **Product strategy** — MVP scoping using MoSCoW, engagement-outcome 
  goals over feature breadth
- **Information architecture** — data model (alumni, events, RSVPs, 
  donations, consent, communication logs), user flows across profiles, 
  search, messaging, admin
- **Interaction design** — dashboard-first UX for administrators, 
  self-service flows for alumni
- **UI system** — component set that carries every surface, 
  FERPA constraints handled at the design layer
- **Frontend implementation** — Next.js, TypeScript, deployed on Vercel
- **Delivery** — GitHub repository management, deployment workflow

This was a five-person Master's project (Team FalconSix). Team credits 
below. In practice I carried design and implementation end-to-end.

---

## Key design decisions

- **Designed for scale from day one.** Same component set carries every 
  surface — no one-off UI for admin vs alumni views.
- **FERPA at the design layer, not bolted on.** Consent management and 
  privacy states built into the component library, not retrofit.
- **Dashboard-driven, not feed-driven.** Admins need signal, not scroll. 
  KPIs and engagement patterns surface first.
- **Synthetic data modeled on real engagement behavior** — validated 
  assumptions without privacy risk.

---

## Stack

- **Design:** Figma, component library, interaction prototypes
- **Frontend:** Next.js, TypeScript, React
- **Data layer:** Prisma-ready architecture (PostgreSQL migration path)
- **Deployment:** Vercel

---

## Team

Master's project developed under Team FalconSix:
Baba SriHarsha Asapu · Deep Hemanth Illuri · Dheeraj Athyam · 
Jaswanth Chokkareddygari · Sai Prasad Aluvala

---

## Live

**Application:** https://slu-alumni-connect-main.vercel.app
