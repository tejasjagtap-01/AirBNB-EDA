https://github.com/user-attachments/assets/c058dee8-4a2e-4107-b243-c74c43cb38b7

---

## Repository Structure

```text
bitcoin-market-analytics/
├── AirBNB.ipynb/          # Jupyter Notebook & exploratory visualizations
├── powerbi_dashboard/     # Power BI (.pbix), JSON theme, Figma SVG & dashboard preview
└── README.md              # Project documentation & key findings
```

---

## Quick Overview

1. **Why It Was Required (Business Problem):** Following NYC's strict Local Law 18 regulations, short-term rental hosts and real estate investors faced saturated Manhattan inventory and shifting unit-type economics, requiring data-backed guidance on property layout ROI, neighborhood expansion, and guest rating drivers.

2. **How It Was Found (Methodology & Pipeline):** Conducted borough-level pricing tier comparisons, geospatial density mapping across NYC corridors, correlation testing of listing attributes against review ratings, and supply-side host concentration segmentation.

3. **What It Found (Key Analytical Insights):** 2-bedroom units earn a 35% price premium over 1-bedrooms in Manhattan versus only 12% in Queens. Underserved Brooklyn corridors offer high prices and top review velocity with low competition; room privacy drives 2x higher rating impact than extra beds; and 15% of commercial mega-hosts control over 40% of inventory.

4. **Business Benefits of the Data (Impact):** Directs investor capital away from saturated Manhattan blocks into high-yield Brooklyn corridors, prioritizes privacy upgrades over extra bedding for 5-star algorithm ranking, and identifies B2B mega-host segments for property-tech outreach.

--- 

# 📈 Executive Summary & Business Insights

---

## 1. Dynamic Pricing & Revenue Optimization
* **Insight:** Identified a pricing inflection point where **2-bedroom listings in Manhattan command a 35% premium** over 1-bedroom listings, whereas in Queens, the premium is only **12%**.
* **Strategic Recommendation:** New hosts in Manhattan should prioritize converting property layouts to accommodate multi-room setups, while Queens hosts should focus on maximizing occupancy rates for 1-bedroom units rather than investing in expansions.

## 2. Geospatial ROI & Expansion Strategy
* **Insight:** Geospatial density mapping revealed **"underserved high-yield zones"** in specific Brooklyn corridors. These areas exhibit low listing counts but maintain above-average price points and maximum review velocity.
* **Strategic Recommendation:** Real estate investors targeting the short-term rental market should pivot capital away from saturated Manhattan sectors and target these high-yield Brooklyn neighborhoods for faster ROI.

## 3. Customer Satisfaction Drivers
* **Insight:** Correlation analysis proves that `room_type` (privacy) has a **2x higher impact** on guest satisfaction ratings than physical capacity features like extra beds or baths.
* **Strategic Recommendation:** To maintain a 5-star rating (critical for algorithm visibility), hosts should invest in "privacy-first" amenities (e.g., private entrances, soundproofing) rather than over-crowding a listing with extra bedding.

## 4. Market Structure & Regulatory Impact
* **Insight:** Supply-side segmentation indicates a heavily commercialized landscape where **15% of hosts control over 40% of active inventory**. Additionally, a high concentration of "Private Room" listings reflects adaptation to NYC’s strict Local Law 18 regulations.
* **Strategic Recommendation:** Platforms or new property management tech firms looking to enter the NYC market should target B2B marketing strategies toward these mega-hosts rather than casual, single-listing users.

---

**Note: Built in Power BI Desktop. Because public web publishing requires an organizational Power BI Service license, a full-resolution screenshot, an interactive GIF walkthrough, and the source .pbix file are included in /powerbi_dashboard for local exploration.**

---

## 📊 Power BI Report GIF
---

<img width="1452" height="720" alt="3" src="https://github.com/user-attachments/assets/b900b48b-b812-4583-b5cc-92756416fcac" />

---

<img width="1452" height="722" alt="2" src="https://github.com/user-attachments/assets/d13379fe-fc8d-4641-bba2-1d64b1298b0d" />

---
### 🛠️ Tech Stack Used For This Analysis
`Python 3` | `Pandas` | `NumPy` | `Matplotlib` | `Seaborn` | `Geopandas`
