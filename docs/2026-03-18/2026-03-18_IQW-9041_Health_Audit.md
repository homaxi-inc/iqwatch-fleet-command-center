# Field Health Audit Report: IQW-9041
**Date:** 2026-03-18  
**System ID:** IQW-9041  
**MPPT Serial:** HQ2513A69PJ  
**Firmware Version:** V1.0 (ESP32 IQEdge)  
**Hardware Configuration:** 
*   Solar Array: 200W (12V wired in series)
*   Battery: 12V 120Ah LiFePO4 (1536 Wh)
*   Wiring Topology: ALL loads (Teltonika RUT, PoE Switch, Cameras, ESP32) are connected directly to the MPPT LOAD terminals.

---

## 1. Executive Summary
IQW-9041 is operating in a **textbook perfect, ultra-healthy state**. The system possesses massive hardware redundancy and extreme power efficiency. Furthermore, because it runs the V1.0 ESP32 firmware and utilizes the MPPT LOAD terminals for all devices, its telemetry data in AWS Timestream is 100% accurate, avoiding the bugs present in V2.x firmwares.

## 2. Telemetry Accuracy & Bug Verification
*   **10x Yield Bug Check:** PASSED. The V1.0 firmware correctly scales the VE.DIRECT `0.01 kWh` units. The reported `today_yield_kwh` of `0.32 kWh` perfectly matches the manual integral of the realtime `solar_power` curve.
*   **Load Measurement:** ACCURATE. Because all hardware is on the LOAD terminals, the MPPT's internal shunt accurately captures the entire system's current draw, which is correctly propagated to the cloud DB.

## 3. Real-World Power Consumption Analysis
Based on a 24-hour Timestream query of the `load_power` metric (286 data points):
*   **Minimum Load:** 7.94 W (Likely daytime, IR LEDs off, low CPU/network utilization).
*   **Maximum Load:** 15.90 W (Likely nighttime, IR LEDs on, active video transmission).
*   **24-Hour Average Load:** **12.17 W**

*Note: An average draw of ~12.2W for a full cellular router, PoE switch, and dual-camera setup is exceptionally efficient.*

## 4. Hardware Sizing & Autonomy Audit

### A. Battery Autonomy (Worst-Case Scenario)
*   **Total Battery Capacity:** 12.8V × 120Ah = 1536 Wh
*   **Daily Energy Consumption:** 12.17 W × 24 hours = ~292 Wh/day
*   **Maximum Autonomy:** `(1536 Wh × 90% DoD) / 292 Wh` ≈ **4.7 Days (113 Hours)**
*   **Assessment:** SUPER-REDUNDANT. The system can easily survive 4+ days of total darkness or heavy rain without dropping offline.

### B. Solar Replenishment (Charge Behavior)
*   **Required Daily Harvest:** ~300 Wh to break even.
*   **Panel Capacity:** 200W array in Los Angeles can easily yield 600 Wh - 800 Wh even in winter.
*   **Observed Behavior:** On 2026-03-18, the MPPT harvested ~70W during the morning/midday. By 2:00 PM (14:00 PDT), the battery voltage spiked to **13.94V** (100% Full / Float state). 
*   **Throttling:** Once full, the MPPT intentionally throttled the solar harvest down from 70W to ~15W. This is the correct, healthy behavior of an MPPT preventing overcharge—it only harvests exactly what the real-time load (12.5W) plus minor cable losses demand.

## 5. Conclusion
The decision to wire all loads to the MPPT LOAD terminals is highly validated for this power bracket. It allows for absolute precision in cloud-side load monitoring and utilizes the MPPT's native Low Voltage Disconnect (LVD) to physically protect the 120Ah battery. No action is required for this site.
