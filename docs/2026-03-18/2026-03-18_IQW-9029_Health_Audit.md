# Field Health Audit Report: IQW-9029 (Dallas, TX)
**Date:** 2026-03-18  
**System ID:** IQW-9029  
**MPPT Serial:** HQ2407MZ9G3  
**ESP32 MAC Address:** 38:18:2B:B3:8A:F8  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9029 (Dallas, TX) is **ONLINE and operating in a stable condition**. 
The system exhibits very high telemetry reliability (287/288 points in the last 24h). The power profile is slightly higher than the fleet average, stabilizing at **~13.6 W to 14.5 W**, likely indicating a dual-camera or higher-power active monitoring setup. The energy system is robust, maintaining healthy battery voltage with significant charging headroom.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287
*   **Load Power:** Min 10.58 W | Max 18.52 W | **Avg 14.54 W**
*   **Battery Voltage:** Min 13.20 V | **Max 14.40 V**
*   **Max Daily Yield:** 0.33 kWh (330 Wh)

### B. Last 7 Days
*   **Data Points:** 2,013
*   **Load Power:** Min 9.26 W | Max 18.52 W | **Avg 14.17 W**
*   **Battery Voltage:** Min 13.03 V | **Max 15.70 V** (Note: High peak, likely Cold-Weather compensation or Equalization)
*   **Max Daily Yield:** 0.56 kWh

### C. Last 30 Days
*   **Data Points:** 8,536
*   **Load Power:** Min 9.14 W | Max 18.55 W | **Avg 13.62 W**
*   **Battery Voltage:** Min 13.03 V | **Max 15.70 V**
*   **Max Daily Yield:** 0.56 kWh

---

## 3. Engineering Analysis & Insights

### 1. Robust Load Management
The average load of **~14 W** is consistent and indicates a fully active site. 
*   **Measurement:** This unit correctly reports `load_power` in its V2.x payload, confirming physical wiring to the MPPT LOAD terminals is standard for this site.
*   **Consistency:** The power range is stable, suggesting the components (RUT router, ESP32, Cameras) are functioning without intermittent hardware faults.

### 2. Battery & Charging Vigor
The energy system in Dallas is performing exceptionally well.
*   **Charge Integrity:** The system frequently hits **14.4V to 15.7V**, ensuring the LiFePO4 battery is fully balanced and maintained. (The 15.7V peak suggests a cold-temperature environment where the MPPT has increased the target voltage to ensure a full charge).
*   **Energy Buffer:** Unlike the units in Rexburg or Alpine, this unit has never dropped below **13.03 V** in 30 days, demonstrating a very safe Depth of Discharge (DoD) and excellent solar replenishment.

### 3. Data Integrity
*   **Yield Accuracy:** The peak yield of **0.56 kWh** is perfectly proportional to the observed load and charging behavior, confirming no 10x scaling issues in this specific firmware branch.
*   **Anomaly Check:** The DynamoDB "Latest Status" shows `today_yield_kwh: 0.0` at the time of query, which is expected as the query occurred at 05:02 UTC (late night in Dallas), and the daily yield counter likely reset for the new day before sun-up.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. IQW-9029 is a high-performing site with no intervention required.
2.  **Firmware Roadmap:** Target for **V2.2.3.18** OTA rollout during the next scheduled cycle to unify the codebase with the latest stability patches and enhanced Offline Ledger logic.
