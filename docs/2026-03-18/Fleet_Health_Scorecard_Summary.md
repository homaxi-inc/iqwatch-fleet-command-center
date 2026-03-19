# IQCloud Fleet Phase 1: Global Health Scorecard
**Date:** March 18, 2026

The following scorecard provides a macroscopic overview of the 26 primary IQWatch nodes audited during the Phase 1 fleet review. The health scores reflect a combination of 30-day battery resilience, real-time telemetry uptime, and physical hardware/wiring integrity.

### Health Grade Legend:
*   🟢 **A (Gold Standard)**: 100% Uptime, battery reaches >14.2V (Float) daily, minimum voltage >12.8V. High autonomy margin.
*   🟡 **B (Yellow Alert)**: Currently online and recovered, but suffered a severe deep discharge (<11.5V) in the last 30 days due to weather.
*   🟠 **C (Orange Alert)**: Online but chronically undercharging (voltage maxes out <14.0V) and hovering near LVD thresholds.
*   🔴 **F (Fatal / Blackout)**: Offline due to catastrophic energy collapse (<11.1V LVD), physical network failure, or confirmed hardware damage (bypassed MPPT).

---

| Site ID | Location | MPPT Serial | Firmware | 30d Min (V) | Daily Peak (V) | Avg Load | Health Score | Audit Notes & Insights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [**IQW-9029**](../2026-03-18_IQW-9029_Health_Audit/) | Dallas, TX | HQ2407MZ9G3 | V1.0 | 13.03 V | 15.70 V | 14.5 W | 🟢 **A+** | Perfect health. Fully active site, high solar yield. |
| [**IQW-9026**](../2026-03-18_IQW-9026_Health_Audit/) | Dallas, TX | HQ2407X3TNJ | V1.0 | 12.86 V | 14.71 V | 12.8 W | 🟢 **A+** | Textbook stability. Huge energy buffer. |
| [**IQW-9030**](../2026-03-18_IQW-9030_Health_Audit/) | Dallas, TX | HQ2407QFKD4 | V1.0 | 13.04 V | 15.00 V | 13.5 W | 🟢 **A+** | Perfect health. Dallas standard configuration. |
| [**IQW-9028**](../2026-03-18_IQW-9028_Health_Audit/) | Dallas, TX | HQ2407GZQN7 | V1.0 | 13.03 V | 14.69 V | 13.0 W | 🟢 **A+** | Perfect health. Consistent 14.5V+ charging. |
| [**IQW-9036**](../2026-03-18_IQW-9036_Health_Audit/) | Mesa, AZ | HQ2513VYPQX | V1.0 | 13.00 V | 15.57 V | 10.5 W | 🟢 **A+** | Exceptional performance in high-sunbelt region. |
| [**IQW-9015**](../2026-03-18_IQW-9015_Health_Audit/) | Marina Resort, AZ | HQ2304VTJEF | V1.0 | 13.21 V | 14.57 V | 7.5 W | 🟢 **A+** | Extreme stability. Perfect 180Wh/day load balancing. |
| [**IQW-9041**](../2026-03-18_IQW-9041_Health_Audit/) | Los Angeles, CA | HQ2513A69PJ | V1.0 | 13.23 V | 13.94 V | 12.2 W | 🟢 **A+** | 120Ah battery over-provisioned. Super-redundant. |
| [**IQW-9004**](../2026-03-18_IQW-9004_Health_Audit/) | Midland, TX | HQ2443XPTQY | V1.0 | 13.16 V | 14.49 V | 12.5 W | 🟢 **A+** | Flawless 30-day run. High battery safety margin. |
| [**IQW-9018**](../2026-03-18_IQW-9018_Health_Audit/) | Junction City, OR | HQ2443N7YFK | V1.0 | 13.22 V | 14.68 V | 6.0 W | 🟢 **A** | Highly efficient. Very low DoD. |
| [**IQW-9017**](../2026-03-18_IQW-9017_Health_Audit/) | N. Hollywood, CA | HQ2407967KM | V1.0 | 13.25 V | 14.96 V | 5.5 W | 🟢 **A** | Minimal load. Huge charging headroom. |
| [**IQW-9023**](../2026-03-18_IQW-9023_Health_Audit/) | Myrtle Beach, SC | HQ24074ZGEW | V1.0 | 13.23 V | 14.68 V | 8.0 W | 🟢 **A** | Robust load sizing. Solid 14.5V+ cycles. |
| [**IQW-9008**](../2026-03-18_IQW-9008_Health_Audit/) | Boise, ID | HQ2443C437V | V1.0 | 13.24 V | 14.89 V | 4.0 W | 🟢 **A-** | Ultra-low power node. No cameras active? |
| [**IQW-9011**](../2026-03-18_IQW-9011_Health_Audit/) | Rexburg, ID | HQ2443YUMQ2 | V1.0 | 13.06 V | 14.91 V | 8.0 W | 🟢 **A-** | Perfect health, but MPPT suffers from "Zero Yield" bug. |
| [**IQW-9003**](../2026-03-18_IQW-9003_Health_Audit/) | Rexburg, ID | HQ244397FGJ | V1.0 | **11.21 V** | 14.97 V | 7.5 W | 🟡 **B** | Recovered, but survived a near-fatal winter shading event. |
| [**IQW-9019**](../2026-03-18_IQW-9019_Health_Audit/) | Baton Rouge, LA | HQ2407FFZ2C | V1.0 | **10.78 V** | 14.70 V | 5.5 W | 🟡 **B** | Recovered, but hit 0% SOC recently. Monitor closely. |
| [**IQW-9022**](../2026-03-18_IQW-9022_Health_Audit/) | Rexburg, ID | HQ24436N3NX | V1.0 | **11.07 V** | 14.72 V | 10.5 W | 🟡 **B** | Recovered, but thin autonomy margins for Idaho winter. |
| [**IQW-9024**](../2026-03-18_IQW-9024_Health_Audit/) | Alpine, UT | HQ2443CT74K | V1.0 | **10.84 V** | 14.69 V | 10.9 W | 🟡 **B** | Recovered from 10.8V snow-cover event. High winter risk. |
| [**IQW-9027**](../2026-03-18_IQW-9027_Health_Audit/) | Dallas, TX | HQ2407T3NQV | V1.0 | **10.90 V** | 14.73 V | 12.5 W | 🟡 **B** | Recovered, but suffered localized shading (parked truck?). |
| [**IQW-9021**](../2026-03-18_IQW-9021_Health_Audit/) | Rexburg, ID | HQ2407WM7RY | V1.0 | **11.17 V** | **13.73 V** | 9.5 W | 🟠 **C** | Chronic undercharge. Never reaches 14V. Imminent failure risk. |
| [**IQW-9002**](../2026-03-18_IQW-9002_Health_Audit/) | Rexburg, ID | HQ2443NK3YX | V1.0 | **11.30 V** | **14.01 V** | 7.0 W | 🟠 **C** | Struggling to charge in last 24h. High risk of LVD blackout. |
| [**IQW-9014**](../2026-03-18_IQW-9014_Health_Audit/) | Reno, NV | HQ2304XJ4GA | V1.0 | **10.78 V** | **13.23 V** | 8.5 W | 🔴 **F** | **OFFLINE.** Dead battery (10.78V) due to severe snow cover. |
| [**IQW-9020**](../2026-03-18_IQW-9020_Health_Audit/) | Boise, ID | HQ2407H9AND | V1.0 | **10.85 V** | **13.51 V** | 8.0 W | 🔴 **F** | **OFFLINE.** System died in last 24h. Thick snow suspected. |
| [**IQW-9013**](../2026-03-18_IQW-9013_Health_Audit/) | Rexburg, ID | HQ2443CDXYV | V1.0 | **11.16 V** | **13.62 V** | 9.0 W | 🔴 **F** | **OFFLINE.** Trapped in LVD blackout loop. Snow clearance needed. |
| [**IQW-9010**](../2026-03-18_IQW-9010_Health_Audit/) | Rexburg, ID | HQ2443D4GCX | V1.0 | 13.01 V | 15.01 V | 7.4 W | 🔴 **F** | **OFFLINE.** Network failure. Dead for 11 days (voltage was 13.2V). |
| [**IQW-9025**](../2026-03-18_IQW-9025_Health_Audit/) | Bend, OR | HQ2443MRXWF | V1.0 | N/A | N/A | 8.0 W | 🔴 **F** | **OFFLINE.** Telemetry blackout for >6 months. |
| [**IQW-9007**](../2026-03-18_IQW-9007_Health_Audit/) | El Monte, CA | HQ2218U9W4A | V1.0 | **9.21 V** | **13.61 V** | **0.0 W** | 🔴 **F** | **CRITICAL WIRING ERROR.** Loads bypass MPPT. Battery destroyed. |

---
*Note: All "Zero Yield" bugs observed are hardware/firmware quirks of specific Victron MPPT batches and do not affect physical system energy flow.*
