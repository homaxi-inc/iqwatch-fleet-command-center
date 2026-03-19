# Field Health Audit Report: IQW-9019 (Esentia LA)
**Date:** 2026-03-18  
**System ID:** IQW-9019  
**MPPT Serial:** HQ2407FFZ2C  
**ESP32 MAC Address:** AC:15:18:D5:D0:94  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9019 (Esentia LA) is **ONLINE and currently stable**, maintaining consistent 5-minute telemetry. The system operates in an ultra-low power state (~5.4 W), suggesting minimal hardware (likely router only). 

While currently recovered, this system recorded a **CRITICAL survival event** within the last 30 days, where the battery voltage plummeted to **10.78 V**. This is the lowest recorded voltage in the fleet so far, indicating a total exhaustion of the battery capacity during that period.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 284
*   **Load Power:** Min 3.97 W | Max 7.04 W | **Avg 5.39 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.64 V**
*   **Max Daily Yield:** 0.17 kWh (170 Wh)

### B. Last 7 Days
*   **Data Points:** 2,007
*   **Load Power:** Min 3.97 W | Max 8.15 W | **Avg 5.51 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.68 V**
*   **Max Daily Yield:** 0.17 kWh

### C. Last 30 Days
*   **Data Points:** 6,582 (Consistent reporting)
*   **Load Power:** Min 3.97 W | Max 10.58 W | **Avg 6.06 W**
*   **Battery Voltage:** **Min 10.78 V (CRITICAL)** | Max 14.70 V
*   **Max Daily Yield:** 0.17 kWh

---

## 3. Engineering Analysis & Insights

### 1. Ultra-Low Load Profile
The average load of **~5.5 W** is extremely low, barely enough to run the RUT242 and ESP32. 
*   **Efficiency:** The system is very efficient, but the lack of cameras (or powered-off cameras) means it is likely acting only as a communication hub at this time.

### 2. Historical Near-Death Event (10.78 V)
The 30-day minimum of **10.78 V** is a major red flag.
*   **Assessment:** For LiFePO4, 10.8V is typically the absolute cutoff for BMS protection. This system reached the theoretical limit of its battery life.
*   **Cause:** Since LA weather is generally good, such a low dip with only a 5W load suggests either a multi-day total obstruction of the solar panels or a hardware fault that was temporarily resolved.

### 3. Energy Resilience
*   **Current Recovery:** The system is hitting 14.64V+ daily now, meaning the solar charging is working perfectly and the battery has fully recovered.
*   **Stability:** Despite the 10.78V event, the telemetry for the rest of the month has been remarkably consistent, showing the RTOS-based V2.x firmware's ability to stay alive or auto-recover once power returned.

---

## 4. Actionable Recommendations
1.  **Site Inspection:** Given the extreme 10.78V dip, a physical inspection is recommended to check for temporary shading (e.g., parked vehicle blocking panels) or bird nesting on the array.
2.  **Alert Thresholds:** The cloud Dashboard should be configured to trigger a "P0 Critical Power" alert if this unit ever drops below 11.5V again.
3.  **Firmware Update:** This unit is a prime candidate for the **V2.2.3.18** OTA rollout to ensure the 10x yield bug (if present in its specific branch) is eliminated and the Daily Ledger is fully synchronized.
