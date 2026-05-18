# Real Estate Insights — Melbourne & Arizona

A two-market residential property study, paired with an interactive HTML dashboard. The project compares Melbourne's metropolitan auction-led market (13,580 sales, January 2016 – September 2017) against Arizona's recent single-family resale market (9,916 transactions, 2025–2026), and distils each into a set of practical, decision-grade insights for buyers, sellers, and investors.

> **Live dashboard:** [`realestate_dashboard.html`](realestate_dashboard.html) — a single, self-contained file with KPI cards, dual-handle sliders, an interactive Leaflet map, a heat-map layer, and a comparison view. Open it in any modern browser; no server required.

---

## Why this project

Residential real estate is one of the most analysed asset classes in the world, yet most public commentary still reduces it to a single headline number — *the median is up*, *the median is down*. That framing hides almost everything that actually matters to a buyer or a vendor: which neighbourhoods are out-performing, which property types are commanding a premium, where negotiation power is shifting, and what genuinely drives the price once you control for size and age.

The aim here was to take two large, real, publicly available property datasets and answer those questions in a way a client could act on the same afternoon — with the analysis exposed transparently, the maps drillable, and the conclusions written in plain English rather than statistical jargon.

---

## Datasets

| Market | File | Rows | Period | Variables of interest |
|---|---|---|---|---|
| Melbourne, AU | `melb_data.csv` | 13,580 | Jan 2016 – Sep 2017 | Price, type (house/unit/townhouse), rooms, bathrooms, land/building area, year built, distance from CBD, suburb, region, latitude/longitude, sale method |
| Arizona, US | `arizona_sold_properties_2026.csv` | 9,916 (after cleaning) | 2025 – 2026 | List price, sold price, list-to-sold ratio, $ per sqft, sqft, beds, baths, garage, stories, year built, ZIP code |

Auxiliary star-schema files (`arizona_features_dim.csv`, `arizona_price_dim.csv`, `arizona_specialities_dim.csv`) and a Power BI report (`Project property.pbix`) are included in the project folder. The Python analysis script consumes only the two flat files above.

---

## Methodology

1. **Ingest and clean.** Removed rows missing price or geo-coordinates. For Arizona, dropped clearly erroneous records (sold price under $10k, sqft under 200). Parsed Melbourne dates as day-first. Mapped Arizona property type codes to plain labels (`h` → House, `u` → Unit/Apartment, `t` → Townhouse on the Melbourne side).
2. **Enrich.** Computed Melbourne price-per-room. Computed Arizona negotiation discount (`1 − list_to_sold_ratio`) and an above-asking flag. Bucketed both markets into year-built eras for cohort comparison.
3. **Aggregate.** Median (not mean) at every cut, because residential markets are heavily right-skewed and a handful of trophy properties will otherwise distort the picture. Required ≥30 sales for a Melbourne suburb to qualify for the top/bottom ranking, ≥10 for an Arizona ZIP — small-sample postcodes can look extreme without telling you anything about the market.
4. **Geocode.** Melbourne data ships with property-level latitude/longitude; Arizona has only ZIP, so I built a hand-curated ZIP-to-centroid mapping for the 140 most common Phoenix-metro and outlying ZIPs. 6,385 of 9,916 Arizona rows are placed on the map.
5. **Visualise.** A single-file HTML dashboard with Leaflet (map and heat layer), Chart.js (bars), and vanilla JavaScript for the dual-handle range sliders. Data is embedded in the HTML so the page works offline.

---

## Headline numbers

### Melbourne

| Metric | Value |
|---|---|
| Records analysed | 13,580 |
| Date range | 28 Jan 2016 → 23 Sep 2017 |
| Median sale price | **A$903,000** |
| Mean sale price | A$1,075,684 |
| Suburbs covered | 314 across 8 regions |
| Median price — House | A$1,080,000 |
| Median price — Townhouse | A$846,750 |
| Median price — Unit / Apartment | A$560,000 |
| Median price per room | A$330,000 |

