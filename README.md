# E-Commerce Funnel Analysis — Breaking Games (Extern)

> **Confidentiality note:** This case study is based on a real-company Extern project. All company figures have been sanitized: results are shown as percentages, relative changes, ranges, or indexed values (baseline = 100). No raw spend, revenue, campaign-level costs, product sales, or customer-level data are included. Campaign and product names are described generically where they would identify performance. Methods and directional findings are shared; detailed numbers were presented to stakeholders during the externship.

## TL;DR — Findings first

- **Search was the conversion engine; broad-reach campaigns were the awareness engine — and the budget was drifting toward the wrong balance.** High-intent Search converted at roughly **8–11× the rate** of the broad-reach performance campaign, but Search costs were growing faster than Search traffic period-over-period.
- **Efficiency was slipping as spend scaled.** In every active Google campaign reviewed, spend grew faster than clicks — most sharply in one Search campaign where spend growth was about **2× click growth** (indexed: spend ≈ 246 vs. clicks ≈ 172, baseline = 100).
- **Meta had a working full funnel, with fatigue in the middle.** Top-of-funnel traffic was cheap and plentiful; mid-funnel sales campaigns showed high frequency and rising CPMs (classic ad fatigue), while the bottom-funnel Advantage+ sales campaign was the clear purchase driver but at the highest acquisition cost in the account.
- **The store leaked at checkout and under-retained.** Shopify data showed strong buyer interest with noticeable checkout abandonment, revenue concentrated in a small set of "hero" titles, a stable average order value with headroom to grow via bundles, and a customer mix of roughly **87% new / 13% returning**, with returning customers down **~44%** year-over-year.
- **Recommendation in one line:** shift budget toward the most efficient Search campaign, refresh broad-reach creative, fix checkout friction, and build a retention loop — before scaling spend further.

## My role

**E-Commerce Analytics & Strategy Extern, Breaking Games (via Extern), Sep–Nov 2025.**

Eight-project sequence: online sales overview → Google Analytics traffic → paid ads (Google + Meta) → Shopify funnel → channel gaps → full-funnel synthesis → final strategy presentation to stakeholders.

I owned the analysis end-to-end: pulling and cleaning platform exports, building funnel tables in Google Sheets, classifying each campaign by funnel role, comparing periods, and turning the findings into prioritized, quantified recommendations.

## Tools & data

- **Google Analytics** — traffic, landing pages, devices, demographics, search
- **Google Ads** — Search and Performance Max campaign/ad-group reports
- **Meta Ads** — reach, traffic, and sales campaigns across funnel stages
- **Shopify** — checkouts, sales by product, new vs. returning customers
- **Google Sheets** — cleaning, pivot-style aggregation, funnel tables, period-over-period comparisons

Data covered roughly seven months of campaign activity plus a focused monthly Shopify sales window. No customer-level records are reproduced here.

## Method: how I analyzed the funnel

1. **Classify before comparing.** Each campaign was assigned a funnel role — Traffic Driver (awareness), Balanced Performer, or Sales/Leads Driver — so campaigns were judged against their job, not just raw ROAS.
2. **Three metric layers per campaign:**
   - *Awareness:* impressions/reach, CPM, CTR, frequency
   - *Consideration:* clicks, conversion rate, CPA/CPC
   - *Value:* conversion value and ROAS (reviewed internally; reported here only directionally)
3. **Period-over-period efficiency check.** For each campaign, indexed spend growth vs. indexed click growth (baseline period = 100) to see whether scaling was buying traffic efficiently or just buying inflation.
4. **Cross-platform synthesis.** Google (intent capture) vs. Meta (demand creation + retargeting) vs. Shopify (checkout, product, retention) — where does the funnel actually break?
5. **Prioritized recommendations.** Every finding ended in an action with a size attached (e.g., reallocate a defined % of budget), not just an observation.

## Findings

### 1. Google Ads: Search converts, broad reach informs, costs creep

