# Field Health Audit Report: IQW-9012 (Rexburg, ID)
**Date:** 2026-03-18  
**System ID:** IQW-9012  
**MPPT Serial:** HQ24432HWEN  
**ESP32 MAC Address:** 38:18:2B:8A:2A:A8  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary & Critical Alert (P0)
**STATUS: FAILING / LVD BLACKOUT LOOP**
IQW-9012 is currently in a state of **severe energy collapse**. 
Similar to other sites in Rexburg, ID (e.g., 9013, 9020), this system is trapped in a deep-discharge blackout loop. The battery voltage crashed to **11.11 V** in the last 24 hours, triggering the Low Voltage Disconnect (LVD) and causing the router to go offline. As of the last transmission (02:02 UTC), the battery was functionally dead.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 242 (Missing ~46 points due to blackout)
*   **Load Power:** Min 3.81 W | Max 9.02 W | **Avg 6.56 W**
*   **Battery Voltage:** **Min 11.11 V (CRITICAL DEAD)** | Max 12.90 V
*   **Max Daily Yield:** 0.021 kWh (21 Wh)

### B. Last 7 Days
*   **Data Points:** 885 (Heavy data loss, typical of LVD looping)
*   **Load Power:** Min 3.81 W | Max 12.92 W | **Avg 8.98 W**
*   **Battery Voltage:** **Min 10.99 V** | Max 13.23 V
*   **Max Daily Yield:** 0.021 kWh

### C. Last 30 Days
*   **Data Points:** 7,413
*   **Load Power:** Min 3.81 W | Max 15.60 W | **Avg 7.12 W**
*   **Battery Voltage:** **Min 10.99 V (CRITICAL)** | Max 14.80 V
*   **Max Daily Yield:** 5.5 kWh (Historical high before snow event)

---

## 3. Engineering Analysis & Insights

### 1. Terminal Energy Deficit (Rexburg Weather Crisis)
This site confirms a systemic environmental failure across the Rexburg fleet.
*   **Zero Charging:** Over the last 7 days, the maximum voltage recorded was only **13.23 V**, meaning the battery has not been charged in over a week. The solar array is generating virtually nothing (max 21 Wh/day), which is insufficient to cover even the lowest 6.5W load (which requires ~156 Wh/day).
*   **Root Cause:** The data signature is perfectly consistent with **heavy snow covering the solar panels**.

### 2. Catastrophic LVD Looping
The system is repeatedly dying.
*   The voltage hit **10.99 V** over the past 30 days, and crashed to **11.11 V** again today. 
*   At ~11.1V, the BMS/MPPT cuts all power to the load terminals. The ESP32 and RUT router lose power, causing the missing data points (only 885 points in 7 days instead of the expected 2,016). The system only wakes up briefly when sunlight hits the edges of the panels, only to die again shortly after.

### 3. Load Profile
The average load is extremely modest (**6.5 W to 9 W**), further confirming that the power failure is not due to an abnormal hardware draw, but strictly a lack of generation.

### 4. V2.x Yield Data Integrity
Interestingly, prior to the snow event, the system correctly logged a high yield of **5.5 kWh**. This indicates the firmware at this site may be an early V2.x branch that suffers from the **10x scaling bug** (as 5.5 kWh is abnormally high for a 10W load; the true yield was likely 0.55 kWh).

---

## 4. Actionable Recommendations (Immediate Action Required)
1.  **Site Risk Level: RED (Actively Failing).**
2.  **Immediate Field Dispatch:**
    *   **Snow Clearance:** The field technician must immediately clear snow and ice from the solar panels.
    *   **Battery Assessment:** Because the battery has been deep-cycled below 11V repeatedly, check for permanent capacity loss.
3.  **Firmware Roadmap:** 
    *   This unit's firmware likely contains the 10x yield bug. Once the system is back online and stable, it MUST be targeted for the **V2.2.3.18** OTA update to correct the yield calculation and synchronize the Offline Ledger.
