# Field Health Audit Report: IQW-9036 (Mesa, AZ)
**Date:** 2026-03-18  
**System ID:** IQW-9036  
**MPPT Serial:** HQ2513VYPQX  
**ESP32 MAC Address:** EC:E3:34:1B:E7:FC  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9036 (Mesa, AZ) is **ONLINE and operating in a stable, healthy condition**. 
The system exhibits very high telemetry reliability (278/288 points in the last 24h). The power profile is moderate, stabilizing at **~10.2 W to 11.0 W**. The energy system is robust, taking advantage of the excellent Arizona sun, maintaining healthy battery voltage with significant charging headroom.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 278 (Consistent 5-minute coverage)
*   **Load Power:** Min 7.86 W | Max 14.54 W | **Avg 11.07 W**
*   **Battery Voltage:** Min 13.06 V | **Max 14.54 V**
*   **Max Daily Yield:** 0.29 kWh (290 Wh)

### B. Last 7 Days
*   **Data Points:** 1,948
*   **Load Power:** Min 5.24 W | Max 14.54 W | **Avg 10.86 W**
*   **Battery Voltage:** Min 13.05 V | **Max 14.60 V**
*   **Max Daily Yield:** 0.30 kWh

### C. Last 30 Days
*   **Data Points:** 8,135
*   **Load Power:** Min 5.22 W | Max 14.54 W | **Avg 10.24 W**
*   **Battery Voltage:** Min 13.00 V | **Max 15.57 V**
*   **Max Daily Yield:** 0.30 kWh

---

## 3. Engineering Analysis & Insights

### 1. Typical Load Profile
The average load of **~10.2 W to 11.0 W** indicates a standard, fully active site (Router, ESP32, Camera).
*   **Measurement Accuracy:** As a V2.x device correctly reporting `load_power`, we have full visibility into the physical consumption of all hardware connected to the MPPT LOAD terminals.

### 2. Robust Energy Subsystem
*   **Charging Performance:** The system consistently reaches **14.5V to 15.5V** daily, proving highly effective battery balancing and full recharge cycles. The 15.57V peak indicates periodic equalization or cold temperature compensation.
*   **Energy Buffer:** The minimum voltage recorded in 30 days is **13.00 V**. This means the battery is barely being discharged at night, providing a massive safety margin for LiFePO4 chemistry. The system is perfectly provisioned for its environment.

### 3. Data Integrity
*   **Yield Verification:** The peak yield of **0.30 kWh** is consistent with a ~11W load and a standard battery setup, confirming the firmware is free of the 10x scaling bug.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. IQW-9036 is performing perfectly.
2.  **Firmware Roadmap:** Target for the official **V2.2.3.18** OTA rollout to standardize the codebase across the fleet and ensure the Offline Daily Ledger remains synced.
