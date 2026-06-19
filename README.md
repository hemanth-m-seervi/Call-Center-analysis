# Call Center Performance & Analytics Dashboard

## 📊 Project Overview
This data analyst project focuses on building an interactive **Power BI Dashboard** to track, monitor, and analyze critical Key Performance Indicators (KPIs) for a multi-channel call center operation. The objective is to evaluate service efficiency, customer sentiment, SLA compliance, and customer satisfaction (CSAT) scores to drive data-backed operational improvements.

The underlying analysis evaluates **32,941 customer interactions** to pinpoint specific pain points, channel preferences, and bottleneck regions.

---

## 🛠️ Tech Stack & Skills Demonstrated
*   **Business Intelligence Tool:** Power BI Desktop
*   **Data Source:** Flat-file CSV dataset (`Call Center_Call Center.csv`)
*   **Data Transformation:** Power Query (ETL, data cleaning, type handling, conditional column creation)
*   **Modeling & Metrics:** DAX (Data Analysis Expressions) for calculated measures and columns
*   **Data Visualization:** Custom themes, dynamic KPIs, trend lines, geospatial mapping, and sentiment matrixes

---

## 💾 Dataset Deep-Dive
The analysis references a foundational dataset verbatim: **"Call Center_Call Center.csv"**. 

### **Key Metrics Formulated from Data Insights:**
*   **Total Operations Analyzed:** 32,941 customer interaction records.
*   **Operational SLA Standing:** 20,625 interactions resolved *Within SLA*, 8,148 marked *Below SLA*, and 4,168 breaching thresholds as *Above SLA*.
*   **Overall Performance Metrics:**
    *   **Average Call Duration:** ~25.02 minutes per interaction.
    *   **Average CSAT Score:** 5.55 out of 10.
    *   **Predominant Sentiment Profile:** Heavily skewed negative (11,063 Negative, 6,026 Very Negative) highlighting severe optimization opportunities.

### **Data Schema Architecture:**
| Column Name | Data Type | Description / Unique Segments Found |
| :--- | :--- | :--- |
| `Id` | Text | Unique alphanumeric identifier for each interaction transaction |
| `Call Timestamp` | Date/Time | exact date marking when the interaction occurred |
| `Call-Centres City` | Text | Hub city managing the request (e.g., Los Angeles, Baltimore) |
| `Channel` | Text | Multi-channel choices: *Call-Center*, *Chatbot*, *Email*, *Web* |
| `Reason` | Text | Classification of inquiries: *Billing Question*, *Payments*, *Service Outage* |
| `Response Time` | Text | Performance benchmark: *Within SLA*, *Below SLA*, *Above SLA* |
| `Sentiment` | Text | Emotional grading: *Very Positive*, *Positive*, *Neutral*, *Negative*, *Very Negative* |
| `Call Duration In Minutes` | Integer | Length of individual interaction window |
| `Csat Score` | Decimal | Customer Satisfaction feedback metrics (Scale 1–10) |
| `Customer Name` / `City` / `State`| Text | Granular customer identifiers and geographic fields for mapping |

---

## 📈 Dashboard Features & Insights Derived

### **1. Core Operational KPI Cards**
*   High-level cards showing Total Calls, Average Call Duration, Average CSAT, and percentage ratios of interactions adhering to strict SLAs.

### **2. Inbound Volume Channel Breakdown**
*   **Call-Center (Voice):** Leading channel with 10,639 interactions.
*   **Chatbot:** Alternative self-service driver at 8,256 interactions.
*   **Email & Web:** Accounting for 7,470 and 6,576 records respectively.

### **3. Strategic Contact Drivers**
*   **Billing Inquiries** form the overwhelming majority of contacts (**23,462 cases**), suggesting an urgent organizational need to simplify customer billing formats or clear up invoice visibility.
*   **Service Outages** and **Payments** trail evenly with 4,730 and 4,749 inquiries respectively.

### **4. Geospatial & Sentiment Mapping**
*   An interactive US Map component utilizing standard shape-maps allowing executives to filter operations by state and city metrics.
*   Visual cross-filtering to contrast why specific regions generate a greater volume of "Very Negative" sentiments compared to historical compliance norms.

---

## 🚀 How To Review & Run the Dashboard

1. **Prerequisites:** Ensure you have the latest version of [Power BI Desktop](https://powerbi.microsoft.com/) installed.
2. **Download Resources:** Keep the Power BI (`.pbix`) report file and the verbatim data file `"Call Center_Call Center.csv"` saved inside the same directory.
3. **Data Refresh (If Needed):**
   * Open the file in Power BI Desktop.
   * If paths have shifted, navigate to **Transform Data** > **Data Source Settings** and re-target the local directory path to points back to your `"Call Center_Call Center.csv"`.
   * Click **Refresh** to reload the visuals cleanly.
