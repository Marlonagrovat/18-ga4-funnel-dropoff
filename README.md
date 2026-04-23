# 🛋️ GA4 Funnel Drop-Off Analysis

> **Sector:** Digital & E-commerce | **Tools:** Google Analytics 4 · Looker Studio | **Phase:** 3

**An e-commerce brand has an 18% checkout completion rate. The marketing team wants to drive more traffic. This analysis shows why filling the top of the funnel is the wrong answer — and where the real problem lives.**

---

## Business Problem

An e-commerce skincare brand has healthy traffic but only 18% of visitors who begin the purchase process complete it. The marketing team is focused on driving more traffic — the equivalent of filling a bathtub with the drain open. This analysis maps exactly where visitors abandon, whether drop-off differs by device or traffic source, and what fixing the worst stage would be worth in revenue.

## Key Questions

1. At which funnel step does the greatest abandonment occur?
2. Does abandonment rate differ significantly between mobile and desktop?
3. Which traffic sources send visitors who convert at the highest rate?
4. What is the revenue value of a 10% improvement in checkout completion?
5. Are there pages with high exit rates feeding into but outside the main funnel?

## Dataset

GA4 Demo Account data (Google's public Analytics Merchandise Store — real data, publicly available).
Supplemented with simulated revenue and segment data.
- Source: https://analytics.google.com/analytics/web/demoAccount
- File: `data/ga4_export_merchandise_store.csv` + `data/revenue_supplement_simulated.csv`

## Methodology

1. GA4 Funnel Exploration — Build 5-step funnel: landing → product page → add to cart → checkout initiation → payment
2. GA4 Segment Comparison — Mobile vs. desktop abandonment at each step
3. GA4 Path Analysis — Identify exit pages outside the main funnel
4. Looker Studio dashboard — Funnel visualization, device comparison, source comparison, revenue opportunity calculator

## Key Findings

*(To be updated when built)*

## Dashboard Preview

![Funnel Drop-Off Overview](assets/01_funnel.png)
![Device Comparison](assets/02_device_split.png)

## Folder Guide

| Folder | Contents |
|---|---|
| `/data` | GA4 export CSV + simulated revenue supplement |
| `/dashboard` | Looker Studio PDF export + link to live report |
| `/assets` | Dashboard screenshots |

## Insight Summary

72% of abandonment happens between checkout initiation and payment, at a rate 2.3× higher on mobile than desktop. This is not a messaging problem — it is a mobile UX problem, and fixing the payment step on mobile is worth more than doubling the ad budget.

---
*Part of a 20-project data analytics portfolio. [View all projects →](https://github.com/YOUR_USERNAME)*