- The broad-reach Performance Max campaign delivered the overwhelming majority of impressions at a small fraction of Search CPMs, but converted at under 1% — exactly what an awareness/balanced role should look like, except its efficiency declined as spend rose (spend index ≈ 110 vs. clicks ≈ 102).
- Two high-intent Search campaigns converted in the **~7–9% range** — an order of magnitude above broad reach — confirming Search as the sales/leads driver.
- But both Search campaigns showed cost growing faster than traffic: one at roughly **spend +65% vs. clicks +36%**, the other at roughly **spend +146% vs. clicks +72%**. Scaling without keyword/bid hygiene was buying more expensive clicks.
- Video/Display awareness campaigns were paused, leaving the top of the funnel under-supported and increasing reliance on Search — a brand-fatigue risk over time.
- One Search campaign combined strong conversion rate with poor return on ad spend, pointing to low-intent queries and keyword-level waste rather than a demand problem.

### 2. Meta Ads: a real full funnel, fatiguing in the middle

- Top-of-funnel reach/traffic campaigns drove large-scale awareness and inexpensive clicks (CTR in the low single digits, at the lowest cost-per-click in the account), effectively feeding retargeting pools.
- Mid-funnel sales campaigns carried the highest frequency in the account (approaching ~4) with rising CPMs — the signature of creative/audience fatigue.
- The bottom-funnel Advantage+ sales campaign was the only Meta campaign clearly driving tracked purchases, but at the account's highest cost per acquisition — worth keeping, worth optimizing with creative variants and tighter audience segmentation.
- Takeaway: Meta was complementing Google well (creating demand Google captures), but creative rotation and frequency caps were overdue.

### 3. Shopify: interest is there, checkout and retention leak

- **Checkout abandonment** was the biggest on-site gap: popular titles appeared frequently in abandoned carts, suggesting friction (shipping-cost surprise, payment options, flow complexity) rather than lack of interest.
- **Revenue concentration:** a small set of hero titles in one flagship product line drove the majority of sales — strong collector loyalty, but concentration risk. Smaller titles moved modestly and were candidates for bundling/cross-sell.
- **Stable AOV, room to grow:** average order value held steady through the month (reported here without the raw figure), with mid-month peaks suggesting promotions/bundles worked and late-month softness suggesting campaign momentum faded.
- **Weak retention:** roughly **87% of customers were new vs. 13% returning**, and returning customers were down **~44%** vs. the prior year. Acquisition was working; the loyalty loop was not.

## Recommendations I presented

1. **Reallocate ~15% of budget** from the inefficient Search campaign to the most efficient one (better CPA consistency), and scale the winner moderately (**+10–15%**) while monitoring CPA weekly.
2. **Keyword hygiene:** review bids, exclude low-intent queries, pause ad groups returning below break-even (ROAS < 1) and refocus on profitable segments.
3. **Refresh broad-reach creative** and test new asset groups/audience signals to lift CTR and stabilize returns; reintroduce one video reach campaign to refill the top of funnel.
4. **Meta fatigue controls:** cap mid-funnel frequency (target ≤ ~2.5), rotate creative, and test bottom-funnel variants to bring acquisition cost down toward target.
5. **Fix checkout friction:** simplify flow, surface shipping costs earlier, review payment options — aimed at the abandoned-cart titles specifically.
6. **Grow AOV with bundles:** "buy two, save" offers and hero-title + small-title bundles to lift basket size and diversify product appeal.
7. **Build retention:** post-purchase email flow, loyalty incentives, and early-access offers to reverse the returning-customer decline.
8. **Weekly efficiency tracking:** CPA and ROAS trend checks so scaling decisions catch inflation early, not after the month closes.

## Skills demonstrated

- Funnel analysis across GA, Google Ads, Meta Ads, and Shopify
- Metric fluency: CPM, CTR, CPC, CVR, CPA, ROAS, AOV, frequency, retention mix
- Google Sheets: data cleaning, aggregation, period-over-period indexed comparisons
- Campaign classification by funnel role; budget reallocation logic
- Stakeholder communication: exec summaries, prioritized quantified recommendations, final strategy presentation
- Data confidentiality: sanitizing real-company results for public portfolio use

## What I'd do next with more time

- Formalize campaign comparisons as structured tests (holdouts / geo splits) instead of observational period comparisons
- Rebuild the funnel view in a BI dashboard (Tableau/Power BI) with indexed metrics for weekly stakeholder use
- Cohort analysis on returning customers to find which first-purchase products predict repeat buying