### Arizona

| Metric | Value |
|---|---|
| Records analysed | 9,916 single-family homes |
| Median sold price | **US$459,946** |
| Mean sold price | US$652,726 |
| Median $ per sqft | US$250 |
| Median living area | 1,910 sqft |
| Median negotiation discount (off list) | 1.05% |
| Share of sales clearing above asking | 20.3% |
| ZIP codes covered | 290 |

---

## What the data actually says

### Melbourne — five practical findings

1. **The house premium is the most reliable price signal in the dataset.** A Melbourne house sells for roughly twice a unit (A$1.08 m vs A$560 k). That single split explains more variance than distance, era, or suburb. If you are comparing two listings, the typology gap matters more than almost any other lever; if you are advising a developer, the long-run economics of pulling down a unit block and building houses are obvious in the numbers.
2. **Auctions are theatre; private treaty is where deals close.** Of the 13,580 transactions, just 92 were recorded as *Sold after auction*; 9,022 were private sales. More properties were passed in (1,564) than closed under the hammer. The Melbourne reputation for auction culture is real in mood but small in volume — advisers should focus campaign strategy on private-treaty conversion, not auction-day spectacle.
3. **Distance from the CBD is a weak predictor of price.** The correlation between *Distance* and *Price* is only −0.16. Balwyn, Canterbury, and Brighton — all between 8 and 11 km out — appear in the top ten most expensive suburbs. School zones, heritage character, and topography do more pricing work than raw radial proximity. Searching by kilometre band is a blunt instrument; searching by suburb quality is sharper.
4. **Pre-1900 stock carries a structural premium.** Median price for homes built before 1900 is A$1.35 m, versus A$738 k for builds from 2000–2020. Owners of period homes in inner suburbs are sitting on supply-constrained land; conversely, buyers chasing affordability in newer stock should expect to pay less but accept outer-ring locations.
5. **The cheapest suburbs cluster 15–32 km out.** Werribee, Sunbury, Hoppers Crossing, Craigieburn, and Epping all trade at A$490 k – A$561 k. For buyers willing to commute, the median saving versus inner-ring equivalents runs 40–50%. For investors, these are the postcodes where rental yields tend to mathematically work; for sellers, they are the postcodes most exposed to interest-rate sensitivity.

### Arizona — five practical findings

1. **It remains a seller's market, but only just.** The median home in the dataset sells at 99% of list. One in five clears *above* list. Sellers should not over-price assuming they can absorb a big discount — half of all properties take less than 1% off. Buyers should not expect the market to do the negotiating for them; meaningful concessions are the exception.
2. **Buy square footage, not bedrooms or finishes.** Living area correlates 0.52 with sold price; bedroom count correlates 0.22; year built correlates 0.04. A four-bedroom 1,800 sqft home and a three-bedroom 1,800 sqft home will sell within a few percent of each other. Buyers paying a premium for an extra bedroom carved out of fixed floor area are paying for paperwork, not utility.
3. **Newer is not the same as more valuable.** Homes built in the 1990s have a higher median sale price ($518 k) than homes built since 2020 ($459 k). The reason is composition: post-2020 stock is heavily weighted to outer master-planned communities (Buckeye, Maricopa, Surprise) where land is cheap and finishes are standardised. Premium new-construction exists, but the *average* new-build is cheaper than the *average* 1990s home in an established neighbourhood.
4. **Premium Arizona is a five-ZIP story.** Paradise Valley (85253) clears at a median of $4.79 m, at $947 per sqft. Arcadia (85018), North Scottsdale (85255, 85262), and Carefree (85266 / 85377) make up almost the entire premium tier. Below those handful of ZIPs, the market is recognisably middle-class; above them, it is a different asset class. A pricing strategy that doesn't acknowledge this stratification will mis-price assets in both directions.
5. **Negotiation latitude widens with price.** Sub-$300 k homes mostly transact within 1% of list. $1m+ homes show a far wider discount distribution — and they are also where the largest *above-asking* premia appear. The luxury end of the market is less efficiently priced; both upside and downside risk widen for a vendor who guesses wrong on the list price.

