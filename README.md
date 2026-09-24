# 📞 Salla Call Center Performance & SLA Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Operational_KPIs-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **Salla Call Center Performance & SLA Dashboard** is an operational telemetry solution developed in **Power BI**. Designed for call center supervisors, customer support heads, and workforce management leads, this dashboard monitors call volumes, agent productivity, SLA compliance, call abandonment, average speed of answer (ASA), and volume forecast accuracy.

Analyzing **1.74 Million offered calls** and **1.72 Million handled calls** across **16 call center agents**, the dashboard delivers a **91.06% Service Level Agreement (SLA)** compliance rate, a **1.32% Abandonment Rate**, an **ASA of 9.22 seconds**, and a **71.60% Forecast Accuracy**.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Dashboard Snapshot
![Salla Call Center Performance Dashboard](dashboard.png)

### 📄 Executive PDF Report
- 📄 **[Download / View PDF Executive Report](report.pdf)** - Complete operational report detailing SLA benchmarks, agent performance scorecards, and call distributions.

---

## 🎯 Business Problem & Core Telemetry Objectives

Customer support leadership needed clear visibility into high-volume call traffic to answer:
1. **SLA Compliance**: Are customer calls answered within the targeted threshold (80% answered in under 20 seconds)?
2. **Call Abandonment Risk**: What proportion of incoming callers disconnect before reaching an agent, and when do abandonment peaks occur?
3. **Agent Workload Balance**: How are calls distributed across the 16 agents, and who maintains the best handled-to-offered ratio?
4. **Workforce Forecasting**: How closely did actual call volume align with projected forecast figures?

---

## 🏗️ Data Schema & Processing Pipeline

Raw telephony logs were cleaned in **Power Query** to remove invalid timestamp duplicates, standardize status flags (Handled, Abandoned, Transferred), and construct a relational schema:

```
┌────────────────────────┐         ┌────────────────────────┐
│     Dim_Call_Agent     │         │      Dim_Calendar      │
└───────────┬────────────┘         └───────────┬────────────┘
            │ (1:N)                            │ (1:N)
            ▼                                  ▼
┌───────────────────────────────────────────────────────────┐
│                    Fact_Call_Records                      │
│ (OfferedCalls, HandledCalls, SpeedOfAnswer, SLA_Flag)     │
└───────────────────────────────────────────────────────────┘
```

---

## 📐 Key DAX Measures

```dax
// 1. Total Offered Calls (1.74M)
Total Offered Calls = SUM(Fact_Call_Records[OfferedCalls])

// 2. Total Handled Calls (1.72M)
Total Handled Calls = SUM(Fact_Call_Records[HandledCalls])

// 3. Service Level Agreement % (Target > 90%)
SLA % = 
VAR CallsWithinTarget = CALCULATE(SUM(Fact_Call_Records[HandledCalls]), Fact_Call_Records[AnswerTime_Sec] <= 20)
RETURN DIVIDE(CallsWithinTarget, [Total Offered Calls], 0)

// 4. Abandonment Rate % (1.32%)
Abandonment Rate % = 
VAR AbandonedCalls = SUM(Fact_Call_Records[AbandonedCalls])
RETURN DIVIDE(AbandonedCalls, [Total Offered Calls], 0)

// 5. Average Speed of Answer (9.22 seconds)
Average Speed of Answer (ASA) = AVERAGE(Fact_Call_Records[AnswerTime_Sec])

// 6. Call Volume Forecast Accuracy % (71.60%)
Forecast Accuracy % = 
VAR ActualVolume = [Total Offered Calls]
VAR ForecastedVolume = SUM(Fact_Call_Records[ForecastedCalls])
RETURN 1 - DIVIDE(ABS(ActualVolume - ForecastedVolume), ForecastedVolume, 0)
```

---

## 📈 Key Dashboard Visualizations

1. **Executive Operational Scorecard**:
   - Primary Cards: 1.74M Offered Calls | 1.72M Handled Calls | 91.06% SLA | 1.32% Abandonment | 9.22s ASA.
   - Hourly call volume distribution chart highlighting peak traffic windows.

2. **Agent Performance Scorecard**:
   - Matrix of 16 agents showing total calls handled, average handle time (AHT), and customer satisfaction scores.
   - Comparative bar chart of agent response speeds against SLA targets.

3. **WFM & Forecast Variance Page**:
   - Actual vs. Forecasted call traffic overlay.
   - Abandonment trend lines correlating hold times with caller disconnects.

---

## 💡 Operational Recommendations & Impact

- **Optimized Shift Scheduling**: Increase staffing during peak call hours identified between 10 AM and 2 PM.
- **Agent Coaching**: Conduct targeted training for agents with handle times significantly above team averages.
- **Forecast Model Refinement**: Incorporate historical seasonal spikes to raise forecast accuracy from 71.60% toward 85%+.

---

## 🛠️ How to Open & Run

1. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/salla-call-center-performance-dashboard.git
   ```
2. Open `dashboard.png` or `report.pdf` to review the call center scorecard layout and DAX metrics.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)
