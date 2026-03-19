# Field Health Audit Report: IQW-9018
**Date:** 2026-03-18  
**System ID:** IQW-9018  
**MPPT Serial:** HQ2443N7YFK  
**ESP32 MAC Address:** AC:15:18:D6:C8:84  
**Firmware Version:** V1.0 (Legacy ESP32 IQEdge, inferred from payload structure)

---

## 1. Executive Summary
IQW-9018 is **ONLINE and operating in a very healthy, stable condition**. 
The system demonstrates consistent data reporting (5-minute intervals) and excellent energy balance. The power consumption is modest (~6W), indicating a standard efficient deployment. The battery reaches full charge daily, and the system shows no signs of historical distress over the past 30 days.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 288 (Perfect 5-minute coverage)
*   **Load Power:** Min 3.98 W | Max 7.99 W | **Avg 6.21 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.60 V**
*   **Max Daily Yield:** 0.23 kWh (230 Wh)

### B. Last 7 Days
*   **Data Points:** 2,013
*   **Load Power:** Min 3.98 W | Max 8.00 W | **Avg 6.13 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.61 V**
*   **Max Daily Yield:** 0.23 kWh

### C. Last 30 Days
*   **Data Points:** 8,539
*   **Load Power:** Min 2.65 W | Max 9.28 W | **Avg 6.02 W**
*   **Battery Voltage:** Min 13.22 V | **Max 14.68 V**
*   **Max Daily Yield:** 0.26 kWh

---

## 3. Engineering Analysis & Insights

### 1. Optimal Load Management
The average load of **~6.0 W** is ideal for this system type. 
*   This power draw easily covers the RUT router and ESP32, with additional margin for localized processing or an efficient camera.
*   **Accuracy Check:** As a V1.0 firmware device, the `load_power` data is directly measured from the MPPT LOAD terminals and is considered highly reliable.

### 2. Battery & Solar Performance
The energy subsystem is performing flawlessly.
*   **Full Recharge:** The battery voltage hits **>14.6V** every single day, confirming the system enters Absorption/Float stages.
*   **Deep Discharge Protection:** The minimum voltage recorded in 30 days is **13.22 V**, which is extremely conservative. The battery is barely being cycled, ensuring a very long physical lifespan for the LiFePO4 cells.
*   **Yield Accuracy:** The daily yield of **0.23 kWh to 0.26 kWh** is consistent with the observed solar power and battery state, confirming the V1.0 firmware does not suffer from the 10x inflation bug.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. No immediate physical or remote intervention is required for IQW-9018.
2.  **Firmware Roadmap:** Like other V1.0 devices, it lacks OTA and the Offline Ledger. While it's currently stable, it should be scheduled for a physical upgrade to **V2.2.3.18** during the next routine site visit to future-proof the unit and enable remote management.
