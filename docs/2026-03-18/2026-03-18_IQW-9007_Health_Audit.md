# Field Health Audit Report: IQW-9007 (El Monte, CA)
**Date:** 2026-03-18  
**System ID:** IQW-9007  
**MPPT Serial:** HQ2218U9W4A (Note: Historically used HQ2443UYWAV)  
**ESP32 MAC Address:** 38:18:2B:83:E1:20  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9007 (El Monte, CA) is **ONLINE but in a CRITICAL / SEVERELY DEGRADED state (P0 Alert)**. 
While the telemetry is successfully reaching the cloud, the energy subsystem is failing. The battery is chronically undercharged, never reaching a proper Float voltage. Furthermore, the system experienced a **catastrophic voltage collapse to 9.21 V** within the last 30 days, which indicates the battery was completely drained to the point of potential chemical damage.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287 (Consistent coverage)
*   **Load Power:** Min 0.00 W | Max 4.04 W | **Avg 0.63 W** (Abnormally Low)
*   **Battery Voltage:** Min 12.92 V | **Max 13.60 V (CRITICAL: Fails to reach 14.4V)**
*   **Max Daily Yield:** 0.50 kWh

### B. Last 7 Days
*   **Data Points:** 2,011
*   **Load Power:** Min 0.00 W | Max 4.06 W | **Avg 0.54 W**
*   **Battery Voltage:** Min 11.59 V | Max 13.61 V
*   **Max Daily Yield:** 0.52 kWh

### C. Last 30 Days
*   **Data Points:** 7,238
*   **Load Power:** Min 0.00 W | Max 5.49 W | **Avg 0.20 W**
*   **Battery Voltage:** **Min 9.21 V (CATASTROPHIC)** | Max 13.61 V
*   **Max Daily Yield:** 0.52 kWh

---

## 3. Engineering Analysis & Insights

### 1. Chronic Undercharging (Failing Solar Array or Charge Controller)
The absolute maximum voltage recorded over the past 30 days is **13.61 V**. 
*   **Analysis:** A healthy 12V LiFePO4 charging cycle MUST reach >14.2V. Peaking at 13.61V means the battery is trapped in a perpetual state of partial charge (currently sitting at 50.5% SOC during midday).
*   **Cause:** Given the location (El Monte, CA - high sun availability) and the reported 0.50 kWh yield, either the solar panels are severely degraded/shaded, or the MPPT charge controller profile is incorrectly configured for a Lead-Acid battery instead of LiFePO4.

### 2. Catastrophic Discharge Event (9.21 V)
The 30-day minimum voltage is an alarming **9.21 V**.
*   **Assessment:** 9.21 V is far below the safe operational limit of a 12V LiFePO4 battery. At this voltage, the internal Battery Management System (BMS) should have shut down completely. This indicates a total energy collapse, likely causing irreversible degradation to the battery cells.

### 3. Load Wiring Anomaly (0.0 W to 0.6 W)
The `load_power` reading on the MPPT LOAD terminals is near zero (averaging 0.2W to 0.6W). 
*   **Assessment:** This means practically nothing is connected to the MPPT LOAD port—possibly just the ESP32 drawing trickle current, or nothing at all. 
*   **Implication:** If the site is actually running cameras and a router, they have been wired *directly to the battery terminals*, bypassing the MPPT's low-voltage disconnect (LVD) protection. This completely explains why the battery was allowed to drain down to the destructive 9.21 V level.

### 4. Hardware History
DynamoDB records show this MAC address was previously associated with MPPT `HQ2443UYWAV` in August 2025. It appears the MPPT was replaced with the current unit (`HQ2218U9W4A`), but the underlying systemic issues (wiring and charging) persist.

---

## 4. Actionable Recommendations (Immediate Action Required)
1.  **Site Risk Level: RED (Imminent Hardware Failure).**
2.  **Immediate Field Dispatch:**
    *   **Rewiring:** A technician MUST rewire the system. All loads (Router, PoE Switch, Cameras) should be moved to the MPPT LOAD terminals (if under 15A) to ensure the MPPT's LVD protects the battery from ever hitting 9V again.
    *   **Battery Replacement:** Given the 9.21V event, the battery is likely permanently damaged and should be tested/replaced.
    *   **MPPT Configuration:** Connect via Victron Bluetooth to verify the MPPT charge profile is set to "LiFePO4" (Absorption 14.4V), not a generic or gel setting.
3.  **Firmware:** While the ESP32 is running V2.x and reporting accurately, software cannot fix this physical wiring and battery health crisis.
