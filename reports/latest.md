# Health Authority Watch: run 2026-12-28T10:13Z

Classifier: `rules` · items tracked: 404

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.1 | OK |
| fda_medwatch | US FDA | 0 | 0.1 | FAIL (collect failed: https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/medwatch/rss.xml: HTTP 401; only 0 items (min 5)) x1 |
| mhra_govuk | UK MHRA | 50 | 0.9 | OK |
| aemps_es | Spain AEMPS | 30 | 13.9 | OK |
| cdsco_notices | India CDSCO | 0 | 60.6 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x68 |

## New and revised (1)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | new | Spain AEMPS | [La AEMPS informa de la retirada de un lote de la grúa Mobiclinic Fortuna Basic por riesgo de vuelco](https://www.aemps.gob.es/informa/la-aemps-informa-de-la-retirada-de-un-lote-de-la-grua-mobiclinic-fortuna-basic-por-riesgo-de-vuelco/) | keyword rule |
