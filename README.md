# 🏠 Seattle Airbnb Listings Dashboard — Tableau

An interactive Tableau dashboard analyzing Seattle Airbnb listings data, exploring pricing patterns by zipcode, bedroom count, and property type — alongside annual revenue trends — to help hosts and investors make data-driven decisions in the short-term rental market.

---

## 📌 Project Overview

This project builds a comprehensive Airbnb market analysis dashboard in Tableau using the **Seattle Airbnb Open Dataset**. By joining listings and calendar data, the dashboard uncovers how location, bedroom count, and room type influence nightly pricing and annual revenue — giving hosts, investors, and analysts actionable insights into the Seattle short-term rental market.

---

## 📁 Repository Structure

```
└── Seattle_Airbnb_Listings_Dashboard.twbx   # Packaged Tableau workbook (data + dashboard)
```

> **Data Source:** Seattle Airbnb Open Data (embedded in `.twbx`)
> Two tables joined: `Listings` (3,818 properties) + `Calendar` (availability & pricing by date)

---

## 🗄️ Dataset

### Table 1: Listings (~3,818 rows × 92 columns)

Key fields used in the dashboard:

| Field | Description |
|---|---|
| `id` | Unique listing identifier |
| `price` | Nightly price (USD) |
| `weekly_price` / `monthly_price` | Weekly and monthly rate |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `beds` | Number of beds |
| `room_type` | Entire home, Private room, or Shared room |
| `property_type` | House, Apartment, Condo, etc. |
| `neighbourhood_cleansed` | Standardized neighborhood name |
| `zipcode` | Seattle ZIP code |
| `latitude` / `longitude` | Geographic coordinates |
| `number_of_reviews` | Total reviews received |
| `host_id` / `host_name` | Host information |
| `accommodates` | Maximum guest capacity |
| `amenities` | List of amenities offered |

### Table 2: Calendar

| Field | Description |
|---|---|
| `listing_id` | Links to `Listings.id` |
| `date` | Calendar date |
| `available` | Availability flag |
| `price` | Price for that specific date |

**Join:** `Listings.id = Calendar.listing_id` (Inner Join)

---

## 📊 Dashboard — 5 Sheets

### Sheet 1 — Price Categorized by Zipcodes (Map)
- Geographic map of Seattle color-coded by average nightly price per ZIP code
- Instantly reveals which neighborhoods command premium pricing
- Enables geographic comparison of listing prices across the city

### Sheet 2 — Price by Zipcode (Bar Chart)
- Horizontal bar chart ranking Seattle ZIP codes by average nightly price
- Complements the map view with exact price values per area
- Allows side-by-side comparison of zipcode pricing performance

### Sheet 3 — Revenue for the Year (Line Chart)
- Time series tracking total revenue across all listings throughout the year
- Identifies seasonal peaks and troughs in Seattle Airbnb demand
- Key for hosts to optimize pricing strategies around high-demand periods

### Sheet 4 — Average Price by Number of Bedrooms (Bar Chart)
- Bar chart showing how average nightly price scales with bedroom count
- Quantifies the price premium for larger properties (1 → 2 → 3+ bedrooms)
- Helps hosts benchmark their pricing relative to bedroom count

### Sheet 5 — Distinct Number of Listings by Bedrooms (Table/Chart)
- Shows the distribution of listings across bedroom categories
- Reveals market supply — which bedroom types are most/least common
- Helps identify underserved segments in the market

---

## 🔗 Data Preparation

- **Inner join** applied between `Listings` and `Calendar` tables on `listing_id = id`
- Joined data enables revenue calculation by multiplying price × booked dates per listing
- Geographic coordinates (`latitude`, `longitude`) used for map visualization with `AVG` aggregation
- `AVG(price)` calculated at zipcode and bedroom level for comparison charts
- Date field used for time series revenue aggregation across the full year

---

## 💡 Key Findings

- **Location matters most** — ZIP codes in premium Seattle neighborhoods show significantly higher average nightly prices than peripheral areas
- **Bedroom count drives price** — average nightly price increases consistently with each additional bedroom, with a clear premium for multi-bedroom listings
- **Revenue is seasonal** — the annual revenue chart reveals clear peak periods in Seattle, enabling strategic pricing adjustments
- **Market supply is uneven** — certain bedroom counts dominate listings while others are underrepresented, revealing potential gaps for new hosts to exploit
- **1-bedroom listings** are the most common on the platform — highest supply but not necessarily highest revenue per listing

---

## 🛠️ Tools & Technologies

- **Visualization:** Tableau Desktop / Tableau Public
- **Data Format:** Excel (.xlsx) — Listings + Calendar sheets
- **Techniques:** Inner join across tables, geographic map visualization, time series line chart, bar chart ranking, avg price aggregation, bedroom-level segmentation, zipcode-level analysis, interactive filters

---

## 🚀 Getting Started

1. Clone this repository
2. Open `Seattle_Airbnb_Listings_Dashboard.twbx` in **Tableau Desktop** or **Tableau Public** (free)
3. The `.twbx` file is self-contained — data is embedded, no external files needed
4. Interact with filters to explore pricing by neighborhood, bedroom count, and season

> Compatible with **Tableau Desktop 2023.2+** or **Tableau Public** (free download from Tableau's website)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
