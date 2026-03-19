# Field Health Audit Report: IQW-9025
**Date:** 2026-03-18  
**System ID:** IQW-9025  
**MPPT Serial:** HQ2443MRXWF  
**ESP32 MAC Address:** 94:54:C5:2E:7F:AC  
**Firmware Version:** V1.0 (Legacy ESP32 IQEdge, inferred from payload structure)

---

## 1. Executive Summary & Critical Alert (P0)
**STATUS: FATAL OFFLINE**
Unlike the exceptionally healthy IQW-9041 system, **IQW-9025 is currently in a state of complete telemetry blackout.** 

A direct audit of the AWS DynamoDB `DeviceLatestStatus` table and the Timestream time-series database reveals that this device has not successfully transmitted a single MQTT payload to the cloud since **August 28, 2025 (14:55:12 UTC)**. 

Because the system has been offline for over 6 months, no recent data exists for the requested 24-hour, 7-day, or 30-day reporting periods.

---

## 2. Telemetry Query Results

### A. Last 24 Hours
*   **Data Points Found:** 0
*   **Status:** OFFLINE / NO DATA
*   **Assessment:** The system is currently unreachable and disconnected from AWS IoT.

### B. Last 7 Days
*   **Data Points Found:** 0
*   **Status:** OFFLINE / NO DATA
*   **Assessment:** The device has been offline for the entire week. No solar yield or battery degradation data is available.

### C. Last 30 Days
*   **Data Points Found:** 0
*   **Status:** OFFLINE / NO DATA
*   **Assessment:** The device has been offline for the entire month. AWS Timestream retains no records for this device in the recent tier.

---

## 3. Last Known State Analysis (August 28, 2025)
To understand the circumstances leading to the system's disappearance, we must analyze the final payload recorded in AWS DynamoDB before it went dark:

```json
{
  "timestamp": "2025-08-28 14:55:12 UTC",
  "battery_voltage": 13.36,
  "soc": 86.0,
  "solar_power": 0.0,
  "load_power": 8.02,
  "status": "running"
}
```

### Last Known Health Assessment:
1.  **Battery Health (Excellent at the time):** At 13.36V and 86% SOC, the battery was extremely healthy and well-charged right before the device dropped offline. 
2.  **Load Power (Accurate Measurement):** The `load_power` was registering at **8.02 W**, and it was using the V1.0 payload format (where load data was successfully packaged and sent). This confirms that IQW-9025, like IQW-9041, had its core hardware wired correctly to the MPPT LOAD terminals.
3.  **Solar Power (0.0 W):** At 14:55 UTC (which is early morning PDT), the solar power was 0W.

### Why Did It Go Offline?
Since the battery was at 86% (13.36V) when the final packet was transmitted, **it did not shut down due to a low battery / Low Voltage Disconnect (LVD)**. The abrupt loss of communication was almost certainly caused by a catastrophic network or hardware failure, such as:
1.  **Cellular Network Failure:** The Teltonika RUT router may have lost its SIM card connection, cellular data plan expired, or the router itself suffered a hardware failure.
2.  **Physical Disconnection/Tampering:** The ESP32 communication wire to the MPPT or router was severed, or the device was physically damaged/stolen.
3.  **Firmware Lockup (V1.0 Bug):** The legacy V1.0 firmware was known for occasionally locking up the single-core CPU during TLS handshakes with AWS. However, without an automatic watchdog reboot taking effect, this suggests a deeper physical failure.

---

## 4. Actionable Recommendations for Field Maintenance
Since this device is running the legacy V1.0 firmware and has no connection to AWS IoT, it **cannot be recovered via an OTA update**. 

**Immediate Field Dispatch Required:**
1.  **Check Cellular Connectivity:** Verify that the 4G Router (RUT) is powered on and has an active internet connection.
2.  **Hard Reboot:** Physically power-cycle the ESP32 IQEdge controller. 
3.  **Firmware Upgrade (Physical):** Once the technician is on-site, they must manually flash the ESP32 via USB to the latest **V2.2.3.18** firmware to introduce Dual-Core stability, the Offline Daily Ledger (to prevent future data loss), and OTA capabilities.
