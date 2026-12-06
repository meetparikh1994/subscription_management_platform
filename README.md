# Fintech Subscription Management Platform

> One dashboard to find every subscription across UPI and cards, get warned before renewals, spot unused ones, and cancel in one tap.

**Role:** Product Manager (team case study) | **Type:** Consumer fintech, 0-to-1 | **Market:** India
**Deliverables:** PRD, user research, competitor analysis, user journeys, clickable prototype
**Live prototype:** [Open prototype](https://preview--group-5-pocket-wise.lovable.app/)
**Full PRD:** [Add your Google Doc link here]

---

## 1. The Problem

People lose money every month on subscriptions they no longer use. Small charges (₹99, ₹149, ₹299) go unnoticed, and over a year they add up to thousands of rupees.

> Users are unknowingly losing money to unused subscriptions because today's tools don't catch them early or make cancelling easy.

**Why it matters**
- UPI AutoPay processed ~175M recurring transactions in Jan 2025, nearly 3x Jan 2024, and now holds 53%+ of recurring payments in India.
- Survey signals: 56% forget billing dates, 50% find cancellation difficult, 53% face hidden charges even after cancelling.
- Estimated ~₹6,750 crore wasted annually on unused subscriptions in India.

---

## 2. Research

**Primary**
- User survey: unused or missed-to-cancel subscriptions make up ~30-35% of a user's total.
- ~68% do not track subscriptions effectively.
- ~70% say SMS, email or payment-app alerts are not effective for acting in time.
- 18 user interviews (ages 22-35, working professionals) using neutral, non-leading prompts.

**Secondary**
- Mapped the recurring-payment lifecycle across user, merchant, UPI/card rails and banks, including the 24-hour pre-debit window.
- Category churn patterns: Gaming 25-35%, Fitness 20-30%, OTT 18-25%, Edtech 15-20%, Cloud storage 10-15%.
- Market sizing and international comparison (US, UK, India).

### Key insights
| Insight | What users said / did |
|---|---|
| Inertia | "I'll do it later" - small charges get postponed |
| Fragmentation | Dates and amounts are scattered across apps, emails and cards |
| Noisy reminders | Alerts are late, generic or buried |
| Cancellation friction | Hidden, multi-step, OTP or web-only flows |
| Automation demand | Users want set-and-forget detection and nudges |

---

## 3. Competitive Landscape

Analysed Google Pay, PhonePe, Apple ecosystem, CRED, Jupiter, Fleek, CancelMates and Rocket Money.

**Gap found:** No single India-first tool unifies UPI and card subscriptions, shows usage vs cost, and makes cancellation quick. Most apps cover one payment rail, and none offer subscription usage insights.

---

## 4. Target Users

**MVP segments:** ages 18-24 (students, early careers) and 25-34 (mid-career professionals).
**Deliberately excluded from MVP:** 35+ family managers, seniors, teens with parent billing, small businesses, feature-phone and rural users.

| Persona | Pain | Trigger |
|---|---|---|
| Rohan, 27, Bangalore | Forgets ₹100-200 charges across OTT and music | Small charges pile up to ~₹2k/month |
| Arjun, 24, Tier-2 city | Cancellation is painful, so he keeps postponing | First month of overspending |

---

## 5. Solution & MVP Scope

| Feature | Purpose | Acceptance criteria |
|---|---|---|
| Unified Dashboard | See all subscriptions in one place | Detect ≥90% of active UPI mandates; manual-entry fallback |
| Predictive Renewal Alerts | Warn before charges | ≥95% delivered on time (7, 5 and 2 days before) |
| One-Tap Cancellation | Remove cancel friction | UPI mandates revocable in 1 step; fallback flow for merchants |
| Dead Spend Detector | Flag unused subs | 90+ days of inactivity; ≥90% accuracy on top 3 |
| Duplicate Detection | Prevent double billing | Detect ≥85% of duplicate charges |
| Usage vs Cost Analytics | Show if a sub is worth it | Report available within 24 hrs of sync |

**Out of scope (to avoid feature creep):** international payments, AI spend forecasting, full personal finance management, social or gamified features, merchant negotiation.

### Core user flows
1. **Onboarding:** Sign up → sync UPI and cards → demographics → configure alerts
2. **Dashboard:** Total annual spend, dead spend CTA, filters (All / Upcoming / Paused / Cancelled)
3. **Manage:** Pause or cancel with a confirmation and activity log
4. **Dead Spend:** Flagged subs with last-activity date → "Cancel Now" or "Keep Anyway"
5. **Analytics:** Cost per use, "Top Value" vs "Low Value" subscriptions
6. **Alerts:** Multi-stage reminders with Keep / Pause / Cancel actions
7. **Cancellation:** Confirm → revoke mandate → status updates, with an undo window

Each flow documents system behaviour, edge cases (bank downtime, shared accounts, unrecognised merchants, trials under 60 days) and exit conditions.

---

## 6. Design Principles

- **Linear onboarding:** money means high trust, so no confusing branches.
- **Green success states:** colour plus animation to reinforce confidence.
- **Dashboard as home:** a single source of truth, always one tap away.
- **Calm, jargon-free tone:** reassuring, never scare-driven.
- **Dark theme:** accent green for savings, red for cancellations, large numerals for money.

---

## 7. Product Decisions & Trade-offs

- **UPI first**, then cards, app stores and manual entry, because UPI AutoPay is the fastest-growing rail.
- **Conservative dead-spend rules:** subs under 60 days old are never flagged, and shared accounts prompt the user instead of assuming.
- **Graceful fallbacks:** when usage data is unavailable, show cost-only insights rather than guessing.

## 8. Open Questions

Reviewer feedback highlighted areas to strengthen:
- **RBI regulations:** mandate and e-mandate rules need deeper coverage before build.
- **Card and bank auto-debits:** the research was UPI-heavy, so card coverage needs validating.
- **Document redundancy:** the problem statement appeared in more than one place and should be tightened.

## 9. Success Metrics (proposed)

- Activation: % of users who sync at least one payment source
- Alert effectiveness: % of renewal alerts followed by an action
- Savings: ₹ saved per user from cancelled or paused subscriptions
- Monetization hypothesis: ~10% fee on savings, roughly ₹337 per user per year (market-sizing estimate)

---

## Team

[Add teammates' names / roles here]

## Contact

[Your name] · [LinkedIn] · [Email]
