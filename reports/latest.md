# Health Authority Watch: run 2026-12-15T22:00Z

Classifier: `rules` · items tracked: 338

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.6 | OK |
| fda_medwatch | US FDA | 20 | 0.2 | OK |
| mhra_govuk | UK MHRA | 50 | 0.8 | OK |
| aemps_es | Spain AEMPS | 30 | 1.0 | OK |
| cdsco_notices | India CDSCO | 0 | 60.5 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x43 |

## New and revised (11)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 1 | high | new | US FDA | [Not Yet Classified recall: Phytonadione Injectable Emulsion, USP, 10 mg/mL, 25 x 1 Single-Dose Ampuls, Rx only, For Intramuscular, Subcutaneous or Intravenous, Distributed by: Glenmark Ph](https://api.fda.gov/drug/enforcement.json?search=recall_number:"N/A") | keyword rule |
| 2 | medium | new | US FDA | [Early Alert: Edwards Lifesciences Removes ECLIPTIS Left Atrial Appendage Exclusion System](http://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/early-alert-edwards-lifesciences-removes-ecliptis-left-atrial-appendage-exclusion-system) | keyword rule |
| 2 | medium | new | US FDA | [B. Braun Medical Inc. Issues Nationwide Recall of Certain B3 Low Volume Bloodlines Due to Potential Blood Leakage](http://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/b-braun-medical-inc-issues-nationwide-recall-certain-b3-low-volume-bloodlines-due-potential-blood) | keyword rule |
| 2 | medium | new | UK MHRA | [Field Safety Notices: 07 to 11 December 2026](https://www.gov.uk/drug-device-alerts/field-safety-notices-07-to-11-december-2026) | keyword rule |
| 2 | medium | new | UK MHRA | [Treprostinil (Atybry) approved to treat pulmonary hypertension associated with interstitial lung disease](https://www.gov.uk/government/news/treprostinil-atybry-approved-to-treat-pulmonary-hypertension-associated-with-interstitial-lung-disease) | keyword rule |
| 2 | medium | new | UK MHRA | [MHRA published its Business Plan for 2026/2027](https://www.gov.uk/government/news/mhra-published-its-business-plan-for-20262027) | keyword rule |
| 2 | medium | new | UK MHRA | [MHRA Business Plan: 2026 to 2027](https://www.gov.uk/government/publications/mhra-business-plan-2026-to-2027) | keyword rule |
| 2 | medium | new | UK MHRA | [MHRA Corporate Plan: 2023 to 2026 and Business Plan: 2025 to 2026](https://www.gov.uk/government/publications/mhra-corporate-plan-2023-to-2026) | keyword rule |
| 2 | medium | revised | UK MHRA | [Medical devices given exceptional use authorisations](https://www.gov.uk/government/publications/medical-devices-given-exceptional-use-authorisations) | keyword rule |
| 3 | low | new | US FDA | [Class II recall: Pantoprazole Sodium Delayed Release Tablets, USP, 40 mg, 1000-count bottle, Rx only, Manufactured for: XL Care Pharmaceuticals, Inc. 242 South Culver Street, Su](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0197-2027") | keyword rule |
| 3 | low | new | US FDA | [Class I recall: 10 Day Forecast, 3200mg per capsule, Dietary Supplement, packaged in cards of 1 to 2 capsules per card, sold in various box configurations, UPC 1 91645 85271 7](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0196-2027") | keyword rule |
