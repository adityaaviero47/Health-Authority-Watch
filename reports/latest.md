# Health Authority Watch: run 2026-12-30T09:45Z

Classifier: `rules` · items tracked: 413

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.5 | OK |
| fda_medwatch | US FDA | 20 | 0.1 | OK |
| mhra_govuk | UK MHRA | 50 | 0.6 | OK |
| aemps_es | Spain AEMPS | 30 | 1.8 | OK |
| cdsco_notices | India CDSCO | 0 | 60.5 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x72 |

## New and revised (2)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | revised | UK MHRA | [Medical devices given exceptional use authorisations](https://www.gov.uk/government/publications/medical-devices-given-exceptional-use-authorisations) | keyword rule |
| 2 | medium | new | Spain AEMPS | [La AEMPS informa del riesgo de sobrecalentamiento y lesiones cutáneas asociado al uso de determinados modelos de gafas Meta con lentes graduadas](https://www.aemps.gob.es/informa/la-aemps-informa-del-riesgo-de-sobrecalentamiento-y-lesiones-cutaneas-asociado-al-uso-de-determinados-modelos-de-gafas-meta-con-lentes-graduadas/) | keyword rule |
