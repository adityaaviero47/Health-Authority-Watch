# Health Authority Watch: run 2026-12-08T03:43Z

Classifier: `rules` · items tracked: 303

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.3 | OK |
| fda_medwatch | US FDA | 20 | 0.1 | OK |
| mhra_govuk | UK MHRA | 50 | 0.3 | OK |
| aemps_es | Spain AEMPS | 30 | 1.2 | OK |
| cdsco_notices | India CDSCO | 0 | 60.5 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x35 |

## New and revised (9)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 1 | high | new | US FDA | [Class II recall: Propranolol Hydrochloride, 60 mg, Extended-Release Capsules, USP, 100-count bottles, Rx only, Manufactured by: Adare Pharmaceuticals Inc., Vandalia, OH 04377; D](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0194-2027") | keyword rule |
| 2 | medium | new | US FDA | [Positive Airway Pressure Device Correction: BMC Medical and React Health Update Firmware for Luna G3 APAP Devices](http://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/positive-airway-pressure-device-correction-bmc-medical-and-react-health-update-firmware-luna-g3-apap) | keyword rule |
| 2 | medium | revised | UK MHRA | [Suspended and revoked licences and registrations for manufacturers and wholesalers of medicines and ingredients](https://www.gov.uk/government/publications/suspended-licences-for-manufacturers-and-wholesalers-of-medicines) | keyword rule |
| 2 | medium | new | UK MHRA | [Statement on Drug Safety Update for progestogen containing medicines](https://www.gov.uk/government/news/statement-on-drug-safety-update-for-progestogen-containing-medicines) | keyword rule |
| 2 | medium | new | UK MHRA | [Progestogen containing medicines: be aware of a small increased risk of meningioma with certain products](https://www.gov.uk/drug-safety-update/progestogen-containing-medicines-be-aware-of-a-small-increased-risk-of-meningioma-with-certain-products) | keyword rule |
| 2 | medium | new | UK MHRA | [Class 4 Medicines Defect Notification: Dawa Limited, Metronidazole 200mg Tablets, EL(26)A/53](https://www.gov.uk/drug-device-alerts/class-4-medicines-defect-notification-dawa-limited-metronidazole-200mg-tablets-el-26-a-slash-53) | keyword rule |
| 3 | low | new | US FDA | [Class II recall: Oxycodone Hydrochloride Tablets, USP, 5 mg, 100 Tablets per carton (10 x 10 unit dose blister cards), Rx Only, Distributed by: American Health Packaging, Columb](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0195-2027") | keyword rule |
| 3 | low | new | US FDA | [Class I recall: Vancomycin Hydrochloride for Injection USP, 1.25 g per vial, 30 mL vials, packaged in cartons of 10 x 1.25 g Single-Dose Vials, Rx only, Manufactured in India f](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0200-2027") | keyword rule |
| 3 | low | new | US FDA | [Balloon Pump Correction: Datascope/Getinge Updates Use Instructions for Cardiosave Hybrid and Cardiosave Rescue Intra-Aortic Balloon Pump](http://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/balloon-pump-correction-datascopegetinge-updates-use-instructions-cardiosave-hybrid-and-cardiosave) | keyword rule |
