# SwiftRoute-Logistics-Operations-Fleet-Management-Dashboard

📌 Overview <br>
This project involves the development of a comprehensive Power BI dashboard designed to streamline logistics operations and fleet management. The dashboard provides actionable insights into operational KPIs, hub performance, driver efficiency, and fleet health, enabling data-driven decision-making for logistics managers.

📊 Dataset
- Records: 28,085 | Columns: 31 | 4 CSV files
- Missing values: 22,575 (in Orders dataset)
- Includes order details, delivery performance, delay reasons, driver and vehicle information, hub capacity, processing time, and customer satisfaction scores.

 🛠️ Tools
- Power BI: Data visualization and dashboard design. <br>
  Power Query: Data cleaning, transformation, and ETL processes. <br>
  DAX (Data Analysis Expressions): Development of complex measures for KPIs and time-intelligence       calculations.

🔄 Workflow
- Extracted and transformed raw logistics data using Power Query to ensure data integrity.
- Created a robust data model to support multi-dimensional analysis across different logistics facets.
- Implemented DAX measures to calculate real-time performance metrics and historical comparisons.

💡 Business Recommendations
- Optimized Resource Allocation: Align hub capacity and vehicle availability with actual demand fluctuations.
- Proactive Fleet Maintenance: Identify aging vehicles with high breakdown risks before they impact delivery schedules.
- Enhanced Service Quality: Improve customer satisfaction by identifying the root causes of delivery delays at both the hub and driver level.
- Data-Driven Workforce Management: Utilize performance ratings and delivery data to reward top drivers and support those with high delay rates.

▶️ How to Run
1. Open the `.pbix` file in Power BI Desktop.
2. Navigate through the report pages using the sidebar or bottom tabs.
3. Use the slicers (Date, Region, Vehicle Type) to filter the data for specific insights.

📁 Repository Contents
- powerbi/ — Power BI dashboard
---
## 📄 License
This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
