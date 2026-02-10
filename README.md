# Optimized-Equipment-Utilization-and-Management-for-IVF-Laboratory-Operations

## 📖 Project Description
- Analyzed IVF laboratory equipment usage to identify inefficiencies in utilization, idle time, downtime, and workflow delays.
- Focused on high-cost equipment such as incubators, microscopes, and ICSI workstations.
- Designed data-driven insights to reduce operational costs, improve scheduling, and increase patient throughput.

## 🎯 Business Problem
- Equipment utilization varies between 40–85%, causing 20–30% idle time.
- Poor scheduling leads to 10–15% workflow delays.
- Equipment unavailability causes 2–4 hour procedure delays, impacting embryo viability.
- High idle time results in 15–25% unnecessary operating costs.

## 🔍 Project Objectives
- Measure actual equipment utilization vs capacity.
- Identify idle time, downtime, and workflow delays.
- Detect bottlenecks caused by scheduling or breakdowns.
- Improve lab efficiency without additional equipment investment.
- Support better decision-making using dashboards and analytics.

## 🧹 Data Preprocessing Steps
1. Converted mixed date formats into standard date format.
2. Removed duplicate records and fixed incorrect data types.
3. Handled missing values using median, zero-fill, and forward/backward fill.
4. Treated zero-heavy columns by creating downtime and delay flags.
5. Applied IQR / percentile capping to manage outliers.
6. Engineered new features such as:
- Utilization Category (Low / Medium / High)
- Idle Percentage
- Delay Severity
- Equipment Efficiency
7. Scaled numeric features for modeling and visualization.

## 📈 Key Insights
- Most IVF lab equipment is underutilized.
- High idle time significantly increases operational costs.
- Majority of delays are due to poor scheduling, not equipment failure.
- A small number of major breakdowns cause most disruptions.
- Existing equipment can handle more cases with better utilization planning.

## 📊 Visualization & Tools
- Created interactive dashboards using Power BI.
- Visualized utilization trends, idle time, downtime, and delays.
- Highlighted bottlenecks and efficiency improvement opportunities.

## 🚀 Final Outcome
- Delivered clean, business-ready data for analysis and reporting.
- Enabled data-driven scheduling and capacity optimization.
- Helped reduce delays, idle time, and unnecessary operational costs.
- Improved lab throughput without additional capital expenditure.
