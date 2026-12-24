# ga4-funnel-analysis
GA4 + BigQuery funnel analysis: where shoppers drop off, and which traffic sources bring buyers.
# GA4 E-commerce Funnel Analysis (BigQuery SQL)

Where do online shoppers drop off between looking and buying, and which traffic sources bring buyers rather than browsers?

This project analyses Google's public **GA4 obfuscated sample e-commerce dataset** (Google Merchandise Store, November 2020 to January 2021) with SQL in **Google BigQuery**.

## Key findings

1. **Only 1.7% of users who start a session go on to buy** (4,419 of 267,116).
2. **The biggest loss is at the top of the funnel.** Only 23% of users view a product, and only about 20% of viewers add one to their basket.
3. **Checkout is a second leak.** Between 40% and 64% of users who begin checkout never complete a purchase, depending on the traffic source.
4. **Device is not the cause.** Desktop and mobile convert almost identically, with mobile slightly ahead (7.5% vs 7.0% of viewers).
5. **Referral traffic converts 1.7 times better than paid search.** 8.1% of referral viewers buy, against 4.8% for paid search (cpc), which also brings the least traffic.

![Overall funnel](images/overall_funnel.png)

![Conversion by traffic source](images/conversion_by_source.png)

## Recommendations

- **Test shifting budget towards referral and partner sites** before increasing paid search spend, since referral visitors convert far better.
- **Improve product pages to lift basket adds**, the step where most viewers are lost.
- **Investigate checkout abandonment**, for example by checking whether shipping costs are revealed late or whether the payment form has too many steps.

## Method

All queries count **distinct users** (`user_pseudo_id`) reaching each step, so a person who views an item several times counts once.

| Query | What it does |
|---|---|
| [`01_overall_funnel.sql`](queries/01_overall_funnel.sql) | Distinct users at each funnel step |
| [`02_funnel_by_device.sql`](queries/02_funnel_by_device.sql) | The same funnel split by desktop, mobile and tablet |
| [`03_funnel_by_traffic_source.sql`](queries/03_funnel_by_traffic_source.sql) | The same funnel split by traffic medium |

Queries 2 and 3 use `COUNT(DISTINCT IF(event_name = ..., user_pseudo_id, NULL))` to place every funnel step side by side in one row.

## Results

### Overall funnel

| Step | Users | % of previous step |
|---|---:|---:|
| Session start | 267,116 | |
| Viewed item | 61,252 | 22.9% |
| Added to cart | 12,545 | 20.5% |
| Began checkout | 9,715 | 77.4% |
| Added payment info | 5,751 | 59.2% |
| Purchased | 4,419 | 76.8% |

### By device

| Device | Viewed | Added | Checkout | Purchased | View → add | Add → checkout | Checkout → buy | View → buy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Desktop | 36,323 | 7,384 | 5,665 | 2,541 | 20.3% | 76.7% | 44.9% | 7.0% |
| Mobile | 24,810 | 5,142 | 3,968 | 1,851 | 20.7% | 77.2% | 46.6% | 7.5% |
| Tablet | 1,443 | 276 | 219 | 97 | 19.1% | 79.3% | 44.3% | 6.7% |

### By traffic source (medium)

| Medium | Viewed | Added | Checkout | Purchased | View → add | Add → checkout | Checkout → buy | View → buy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| organic | 24,077 | 4,508 | 3,298 | 1,323 | 18.7% | 73.2% | 40.1% | 5.5% |
| (none) | 16,492 | 3,338 | 2,430 | 1,054 | 20.2% | 72.8% | 43.4% | 6.4% |
| referral | 12,730 | 2,704 | 2,099 | 1,026 | 21.2% | 77.6% | 48.9% | 8.1% |
| <Other> | 10,439 | 1,962 | 1,368 | 499 | 18.8% | 69.7% | 36.5% | 4.8% |
| (data deleted) | 4,994 | 1,368 | 1,141 | 688 | 27.4% | 83.4% | 60.3% | 13.8% |
| cpc | 3,156 | 561 | 390 | 152 | 17.8% | 69.5% | 39.0% | 4.8% |

## Limitations

- **The data is obfuscated.** Google masked some values to protect privacy, so exact numbers should be read as indicative. Patterns, not precise figures, are the point.
- **"(data deleted)" is a masked source.** It converts best (13.8%), but its real channel is hidden, so it is excluded from recommendations.
- **Traffic source is first-touch.** In the GA4 export, `traffic_source` records how each user was *first* acquired, not the source of every visit. A user first acquired through paid search may later buy via a direct visit.
- **Users can appear on more than one device**, so device rows do not sum to the overall total.
- **The data covers one holiday season.** Results may differ at other times of year.
- **Correlation, not causation.** Referral visitors may convert better because of who they are, not because referral works better. A controlled test would be needed to prove the effect.

## Tools

Google BigQuery · SQL · GA4 BigQuery export · Python (matplotlib) for charts

## How to reproduce

1. Create a free Google Cloud project and open BigQuery (the free sandbox needs no card).
2. Run the queries in the `queries/` folder. Each scans the public dataset `bigquery-public-data.ga4_obfuscated_sample_ecommerce`.
