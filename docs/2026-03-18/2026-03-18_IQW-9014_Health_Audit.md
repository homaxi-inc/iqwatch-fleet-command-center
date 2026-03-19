# Field Health Audit Report: IQW-9014 (Reno, NV)
**Date:** 2026-03-18  
**System ID:** IQW-9014  
**MPPT Serial:** HQ2304XJ4GA  
**ESP32 MAC Address:** F4:65:0B:48:82:48  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary & Critical Alert (P0)
**STATUS: OFFLINE / CRITICAL BLACKOUT**
IQW-9014 (Reno, NV) is currently in a state of **complete energy collapse**. 
The system has exhausted its battery reserves, hitting an absolute minimum of **10.78 V** (the physical limit for LiFePO4 before BMS cutoff). As a result, the device triggered a Low Voltage Disconnect (LVD) and has produced **zero data points in the last 24 hours**. 

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points Found:** 0
*   **Status:** OFFLINE / LVD BLACKOUT

### B. Last 7 Days
*   **Data Points:** 1,573 (Significant data loss due to blackouts)
*   **Load Power:** Min 4.78 W | Max 11.62 W | **Avg 8.72 W**
*   **Battery Voltage:** **Min 10.78 V (CRITICAL DEAD)** | **Max 13.23 V (Never Charged)**
*   **Max Daily Yield:** 0.0 kWh (Firmware/Hardware Quirk)

### C. Last 30 Days
*   **Data Points:** 5,650
*   **Load Power:** Min 4.78 W | Max 11.93 W | **Avg 8.02 W**
*   **Battery Voltage:** **Min 10.78 V (CRITICAL DEAD)** | Max 14.59 V
*   **Max Daily Yield:** 0.0 kWh

---

## 3. Engineering Analysis & Insights

### 1. Terminal Energy Deficit (Reno Snow/Shading)
The primary driver for this blackout is identical to the Rexburg sites (IQW-9012, 9013, 9020).
*   **Chronic Undercharging:** Over the last 7 days, the absolute highest voltage recorded was **13.23 V**. This means the solar array failed to provide any meaningful charge for an entire week. 
*   **Diagnosis:** Given the Reno, NV location and the time of year, this is highly indicative of heavy snow accumulation completely blocking the solar panels. The battery was slowly drained by the 8W continuous load until it physically could not sustain the system.

### 2. Catastrophic Discharge (10.78 V)
*   **Assessment:** The DynamoDB latest record shows that before dying on March 17 (16:27 UTC), the voltage was exactly **10.78 V**, and the SOC was at **3.01%**. 
*   This confirms a text-book LVD event. The battery is completely empty, and the system is physically powerless. 

### 3. Load Profile
The average load of **~8.0 W to 8.7 W** is healthy and normal. There are no signs of hardware short circuits or excessive parasitic loads. The failure is entirely on the generation side.

### 4. The "Zero Yield" Anomaly
This unit consistently reports `0.0 kWh` for its daily and total yield. As confirmed with other V2.x devices, this points to a specific Victron MPPT (HQ2304XJ4GA) firmare limitation where the `H19`/`H20` registers fail to broadcast.

---

## 4. Actionable Recommendations (Immediate Action Required)
1.  **Site Risk Level: RED (Currently Dead).**
2.  **Immediate Field Dispatch:**
    *   **Snow Clearance:** The field technician in Reno must be dispatched to clear the solar panels of snow, ice, or other debris.
    *   **Battery Health Check:** Because the LiFePO4 battery reached 10.78V, there is a risk of permanent capacity degradation. Test the battery's ability to hold a charge once sunlight is restored.
3.  **Firmware Roadmap:** 
    *   Once the system is back online, it should be targeted for the **V2.2.3.18** OTA update. Its V2.x Offline Daily Ledger is likely currently buffering the blackout records locally and will sync to the cloud upon reconnection.
