# Field Health Audit Report: IQW-9011 (Hall Pond)
**Date:** 2026-03-18  
**System ID:** IQW-9011  
**MPPT Serial:** HQ2443YUMQ2  
**ESP32 MAC Address:** 04:83:08:57:46:EC  
**Firmware Version:** V1.0 (Legacy ESP32 IQEdge, inferred from consistent 30-day `load_power` history)

---

## 1. Executive Summary
IQW-9011 is **ONLINE and maintaining an exceptionally healthy power profile**, successfully keeping the battery fully charged every day. The system load is stable and optimized. However, a specific anomaly exists with this unit's telemetry: while the real-time solar harvesting is strong and active, the daily total yield (`today_yield_kwh`) consistently reports as `0.0 kWh`.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 213
*   **Load Power:** Min 5.32 W | Max 10.62 W | **Avg 8.40 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.45 V**
*   **Solar Power:** Active (Reaches > 100W during peak daylight)
*   **Max Daily Yield:** 0.0 kWh (Anomalous)

### B. Last 7 Days
*   **Data Points:** 1,930
*   **Load Power:** Min 5.30 W | Max 10.62 W | **Avg 7.86 W**
*   **Battery Voltage:** Min 13.22 V | **Max 14.70 V**
*   **Max Daily Yield:** 0.0 kWh

### C. Last 30 Days
*   **Data Points:** 7,615
*   **Load Power:** Min 5.24 W | Max 10.62 W | **Avg 7.83 W**
*   **Battery Voltage:** Min 13.06 V | **Max 14.91 V**
*   **Max Daily Yield:** 0.0 kWh

---

## 3. Engineering Analysis & Insights

### 1. Load Sizing & Health
The average load of **~7.8 W to 8.4 W** is very healthy.
*   This power draw is sufficient to run the 4G Router (RUT241) and the ESP32 controller, and likely includes a highly efficient or singular PoE camera.
*   Since this device runs the V1.0 firmware, the `load_power` metric is an accurate reflection of all devices connected to the MPPT LOAD terminals.

### 2. Battery & Charging Vigor
The battery cycling is in **perfect condition**.
*   The battery voltage regularly peaks between **14.45 V and 14.91 V**, proving that the solar array is successfully driving the battery into the 100% full Absorption/Float stages.
*   Even during the night, the voltage never drops below **13.06 V**, indicating that the daily 8W load (approx. ~190 Wh per day) is easily sustained without causing any meaningful depth of discharge (DoD) to the LiFePO4 battery.

### 3. The "Zero Yield" Anomaly
Despite the solar array actively generating power (verified up to **111.0 W** during peak sun), the `today_yield_kwh` parameter consistently reports `0.0 kWh` over the entire 30-day period.
*   **Root Cause Hypothesis:** Because the V1.0 firmware correctly parses the yield on other devices (e.g., IQW-9008, IQW-9041), this is unlikely to be a universal code bug. It is highly probable that the specific Victron MPPT installed at this site (HQ2443YUMQ2) has a firmware quirk where the `H20` (Today Yield) register in the VE.DIRECT frame is either disabled, frozen, or not being broadcasted.
*   **Impact:** Zero functional impact. The battery is charging perfectly. It only affects the cosmetic "Yield" metric on the Dashboard.

---

## 4. Actionable Recommendations
1.  **No Urgent Action Needed:** The site is fully functional, safe, and generating plenty of solar power to keep the battery at 100%.
2.  **Future Site Visit (Firmware Update):** During the next routine maintenance window, the field technician should:
    *   Update the MPPT's internal firmware via the VictronConnect Bluetooth App (which may fix the `H20` yield broadcasting issue).
    *   Physically flash the ESP32 to the new **V2.2.3.18** firmware via USB to gain Dual-Core stability, Offline Daily Ledger support, and AWS IoT OTA upgrade capabilities.