### What both markets agree on

- **Per-unit-of-utility pricing travels better than headline price.** Melbourne's price-per-room (A$330 k) and Arizona's $-per-sqft ($250) are the most stable yardsticks for cross-listing comparison.
- **Liquidity premium and scarcity premium are distinct.** Both markets have *trophy zones* whose pricing is largely disconnected from the rest of the city — Albert Park / Canterbury in Melbourne, Paradise Valley / Arcadia in Phoenix.
- **Distance is a Melbourne concept, not a Phoenix one.** Melbourne organises around its CBD; Phoenix is polycentric. A single radial-distance variable would be misleading in Arizona.

---

## Recommendations for a client engagement

For a real-estate business operating in either market, the dataset supports three immediate operational improvements:

1. **Reprice list-price recommendations using $/sqft (AZ) or price-per-room (MEL) bands by suburb / ZIP cohort,** not by overall medians. The cohort-level dispersion is large enough that a headline median-based recommendation is wrong by 15–25% on a meaningful share of properties.
2. **Reduce reliance on auction-style marketing** in suburbs where pass-in rates exceed 15% of the campaign mix. The data shows pass-ins outnumber post-auction sales by 17 : 1 — campaign budget is being spent on a low-yield channel.
3. **Build a heritage-stock segmentation** in Melbourne and a luxury-ZIP segmentation in Arizona. Marketing materials, comparable selection, and commission tiering should differ for these segments because their underlying economics differ.

---

## Tools and stack

- **Python** (pandas, numpy) for cleaning, joining, aggregation, and JSON export
- **HTML / CSS / JavaScript** (vanilla) for the single-file dashboard
- **Leaflet 1.9** with the **Leaflet.heat** plugin for the map and heat layer
- **Chart.js 4** for bar charts
- **Power BI** (`Project property.pbix`) for the original company-facing dashboard
- **Star-schema modelling** for the Arizona dataset (`arizona_features_dim.csv`, `arizona_price_dim.csv`, `arizona_specialities_dim.csv`)

---

## Project structure

```
P-2 Real Estate/
└── Arizona Real estate Project/
    ├── melbourne and arizona data/
    │   ├── melb_data.csv
    │   └── arizona_sold_properties_2026.csv
    ├── power bi/
    │   └── Project property.pbix
    ├── star schema/
    │   ├── arizona_features_dim.csv
    │   ├── arizona_price_dim.csv
    │   ├── arizona_specialities_dim.csv
    │   └── arizona_sold_properties_2026.csv
    ├── analyze.py                    # data cleaning + aggregation pipeline
    ├── build_dashboard.py            # generates the HTML dashboard
    ├── realestate_dashboard.html     # the deliverable (open in browser)
    └── README.md                     # this file
```

---

## Reproducing the analysis

```bash
# 1. clean + aggregate
python3 analyze.py            # writes realestate_data.json
# 2. build the dashboard
python3 build_dashboard.py    # writes realestate_dashboard.html
```

Both scripts are small and unopinionated — the cleaning rules, the era buckets, and the sample sizes are all parameterised at the top of `analyze.py` and easy to adjust for a different cut of the same data.

---

## A note on framing

These conclusions are framed for *decision-makers*, not for academic readers. That means the analysis privileges directional clarity over statistical exhaustiveness — I have not reported confidence intervals, run hold-out tests, or controlled for endogeneity in the price drivers. For a published valuation model or a regulator-facing brief, the methodology would need to be extended; for a brokerage or an investor sizing a market, the medians and correlations here are the right level of detail to act on.

— Varun
