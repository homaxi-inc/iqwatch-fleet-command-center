# Field Health Audit Report: IQW-9003 (Chester Estates)
**Date:** 2026-03-18  
**System ID:** IQW-9003  
**MPPT Serial:** HQ244397FGJ  
**ESP32 MAC Address:** 14:33:5C:09:E1:74  
**Firmware Version:** V2.x Architecture (Confirmed via DynamoDB payload containing `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9003 (Chester Estates) is **ONLINE and currently stable**, showing consistent 5-minute reporting intervals. The system architecture utilizes the MPPT LOAD terminals for power distribution, with an average system draw of **~7.3 W - 7.6 W**. 

While the system is currently healthy (battery reaching Float daily), there was a **concerning deep discharge event** within the last 30 days. Furthermore, this device exhibits the "Zero Yield" anomaly, reporting 0.0 kWh for daily and total yields.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 279
*   **Load Power:** Min 5.30 W | Max 10.61 W | **Avg 7.64 W**
*   **Battery Voltage:** Min 13.24 V | **Max 14.55 V**
*   **Max Daily Yield:** 0.0 kWh

### B. Last 7 Days
*   **Data Points:** 1,973
*   **Load Power:** Min 5.30 W | Max 10.62 W | **Avg 7.45 W**
*   **Battery Voltage:** Min 13.22 V | **Max 14.97 V**
*   **Max Daily Yield:** 0.0 kWh

### C. Last 30 Days
*   **Data Points:** 8,011
*   **Load Power:** Min 3.83 W | Max 10.63 W | **Avg 7.34 W**
*   **Battery Voltage:** **Min 11.21 V** | Max 14.97 V
*   **Max Daily Yield:** 0.0 kWh

---

## 3. Engineering Analysis & Insights

### 1. The "Zero Yield" Anomaly (Firmware/Hardware Quirk)
Like IQW-9011, this unit reports exactly `0.0 kWh` daily yield and `0.0 kWh` total yield, despite the battery being consistently charged to 14.9V. 
*   **Context:** The DynamoDB payload confirms this device runs a V2.x firmware variant. Since `total_yield_kwh` and `today_yield_kwh` are actively being sent as `0.0`, it is highly probable that the specific Victron MPPT (HQ244397FGJ) has frozen or disabled its internal `H19`/`H20` registers, causing the VE.DIRECT output to be zero.

### 2. Historical Red-Line Event (11.21 V)
The 30-day minimum voltage of **11.21 V** is a critical finding. 
*   **Assessment:** For a LiFePO4 battery, 11.2V represents a **~95% depth of discharge**, very close to the Low Voltage Disconnect (LVD) cutoff. 
*   **Current State:** The system is currently at 13.26V (nighttime) and 14.5V (daytime), meaning it has fully recovered. However, this event indicates that during a period of bad weather or solar obstruction in the last 30 days, the battery was almost completely exhausted.

### 3. Load Consistency
The load is rock-steady at ~7.5 W. 
*   This draw is perfectly aligned with a RUT241 + ESP32 + 1 highly efficient Camera configuration.
*   The tight range (5.3W to 10.6W) suggests no intermittent high-power loads.

---

## 4. Actionable Recommendations
1.  **Monitor Weather Resilience:** IQW-9003 is more "at risk" during prolonged dark periods. If the 11.2V event repeats, operations should consider adding a second solar panel or upgrading the battery capacity.
2.  **No Immediate On-Site Action Required:** The system is currently in a state of full recovery.
3.  **Firmware Alignment:** While running a V2.x variant, it should be included in the next fleet-wide OTA rollout to synchronize with the official **V2.2.3.18** release, ensuring uniform handling of the Offline Daily Ledger.
