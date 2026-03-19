# Field Health Audit Report: IQW-9002 (Wakeside Lake)
**Date:** 2026-03-18  
**System ID:** IQW-9002  
**MPPT Serial:** HQ2443NK3YX  
**ESP32 MAC Address:** 14:33:5C:02:A3:0C  
**Firmware Version:** V2.x Architecture (Confirmed via DynamoDB payload containing `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9002 (Wakeside Lake) is **ONLINE and generally stable**, maintaining regular 5-minute telemetry intervals. The system's power consumption is efficiently managed (~7 W), utilizing the MPPT LOAD terminals. 

However, similar to IQW-9003, it exhibits the "Zero Yield" reporting quirk and has experienced a **near-critical deep discharge event** within the last 30 days, dropping to 11.30V. Furthermore, over the last 24 hours, the battery has struggled to reach a proper Float stage, indicating potential temporary shading or sustained poor weather.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 278
*   **Load Power:** Min 3.98 W | Max 9.30 W | **Avg 7.43 W**
*   **Battery Voltage:** Min 13.23 V | **Max 14.01 V** (Warning: Below standard Absorption/Float levels)
*   **Max Daily Yield:** 0.0 kWh (Hardware/Firmware Quirk)

### B. Last 7 Days
*   **Data Points:** 1,985
*   **Load Power:** Min 3.94 W | Max 10.62 W | **Avg 7.10 W**
*   **Battery Voltage:** Min 13.12 V | **Max 14.75 V**
*   **Max Daily Yield:** 0.0 kWh

### C. Last 30 Days
*   **Data Points:** 7,770
*   **Load Power:** Min 3.86 W | Max 11.83 W | **Avg 6.97 W**
*   **Battery Voltage:** **Min 11.30 V** | Max 14.75 V
*   **Max Daily Yield:** 0.0 kWh

---

## 3. Engineering Analysis & Insights

### 1. Load Management
The average load of **~7.0 W to 7.4 W** is very healthy.
*   This represents a standard deployment (RUT router + ESP32 + 1 efficient Camera) drawing power directly from the MPPT LOAD terminals. The load remains stable without any unexplained spikes.

### 2. Battery Health & Charging Stress
While the long-term charging shows the battery has the capability to reach a full 14.75V, recent data highlights significant stress:
*   **24-Hour Charging Deficit:** In the past 24 hours, the maximum battery voltage recorded was only **14.01 V**. This indicates that the solar array failed to generate enough power to push the LiFePO4 battery into its final Absorption phase. It is currently operating at a net deficit or is severely limited by recent weather conditions.
*   **30-Day Critical Event (11.30 V):** The system recorded a minimum of **11.30 V** over the past month. For a LiFePO4 battery, this represents an extreme depth of discharge (~90-95%), placing the site perilously close to a Low Voltage Disconnect (LVD) blackout.

### 3. The "Zero Yield" Anomaly (Confirmed V2.x Quirk)
The unit consistently reports `0.0 kWh` for both `today_yield_kwh` and `total_yield_kwh`. 
*   **Context:** Like IQW-9003, this device is confirmed to be running a V2.x firmware branch. The persistent zero values confirm that the Victron MPPT (HQ2443NK3YX) is not broadcasting valid `H19` or `H20` VE.DIRECT frames.

---

## 4. Actionable Recommendations
1.  **Immediate Monitoring Required (Yellow Alert):** The failure to exceed 14.01V in the last 24 hours paired with the historical 11.30V event means this system's energy margins are thin. If weather in Rexburg, ID, remains poor, the system may soon drop offline.
2.  **Hardware Assessment:** Consider evaluating the site for a secondary solar panel or a larger capacity battery to increase winter/overcast autonomy.
3.  **Firmware Roadmap:** Because this device runs a V2.x variant, it is eligible for the upcoming fleet-wide OTA update to **V2.2.3.18**. This will ensure consistent data handling and reliable access to the Offline Daily Ledger to better track future power dips.
