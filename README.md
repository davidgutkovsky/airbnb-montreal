# Airbnb Montreal — Data Analysis Project

**Author:** David Gutkovsky

## Objective

Analyze a one-day scrape of Airbnb listings in Montreal to answer two business questions:

1. **Which neighbourhoods are the most in-demand?** — measured via occupancy, revenue, review activity, and a seasonality index.
2. **What types of listings exist?** — K-Means clustering to segment listings into intuitive profiles.

---

## Dataset

- **Source:** Airbnb scrape (InsideAirbnb-style), scraped on September 18, 2025
- **Raw file:** `data/listings.csv` — 9,550 listings, 79 columns
- **Clean file:** `clean_listings.csv` — 9,550 rows, 69 columns, after cleaning and imputation

---

## File Structure

```
├── data/
│   └── listings.csv                  # Raw scraped data (79 columns)
├── clean_listings.csv                # Cleaned dataset ready for analysis (69 columns)
├── segmented_listings.csv            # Clean dataset enriched with cluster and segment columns
├── data_cleaning.ipynb               # Step-by-step data cleaning pipeline
├── metric_design.ipynb               # Neighbourhood occupancy metrics and rankings
├── listing_segmentation.ipynb        # K-Means clustering — listing segmentation
├── Airbnb Listing Reporting Tool.twb  # Tableau dashboard — neighbourhood metrics explorer
└── README.md
```

---

## Notebooks

### `data_cleaning.ipynb`

Transforms the raw scrape into a structured, analysis-ready dataset in 12 steps:

1. Drop irrelevant and empty columns
2. Parse `price` → `clean_price` (float)
3. Parse boolean columns (`host_is_superhost`, `instant_bookable`, etc.)
4. Parse percentage columns (`host_response_rate`, `host_acceptance_rate`)
5. Parse date columns (`host_since`, `first_review`, `last_review`, etc.)
6. Parse `bathrooms_text` → `number_baths` + `is_shared_bath`
7. Parse `amenities` JSON → `nb_amenities` (count)
8. Parse `host_verifications` → `is_host_email`, `is_host_phone`, `is_host_work_email`
9. Extract license presence → `has_license` flag
10. Impute missing values (bedrooms by room type, bathrooms by property type)
11. Validate ID uniqueness
12. Export `clean_listings.csv`

### `metric_design.ipynb`

Aggregates listings by neighbourhood to measure demand:

- Mean and median `estimated_occupancy_l365d`
- Mean `availability_30`, `reviews_per_month`, `number_of_reviews_ltm`
- **Seasonality index** = `AVG(1 - availability_30/30) / AVG(estimated_occupancy_l365d/365)` — ratio of the 30-day occupancy rate to the annual occupancy rate; values above 1 indicate a neighbourhood is currently busier than its yearly average
- Top-10 neighbourhood ranking (minimum 10 listings)
- Correlation matrix across neighbourhood-level metrics

### `listing_segmentation.ipynb`

Clusters all listings into 9 segments using K-Means:

- 12 features: price, size, amenities, occupancy, revenue, availability, ratings, review activity, host scale, minimum nights, room type
- Optimal k selected via elbow method and silhouette score
- PCA 2D visualisation
- Cluster profile heatmap
- Segment distribution and dominant segment per neighbourhood
- Exports `segmented_listings.csv`

---

## How to Run

1. Create and activate the virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install pandas numpy scikit-learn jupyter matplotlib seaborn
   ```

2. Run notebooks in order:
   ```
   1. data_cleaning.ipynb        → produces clean_listings.csv
   2. metric_design.ipynb        → neighbourhood-level analysis
   3. listing_segmentation.ipynb → produces segmented_listings.csv
   ```

---

## Dashboard

`Airbnb Listing Reporting Tool.twb` is a Tableau workbook connected to `segmented_listings.csv`. It allows exploration of key metrics for any given neighbourhood:

- Occupancy rate, revenue, and seasonality index
- Segment distribution (share of each listing type per neighbourhood)
- Review scores breakdown
- Dominant segment and listing count per neighbourhood

---

## Listing Segments

9 segments identified from K-Means (k=9):

| Segment | Listings | Key characteristics |
|---|---|---|
| High-Demand Bargain | 2,548 | Affordable, occupancy ~93%, availability ~3 days |
| Top-Performing Host | 1,683 | Occupancy ~237%, 43 reviews/year, revenue ~$41k |
| Budget Private Room | 1,514 | Price ~$76, private room, small size |
| Occasional Rental | 1,267 | Occupancy ~33%, high availability, few reviews |
| Spacious Family Home | 1,077 | 7+ guests, 3 bedrooms, price ~$237 |
| Corporate Monthly Rental | 737 | 100+ host listings, 30-day minimum, ~1 review/year |
| Premium Luxury Unit | 390 | Price ~$573, revenue ~$80k, large capacity |
| Long-Term Stay | 186 | Minimum nights ~166 days |
| Underperforming Listing | 148 | Rating ~2.5, low revenue, low occupancy |
