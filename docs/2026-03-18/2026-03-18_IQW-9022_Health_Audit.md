# Field Health Audit Report: IQW-9022 (Chappell Pond, ID)
**Date:** 2026-03-18  
**System ID:** IQW-9022  
**MPPT Serial:** HQ24436N3NX  
**ESP32 MAC Address:** 38:18:2B:B2:18:88  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9022 (Chappell Pond) is **ONLINE and operating in a stable condition**. 
The system exhibits very consistent telemetry and a well-balanced power profile. Average consumption is stable at **~10.1 W to 10.5 W**. While the system is currently healthy and reaching full charge daily, it experienced a **critical deep discharge event** (11.07 V) within the last 30 days, indicating vulnerability during extended periods of low solar harvest.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 286 (Excellent 5-minute coverage)
*   **Load Power:** Min 6.62 W | Max 13.25 W | **Avg 10.45 W**
*   **Battery Voltage:** Min 13.20 V | **Max 14.39 V**
*   **Max Daily Yield:** 0.28 kWh (280 Wh)

### B. Last 7 Days
*   **Data Points:** 2,013
*   **Load Power:** Min 5.31 W | Max 14.55 W | **Avg 10.27 W**
*   **Battery Voltage:** Min 12.99 V | **Max 14.62 V**
*   **Max Daily Yield:** 0.58 kWh

### C. Last 30 Days
*   **Data Points:** 8,270
*   **Load Power:** Min 5.21 W | Max 14.55 W | **Avg 10.08 W**
*   **Battery Voltage:** **Min 11.07 V (CRITICAL)** | Max 14.72 V
*   **Max Daily Yield:** 0.58 kWh

---

## 3. Engineering Analysis & Insights

### 1. Stable Load Profile
The average load of **~10.2 W** is very consistent across all timeframes.
*   This power draw is sufficient to run the RUT router, ESP32, and one standard PoE camera.
*   **Accuracy Check:** This unit correctly reports `load_power` in the V2.x payload, providing high visibility into real-time consumption.

### 2. Battery Cycle & Resilience
*   **Current Health:** The battery is currently performing well, reaching **14.39 V to 14.62 V** daily, confirming successful Absorption/Float charging stages.
*   **Historical Vulnerability:** The 30-day minimum voltage of **11.07 V** is a major survival event (nearly 95% DoD). This site, like others in the Rexburg area, has thin energy margins and is highly susceptible to extended overcast conditions.

### 3. Yield Data Accuracy
Unlike some other units in the fleet, the MPPT at this site (HQ24436N3NX) **successfully reports daily and total yield data**. The peak yield of **0.58 kWh** is accurate and consistent with the observed load and battery capacity, confirming this V2.x branch is not suffering from the 10x multiplier bug.

---

## 4. Actionable Recommendations
1.  **Site Monitoring:** Maintain a "Yellow Alert" for this site during winter. The 11.07V event proves there is very little autonomy buffer.
2.  **Hardware Evaluation:** Consider a battery capacity upgrade (e.g., to 120Ah) if the system frequently approaches the 11.5V threshold.
3.  **Firmware Roadmap:** This unit is a perfect candidate for the **V2.2.3.18** OTA rollout. The Offline Daily Ledger will be invaluable for capturing high-resolution data during future discharge events.
