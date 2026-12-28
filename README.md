# Cyclistic Bike-Share Analysis: Converting Casual Riders into Annual Members

**Author:** Will MacEachern | **Date:** December 28, 2026  
📄 **[View Executive Presentation Deck (PDF)](Cyclistic_Case_Study_Presentation.pdf)**

## Executive Summary
Cyclistic, a Chicago-based bike-share company, aims to maximize future profitability by converting casual riders (single-ride and full-day pass users) into annual members. An analysis of **12 months of historical trip data (`202512` through `202611`)** revealed clear behavioral differences between the two groups: annual members rely on Cyclistic for consistent weekday commuting (~580K–665K weekday rides peaking at 8:00 AM and 5:00 PM), whereas casual riders take significantly longer leisure trips (15.0–20.4 minutes) concentrated on Friday–Sunday afternoons, during warm-weather months (June–September), and along lakefront landmarks—with **75.9% of casual rides taken on electric bikes**.

To convert high-intent casual riders into annual members, Cyclistic should deploy geofenced digital campaigns at top lakefront stations, highlight per-minute e-bike cost savings via in-app post-ride recaps, and introduce first-month e-bike credits paired with a weekday commute challenge.

---

## Business Questions & Objectives
1. **How do annual members and casual riders use Cyclistic bikes differently?** (Analyzed across weekly cadence, trip duration, hourly demand, bike type preference, seasonality, and top stations.)
2. **Why would casual riders buy Cyclistic annual memberships?**
3. **How can Cyclistic use digital media to influence casual riders to become members?**

---

