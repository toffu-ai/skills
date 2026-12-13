---
id: reporting-kpis-paid-media
title: "Paid Media KPIs: What to Report and What Misleads"
description: The paid media KPIs with their formulas, which ones drive decisions, which ones lie, and how to report them honestly
tags:
  - reporting
  - kpis
  - metrics
  - paid-media
category: reporting
author:
  name: Toffu
  pic_url: /toffu-logo.png
  profile_url: https://toffu.ai
---

Apply this when reporting on paid media performance, planning a paid media strategy, or choosing which metrics to surface.

## The Core Paid Media KPIs and Their Formulas

- **CPM** = Spend / impressions x 1,000. Use it for: cost of reach; auction pressure. Watch out: a market price, not performance.
- **CTR** = Clicks / impressions. Use it for: whether the ad earns attention. Watch out: means little without conversion rate.
- **CPC** = Spend / clicks. Use it for: cost of traffic. Watch out: cheap clicks that never convert are expensive.
- **Conversion rate** = Conversions / clicks. Use it for: landing page and offer fit. Watch out: changes when the conversion definition changes.
- **CPA** = Spend / conversions. Use it for: cost of each result. Watch out: an average; hides the cost of the last conversion.
- **ROAS** = Conversion value / spend. Use it for: campaign efficiency inside one platform. Watch out: platform-attributed; ignores margin.
- **MER (blended ROAS)** = Total revenue / total ad spend, all channels. Use it for: whether paid media pays for the business. Watch out: includes organic sales; read the trend, not one week.
- **Blended CAC** = Total marketing spend / new customers. Use it for: the acquisition cost the CFO sees. Watch out: needs new customers counted from the backend.
- **Marginal CPA** = Extra spend / extra conversions between two spend levels. Use it for: whether to scale or cut. Watch out: needs at least two comparable periods.
- **Contribution after ad spend** = Revenue - COGS - ad spend. Use it for: profit from paid media. Watch out: needs margin data the ad platform does not have.

## KPIs by Goal

Pick the KPI that matches the campaign's job, and judge each campaign only on that.

- **Awareness:** reach, frequency, CPM. Success is reaching the right audience at a stable frequency, not clicks.
- **Consideration:** CTR, CPC, landing page view rate, engaged sessions. Success is qualified visits.
- **Conversion:** CPA, conversion rate, ROAS. Success is results at or under the target cost.
- **Business:** MER, blended CAC, contribution after ad spend, new-customer share. These go in the summary of every report, because they are the ones the business pays for.

When you plan a paid media strategy, set one target per goal before launch (for example, a CPA ceiling for conversion campaigns and a frequency cap for awareness campaigns). A KPI chosen after the results come in is a story, not a measurement.

## Metrics That Drive Decisions

- **Marginal CPA** - Not average CPA. The cost of the NEXT conversion at current spend levels. Compare two spend levels: if spend went from $10,000 to $12,000 and conversions went from 200 to 210, the average CPA is $57 but the last 10 conversions cost $200 each. You are in diminishing returns.
- **Blended CAC and MER** - Totals across ALL channels. Individual platform ROAS is an optimization metric, not a business metric.
- **Contribution after ad spend** - Break-even ROAS = 1 / gross margin. At a 20% margin you need 5x ROAS to break even, so a 3x ROAS loses money. At a 60% margin, break-even is about 1.7x, so a 2x ROAS makes a profit. ROAS without margin context is meaningless.
- **New vs. returning customers** - If 40% of the conversion value comes from returning customers who would have bought anyway, your new-customer ROAS is 40% lower than reported. Separate these in every report.

## Metrics That Mislead

- **Platform-reported ROAS** - Each platform counts conversions by its own rules. Meta's attribution setting can count a purchase made within a day of only seeing an ad ([Jon Loomer on Meta's attribution setting](https://www.jonloomer.com/meta-ads-attribution-setting-a-complete-guide/)). Google Ads counts engaged-view conversions after a video view ([Google Ads Help](https://support.google.com/google-ads/answer/10048752)). When a buyer touched both, both platforms can claim the same sale. Add up the platforms' conversions and compare the sum with backend orders before you report ROAS.
- **CTR in isolation** - High CTR with a low conversion rate means the ad promises something the landing page does not deliver. Low CTR with a high conversion rate is fine: the ad filters for buyers.
- **CPM** - A market price, not a performance metric. CPMs often rise when auction demand rises, for example in Q4. Judging a campaign by CPM is like judging a trader by the price of shares instead of returns.
- **Impressions and reach** - Proof of spending money, not proof of impact. Put them in appendices for transparency, not in the summary, except for awareness campaigns.

## How to Report Honestly

- Compare to the same period last year, not only last month. Marketing has seasonality. Comparing January to December without context creates false crises or fake wins.
- When ROAS improves but revenue is flat, spend went down. When ROAS declines but revenue grew, you are scaling. Report efficiency and volume together.
- If a metric moved more than 30% week over week, check for data issues before you report it as a real change. Tracking breaks, attribution settings change, and weekday/weekend ratios vary.
- Never average percentages or ratios across campaigns with different spend. A campaign with $100 spend at 10x ROAS and a campaign with $50,000 spend at 1.5x ROAS average to 5.75x, but together they returned $76,000 on $50,100: 1.52x. Use spend-weighted numbers: total value / total spend.
