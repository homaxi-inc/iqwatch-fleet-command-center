# Field Health Audit Report: IQW-9026 (Dallas, TX)
**Date:** 2026-03-18  
**System ID:** IQW-9026  
**MPPT Serial:** HQ2407X3TNJ  
**ESP32 MAC Address:** 94:54:C5:2F:3F:5C  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9026 (Dallas, TX) is **ONLINE and operating in a stable condition**. 
The system exhibits very high telemetry reliability (287/288 points in the last 24h). The power profile is moderate to high, stabilizing at **~12.0 W to 12.8 W**, indicating a fully active site. The energy system is robust, maintaining a very safe battery voltage with ample charging headroom over the last 30 days.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287
*   **Load Power:** Min 7.94 W | Max 17.20 W | **Avg 12.82 W**
*   **Battery Voltage:** Min 13.19 V | **Max 14.21 V**
*   **Max Daily Yield:** 0.34 kWh (340 Wh)

### B. Last 7 Days
*   **Data Points:** 2,014
*   **Load Power:** Min 7.79 W | Max 17.20 W | **Avg 12.71 W**
*   **Battery Voltage:** Min 12.95 V | **Max 14.70 V**
*   **Max Daily Yield:** 0.56 kWh

### C. Last 30 Days
*   **Data Points:** 8,536
*   **Load Power:** Min 6.53 W | Max 17.20 W | **Avg 11.99 W**
*   **Battery Voltage:** Min 12.86 V | **Max 14.71 V**
*   **Max Daily Yield:** 0.56 kWh

---

## 3. Engineering Analysis & Insights

### 1. Active Load Management
The average load of **~12.8 W** is consistent and indicates a fully active site. 
*   **Measurement:** This unit correctly reports `load_power` in its V2.x payload, confirming physical wiring to the MPPT LOAD terminals.
*   **Consistency:** The power range is stable, suggesting the components (RUT router, ESP32, Camera) are functioning normally without intermittent hardware faults.

### 2. Excellent Battery & Charging Vigor
The energy system in Dallas is performing very well.
*   **Charge Integrity:** Over the past month, the system frequently hits **14.7 V**, ensuring the LiFePO4 battery is fully balanced and maintained. In the last 24 hours, the peak was slightly lower (14.21 V), which is normal for a single day of potential overcast weather, as it still reached a healthy charging voltage.
*   **Energy Buffer:** This unit has an excellent safety margin. The lowest voltage recorded in 30 days is **12.86 V**, demonstrating an extremely safe Depth of Discharge (DoD). This battery is barely being cycled.

### 3. Data Integrity
*   **Yield Accuracy:** The peak yield of **0.56 kWh** is perfectly proportional to the observed load and charging behavior, confirming no 10x scaling issues in this specific firmware branch.
*   **Anomaly Check:** The DynamoDB "Latest Status" shows `today_yield_kwh: 0.0` at the time of query, which is expected as the query occurred late at night in Dallas, and the daily yield counter reset for the new day.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. IQW-9026 is a high-performing site with no intervention required.
2.  **Firmware Roadmap:** Target for **V2.2.3.18** OTA rollout during the next scheduled cycle to unify the codebase with the latest stability patches and enhanced Offline Ledger logic.
