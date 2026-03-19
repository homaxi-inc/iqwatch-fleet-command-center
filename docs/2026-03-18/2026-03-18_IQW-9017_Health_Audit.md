# Field Health Audit Report: IQW-9017
**Date:** 2026-03-18  
**System ID:** IQW-9017  
**MPPT Serial:** HQ2407967KM  
**ESP32 MAC Address:** 5C:01:3B:96:91:FC  
**Firmware Version:** V1.0 (Legacy ESP32 IQEdge, based on payload structure)

---

## 1. Executive Summary
IQW-9017 is **ONLINE and operating in a stable and healthy condition**. 
The system exhibits very consistent telemetry and a well-balanced energy profile. Power consumption is low (~5.4 W to 5.8 W on average), indicating an efficient setup likely consisting of the RUT router, ESP32, and perhaps one highly efficient camera or no active cameras on the LOAD terminals. The battery is consistently reaching full charge.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 287 (Consistent 5-minute reporting)
*   **Load Power:** Min 3.98 W | Max 8.05 W | **Avg 5.80 W**
*   **Battery Voltage:** Min 13.26 V | **Max 14.33 V**
*   **Max Daily Yield:** 0.17 kWh (170 Wh)

### B. Last 7 Days
*   **Data Points:** 2,013
*   **Load Power:** Min 3.98 W | Max 8.11 W | **Avg 5.69 W**
*   **Battery Voltage:** Min 13.26 V | **Max 14.55 V**
*   **Max Daily Yield:** 0.17 kWh

### C. Last 30 Days
*   **Data Points:** 8,537
*   **Load Power:** Min 3.98 W | Max 8.33 W | **Avg 5.41 W**
*   **Battery Voltage:** Min 13.25 V | **Max 14.96 V**
*   **Max Daily Yield:** 0.17 kWh

---

## 3. Engineering Analysis & Insights

### 1. Reliable Load Monitoring
The average load of **~5.4W to 5.8W** is very stable.
*   This power draw is characteristic of a RUT241 + ESP32 setup.
*   **Accuracy Check:** As a V1.0 firmware device, the `load_power` metric is directly measured from the MPPT LOAD terminals and is considered highly reliable.

### 2. Excellent Battery Health
The battery performance is optimal.
*   **Recharge Cycles:** The battery voltage daily peaks between **14.33 V and 14.96 V**, ensuring it reaches the Absorption/Float stages regularly.
*   **Conservative Discharge:** The minimum voltage over the last 30 days is **13.25 V**, which represents a very shallow discharge depth. The system has ample energy reserves and is not at risk of power failure under current conditions.

### 3. Yield Consistency
The reported daily yield of **0.17 kWh** is consistent and believable for the measured load and battery state, further confirming that this V1.0 unit is not affected by the 10x inflation bug found in V2.x.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. IQW-9017 requires no immediate physical or remote intervention.
2.  **Firmware Roadmap:** Plan for a physical USB upgrade to **V2.2.3.18** during the next scheduled maintenance visit to enable future OTA updates and the Offline Daily Ledger.
