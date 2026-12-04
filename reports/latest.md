# Health Authority Watch: run 2026-12-04T22:08Z

Classifier: `rules` · items tracked: 295

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.4 | OK |
| fda_medwatch | US FDA | 0 | 0.1 | FAIL (collect failed: https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/medwatch/rss.xml: HTTP 404; only 0 items (min 5)) x1 |
| mhra_govuk | UK MHRA | 50 | 0.2 | OK |
| aemps_es | Spain AEMPS | 30 | 0.9 | OK |
| cdsco_notices | India CDSCO | 0 | 63.7 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x29 |

## New and revised (5)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | revised | UK MHRA | [Parallel import licences granted in 2026](https://www.gov.uk/government/publications/parallel-import-licences-granted-in-2026) | keyword rule |
| 2 | medium | revised | UK MHRA | [Marketing authorisations granted in 2026](https://www.gov.uk/government/publications/marketing-authorisations-granted-in-2026) | keyword rule |
| 2 | medium | new | UK MHRA | [MHRA investigation helps bring former councillor to justice over fraudulent Covid-19 testing lab](https://www.gov.uk/government/news/mhra-investigation-helps-bring-former-councillor-to-justice-over-fraudulent-covid-19-testing-lab) | keyword rule |
| 2 | medium | revised | UK MHRA | [Advertising investigations: November 2026](https://www.gov.uk/government/publications/advertising-investigations-november-2026) | keyword rule |
| 2 | medium | new | Spain AEMPS | [Abierto el plazo de participación en las acciones conjuntas de EU4Health correspondientes a su plan de trabajo 2026](https://www.aemps.gob.es/informa/abierto-el-plazo-de-participacion-en-las-acciones-conjuntas-de-eu4health-correspondientes-a-su-plan-de-trabajo-2026/) | keyword rule |
