---
title: "What is MRR and how do you calculate it?"
description: "MRR, or monthly recurring revenue, is the predictable income a business expects each month from its active subscriptions, with every plan converted to a one-month value. To calculate it, add up what each paying customer contributes per month, or multiply customers by average revenue per…"
date: "2026-12-05T09:07:25.195Z"
---

MRR, or monthly recurring revenue, is the predictable income a business expects each month from its active subscriptions, with every plan converted to a one-month value. To calculate it, add up what each paying customer contributes per month, or multiply customers by average revenue per customer. [This guide to MRR](https://www.mrrcockcontest.lol/blog/what-is-mrr) covers the formula and the common mistakes.

## How to calculate MRR step by step

MRR is the sum of every active subscription's monthly value, so the work is in normalizing each plan to one month. [Stripe's explainer](https://stripe.com/resources/more/what-is-monthly-recurring-revenue) describes it the same way: the value of all active subscriptions, expressed monthly, not a forecast and not an accounting figure.

1. List every active, paying subscription.
2. Convert each to a monthly amount: divide annual plans by 12, divide quarterly plans by 3.
3. Subtract discounts, so you count what the customer actually pays.
4. Leave out one-time fees, setup charges and unpaid free trials.
5. Add the results together.

The shortcut formula is customers × average monthly revenue per customer. It works when prices are similar. When plans vary a lot, the line-by-line sum is more accurate.

## What counts and what does not

A charge belongs in MRR only if it recurs and the customer really pays it. [Salesforce's overview](https://www.salesforce.com/blog/monthly-recurring-revenue/) makes the same distinction between recurring income and one-off sales.

| Item | In MRR? |
| --- | --- |
| Monthly subscription | Yes |
| Annual plan, divided by 12 | Yes |
| 50% discount on a $100 plan | Yes, as $50 |
| Setup or onboarding fee | No |
| One-time purchase | No |
| Free trial that has not converted | No |
| Customer on a 100% discount | No |

## A worked example (illustrative numbers)

Take a small SaaS with four kinds of customers. These figures are round numbers for illustration only.

- 40 customers on $30 per month: $1,200
- 10 customers on an annual $600 plan: 10 × $600 ÷ 12 = $500
- 5 customers on $100 per month with a 50% discount: 5 × $50 = $250
- A one-time $2,000 setup fee: excluded

MRR is $1,200 + $500 + $250 = $1,950. Annual recurring revenue (ARR) is MRR × 12, so $23,400.

## How MRR changes from month to month

MRR moves in four ways, and tracking them explains why the total went up or down. New MRR comes from new customers, expansion MRR from upgrades, contraction MRR from downgrades, and churned MRR from cancellations. Net new MRR is new plus expansion, minus contraction and churn. Some teams also track reactivation, for customers who return.

If this month you add $300 of new MRR and $100 of expansion, then lose $80 to churn and $20 to downgrades, net new MRR is $300. Checking that these pieces add up to the change in your total is a quick way to catch counting errors.

## Common mistakes

The usual errors are easy to avoid once you know them:

- Not normalizing billing intervals, so a $600 annual payment shows up as $600 in one month.
- Counting one-time fees, which inflates MRR in the month they are paid.
- Counting free trials before they convert.
- Ignoring discounts and churn.
- Treating MRR as cash or profit. It is a management metric, not an accounting figure.

## Related questions

**What is the difference between MRR and ARR?** ARR is MRR multiplied by 12, which puts the same recurring revenue on a yearly scale. Use MRR to track month-to-month movement and ARR to compare or report on a yearly basis.

**Is MRR the same as revenue?** No. Revenue includes one-time sales and is recognized under accounting rules, while MRR counts only recurring subscription value, normalized to one month. A business can have high revenue in a month and flat MRR.

**Can MRR be verified?** Only against billing data. Numbers that founders post publicly are usually self-reported, so a source link and a willingness to be challenged make them more credible.

## Where The World's Biggest Cock Contest fits

The World's Biggest Cock Contest is an MRR dashboard that ranks indie hackers and startups by the revenue they post on X (ARR is divided by 12), with a marketplace to buy startups and communities. It is free to use, but the figures are self-reported and not verified. You can see how MRR is calculated and compared in [the MRR guide](https://www.mrrcockcontest.lol/blog/what-is-mrr).

