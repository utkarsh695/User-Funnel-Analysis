# 📊 E-Commerce Conversion Funnel Analysis

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Modeling-blue?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-Insights-green?style=for-the-badge)

## 🎯 Business Problem
Understanding user drop-off during the checkout flow is critical for maximizing revenue. This project analyzes event-level data from a signup-to-checkout sequence to calculate stage-to-stage conversion rates, identify major leakage points, and provide data-driven product recommendations.

## 🛠️ Tech Stack & Methods
* **Tool:** Power BI Desktop
* **Data Transformation:** Power Query (Custom conditional columns for step-sequence enforcement)
* **Data Modeling:** DAX (Dynamic distinct counts, previous-stage filtering, and division logic)

## 🔀 The Funnel Sequence
1. `visited_site`
2. `signup_started`
3. `details_filled`
4. `email_verified`
5. `purchase_completed`

## 📊 Dashboard Features
* **Interactive Funnel Chart:** Visualizes the volume of users progressing through the predefined steps.
* **Conversion Matrix:** Displays precise stage-to-stage conversion percentages and raw user counts.
* **Cohort Segmentation:** Slicer filtering user segments (`U0xx` vs `U1xx`) to identify behavioral anomalies.

## 💡 Key Insights & Analytics
1. **Critical Funnel Leak:** The single largest drop-off occurs between **Details Filled** and **Email Verified**, with a **45.8% churn rate**.
2. **Behavioral Anomaly:** Segment `U1xx` bypasses the email verification step entirely, advancing straight to purchase. Segment `U0xx` verifies their email but almost entirely fails to convert to purchase.
3. **Time-to-Convert:** Users spend an average of 18.5 minutes from site visit to signup initiation.

## 🚀 Strategic Recommendations
To mitigate the 45.8% drop-off at the verification stage, implementing **Single Sign-On (SSO)** via Google or Apple is recommended to remove friction. Alternatively, deferring email verification until *after* the purchase is completed will immediately unblock the revenue stream.

---
### 👨‍💻 Author
**Utkarsh Verma** 
*Data Science & Analytics*
