# Health Authority Watch: run 2027-01-01T10:05Z

Classifier: `rules` · items tracked: 420

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.2 | OK |
| fda_medwatch | US FDA | 20 | 0.1 | OK |
| mhra_govuk | UK MHRA | 50 | 0.2 | OK |
| aemps_es | Spain AEMPS | 30 | 1.3 | OK |
| cdsco_notices | India CDSCO | 0 | 60.7 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x76 |

## New and revised (1)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | new | Spain AEMPS | [XVIII Jornadas de Inspección Farmacéutica](https://www.aemps.gob.es/la-aemps/xviii-jornadas-de-inspeccion-farmaceutica/) | keyword rule |
