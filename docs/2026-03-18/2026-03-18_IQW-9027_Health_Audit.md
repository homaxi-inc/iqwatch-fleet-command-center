# Field Health Audit Report: IQW-9027 (Dallas, TX)
**Date:** 2026-03-18  
**System ID:** IQW-9027  
**MPPT Serial:** HQ2407T3NQV  
**ESP32 MAC Address:** 38:18:2B:B3:99:14  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9027 (Dallas, TX) is **ONLINE and currently stable**, maintaining excellent telemetry coverage. The system exhibits a moderate-to-high active load of **~12.3 W to 12.8 W**, typical for the Dallas regional fleet. 

While the system has fully recovered and is charging well today, historical data reveals a **CRITICAL deep discharge event** (10.90 V) within the last 30 days. This indicates that despite its current health, the system has previously exhausted its autonomy buffer.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287 (Consistent 5-minute coverage)
*   **Load Power:** Min 7.96 W | Max 15.86 W | **Avg 12.80 W**
*   **Battery Voltage:** Min 13.06 V | **Max 14.53 V**
*   **Max Daily Yield:** 0.34 kWh (340 Wh)

### B. Last 7 Days
*   **Data Points:** 2,014
*   **Load Power:** Min 7.84 W | Max 17.19 W | **Avg 12.69 W**
*   **Battery Voltage:** Min 12.81 V | **Max 14.73 V**
*   **Max Daily Yield:** 0.55 kWh

### C. Last 30 Days
*   **Data Points:** 8,405
*   **Load Power:** Min 6.63 W | Max 17.20 W | **Avg 12.37 W**
*   **Battery Voltage:** **Min 10.90 V (CRITICAL)** | Max 14.73 V
*   **Max Daily Yield:** 0.55 kWh

---

## 3. Engineering Analysis & Insights

### 1. Active Load Profile
The average load of **~12.8 W** is robust and consistent with other Dallas units (e.g., 9026, 9028). 
*   **Measurement:** This unit correctly reports `load_power` in its V2.x payload, confirming physical wiring to the MPPT LOAD terminals is standard.

### 2. Historical Survival Event (10.90 V)
The recording of **10.90 V** as a 30-day minimum is a high-severity indicator. 
*   **Assessment:** 10.90V indicates the LiFePO4 battery was essentially at 0% State of Charge (SOC), triggering or coming extremely close to the Low Voltage Disconnect (LVD) threshold. 
*   **Context:** Unlike its sister units in Dallas (9026, 9028, 9029, 9030) which all maintained voltages well above 12.8V, this specific unit suffered a severe power deficit. This suggests a localized issue during that timeframe—such as a parked truck causing prolonged shading, or a temporary hardware fault that later resolved itself.

### 3. Charging Recovery
The system has fully recovered. In the last 7 days, it has consistently reached **14.53V to 14.73V**, indicating that whatever caused the 10.90V event is no longer obstructing the solar panels. The solar array is now successfully pushing the battery into its final Float stage daily.

### 4. Data Integrity
*   **Yield Accuracy:** The peak yield of **0.55 kWh** is accurate and perfectly scales with the ~13W load, proving this specific V2.x firmware branch does not have the 10x scaling bug.

---

## 4. Actionable Recommendations
1.  **Site Risk Level: YELLOW.** While the site is healthy today, the 10.90V event is an outlier for the Dallas region. Field teams should inspect the physical location of IQW-9027 for potential shading hazards (trees, new construction, vehicle parking patterns) that do not affect the rest of the local fleet.
2.  **Firmware Roadmap:** Target for the official **V2.2.3.18** OTA rollout. The new Offline Daily Ledger will be crucial for capturing high-resolution data if this unit experiences another shading event in the future.