## Data Source & Preparation
* **Source:** Historical trip data provided by Motivate International Inc. via the [Divvy Trip Data Repository](https://divvy-tripdata.s3.amazonaws.com/index.html) under the [Divvy Data License Agreement](https://divvybikes.com).
* **Dataset Scope:** 12 monthly CSV files covering **December 2025 through November 2026** (`202512-divvy-tripdata.csv` to `202611-divvy-tripdata.csv`), totaling **~5 GB** of raw data.
* **Repository Data Note:** Due to GitHub's 100 MB file size limit, the raw monthly CSVs (`Data/Raw/`) are excluded via `.gitignore`. A cleaned 100-row sample (`Data/sample_cyclistic_clean.csv`) is included in this repository to demonstrate the final schema.

### Data Cleaning & Feature Engineering (`trips_clean`)
Using Python (`pandas`, `numpy`, `glob`), the 12 monthly datasets were merged and processed through the following pipeline:
1. **Schema Standardization:** Unified column headers and parsed `started_at` and `ended_at` timestamps into `datetime` formats.
2. **Feature Engineering:** Calculated `ride_length` (duration in minutes), `day_of_week`, `month`, and `hour_of_day`.
3. **Quality Filtering:** Removed duplicate ride records, missing critical fields, and invalid trip durations (negative values, rides under 1 minute, or extreme outliers over 24 hours).

---

## Key Findings & Visualizations

### 1. Weekly Cadence & Trip Duration
* **Members Ride Midweek; Casuals Ride Longer on Weekends:** Annual members log **~580K–665K rides per weekday** with consistent, shorter durations (**~11.5–12.0 minutes**), reflecting routine commuting.
* **Weekend Leisure Surge:** Casual ridership builds on Friday (**~335K rides**) and peaks on Saturday (**~465K rides**), averaging **15.0 to 20.4 minutes** daily (peaking at **20.2–20.4 minutes** on weekends).

![Total Rides and Average Duration by Day of Week](charts/1_day_of_week_comparison.png)

### 2. Hourly Demand Patterns
* **Commute Peaks vs. Afternoon Leisure:** Member demand spikes sharply during morning (**8:00 AM, ~295K rides**) and evening (**5:00 PM, ~430K rides**) rush hours, dominating 6:00–9:00 AM traffic.
* **Steady Afternoon Build:** Casual ridership grows steadily after 10:00 AM and peaks at **5:00 PM (~205K rides)**, matching member volume during late-night hours (midnight–4:00 AM).

![Hourly Ridership Demand](charts/2_hourly_demand.png)

### 3. Seasonal Ridership Trends
* **Summer Surge & Fall Utility:** Both groups climb through spring and summer—casuals peak in **August (~345K rides)** while members peak in **September (~510K rides)**.
* **Sustained Member Retention:** Casual ridership surges from **June (~235K) through September (~335K)** before dropping sharply in winter (**~123K in December**), whereas members sustain strong utility through October and November (**~470K–500K rides**).

![Monthly Ridership Trends](charts/3_monthly_seasonality.png)

### 4. Top Casual Start Stations
* **Lakefront Landmark Concentration:** All top 10 casual start stations cluster along Chicago's lakefront parks, harbors, and museums.
* **High-Visibility Hubs:** **Navy Pier** leads all stations (**~50K casual rides**), nearly doubling the second-highest hub, **DuSable Lake Shore Dr & Monroe St (~28K)**, followed by **Michigan Ave & Oak St**, **Millennium Park**, and **DuSable Lake Shore Dr & North Blvd**.

![Top 10 Start Stations for Casual Riders](charts/4_top_casual_stations.png)

### 5. Bike Type Preference
* **Heavy Electric Bike Reliance:** Both rider groups strongly prefer electric bikes over classic bikes, led by casual riders at **75.9% e-bike usage** (vs. **24.1%** classic) and annual members at **69.7% e-bike usage** (vs. **30.3%** classic).
* **Pricing Friction:** Because casual riders pay higher per-minute e-bike rates across longer 15–20.4 minute trips, frequent warm-weather casual riders experience significant single-ride cost friction compared to discounted member e-bike rates.

![Bike Type Preference](charts/5_bike_type_preference.png)

---

## Actionable Recommendations & Digital Conversion Strategy

1. **Launch Geofenced Summer Campaigns at Top Lakefront Stations**
   * **Targeting:** Deploy location-based mobile ads and QR-code dock signage at the top 10 casual hubs—prioritizing **Navy Pier, Monroe St, Oak St, and Millennium Park**.
   * **Timing:** Ramp campaigns in May and peak from **June through September** (>235K casual rides/month), pushing notifications on **Friday–Sunday afternoons** ahead of the 5:00 PM demand peak.
2. **Reduce E-Bike Cost Anxiety with In-App Savings Recaps & Credits**
   * **Post-Ride Cost Recap:** Immediately after a 20-minute casual e-bike ride, display an in-app breakdown showing exact per-minute savings under an annual membership.
   * **First-Month E-Bike Credit:** Leverage the **75.9% casual e-bike preference** by offering waived e-bike unlock fees or discounted per-minute credits for the first 30 days of a new annual membership.
3. **Convert Weekend Riders into Weekday Commuters**
   * **5:00 PM "Ride Home Free" Challenge:** Target repeat Friday–Sunday casual riders with a weekday evening trial nudge around the 5:00 PM peak to build recurring utility habits that carry into fall and winter.

### Success Metrics
* **Primary KPI:** Casual-to-member conversion rate originating from geofenced campaigns at **Navy Pier** and the top 10 lakefront stations.
* **Secondary KPI:** Redemption rate of first-month e-bike trial credits and repeat weekday ride conversion among summer weekend riders.

---

## Repository Structure & Tools
```text
├── Data/
│   └── sample_cyclistic_clean.csv            # 100-row sample of cleaned dataset
├── charts/
│   ├── 1_day_of_week_comparison.png          # Weekly ride volume & duration
│   ├── 2_hourly_demand.png                   # 24-hour demand curve
│   ├── 3_monthly_seasonality.png             # Monthly ridership trends
│   ├── 4_top_casual_stations.png             # Top 10 casual start stations
│   └── 5_bike_type_preference.png            # Classic vs. electric bike split
├── Cyclistic_Case_Study_Presentation.pdf     # Executive slide deck (optional)
├── cyclistic_analysis.ipynb                  # Python cleaning, EDA & visualization notebook
├── .gitignore                                # Excludes local 5 GB raw data directory
└── README.md                                 # Project summary and findings
```

* **Tools & Libraries:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `glob`), Jupyter Notebook, Git/GitHub.

### How to Reproduce Locally
1. Clone this repository to your local machine.
2. Download files `202512-divvy-tripdata.csv` through `202611-divvy-tripdata.csv` from the [Divvy Trip Data Repository](https://divvy-tripdata.s3.amazonaws.com/index.html) and place them inside `Data/Raw/`.
3. Open `cyclistic_analysis.ipynb` and run all cells from top to bottom.
