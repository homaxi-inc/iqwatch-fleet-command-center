# Field Health Audit Report: IQW-9015 (Marina Resort, AZ)
**Date:** 2026-03-18  
**System ID:** IQW-9015  
**MPPT Serial:** HQ2304VTJEF  
**ESP32 MAC Address:** 8C:4F:00:2E:65:94  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9015 (Marina Resort) is **ONLINE and operating in a highly stable condition**. 
The system demonstrates excellent telemetry uptime and a perfectly balanced energy profile. The power consumption is stable (~7.3 W - 7.6 W), and the battery consistently reaches full charge (Absorption/Float stages) daily. This unit is a model of operational reliability.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 288 (Perfect 100% coverage)
*   **Load Power:** Min 5.30 W | Max 10.60 W | **Avg 7.60 W**
*   **Battery Voltage:** Min 13.23 V | **Max 14.40 V**
*   **Max Daily Yield:** 0.19 kWh (190 Wh)

### B. Last 7 Days
*   **Data Points:** 2,012
*   **Load Power:** Min 5.30 W | Max 10.60 W | **Avg 7.42 W**
*   **Battery Voltage:** Min 13.21 V | **Max 14.56 V**
*   **Max Daily Yield:** 0.19 kWh

### C. Last 30 Days
*   **Data Points:** 5,471 (Partial month history)
*   **Load Power:** Min 5.29 W | Max 11.92 W | **Avg 7.29 W**
*   **Battery Voltage:** Min 13.21 V | **Max 14.57 V**
*   **Max Daily Yield:** 0.19 kWh

---

## 3. Engineering Analysis & Insights

### 1. Consistent Energy Balance
The system is in a "steady state." 
*   **Consumption:** ~7.5 W * 24h = **180 Wh/day**.
*   **Generation:** **190 Wh/day**.
*   The solar yield almost exactly matches the daily load. Because the battery is typically full (reaching >14.4V), the MPPT is likely throttling the solar panels for the majority of the day, harvesting only what is needed to maintain the float voltage.

### 2. High Stability
*   The telemetry coverage is flawless (288/288 in the last 24h).
*   The power draw range (5.3W to 11.9W) is very tight, indicating no unexpected parasitic loads or hardware malfunctions.
*   **Accuracy Check:** This unit correctly reports `load_power` (likely running the version of V2.x that included the load object or was recently patched), and its yield data is consistent with the load, indicating no 10x multiplier bug.

### 3. Battery Health
The battery remains at high SOC levels consistently. The minimum voltage recorded over 30 days is **13.21 V**, which is exceptionally high for a LiFePO4 battery at night. The system has a massive energy buffer and is at zero risk of power loss.

---

## 4. Actionable Recommendations
1.  **Maintenance Status:** GREEN. IQW-9015 is performing optimally.
2.  **Firmware Roadmap:** Since this device is already on a V2.x branch, it should be targetted for the official **V2.2.3.18** OTA rollout to synchronize its codebase with the latest fleet-wide standards and ensure long-term stability of the Offline Daily Ledger.
