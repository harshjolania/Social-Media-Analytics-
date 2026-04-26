# Social Media Analytics Dashboard (Excel)

## 📊 Project Overview
This project focuses on transforming raw, unstructured data from multiple social media platforms (**Instagram, X, LinkedIn, and Facebook**) into a clean, actionable, and interactive visual dashboard. It demonstrates the use of Advanced Excel for data cleaning, KPI calculation, and trend analysis.

---

## 🚀 Key Features
* **Unified Analysis:** Aggregated data from various platform exports into one central view.
* **Dynamic Dashboard:** Integrated **Slicers** and **Timeline** filters for real-time data exploration.
* **Automated ETL:** Leveraged **Power Query** to automate the cleaning of messy CSV/XLS exports.
* **Granular Insights:** Detailed analysis of hashtags and post-type performance.

---

## 🛠️ Technical Workflow (ETL Process)
To ensure the analysis was accurate, I performed the following steps in **Power Query**:

1.  **Data Cleaning:** * Removed duplicates and null values.
    * Standardized date formats across all platforms to `DD-MM-YYYY`.
    * Handled "Numeric as Text" errors to enable mathematical calculations.
2.  **Feature Engineering:** * **Hashtag Splitting:** Split comma-separated hashtags into individual rows for frequency analysis.
    * **KPI Calculations:**
        * **Engagement Rate:** `(Likes + Comments + Shares) / Impressions`
        * **CTR:** `Clicks / Impressions`
3.  **Data Modeling:** Created relationships between platform data tables and a Master Calendar table.

---

## 📈 Dashboard Preview
![Dashboard Screenshot](https://via.placeholder.com/800x400?text=Insert+Your+Dashboard+Screenshot+Here)
*Tip: Replace this link with your actual screenshot uploaded to GitHub!*

---

## 💡 Key Insights Generated
* **Engagement Peak:** [Insert Day, e.g., Wednesday] shows the highest user interaction across all platforms.
* **Content King:** [Insert Type, e.g., Video content] outperformed static images by **X%** in click-through rates.
* **Growth:** Achieved a consistent **X%** month-over-month follower growth during the analysis period.

---

## 🧰 Tools Used
* **Microsoft Excel:** Pivot Tables, Pivot Charts, and Slicers.
* **Power Query:** Data transformation and cleaning.
* **DAX (Simple):** Custom measures for engagement metrics.

---

## 📂 How to Use
1.  Download the `Social_Media_Analytics.xlsx` file.
2.  Open the file and navigate to the **Dashboard** tab.
3.  Use the **Slicers** on the left to filter by Month, Platform, or Post Category.
