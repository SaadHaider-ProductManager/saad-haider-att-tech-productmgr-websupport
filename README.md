# Digital Support Experience — Large US Telecom Provider

**Technical Product Manager:** Muhammad Saad Haider · **Tenure:** Jul 2025 – Present · **Location:** Dallas, TX
`Digital Support` · `Agentic AI Troubleshooting` · `Self-Service` · `Guarantee Flows` · `Product Catalog` · `Adobe Analytics` · `Power BI`

> **Note:** This repository is a generalized case study. Company-specific systems, data, and internal figures are intentionally omitted or abstracted. It documents my product approach, not any employer's proprietary work.

---

## Table of Contents
1. [Overview](#overview)
2. [Product Vision](#product-vision)
3. [Customer Segments](#customer-segments)
4. [Key Outcomes Delivered](#key-outcomes-delivered)
5. [Roadmap](#roadmap)
6. [Epics & Feature Breakdown](#epics--feature-breakdown)
7. [Representative User Stories](#representative-user-stories)
8. [Architecture Overview](#architecture-overview)
9. [KPIs & Success Metrics](#kpis--success-metrics)
10. [Tech Stack & Tools](#tech-stack--tools)
11. [AI-Assisted Product Workflow](#ai-assisted-product-workflow)
12. [Risk Register](#risk-register)
13. [Team & Stakeholders](#team--stakeholders)
14. [Definition of Done](#definition-of-done)

---

## Overview

This case study covers the product management of a high-traffic digital support experience for a large US telecom provider, serving millions of customers across **authenticated** (logged-in account holders) and **unauthenticated** (visitors, prospects, and signed-out customers) journeys.

The product's job is to let customers solve problems and understand their services **without calling support**, while also connecting high-intent moments (such as product discovery) to sales.

**Role:** Technical Product Manager (Contract)
**Platforms:** Web (desktop + mobile web)
**Key Tools:** Jira · Figma · Adobe Analytics · Power BI · GitHub Copilot · Lovable

---

## Product Vision

> "Give every customer — signed in or not — a fast, clear, self-service path to fix a problem, understand their service, or get what they're owed, so that support calls become the exception and not the default."

### Strategic Goals

| Goal | Target | Measurement |
|---|---|---|
| Improve troubleshooting effectiveness | [baseline → target] | Troubleshooting session outcomes |
| Reduce support call volume on guarantee/outage topics | [target] | Contact-center call volume |
| Increase self-service resolution rate | [target] | Adobe Analytics funnel |
| Drive product-catalog-to-sales conversion | [target] | Catalog → sales-page click-through and orders |
| Keep releases low-risk | Zero customer-impacting incidents per release | Release / incident log |

---

## Customer Segments

| Segment | Key Needs |
|---|---|
| **Authenticated customers** | Account-aware troubleshooting, outage status, guarantee claims, service visibility |
| **Unauthenticated visitors** | Generic troubleshooting, outage lookup, product information before buying |
| **Prospects / shoppers** | Clear product details, comparisons, direct path to purchase |
| **Internal support / contact center** | Fewer avoidable calls, cleaner hand-offs when self-service fails |

---

## Key Outcomes Delivered

| Outcome | Metric | Method |
|---|---|---|
| Agentic AI troubleshooting | 65% improvement in troubleshooting effectiveness [define metric] | Agentic AI integrated into the troubleshooting flow |
| Outage Guarantee flow | 25% reduction in customer service calls [confirm baseline] | Real-time outage visibility + self-service compensation claim |
| Whole Home WiFi Guarantee experience | Streamlined customer flow [add metric] | Redesigned guarantee journey |
| Digital product catalog | 15% increase in sales [confirm basis] | Detailed specs, interactive experience, direct link to sales page |
| Internet Backup experience | Cleaner experience, better visibility of backup cards on support page | Iterative releases driven by customer requests |
| Analytics reporting | Impact measured on every new and existing initiative | Adobe Analytics + Power BI |
| AI-assisted delivery | ~40% less story-writing time | Copilot + Lovable for stories, AC, and prototypes |

---

## Roadmap

*Phases are shown in sequence rather than exact dates.*

```
PHASE 1 ─ Foundation & Measurement
  ✅ Audit authenticated vs. unauthenticated support journeys
  ✅ Define success metrics and analytics tagging plan
  ✅ Establish backlog prioritization: self-service resolution + call-volume impact

PHASE 2 ─ Guarantee & Outage Experiences
  ✅ Outage Guarantee flow: real-time outage visibility + claim path
  ✅ Whole Home WiFi Guarantee experience
  ✅ Analytics validation of call-volume reduction

PHASE 3 ─ AI-Powered Troubleshooting
  ✅ Agentic AI integrated into troubleshooting experience
  ✅ Fallback and escalation paths defined
  ✅ Effectiveness measured against total troubleshooting requests

PHASE 4 ─ Discovery & Conversion
  ✅ Digital product catalog for new / high-demand products
  ✅ Direct link from catalog to sales page
  ✅ Sales impact measured

PHASE 5 ─ Ongoing Iteration
  ✅ Internet Backup experience: iterative releases
  ✅ Analytics reporting for all new and existing projects
```

---

## Epics & Feature Breakdown

### Epic 1 — AI-Powered Troubleshooting
**Objective:** Resolve more customer issues in-session by adding agentic AI to the troubleshooting experience.

| Feature | Status | Priority |
|---|---|---|
| Agentic AI troubleshooting assistant | ✅ Done | High |
| Authenticated vs. unauthenticated paths | ✅ Done | High |
| Escalation to human support when unresolved | ✅ Done | High |
| Outcome tracking (resolved / abandoned / escalated) | ✅ Done | High |

### Epic 2 — Outage & Guarantee Experiences
**Objective:** Give customers visibility into outages and a simple way to claim guaranteed compensation.

| Feature | Status | Priority |
|---|---|---|
| Real-time outage status | ✅ Done | High |
| Self-service compensation claim flow | ✅ Done | High |
| Whole Home WiFi Guarantee flow | ✅ Done | Medium |
| Claim status confirmation | ✅ Done | Medium |

### Epic 3 — Product Catalog & Discovery
**Objective:** Help customers understand products before buying, and link them to purchase.

| Feature | Status | Priority |
|---|---|---|
| Product catalog for new / high-demand wireless products | ✅ Done | High |
| Interactive product detail experience | ✅ Done | Medium |
| Direct link to sales page | ✅ Done | High |

### Epic 4 — Support Page Experience & Iteration
**Objective:** Keep the support page clean, clear, and responsive to customer requests.

| Feature | Status | Priority |
|---|---|---|
| Internet Backup card visibility improvements | ✅ Done | Medium |
| Iterative release cadence for Internet Backup | ✅ Ongoing | Medium |
| Auth / unauth experience consistency | ✅ Ongoing | High |

### Epic 5 — Analytics & Reporting
**Objective:** Measure the customer-experience impact of every initiative.

| Feature | Status | Priority |
|---|---|---|
| Adobe Analytics tagging for new features | ✅ Done | High |
| Power BI reporting for new and existing projects | ✅ Done | High |

---

## Representative User Stories

*Illustrative stories showing format and standards. Not copied from any internal backlog.*

### Epic 1 — AI-Powered Troubleshooting

**US-001 · Guided Troubleshooting**
As a customer with a service problem,
I want an assistant that walks me through fixes step by step,
So that I can resolve the issue without calling support.

```
Acceptance Criteria:
  GIVEN a customer opens the troubleshooting experience,
  WHEN they describe their issue,
  THEN the assistant proposes relevant next steps based on the issue
   AND the customer can mark each step as resolved / not resolved
   AND unresolved issues offer a clear path to a human agent
   AND each session outcome is logged for analytics.
```
Priority: High | Epic: 1

### Epic 2 — Outage & Guarantee

**US-002 · Outage Visibility & Compensation Claim**
As a customer affected by an outage,
I want to see whether an outage is happening and claim compensation I'm owed,
So that I don't have to call to find out or ask for it.

```
Acceptance Criteria:
  GIVEN a customer opens the outage experience,
  WHEN an outage affecting them is detected,
  THEN current outage status is displayed
   AND eligibility for guaranteed compensation is stated clearly
   AND the customer can submit a claim in a few steps
   AND they receive confirmation of the claim.
```
Priority: High | Epic: 2

### Epic 3 — Product Catalog

**US-003 · Product Details to Purchase**
As a shopper,
I want to see detailed product information and go straight to buying,
So that I can decide with confidence and complete my purchase quickly.

```
Acceptance Criteria:
  GIVEN a shopper views a product in the catalog,
  WHEN they review details and choose to purchase,
  THEN specs and key features are shown on the page
   AND a clear call-to-action links to the sales page for that product
   AND click-through is tracked in analytics.
```
Priority: High | Epic: 3

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────┐
│                  Digital Support Experience (Web)                  │
├──────────────────────┬─────────────────────────────────────────────┤
│  Authenticated       │  Unauthenticated                            │
│  · Account-aware     │  · Generic troubleshooting                  │
│    troubleshooting   │  · Outage lookup                            │
│  · Guarantee claims  │  · Product catalog                          │
│  · Service cards     │                                             │
├──────────────────────┴─────────────────────────────────────────────┤
│                   Service / API Layer                              │
├──────────────┬───────────────┬──────────────┬──────────────────────┤
│ Agentic AI   │ Outage &      │ Product      │ Customer / Account   │
│ Troubleshoot │ Guarantee     │ Catalog      │ Services             │
├──────────────┴───────────────┴──────────────┴──────────────────────┤
│        Analytics Layer: Adobe Analytics → Power BI reporting       │
└────────────────────────────────────────────────────────────────────┘

Feedback loop:
  Customer behavior → Analytics → Insights → Backlog → Release → Measure
```

---

## KPIs & Success Metrics

### Product Health

| Metric | Baseline | Target | Result | Tool |
|---|---|---|---|---|
| Troubleshooting effectiveness | [x] | [x] | 65% improvement [define] | Adobe Analytics |
| Outage/guarantee-related call volume | [x] | [x] | -25% [confirm basis] | Contact-center data |
| Catalog-driven sales | [x] | [x] | +15% [confirm basis] | Adobe Analytics |
| Self-service resolution rate | [x] | [x] | [x] | Adobe Analytics |
| Escalation-to-agent rate | [x] | [x] | [x] | Session outcome logging |

### Delivery

| Metric | Target |
|---|---|
| Customer-impacting incidents per release | 0 |
| Story-writing time | ~40% reduction (AI-assisted) |

---

## Tech Stack & Tools

**Product & Delivery:** Jira · Figma
**Analytics:** Adobe Analytics · Power BI · A/B testing
**AI Tooling:** GitHub Copilot · Lovable (story writing, acceptance criteria, prototyping)
**Integration concepts:** REST APIs · CI/CD · staged rollouts

---

## AI-Assisted Product Workflow

I use AI tools to speed up the repeatable parts of product work, while keeping decisions and acceptance with me.

| Task | AI Role | My Role |
|---|---|---|
| Story drafting | Generate first-pass stories from a feature brief | Edit for accuracy, scope, and edge cases |
| Acceptance criteria | Propose GIVEN/WHEN/THEN scenarios | Validate against business rules |
| Prototyping | Generate quick UI mockups | Decide what's worth building |

Result: ~40% less time spent writing stories, freeing time for discovery and analysis.

---

## Risk Register

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| AI gives incorrect troubleshooting guidance | Medium | High | Guardrails, escalation path, outcome monitoring |
| Outage data is delayed or inaccurate | Medium | High | Clear data-freshness messaging, fallback copy |
| Guarantee claim abuse or errors | Low | Medium | Eligibility checks, claim validation |
| Sales-link changes break catalog flow | Low | Medium | Link monitoring, analytics alerts |
| Auth / unauth experience drift | Medium | Medium | Shared components, regression checks |

---

## Team & Stakeholders

| Role | Responsibility |
|---|---|
| Technical Product Manager (me) | Roadmap, prioritization, requirements, analytics, stakeholder alignment |
| Engineering | Web, API, AI integration |
| UX/UI Design | Flows, prototypes, usability |
| Marketing / Sales | Catalog content, sales-page alignment |
| Customer Support | Call-driver insights, escalation design |
| Analytics | Tagging, dashboards |

---

## Definition of Done

- [ ] Code reviewed and approved
- [ ] Acceptance criteria verified by PM
- [ ] QA regression passed (desktop + mobile web)
- [ ] Analytics events instrumented and verified
- [ ] Design review completed
- [ ] Staged rollout / rollback plan defined
- [ ] Jira ticket updated with verification notes

---

*Repository maintained by Muhammad Saad Haider — Technical Product Manager*
*Generalized case study · No proprietary data*
