# Health Authority Watch: run 2026-12-01T04:55Z

Classifier: `rules` · items tracked: 276

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.3 | OK |
| fda_medwatch | US FDA | 20 | 0.3 | OK |
| mhra_govuk | UK MHRA | 50 | 0.3 | OK |
| aemps_es | Spain AEMPS | 30 | 1.2 | OK |
| cdsco_notices | India CDSCO | 0 | 61.9 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x25 |

## New and revised (12)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 1 | high | new | US FDA | [Class II recall: shield labs BODY ACNE WASH (benzoyl peroxide10%), 8.5 fl oz / 250 mL bottles, Distributed by Shield Skin LLC, Miami, FL 333130 UPC 1 991284 72073 2](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0184-2027") | keyword rule |
| 1 | high | revised | US FDA | [Not Yet Classified recall: Succinylcholine Chloride 120 mg/6mL, 20 mg/mL, 10 mL syringe, Rx Only, Injection for IV use, Leesar INC 2727 Winkler Ave Fort Meyers FL 33901, NDC 6898562991](https://api.fda.gov/drug/enforcement.json?search=recall_number:"") | keyword rule |
| 1 | high | new | US FDA | [Class II recall: Cyanocobalamin Injection, USP, 1,000 mcg/mL, 1 mL in a 2mL Multiple-Dose Vial, Rx only, American Regent, Inc., Shirley, NY 11967, Pack NDC: 0517-0031-25, Vial N](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0190-2027") | keyword rule |
| 1 | high | new | US FDA | [Class II recall: foamgle Mouthwash, Super Mint (Allantoin 0.05%), 50 ml/1.69 fl. oz per bottle, Manufacturer & Distributor: KM PHARMACEUTICAL Co., Ltd., 121 Pyeongtaekhang-ro, 2](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0188-2027") | keyword rule |
| 1 | high | new | US FDA | [Class II recall: Sterile Water for Injection, USP, 2000 mL, 2L Bag, B. Braun Medical Inc., Bethlehem, PA 18018 USA, NDC 0264-7385-50.](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0191-2027") | keyword rule |
| 2 | medium | new | US FDA | [Class II recall: Dasatinib Tablets, 100 mg, 30 Tablets per bottle, Rx only, Manufactured For: Teva Pharmaceuticals, Parsippany, NJ 07054. NDC: 0480-5104-56](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0193-2027") | keyword rule |
| 2 | medium | new | US FDA | [Class II recall: Amiodarone Hydrochloride Tablets, USP, 200 mg, 60 Tablets per bottle, Rx Only, Manufactured by: UNICHEM LABORATORIES LTD., Ind. Area, Meerut Road, Ghaziabad -20](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0183-2027") | keyword rule |
| 2 | medium | new | US FDA | [Spring Wire Guide Recall: Arrow International Removes Products Containing Spring Wire Guide Components](http://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/spring-wire-guide-recall-arrow-international-removes-products-containing-spring-wire-guide) | keyword rule |
| 2 | medium | new | UK MHRA | [Opportunities for patients and the public to be involved in the work of the MHRA](https://www.gov.uk/guidance/opportunities-for-patients-and-the-public-to-be-involved-in-the-work-of-the-mhra) | keyword rule |
| 2 | medium | new | Spain AEMPS | [La AEMPS retira todas las fórmulas magistrales estériles elaboradas por una oficina de farmacia en Valencia](https://www.aemps.gob.es/informa/la-aemps-retira-todas-las-formulas-magistrales-esteriles-elaboradas-por-una-oficina-de-farmacia-en-valencia/) | keyword rule |
| 3 | low | new | US FDA | [Class II recall: Sumatriptan and Naproxen Sodium Tablets, 85mg/500mg, 9-count bottle, Rx only, Northstar Healthcase Holdings Ltd., NDC 16714-891-01.](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0187-2027") | keyword rule |
| 3 | low | new | US FDA | [Class II recall: Sumatriptan and Naproxen Sodium Tablets, 85mg/500mg,9-count bottle, Rx only, SUN PHARMA, NDC 47335-410-22.](https://api.fda.gov/drug/enforcement.json?search=recall_number:"D-0186-2027") | keyword rule |
