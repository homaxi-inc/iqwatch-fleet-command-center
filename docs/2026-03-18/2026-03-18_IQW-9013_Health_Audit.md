# Field Health Audit Report: IQW-9013 (Rexburg, ID)
**Date:** 2026-03-18  
**System ID:** IQW-9013  
**MPPT Serial:** HQ2443CDXYV  
**ESP32 MAC Address:** 00:4B:12:34:61:90  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary & Critical Alert (P0)
**STATUS: OFFLINE / LVD BLACKOUT**
IQW-9013 is currently in a state of **critical energy failure**. 
The system is suffering from chronic undercharging and has repeatedly hit the absolute bottom of the battery capacity. As of the last recorded telemetry (March 18, 07:31 UTC), the battery voltage plummeted to **11.17 V**, triggering the Low Voltage Disconnect (LVD) and physically cutting power to the router and ESP32. The system is currently offline, waiting for enough solar input to wake back up.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 25 (Extremely sparse, indicates mostly offline due to blackout)
*   **Load Power:** Min 8.36 W | Max 9.84 W | **Avg 9.25 W**
*   **Battery Voltage:** **Min 11.17 V (CRITICAL DEAD)** | **Max 12.30 V (Severely Undercharged)**
*   **Max Daily Yield:** 0.0 kWh (Hardware/Firmware Quirk)

### B. Last 7 Days
*   **Data Points:** 731 (Missing ~60% of expected data points)
*   **Load Power:** Min 5.09 W | Max 11.17 W | **Avg 7.78 W**
*   **Battery Voltage:** Min 11.16 V | Max 13.36 V
*   **Max Daily Yield:** 0.0 kWh

### C. Last 30 Days
*   **Data Points:** 4,289 (Heavy data loss)
*   **Load Power:** Min 3.92 W | Max 11.78 W | **Avg 7.72 W**
*   **Battery Voltage:** Min 11.16 V | **Max 13.62 V (Never reached Float)**
*   **Max Daily Yield:** 0.0 kWh

---

## 3. Engineering Analysis & Insights

### 1. Terminal Energy Deficit
This site is suffering from the exact same severe environmental constraints as IQW-9020 (also in Rexburg, ID).
*   **Zero Charging Headroom:** In the past 30 days, the absolute maximum battery voltage recorded was **13.62 V**, and in the last 24 hours, it only managed to reach **12.30 V**. 
*   **Diagnosis:** The LiFePO4 battery has not been fully charged (>14.2V) in over a month. The solar array is generating virtually nothing, barely keeping the battery alive before the nightly ~8W load drains it back down. This strongly points to heavy snow coverage on the panels.

### 2. Catastrophic Discharge & LVD Loops
The system is trapped in a "brown-out" loop.
*   The voltage bottoms out at **11.16 V - 11.17 V** almost every night.
*   At 11.16V, the battery is at 0% SOC and the BMS/MPPT physically cuts power to the router (hence only 25 data points reported in the last 24 hours).
*   The system only wakes up briefly during the day when the trickle of solar power is just enough to lift the voltage above the 12.0V reconnect threshold, only to die again hours later.

### 3. The "Zero Yield" Anomaly
Like several other units in the fleet, this device consistently reports `0.0 kWh` for both daily and total yield. This confirms the Victron MPPT (HQ2443CDXYV) is not broadcasting valid `H19` or `H20` VE.DIRECT frames.

---

## 4. Actionable Recommendations (Immediate Action Required)
1.  **Site Risk Level: RED (Actively Failing).**
2.  **Immediate Field Dispatch:**
    *   **Snow Clearance:** The field technician in Rexburg must immediately clear snow and ice from the solar panels.
    *   **Battery Health Check:** The battery has been deep-cycled to 11.16V repeatedly over the last month. The technician must test the battery to ensure it hasn't suffered irreversible capacity loss.
3.  **Firmware Roadmap:** Because this device runs a V2.x variant, its Offline Daily Ledger is likely recording data locally while the router is dead. Once the network is restored, it should sync. Schedule it for the **V2.2.3.18** OTA update once stable.
