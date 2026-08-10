# Employer Trust in Blue-Collar Hiring Marketplaces

### WorkIndia Product Case Study

**Skills:** Root-Cause Analysis · Product Strategy · Marketplace Dynamics · Metrics · Experiment Design

**TL;DR:** Public employer reviews surfaced recurring complaints around unreachable candidates, irrelevant matches, and unclear credit policies. I investigated the employer-side experience and proposed a candidate reachability system to improve unlock quality, employer trust, and ultimately plan renewals.

---

## Problem

Blue-collar hiring platforms rely on employers paying to unlock candidate profiles and contact potential hires.

Public employer reviews showed recurring complaints around:

- Candidates not responding after being unlocked
- Irrelevant candidates appearing in searches
- Unclear credit, cap, and unlock policies

WorkIndia already provides signals such as **Match %, activity information, filters, and candidate responses**. The product gap I focused on was whether these signals sufficiently help employers answer one critical question:

> **"Is this candidate worth spending an unlock on right now?"**

A high Match % indicates role relevance, but does not necessarily indicate current availability or likelihood of response.

---

## Research & Root Cause

With no access to internal data, I analyzed recurring themes across public employer reviews and the existing recruiter experience.

| Problem | Root Cause Hypothesis | Business Impact |
|---|---|---|
| Candidate doesn't respond | Existing activity signals may not adequately predict reachability | Wasted unlocks |
| Wrong candidates appear | Weak role taxonomy / ranking | Poor hiring outcomes |
| Employer distrust | Unclear credit and unlock rules | Lower perceived value |

The core issue is the gap between **candidate relevance** and **candidate reachability**.

---

## Product Solution

### 1. Candidate Reachability System

Combine candidate signals such as:

- Recent activity
- Recent applications
- Historical response behaviour
- Contact validity
- Job-seeking intent

Use the resulting reachability signal to prioritize candidates more likely to respond.

**Example:**

```
Ramesh
Cook

94% Match

🟢 High Reachability

• Active recently
• Recently applied
• High response history

[Unlock]
```

The Match % remains the role-relevance signal; Reachability addresses the likelihood of a useful contact.

### 2. Role Match Tightening

Improve candidate relevance through:

- Stronger role taxonomy
- Exact-role prioritization
- Validated adjacent-role recommendations
- Detection of obvious job-category mismatches

**Example:**

```
Cook → Restaurant Cook / Line Cook / Commis Chef
```

instead of unrelated roles such as Driver or Delivery.

### 3. Credit Transparency & Refunds

Improve visibility into:

- Unlock limits
- Credit expiry
- Usage
- Refund eligibility

Add an in-app credit ledger and introduce refunds for candidates meeting defined unreachable criteria, with safeguards against refund abuse.

---

## Prioritization

**Priority 1 — Candidate Reachability**
Establish whether candidate activity and response signals can improve unlock quality.

**Priority 2 — Role Match Tightening**
Improve relevance after addressing candidate reachability.

**Priority 3 — Credit Transparency & Refunds**
Strengthen trust and reduce friction around paid access.

---

## Metrics

### Primary Metric

**Contact Success Rate** — % of unlocked candidates who respond within the defined response window.

### Supporting Metrics

- Interview progression rate ↑
- Role-match precision ↑
- Credit-to-hire ratio ↓
- Employer complaint rate ↓
- Plan renewal rate ↑

### Guardrails

- Candidate availability per search
- Search-to-unlock conversion
- Employer abandonment
- Refund rate / refund abuse

---

## Key Trade-off

**Candidate Quality vs. Marketplace Supply**

Aggressive filtering can improve candidate quality while reducing the visible candidate pool.

The initial approach therefore prioritizes better candidates rather than immediately removing weaker candidates, while monitoring candidate availability as a marketplace guardrail.

---

## Validation

### Employer Research

5–8 SMB employers/recruiters to validate the pain points and understand candidate-unlock behaviour.

### Data Analysis

Analyze the relationship between:

`Activity → Contact Success → Interview → Hire → Renewal`

and test whether Match %, activity, application recency, and response history predict contact success.

### A/B Test

- **Control:** Existing candidate ranking
- **Treatment:** Reachability-aware ranking
- **Primary measure:** Contact Success Rate
- **Guardrails:** Candidate availability, search-to-unlock conversion, complaints, and refund rate.

---

## Expected Business Impact

```
Better Candidate Reachability
            ↓
Higher Contact Success
            ↓
More Interviews
            ↓
Better Hiring Outcomes
            ↓
Higher Employer Value
            ↓
Higher Plan Renewal
```

The objective is not to increase the number of candidate profiles available.

The objective is to increase the probability that an employer's paid unlock leads to a useful hiring interaction.

---

## Limitations

This is a self-directed case study based on publicly available employer reviews and product observation. No internal WorkIndia data was available.

Candidate activity, contact success, hiring conversion, complaints, refunds, and renewal relationships therefore remain hypotheses requiring validation with real product data.
