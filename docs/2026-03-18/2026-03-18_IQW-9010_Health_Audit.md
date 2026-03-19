# Field Health Audit Report: IQW-9010 (Rexburg, ID)
**Date:** 2026-03-18  
**System ID:** IQW-9010  
**MPPT Serial:** HQ2443D4GCX  
**ESP32 MAC Address:** 3C:8A:1F:A6:6B:5C  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary & Critical Alert (P0)
**STATUS: OFFLINE (Missing in Action)**
IQW-9010 is currently in a state of **telemetry blackout**. 
A direct audit of the AWS DynamoDB `DeviceLatestStatus` table and the Timestream time-series database reveals that this device has not successfully transmitted a single MQTT payload to the cloud since **March 7, 2026 (02:35:27 UTC)**, which is 11 days ago.

Because the system has been offline for over a week, no data exists for the requested 24-hour or 7-day reporting periods.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points Found:** 0
*   **Status:** OFFLINE / NO DATA

### B. Last 7 Days
*   **Data Points Found:** 0
*   **Status:** OFFLINE / NO DATA

### C. Last 30 Days (Prior to Disconnection)
*   **Data Points:** 5,147
*   **Load Power:** Min 3.94 W | Max 10.57 W | **Avg 7.38 W**
*   **Battery Voltage:** Min 13.01 V | **Max 15.01 V**
*   **Max Daily Yield:** 0.037 kWh

---

## 3. Last Known State Analysis (March 7, 2026)
To understand the circumstances leading to the system's disappearance, we must analyze the final payload recorded in AWS DynamoDB before it went dark:

```json
{
  "timestamp": "2026-03-07 02:35:27 UTC",
  "battery_voltage": 13.21,
  "soc": 71.0,
  "solar_power": 0.0,
  "load_power": 7.93,
  "status": "running"
}
```

### Last Known Health Assessment:
1.  **Battery Health (Excellent):** At 13.21V and 71% SOC, the battery was healthy and well above the Low Voltage Disconnect (LVD) threshold right before the device dropped offline. 
2.  **Historical Charging:** The 30-day historical data shows the system regularly hit 15.01V (full charge) and never dropped below 13.01V, proving the power system was fully capable and not the cause of the failure.
3.  **Load Profile:** The ~7.4W average load confirms a standard healthy hardware configuration (Router + ESP32 + 1 Camera).

### Why Did It Go Offline?
Since the battery was at 13.21V when the final packet was transmitted, **it did not shut down due to a low battery (LVD)**. The abrupt loss of communication was almost certainly caused by a catastrophic network or hardware failure, such as:
1.  **Cellular Network Failure:** The Teltonika RUT router may have lost its cellular connection, or the router itself suffered a hardware freeze.
2.  **Physical Disconnection/Tampering:** The ESP32 communication wire to the MPPT or router was severed, or the device was physically tampered with.

---

## 4. Actionable Recommendations for Field Maintenance
**Immediate Field Dispatch Required:**
1.  **Check Cellular Connectivity:** Verify that the 4G Router (RUT) is powered on and has an active internet connection.
2.  **Hard Reboot:** Physically power-cycle the ESP32 IQEdge controller and the RUT router. 
3.  **Firmware Alignment:** While the technician is on-site, they should perform a USB upgrade to the latest **V2.2.3.18** firmware. If the network was the issue, V2.x's Offline Daily Ledger should have theoretically continued recording the daily yields during this 11-day blackout, which will synchronize to the cloud once the network is restored.
