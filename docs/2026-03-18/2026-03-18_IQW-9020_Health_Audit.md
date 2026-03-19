# Field Health Audit Report: IQW-9020 (Boise, ID)
**Date:** 2026-03-18  
**System ID:** IQW-9020  
**MPPT Serial:** HQ2407H9AND  
**ESP32 MAC Address:** 3C:8A:1F:5E:17:0C  
**Firmware Version:** V2.x Architecture (Confirmed via `is_reconciliation` and `reporting_mode` fields)

---

## 1. Executive Summary
IQW-9020 (Boise, ID) is **ONLINE but in a CRITICAL / DEGRADED state (P0 Alert)**. 
Although the system is successfully transmitting telemetry and the average load (~8 W) is very healthy, the battery subsystem is failing to recharge. The battery voltage has not exceeded 13.51 V in the last 30 days, indicating chronic undercharging. Furthermore, the system has suffered a **catastrophic deep discharge event (10.85 V)** within the last 24 hours, meaning the battery was completely dead and the system likely experienced an intermittent blackout.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 256 (Missing ~32 points, indicating offline periods)
*   **Load Power:** Min 6.00 W | Max 9.30 W | **Avg 7.79 W**
*   **Battery Voltage:** **Min 10.85 V (CRITICAL)** | **Max 13.29 V (CRITICAL: No Charge)**
*   **Max Daily Yield:** 0.30 kWh (300 Wh)

### B. Last 7 Days
*   **Data Points:** 1,677 (Missing data points indicating instability)
*   **Load Power:** Min 6.00 W | Max 10.62 W | **Avg 8.11 W**
*   **Battery Voltage:** Min 10.85 V | Max 13.29 V
*   **Max Daily Yield:** 0.30 kWh

### C. Last 30 Days
*   **Data Points:** 5,920 (Low reporting rate, average ~197 points/day instead of 288)
*   **Load Power:** Min 5.60 W | Max 10.71 W | **Avg 7.95 W**
*   **Battery Voltage:** Min 10.85 V | **Max 13.51 V (Failed to reach Float for 30 days)**
*   **Max Daily Yield:** 0.30 kWh

---

## 3. Engineering Analysis & Insights

### 1. Chronic Undercharging & Imminent Failure
The absolute maximum voltage recorded over the past 30 days is **13.51 V**, and in the last 7 days, it only reached **13.29 V**. 
*   **Analysis:** A healthy 12V LiFePO4 charging cycle MUST reach >14.2V. The fact that the battery voltage peaks at 13.29V means it is never reaching a full charge. The battery is slowly bleeding to death.
*   **Diagnosis:** The reported daily yield of 0.30 kWh is insufficient to cover the 24-hour continuous load of ~8 W (which requires ~192 Wh/day) while also recovering a depleted battery. This strongly points to severe shading (e.g., heavy snow cover typical for Boise, ID) or a degraded solar panel.

### 2. Catastrophic Discharge Event (10.85 V)
The battery voltage plummeted to **10.85 V** within the last 24 hours.
*   **Assessment:** 10.85 V is the absolute "dead" voltage for a LiFePO4 battery, triggering the Low Voltage Disconnect (LVD) and physically cutting power to the router and ESP32.
*   **Impact:** This explains the missing data points (only 256 points in 24h instead of 288). The system physically died and only woke back up when the sun came out enough to push the voltage slightly above the wake-up threshold.

### 3. Load Profile
The average load of **~8.0 W** is completely normal and healthy for the hardware. The issue is purely on the generation/storage side, not an abnormal power draw.

---

## 4. Actionable Recommendations (Immediate Action Required)
1.  **Site Risk Level: RED (Actively Failing).**
2.  **Immediate Field Dispatch:**
    *   **Snow/Obstruction Clearance:** Given the location (Boise, ID), the most likely culprit is thick snow or ice covering the solar panels. A technician must immediately clear the panels.
    *   **Battery Health Check:** Because the battery hit 10.85V, the cells may have sustained permanent capacity loss. The technician should evaluate the battery's ability to hold a charge once the panels are cleared.
3.  **Firmware:** While the ESP32 is running V2.x, software cannot fix this physical energy deficit. The Offline Daily Ledger (if enabled in this V2.x branch) will be critical to retrieve the lost data points during the blackout periods once the network stabilizes.
