# Field Health Audit Report: IQW-9024 (Alpine, UT)
**Date:** 2026-03-18  
**System ID:** IQW-9024  
**MPPT Serial:** HQ2443CT74K  
**ESP32 MAC Address:** 3C:8A:1F:9A:60:5C  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9024 (Alpine, UT) is **ONLINE and currently stable**, showing excellent telemetry consistency. The system draw is stable at **~10.6 W to 10.9 W**, typical for a standard RUT router + ESP32 + 1 Camera setup.

While the system is currently healthy and charging to full capacity daily, the historical audit reveals a **CRITICAL survival event** within the last 30 days, where the battery voltage dropped to **10.84 V**. This site, located in Utah, is clearly vulnerable to snow cover or extended winter overcast periods.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287 (Near perfect 5-minute coverage)
*   **Load Power:** Min 6.67 W | Max 14.55 W | **Avg 10.91 W**
*   **Battery Voltage:** Min 13.22 V | **Max 14.60 V**
*   **Max Daily Yield:** 0.42 kWh (420 Wh)

### B. Last 7 Days
*   **Data Points:** 2,014
*   **Load Power:** Min 6.54 W | Max 14.59 W | **Avg 10.57 W**
*   **Battery Voltage:** Min 13.05 V | **Max 14.69 V**
*   **Max Daily Yield:** 0.49 kWh

### C. Last 30 Days
*   **Data Points:** 7,319
*   **Load Power:** Min 5.06 W | Max 15.74 W | **Avg 10.63 W**
*   **Battery Voltage:** **Min 10.84 V (CRITICAL)** | Max 14.69 V
*   **Max Daily Yield:** 0.49 kWh

---

## 3. Engineering Analysis & Insights

### 1. Consistent Load Profile
The average load of **~10.6 W** is remarkably consistent over 30 days. 
*   **Measurement:** This unit correctly reports `load_power` through the V2.x JSON payload, providing a trustworthy physical measurement of all devices on the MPPT LOAD terminals.

### 2. Historical Survival Event (10.84 V)
The recording of **10.84 V** as a 30-day minimum is a high-severity indicator. 
*   **Assessment:** 10.84V is essentially 0% SOC for a LiFePO4 battery and is the point where the BMS or MPPT LVD typically disconnects to prevent permanent cell damage.
*   **Context:** Alpine, UT, is subject to heavy snowfall. This dip likely corresponds to a period where snow accumulated on the solar panels, completely blocking charging for several days.

### 3. Charging Recovery
The system has fully recovered from the 10.84V event. It is now reaching **14.6V+** daily, indicating that the solar array is clear and the MPPT is successfully completing the Absorption/Float stages. The current daily yield of **0.42 kWh** is sufficient to cover the ~260 Wh daily consumption with enough overhead to maintain the battery.

---

## 4. Actionable Recommendations
1.  **Site Risk Level: ORANGE.** While healthy now, the 10.84V event proves this site has zero autonomy buffer for Alpine winters. 
2.  **Maintenance Plan:** If technicians visit the site, they should verify the solar panel tilt angle to encourage snow shed.
3.  **Firmware Roadmap:** Target for **V2.2.3.18** OTA rollout. The new Offline Daily Ledger will help quantify how many days of power were lost during the 10.84V event.
