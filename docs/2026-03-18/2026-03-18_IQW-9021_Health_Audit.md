# Field Health Audit Report: IQW-9021 (Melaleuca)
**Date:** 2026-03-18  
**System ID:** IQW-9021  
**MPPT Serial:** HQ2407WM7RY  
**ESP32 MAC Address:** 38:18:2B:B3:98:8C  
**Firmware Version:** V1.0 (Legacy ESP32 IQEdge, inferred from payload structure)

---

## 1. Executive Summary
IQW-9021 (Melaleuca) is **ONLINE and currently stable**. The system follows the "Load Terminal Standard" with an average system draw of **~9 W - 9.6 W**. 

While the system is currently operational, the energy audit reveals that this unit is **under significant stress**. The battery voltage barely reaches the top of the charge curve, and a **critical deep discharge event** was recorded within the last 30 days. This site has thin energy margins and is at high risk during winter or overcast periods.

---

## 2. Telemetry Query Results (Timestream Analysis)

### A. Last 24 Hours
*   **Data Points:** 286 (Excellent 5-minute coverage)
*   **Load Power:** Min 7.87 W | Max 10.92 W | **Avg 9.58 W**
*   **Battery Voltage:** Min 13.11 V | **Max 13.67 V**
*   **Max Daily Yield:** 0.42 kWh (420 Wh)

### B. Last 7 Days
*   **Data Points:** 1,997
*   **Load Power:** Min 7.79 W | Max 10.94 W | **Avg 9.22 W**
*   **Battery Voltage:** Min 12.99 V | **Max 13.73 V**
*   **Max Daily Yield:** 0.45 kWh

### C. Last 30 Days
*   **Data Points:** 8,130
*   **Load Power:** Min 6.11 W | Max 10.94 W | **Avg 8.99 W**
*   **Battery Voltage:** **Min 11.17 V** | Max 13.73 V
*   **Max Daily Yield:** 0.45 kWh

---

## 3. Engineering Analysis & Insights

### 1. Insufficient Charging Headroom
A major concern is the peak battery voltage. Over the last 30 days, the battery has **never exceeded 13.73 V**.
*   **Analysis:** For a LiFePO4 battery, a full charge (Absorption/Float) typically requires reaching **14.2V - 14.6V**. 
*   **Diagnosis:** The fact that it maxes out at 13.7V suggests the solar array is struggling to keep up with the ~9.5W constant load. The battery is essentially living in the "middle" of its capacity and rarely getting a full top-off.

### 2. Historical Red-Line Event (11.17 V)
The 30-day minimum voltage of **11.17 V** is a critical survival event.
*   **Assessment:** This represents an almost **100% depth of discharge**. The system was seconds away from a total blackout/LVD cutoff.
*   **Context:** While it has recovered to ~13.2V, the consistent 0.45 kWh yield is barely enough to cover the daily ~230 Wh consumption while also trying to refill a heavily depleted battery.

### 3. Load vs. Generation Gap
*   **Daily Consumption:** ~9.5 W * 24h = **228 Wh/day**.
*   **Recent Yield:** **420 Wh/day**.
*   While the yield is technically double the load, the lack of high-voltage peaks (14V+) indicates that either the battery is very large (requiring more energy to fill) or the solar efficiency is being limited by heat or shading, preventing a proper final charge stage.

---

## 4. Actionable Recommendations
1.  **Immediate Monitoring:** IQW-9021 is a "Yellow Alert" site. It is surviving but has no safety buffer.
2.  **Hardware Optimization:**
    *   Inspect solar panels for shading or bird droppings.
    *   Verify if a higher-capacity battery or an additional panel is required to ensure it hits 14.2V+ daily.
3.  **Firmware Roadmap:** Schedule for physical USB upgrade to **V2.2.3.18** during the next site visit. The Offline Daily Ledger is essential for this site to track the exact duration of future "brown-out" events like the 11.17V incident.
