---
title: Conversion value and signals
publish: true
date: 2026-12-18
tags:
  - ads
  - numbers
  - metrics
---

Conversion value is what a result is actually worth to the business. The ad platform counts an event; you assign value to that event, and the system bids against that value. Confusing "an event happened" with "value was captured" is where campaigns get optimized toward the wrong result.

## What conversion value means

- **Conversion** — a counted action the advertiser cares about: purchase, lead, sign-up, add-to-cart, inquiry, view of a key page.
- **Value** — the worth of that action, in money or in a weight you set. A sale carries revenue; a lead carries an estimated margin, not the full sale price.
- **Value per result** — total conversion value ÷ number of conversions. It tells you whether the result that landed is a good one on average.

## Value is assigned by stage, not equally

| Event stage | Example | Value to assign |
|---|---|---|
| Top of funnel | Video view, page visit, scroll depth | Little or no value; a proxy signal, not revenue |
| Mid funnel | Add-to-cart, initiated checkout, sign-up | Estimated lead weight, kept small |
| Bottom funnel | Purchase, paid order, qualified inquiry | Actual revenue or estimated margin |

Counting a top-funnel event as a conversion teaches the system to chase cheap, shallow actions. Optimize toward the event that matches the campaign objective, and keep earlier events as diagnostics.

## Signals the platform reads

Signals are the events and attributes the algorithm uses to decide who to show the ad to. Better signals mean the delivery model learns who tends to convert.

- **Conversion events** — the tracked action itself, recorded correctly with a value.
- **Customer value / lifetime value** — repeat purchase or high-value customers fed back so the model seeks similar people.
- **Engagement signals** — click, comment, share, time on page; weak signals that support but don't replace conversion data.
- **Audience seed** — a customer or engager list used as the basis for lookalike delivery.

## How value drives bidding

- The bid strategy aims at a target cost per result or a target return on spend, both defined against your value.
- If the value reported is wrong (refunds counted as sales, lead weight inflated), the system optimizes toward a fake target and the real ROAS slides.
- Value should be checked after the event: subtract returns and cancellations, and split first purchase from repeat when the data allows it.

## How it reads against other metrics

- **CPA / CAC** — cost per result; paired with value per result to judge whether the result pays back.
- **ROAS** — conversion value ÷ ad spend; a high ROAS on low-value conversions can still be a loss if the margin isn't covered.
- **Conversion rate** — share of arrivals that convert; it says nothing about what those conversions are worth.

## Common mistakes

- Tracking every click or view as a "conversion" and then reporting a healthy conversion rate with no revenue behind it.
- Hard-coding one value for all products when margins differ a lot between items.
- Reporting value before returns are processed, so early numbers look better than the settled result.

Related: [[numbers/funnel-metrics|funnel metrics]], [[numbers/ab-test|A/B tests]], [[campaign/budget-bidding|budget and bidding]].
