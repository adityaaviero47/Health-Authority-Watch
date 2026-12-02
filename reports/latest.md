# Health Authority Watch: run 2026-12-02T12:37Z

Classifier: `rules` · items tracked: 278

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.4 | OK |
| fda_medwatch | US FDA | 0 | 0.2 | FAIL (collect failed: https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/medwatch/rss.xml: HTTP 404; only 0 items (min 5)) x1 |
| mhra_govuk | UK MHRA | 50 | 0.2 | OK |
| aemps_es | Spain AEMPS | 30 | 1.0 | OK |
| cdsco_notices | India CDSCO | 0 | 62.5 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x26 |

## New and revised (6)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | new | UK MHRA | [Field Safety Notices: 23 to 27 November 2026](https://www.gov.uk/drug-device-alerts/field-safety-notices-23-to-27-november-2026) | keyword rule |
| 2 | medium | revised | UK MHRA | [COVID-19 test validation approved products](https://www.gov.uk/government/publications/covid-19-test-validation-approved-products) | keyword rule |
| 2 | medium | new | UK MHRA | [Are you accidentally doubling up on your cold and flu medicines?](https://www.gov.uk/government/news/are-you-accidentally-doubling-up-on-your-cold-and-flu-medicines) | keyword rule |
| 2 | medium | revised | UK MHRA | [Orphan registered medicinal products](https://www.gov.uk/government/publications/orphan-registered-medicinal-products) | keyword rule |
| 2 | medium | revised | UK MHRA | [Conferences and events](https://www.gov.uk/government/collections/mhra-conferences-and-events) | keyword rule |
| 2 | medium | revised | Spain AEMPS | [Boletín sobre Seguridad de Medicamentos de Uso Humano. Octubre de 2026](https://www.aemps.gob.es/informa/boletin-sobre-seguridad-de-medicamentos-de-uso-humano-octubre-de-2026/) | keyword rule |
