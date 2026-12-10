# GA4 E-commerce Conversion Funnel Analysis

An end-to-end analytics project that extracts raw Google Analytics 4 event data from BigQuery, cleans it in Python, loads it into Snowflake, models it with eight SQL views, and presents the results in a Power BI conversion funnel dashboard.

**Prepared by:** Ezra Okere | **Data window:** 1 Nov 2020 to 31 Jan 2021 | **Stack:** BigQuery, Python (pandas), Snowflake, SQL, Power BI

[![GA4 Conversion Funnel dashboard](assets/dashboard.png)](assets/dashboard.png)

**Stakeholder presentation:** [Findings deck (PDF)](presentation/GA4_Conversion_Funnel_Findings.pdf) | [PowerPoint](presentation/GA4_Conversion_Funnel_Findings.pptx)

---

## Table of Contents

- [Project Background](#project-background)
  - [The Business](#the-business)
  - [Objective](#objective)
  - [Scope and Data](#scope-and-data)
  - [Tools](#tools)
  - [Deliverables](#deliverables)
- [Executive Summary](#executive-summary)
  - [Headline Numbers](#headline-numbers)
  - [Key Findings](#key-findings)
  - [Recommendations](#recommendations)
- [Insights Deep-Dive](#insights-deep-dive)
  - [1. Overall Session Funnel](#1-overall-session-funnel)
  - [2. Strict (Nested) Funnel and the Cart Tracking Gap](#2-strict-nested-funnel-and-the-cart-tracking-gap)
  - [3. User-Level Funnel](#3-user-level-funnel)
  - [4. Funnel by Segment](#4-funnel-by-segment)
  - [5. Weekly Conversion Trend](#5-weekly-conversion-trend)
  - [6. Time to Convert](#6-time-to-convert)
  - [7. Data Quality: Late-January Revenue](#7-data-quality-late-january-revenue)
  - [Dashboard Overview](#dashboard-overview)
  - [Findings Presentation](#findings-presentation)
- [Clarifying Questions, Assumptions, and Caveats](#clarifying-questions-assumptions-and-caveats)
  - [Clarifying Questions](#clarifying-questions)
  - [Assumptions and Definitions](#assumptions-and-definitions)
  - [Caveats and Data Limitations](#caveats-and-data-limitations)
- [Pipeline](#pipeline)
  - [Overview](#overview)
  - [1. Extract](#1-extract)
  - [2. Clean and Transform](#2-clean-and-transform)
  - [3. Load to Snowflake](#3-load-to-snowflake)
  - [4. Model: SQL Views](#4-model-sql-views)
  - [5. Analyze and Visualize](#5-analyze-and-visualize)
- [Repository Structure](#repository-structure)
- [How to Reproduce](#how-to-reproduce)

---

## Project Background

### The Business

The data comes from Google's public GA4 sample for the **Google Merchandise Store**, an online shop selling branded apparel and accessories. It records what visitors do on the site (viewing items, adding to cart, checking out, buying) as a stream of events. That makes it a good stand-in for any e-commerce business that wants to know where visitors drop out before buying.

### Objective

Act as the analyst for the store and answer practical questions about its conversion funnel, grouped into four themes:

| Theme | Questions |
| --- | --- |
| **Funnel health** | What share of sessions reach each step from first visit to purchase? Where is the biggest drop-off? |
| **Funnel integrity** | Can the funnel be trusted? How many sessions skip steps, and does that change the picture? |
| **Segments and trend** | How does the funnel differ by device, country, traffic medium, source and new vs. returning visitors? How does conversion move week to week? |
| **Customers** | What share of users ever buy? How long does it take them? |

The results feed a Power BI dashboard so the same funnel can be monitored going forward.

### Scope and Data

- **Source:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce` (`events_*` tables)
- **Window:** 1 November 2020 to 31 January 2021
- **Events kept:** the seven funnel events only: `session_start`, `view_item`, `add_to_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`

| Output | Rows (after cleaning) | Grain |
| --- | --- | --- |
| `RAW.EVENTS` | 877,316 | One row per funnel event |
| `RAW.SESSIONS` | 356,626 | One row per session, with 0/1 flags for each funnel step |
| Users (`person_id`) | 268,023 | One per GA4 pseudo user ID |

### Tools

| Layer | Tool |
| --- | --- |
| Source | Google BigQuery (public dataset) |
| Extraction and cleaning | Python, pandas, pyarrow (Parquet files) |
| Storage and analysis | Snowflake (database `GA4_FUNNEL`, schemas `RAW` and `ANALYTICS`) |
| Modelling | SQL views |
| Reporting | Power BI |
| Presentation | PowerPoint (8-slide stakeholder deck) |

### Deliverables

1. An extraction notebook that pulls the funnel events from BigQuery month by month and saves them as Parquet.
2. A cleaning notebook that validates the events and builds a one-row-per-session table.
3. A loading notebook that pushes both tables into Snowflake with row-count checks.
4. An analytics notebook that builds eight SQL views with written findings (see [Insights Deep-Dive](#insights-deep-dive)).
5. A Power BI dashboard: **GA4 Conversion Funnel Dashboard**.
6. An 8-slide stakeholder presentation: **GA4 Conversion Funnel Findings** (see [Findings Presentation](#findings-presentation)).

---

## Executive Summary

About **1.4% of sessions end in a purchase** (1.64% of users). The biggest loss is at the very start: only about one in five sessions ever views a product. Once visitors do reach the cart, the strict funnel shows the largest step loss is between cart and checkout (only 39% continue). Most buyers convert fast: 48% purchase in their very first session, and the median time from first session to first purchase is about 1.1 hours. One important caveat sits behind these numbers: `add_to_cart` is missing from the data before 16 November 2020, and about 41% of purchase sessions have no cart event at all, so the funnel has to be read in two ways (loose and strict).

### Headline Numbers

| Metric | Value |
| --- | --- |
| Sessions analysed | 356,626 |
| Users analysed | 268,023 |
| Purchase sessions | 4,836 |
| Session conversion rate | 1.36% |
| User conversion rate | 1.64% (4,408 purchasing users) |
| Strict session conversion (full path) | 0.80% (2,838 sessions) |
| Sessions that view an item | 21.6% |
| Recorded revenue (sum of weekly totals) | about $339.5K (understated, see [Section 7](#7-data-quality-late-january-revenue)) |
| Best week | Week of 7 Dec 2020: 769 purchases, $59.1K, 2.00% conversion |
| Median time to first purchase | About 1.1 hours (0.05 days) |
| Average time to first purchase | 5.35 days |
| Buyers who purchase in their first session | 48% (2,095 of 4,408) |
| Users who never view a product | 77% |

### Key Findings

1. **The funnel narrows hardest at the top.** Only 21.6% of sessions view an item, and only 19.7% of those add to cart. Together, just 4.3% of all sessions reach the cart. At user level, 77% of users never view a product.
2. **The checkout steps are leakier than they first look.** A loose count suggests 73% of cart sessions begin checkout, but that is inflated by sessions that reach checkout without a cart event. Counting only sessions that followed the path, 39.3% of cart sessions begin checkout, 64.7% of those add payment info, and 73.6% of those buy.
3. **Cart tracking is incomplete.** `add_to_cart` records almost nothing before 16 November 2020. Even after that, 1,998 purchase sessions (41% of the 4,836) and 5,145 checkout sessions (46% of 11,106) have no cart event. The 1,998 is exactly the gap between the loose and strict purchase counts (4,836 vs. 2,838).
4. **Shipping info adds nothing to the funnel.** `add_shipping_info` (11,105 sessions) is almost identical to `begin_checkout` (11,106), so it is left out of the strict funnel.
5. **Devices behave alike at the cart.** Desktop (58% of sessions), mobile (40%) and tablet (2%) all add to cart at 19% to 20% of item-viewing sessions. Session conversion is also close, with mobile slightly ahead (1.4% vs. 1.3% for desktop and tablet).
6. **Conversion peaks in early December and falls over the holidays.** Weekly session conversion rose from about 1.0% in early November to 2.0% in the week of 7 December, then dropped to 0.56% in the first week of January before recovering to 1.2% to 1.4%.
7. **Most people buy quickly.** 48% of buyers purchase in their first session, and the median buyer purchases about 1.1 hours after arriving. The average is 5.35 days because a minority return days or weeks later (maximum 89 days).
8. **Late-January revenue cannot be trusted.** Purchases continue but recorded revenue falls to $0 by 31 January.

### Recommendations

These are hypotheses to test, not conclusions.

1. **Audit the `add_to_cart` tracking** before drawing firm conclusions about cart and checkout performance. Compare the event against server-side orders if available.
2. **Improve product discovery on landing pages.** With 78% of sessions never viewing an item, search, navigation and landing-page tests have the largest pool of visitors to work with.
3. **Test the cart-to-checkout step.** It has the largest strict-funnel loss (60.7%). Candidate tests: shipping-cost visibility, guest checkout, and a clearer checkout button.
4. **Review the payment step.** 35.3% of strict-funnel sessions that begin checkout do not add payment info.
5. **Prioritise in-session conversion over long nurture sequences,** since the median buyer converts within about an hour. Retargeting still matters for the minority who return later.
6. **Plan around seasonality.** Conversion falls sharply after mid-December, so judge campaigns against the same weeks of the previous year, not the weeks before.
7. **Fix or exclude the late-January revenue** before using revenue in any report.

---

## Insights Deep-Dive

Funnel counts are **sessions** unless stated. "Loose" means a step counts if the session did it at least once; "strict" (nested) means the session also did every earlier step.

### 1. Overall Session Funnel

**Question:** What share of sessions reach each step from first visit to purchase?

**Method:** Sum the 0/1 step flags on `RAW.SESSIONS` (view `FUNNEL_OVERALL`).

| Step | Sessions | % of previous step | % of all sessions |
| --- | --- | --- | --- |
| Session | 356,626 | n/a | 100% |
| View item | 77,020 | 21.60% | 21.60% |
| Add to cart | 15,188 | 19.72% | 4.26% |
| Begin checkout | 11,106 | 73.12% | 3.11% |
| Add shipping info | 11,105 | 99.99% | 3.11% |
| Add payment info | 6,815 | 61.37% | 1.91% |
| Purchase | 4,836 | 70.96% | 1.36% |

**Findings**

- The two largest relative drops are before the cart: session to item view (78.4% lost) and item view to cart (80.3% lost).
- Begin checkout is 73.1% of cart sessions, which looks strong. Section 2 shows why it is overstated.
- Shipping and checkout are effectively the same step in this data.

**Takeaway:** Conversion is mostly won or lost before the cart, but the later steps cannot be read at face value.

### 2. Strict (Nested) Funnel and the Cart Tracking Gap

**Question:** What does the funnel look like when each session must have completed every earlier step?

**Method:** Views `FUNNEL_NESTED_WEEKLY` and `FUNNEL_NESTED` count a session at a step only if it also did all earlier steps. `add_shipping_info` is dropped because it duplicates `begin_checkout`. Two periods are shown: all dates, and from 16 November 2020 when `add_to_cart` is tracked.

| Step | All dates | % of previous | From 16 Nov 2020 | % of previous |
| --- | --- | --- | --- | --- |
| Session | 356,626 | n/a | 306,952 | n/a |
| View item | 77,020 | 21.60% | 65,390 | 21.30% |
| Add to cart | 15,173 | 19.70% | 15,172 | 23.20% |
| Begin checkout | 5,959 | 39.27% | 5,958 | 39.27% |
| Add payment info | 3,858 | 64.74% | 3,857 | 64.74% |
| Purchase | 2,838 | 73.56% | 2,838 | 73.58% |

**Findings**

- 1,998 purchase sessions and 5,145 checkout sessions have no `add_to_cart` event. Missing early tracking explains only part of this.
- Strict overall conversion is 0.80% for all dates (2,838 of 356,626) and 0.92% from 16 November (2,838 of 306,952), against 1.36% on the loose count.
- Restricting to the period where the cart is tracked lifts item-to-cart from 19.7% to 23.2%. Later steps are unchanged.
- The biggest strict-funnel loss after the cart is **cart to checkout (39.3% continue)**.

**Takeaway:** Report both funnels. The loose one shows how many sessions reach each event; the strict one shows where visitors actually fall out.

### 3. User-Level Funnel

**Question:** What share of users ever reach each step, regardless of which session they did it in?

**Method:** View `USER_FUNNEL` marks a user as having reached a step if any of their sessions did. View `USER_FUNNEL_NESTED` applies the strict version.

| Step (strict, users) | Users | % of previous | % of all users |
| --- | --- | --- | --- |
| User | 268,023 | n/a | 100% |
| View item | 61,252 | 22.85% | 22.85% |
| Add to cart | 12,539 | 20.47% | 4.68% |
| Begin checkout | 5,656 | 45.11% | 2.11% |
| Add payment info | 3,654 | 64.60% | 1.36% |
| Purchase | 2,905 | 79.50% | 1.08% |

**Findings**

- Loose user counts: 4,408 of 268,023 users (1.64%) ever purchase.
- User-level step rates are slightly better than session-level ones (for example 45.1% vs. 39.3% from cart to checkout) because users get several sessions to progress.
- Of users who reach payment info in the strict funnel, 79.5% go on to buy.

**Takeaway:** Giving users several sessions to complete a purchase lifts each step by a few points, but the shape of the funnel is the same.

### 4. Funnel by Segment

**Question:** Does the funnel differ by device, country, traffic medium, source or new vs. returning visitors?

**Method:** View `FUNNEL_BY_SEGMENT` repeats the funnel for one dimension at a time. A `SEGMENT_TYPE` column lets a single Power BI slicer switch between dimensions.

Device split:

| Device | Sessions | Share | View item | Add to cart | Cart rate (of item viewers) |
| --- | --- | --- | --- | --- | --- |
| Desktop | 206,915 | 58.0% | 44,819 | 8,790 | 19.6% |
| Mobile | 141,790 | 39.8% | 30,501 | 6,077 | 19.9% |
| Tablet | 7,921 | 2.2% | 1,700 | 321 | 18.9% |

**Findings**

- Desktop carries more than half of sessions, with mobile close to 40%.
- The cart rate among visitors who view an item is nearly identical across devices (18.9% to 19.9%), so the device is not a differentiator at this step.
- Session conversion by device, as shown on the dashboard: mobile 1.4%, desktop 1.3%, tablet 1.3% (overall 1.36%). The gap is small.
- Returning visitors convert at 3.1% of sessions versus 0.7% for new users, about 4x better (reported in the [findings deck](#findings-presentation)).
- Country, medium, source and new/returning splits are built in the same view and available through the dashboard slicer. Medium and source carry a large share of obfuscated values (see [Caveats](#caveats-and-data-limitations)).

**Takeaway:** Device does not explain drop-off at the cart. Channel comparisons should be treated cautiously because of masked values.

### 5. Weekly Conversion Trend

**Question:** How do sessions, purchases and conversion move week to week?

**Method:** View `CONVERSION_WEEKLY`, with flags `is_full_week` (the week of 26 Oct holds only 1 November) and `is_cart_tracked_week` (from the week of 16 Nov).

| Week starting | Sessions | Purchases | Revenue | Session conversion |
| --- | --- | --- | --- | --- |
| 2020-10-26 (partial) | 2,603 | 13 | $773 | 0.50% |
| 2020-11-02 | 24,750 | 249 | $21.8K | 1.01% |
| 2020-11-09 | 22,321 | 341 | $23.6K | 1.53% |
| 2020-11-16 | 25,697 | 374 | $26.5K | 1.46% |
| 2020-11-23 | 27,311 | 515 | $40.1K | 1.89% |
| 2020-11-30 | 30,829 | 590 | $42.7K | 1.91% |
| **2020-12-07** | **38,376** | **769** | **$59.1K** | **2.00%** |
| 2020-12-14 | 33,187 | 545 | $46.3K | 1.64% |
| 2020-12-21 | 21,910 | 233 | $14.5K | 1.06% |
| 2020-12-28 | 20,293 | 137 | $10.1K | 0.68% |
| 2021-01-04 | 28,794 | 161 | $9.2K | 0.56% |
| 2021-01-11 | 27,449 | 225 | $12.8K | 0.82% |
| 2021-01-18 | 27,208 | 374 | $26.6K | 1.37% |
| 2021-01-25 | 25,898 | 310 | $5.2K | 1.20% |

**Findings**

- Conversion built through November, peaked in the week of 7 December (2.00% on the highest traffic of the period), and fell steadily over the holidays.
- The lowest full week is 4 January (0.56%), even though traffic that week (28,794 sessions) was higher than the Christmas weeks. More visitors, fewer buyers.
- The week of 25 January shows reasonable conversion (1.20%) but only $5.2K revenue, which points to the revenue data problem in Section 7, not a real collapse.

**Takeaway:** Peak buying is concentrated in the weeks before Christmas. The January figures reflect post-holiday behaviour, and should not be compared directly with the November to mid-December run.

### 6. Time to Convert

**Question:** How long does it take a user to go from first session to first purchase?

**Method:** View `USER_TIME_TO_CONVERT` measures minutes and days between a user's first session and first purchasing session, and groups them into buckets (same session, within 24 hours, 1 to 7 days, 8 to 30 days, over 30 days).

| Purchasers | Average days | Median days | Maximum days |
| --- | --- | --- | --- |
| 4,408 | 5.35 | 0.05 (about 1.1 hours) | 89.29 |

| Time bucket | Buyers | Share |
| --- | --- | --- |
| Same session | 2,095 | 47.5% |
| Within 24 hours | 723 | 16.4% |
| 1 to 7 days | 722 | 16.4% |
| 8 to 30 days | 658 | 14.9% |
| Over 30 days | 210 | 4.8% |

**Findings**

- Almost half of buyers (47.5%) purchase in their very first session, and the median buyer converts about 1.1 hours after arriving.
- Roughly 20% of buyers take more than a week (8 to 30 days plus over 30 days).
- The average (5.35 days) is far above the median, which means a minority of buyers return days or weeks later.
- The maximum of 89 days is close to the length of the whole data window, so longer journeys are cut off.

**Takeaway:** Most of the conversion work is in-session. A smaller group is worth re-engaging after the first visit.

### 7. Data Quality: Late-January Revenue

**Question:** Is revenue reliable through the end of the window?

**Method:** Daily sessions, purchases and revenue from 18 January onward.

| Date | Sessions | Purchases | Revenue |
| --- | --- | --- | --- |
| 2021-01-25 | 3,871 | 58 | $3,027 |
| 2021-01-26 | 4,058 | 49 | $1,217 |
| 2021-01-27 | 4,465 | 51 | $457 |
| 2021-01-28 | 4,141 | 55 | $128 |
| 2021-01-29 | 3,755 | 53 | $190 |
| 2021-01-30 | 2,830 | 26 | $159 |
| 2021-01-31 | 2,778 | 18 | $0 |

**Findings**

- Purchases keep coming in at a normal pace, but recorded revenue drops sharply from 26 January and reaches $0 on 31 January.
- This looks like a data issue, not a business one. The dashboard's revenue chart therefore stops at the week of 18 January.

**Takeaway:** Revenue for the last week of January should be excluded or flagged in any report. Purchase counts and conversion rates are not affected.

### Dashboard Overview

The Power BI report is a single executive-overview page, **GA4 Conversion Funnel** (Google Merchandise Store, Nov 2020 to Jan 2021), built on the Snowflake views.

| KPI card | Value |
| --- | --- |
| Total users | 268K (all users in period) |
| Strict session conversion | 0.80% (sessions that completed every step, in order) |
| Session conversion (loose) | 1.36% (any purchase, even with missing steps) |
| User conversion | 1.64% (users who purchased) |
| Median hours to convert | 1.1 hrs (first session to first purchase) |
| Avg days to convert | 5.35 days (first session to first purchase) |

| Chart | What it shows |
| --- | --- |
| **Where users drop off** | User-level funnel: 268K users, 61K view an item, 13K add to cart, 10K begin checkout, 6K add payment info, 4K purchase. Headline: 77% never view a product. |
| **Weekly session conversion** | Full weeks only. Peaks at 2.00% in the week of 7 Dec and bottoms at 0.56% in the week of 4 Jan. |
| **Which segments convert best?** | A slicer switches between dimensions (device shown by default): mobile 1.4%, desktop 1.3%, tablet 1.3%. |
| **Time to convert** | Buyers by time bucket. Headline: 48% purchase in their first session (2,095 buyers). |
| **Weekly revenue** | Peaks at $59K in the week of 7 Dec. Stops at 18 Jan because later revenue is incomplete. |

**Data notes shown on the dashboard**

- Some cart and checkout events are missing from the source data. Strict conversion counts only sessions that completed every step.
- Revenue is incomplete from 26 January 2021 in the source data, so the revenue chart stops at 18 January.
- Time to convert runs from first session to the session of first purchase over a 3-month window, so slow converters are underrepresented.

**Design choices:** each chart title states its takeaway; partial weeks are excluded from trend lines; the funnel chart omits `add_shipping_info`, which duplicates `begin_checkout`. The dashboard funnel uses loose user counts, so its step values differ slightly from the strict user funnel in Section 3.

### Findings Presentation

An 8-slide deck written for stakeholders, built from the same numbers as the dashboard and the sections above. Files: [`presentation/GA4_Conversion_Funnel_Findings.pptx`](presentation/GA4_Conversion_Funnel_Findings.pptx) and a [PDF copy](presentation/GA4_Conversion_Funnel_Findings.pdf) for quick viewing on GitHub.

| Slide | Title | Message |
| --- | --- | --- |
| 1 | Most visitors leave before the cart. Fix the cart data first. | Headline: 0.80% strict and 1.36% loose session conversion, 1.1 hrs median time to purchase |
| 2 | Conversion is won or lost before the cart | Four findings: 77% never view a product, 39% of cart sessions begin checkout, 48% buy in their first session, 41% of purchase sessions have no cart event |
| 3 | 77% of users never view a product | Strict user funnel, plus the biggest drops after the cart |
| 4 | Two ways to count conversion, and why they differ | Strict (0.80%) vs. loose (1.36%) and the 1,998-session cart tracking gap |
| 5 | Conversion peaked in early December, then fell over the holidays | Weekly trend: 2.00% peak, 0.56% low |
| 6 | Most buyers decide fast: 48% buy in their first session | Time to convert |
| 7 | Device does not explain conversion; returning visitors do | Segment view: returning users convert at 3.1% vs. 0.7% for new users |
| 8 | Recommended next steps | Five hypotheses to test, in priority order |

---

## Clarifying Questions, Assumptions, and Caveats

### Clarifying Questions

In a live engagement these would be asked up front. Here, each has a working answer.

| # | Question | Working answer used |
| --- | --- | --- |
| 1 | What is the unit of analysis? | The session for the main funnel, and the user for user-level views. |
| 2 | What counts as a funnel step? | The six events from `view_item` to `purchase`. `session_start` is the entry point, not a step. |
| 3 | Must visitors complete steps in order? | Both ways are reported: loose (any occurrence) and strict (nested). |
| 4 | How should duplicate purchase events be handled? | Keep one event per `transaction_id`. |
| 5 | Is there a campaign or promotion calendar, or ad spend? | None available, so channel efficiency (CAC, ROAS) cannot be assessed. |
| 6 | What currency applies? | Not stated in the data; amounts are shown as `$`. |
| 7 | Should the partial first week be included? | Included in totals, but flagged with `is_full_week` so it can be filtered out. |
| 8 | Which revenue should be trusted? | Through 25 January. Later days are flagged as unreliable. |

### Assumptions and Definitions

| Term | Definition |
| --- | --- |
| **Session** | Identified by `session_key` = `user_pseudo_id` + `ga_session_id`, because session IDs alone are not unique across users. |
| **Person / user** | `person_id` = `user_pseudo_id`. With a real company's data this would be the stitched `COALESCE(user_id, user_pseudo_id)`, and the rest of the pipeline would not need to change. |
| **Funnel flags** | `did_<step>` is 1 if the step happened at least once in the session. |
| **Session conversion rate** | Sessions with a purchase divided by all sessions. |
| **User conversion rate** | Users with at least one purchasing session divided by all users. |
| **Loose funnel** | Step counts based on the flags alone. A step can exceed the previous one. |
| **Strict (nested) funnel** | A session counts at a step only if it also did every earlier step. |
| **New user** | A session with `session_number` = 1. |
| **Session attributes** | Device, country, medium and source are taken from the session's first event. |
| **Time basis** | All timestamps are in UTC. |

### Caveats and Data Limitations

**Data nature**

- **This is a sample from a real demo store, with masked values.** Google obfuscates some fields, so figures show method and reasoning, not the performance of a business you could act on.
- **The window is short and seasonal.** Three months covering Black Friday, Christmas and January means weekly trends are dominated by holiday effects.

**Tracking and completeness**

- **`add_to_cart` is missing before 16 November 2020.** The weeks of 2 and 9 November show 0 cart events. Use the "cart tracked" view for cart-related rates.
- **Many purchase and checkout sessions skip the cart.** 1,998 purchase sessions (41.3%) and 5,145 checkout sessions (46.3%) have no `add_to_cart`. Missing early tracking explains only part of this.
- **3.1% of purchase sessions (150) have no `view_item`.** These were measured and kept, not deleted.
- **Late-January revenue is unreliable** (see [Section 7](#7-data-quality-late-january-revenue)).
- **The first week is partial.** The week of 26 October holds only 1 November.

**Data quality**

- **Masked values:** before cleaning, 21.7% of `first_touch_medium`, 33.9% of `first_touch_source` and 0.7% of `country` values were placeholders (`<Other>`, `(data deleted)`, `(not set)`). They are relabelled "Unknown (obfuscated)" so they do not look like real categories.
- **Purchase events:** 335 duplicate transaction events were removed; 906 purchases without a valid transaction ID were kept; 450 purchases have no revenue value.
- **Event name check:** `session_start` events (354,970) differ slightly from the session count (356,626), because sessions are built from all funnel events, not only the start event.

**Method limits**

- **Users are GA4 pseudo IDs,** which are tied to a browser or device, not a person. The same person on two devices counts twice, so user counts are overstated and user conversion is understated.
- **Channel is first-touch,** meaning how the user was first acquired, not the source of the session that bought. There is no spend data.
- **Time to convert is capped by the window.** Users who first visited near the end have had little time to buy.
- **Weekly user counts are not additive.** A user active in several weeks appears in each, so do not sum weekly users.
- **Correlation, not causation.** The analysis describes patterns and does not prove their causes.

---

## Pipeline

### Overview

```mermaid
flowchart LR
    A[(BigQuery<br/>GA4 sample)] -->|monthly queries| B[Parquet files<br/>data/raw]
    B --> C[Clean and validate<br/>pandas]
    C --> D[Build session table<br/>0/1 funnel flags]
    D -->|write_pandas| E[(Snowflake<br/>GA4_FUNNEL.RAW)]
    E --> F[SQL views<br/>GA4_FUNNEL.ANALYTICS]
    F --> G[Power BI dashboard]
```

### 1. Extract

The notebook queries the public GA4 dataset one month at a time, flattening the nested `event_params` and keeping only the seven funnel events. A dry run first estimates the data scanned (1.28 GB in total, against a 1 TB monthly free tier). Each month is saved as a Parquet file and skipped if it already exists, so reruns are safe.

| Month | Rows | Users | Scanned |
| --- | --- | --- | --- |
| November 2020 | 287,115 | 78,738 | 0.45 GB |
| December 2020 | 352,463 | 103,607 | 0.49 GB |
| January 2021 | 238,073 | 93,922 | 0.35 GB |
| **Total** | **877,651** | **268,023** | **1.28 GB** |

Event counts across the window: `view_item` 386,068; `session_start` 354,970; `add_to_cart` 58,543; `begin_checkout` 38,757; `add_shipping_info` 19,722; `add_payment_info` 13,899; `purchase` 5,692. None of the extracted rows lacked a session ID.

### 2. Clean and Transform

Each issue is profiled before anything is changed.

| Issue found | Action |
| --- | --- |
| Mixed data types | Dates, timestamps (UTC), integers with nulls (`Int64`), floats and strings set explicitly |
| Exact duplicate events | None found (0 removed) |
| Rows without a user or session ID | None found (0 removed) |
| Placeholder values in medium, source, country and OS | Replaced with "Unknown (obfuscated)" |
| GA4's "(none)" medium | Renamed "direct" |
| Duplicate purchase events (page refreshes) | 335 removed, keeping one per `transaction_id` |
| Purchases without a valid transaction ID | 906 kept |
| Purchases with missing revenue | 450 kept and counted, not dropped |

Result: **877,316 clean events** (877,651 raw minus the 335 duplicates), saved as `events_clean.parquet`.

**Session table:** events are grouped by `session_key`. Session attributes come from the first event, each funnel step becomes a 0/1 flag, and revenue and order counts are summed from purchase events. Extra columns: `is_new_user` and `session_week`. This gives **356,626 sessions**, saved as `sessions.parquet`.

**Validation:** `session_key` is unique, revenue is never negative, and revenue appears only on purchase sessions (all PASS).

### 3. Load to Snowflake

1. Connect with key-pair authentication (the private key lives in the user's home folder, never in the project).
2. Create the warehouse `GA4_WH` (XSMALL, auto-suspend after 60 seconds), the database `GA4_FUNNEL` and the schemas `RAW` and `ANALYTICS`. Every statement uses `IF NOT EXISTS`, so it is safe to rerun.
3. Prepare the data: uppercase column names, real dates, timestamps as UTC without timezone.
4. Upload `EVENTS` and `SESSIONS` with `write_pandas` (guarded by a `RUN_UPLOAD` switch so tables are not reloaded by accident).
5. Verify: row counts match pandas (877,316 and 356,626, both PASS), and column types are as expected.

### 4. Model: SQL Views

Eight views in `GA4_FUNNEL.ANALYTICS` read from `RAW.SESSIONS`.

| View | Grain | Purpose |
| --- | --- | --- |
| `FUNNEL_OVERALL` | One row per funnel step | Session counts, step-to-step and overall conversion |
| `FUNNEL_BY_SEGMENT` | One row per segment value | Funnel by device, country, medium, source and new/returning |
| `CONVERSION_WEEKLY` | One row per week | Sessions, users, purchases, conversion %, revenue, plus `is_full_week` and `is_cart_tracked_week` flags |
| `USER_FUNNEL` | One row per user | Whether each user ever reached each step |
| `FUNNEL_NESTED_WEEKLY` | One row per week | Strict session funnel counts |
| `FUNNEL_NESTED` | One row per period and step | Strict session funnel, for all dates and from 2020-11-16 |
| `USER_FUNNEL_NESTED` | One row per funnel step | Strict user funnel |
| `USER_TIME_TO_CONVERT` | One row per purchasing user | Time from first session to first purchase, with buckets |

**Validation:** session totals agree across the raw table, `FUNNEL_OVERALL`, `CONVERSION_WEEKLY` and the device segment (356,626 each), user counts agree (268,023), and the nested funnel never increases from one step to the next (all PASS).

### 5. Analyze and Visualize

- **Analysis:** the views produce the results in the [Insights Deep-Dive](#insights-deep-dive).
- **Visualization:** Power BI connects to the views and publishes the **GA4 Conversion Funnel Dashboard**, shown at the top of this README. See [Dashboard Overview](#dashboard-overview) for the layout. A PDF preview is included in the `dashboard` folder.

---

## Repository Structure

```
ga4-conversion-funnel-analysis/
├── notebooks/
│   ├── 01_extract_ga4.ipynb
│   ├── 02_clean_ga4.ipynb
│   ├── 03_load_snowflake.ipynb
│   └── 04_analytics_views.ipynb
├── dashboard/
│   ├── GA4_Conversion_Funnel_Dashboard.pbix
│   └── dashboard_preview.pdf
├── presentation/
│   ├── GA4_Conversion_Funnel_Findings.pptx
│   └── GA4_Conversion_Funnel_Findings.pdf
├── assets/
│   └── dashboard.png
├── data/                  (not committed: raw and clean Parquet files)
├── .gitignore
├── LICENSE
└── README.md
```

## How to Reproduce

1. Install the packages: `pip install google-cloud-bigquery google-cloud-bigquerystorage pandas pyarrow db-dtypes "snowflake-connector-python[pandas]" cryptography`
2. Authenticate with Google Cloud once: `gcloud auth application-default login`, then set your own `PROJECT_ID` in notebook 01.
3. Set the `SF_ACCOUNT` and `SF_USER` environment variables, and complete the one-time key-pair setup in notebook 03 (run the generated `ALTER USER` statement in Snowsight).
4. Run the notebooks in order, top to bottom: 01, 02, 03 (set `RUN_UPLOAD = True` for the first load), then 04.
5. Open the `.pbix` file in Power BI and point it at your Snowflake `GA4_FUNNEL.ANALYTICS` views.
