# Health Authority Watch: run 2026-12-10T17:11Z

Classifier: `rules` · items tracked: 318

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.5 | OK |
| fda_medwatch | US FDA | 0 | 0.0 | FAIL (collect failed: https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/medwatch/rss.xml: HTTP 404; only 0 items (min 5)) x1 |
| mhra_govuk | UK MHRA | 50 | 0.5 | OK |
| aemps_es | Spain AEMPS | 30 | 1.1 | OK |
| cdsco_notices | India CDSCO | 0 | 63.5 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x38 |

## New and revised (6)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | new | UK MHRA | [MHRA approves taletrectinib (Taldroz) for the treatment of advanced lung cancer](https://www.gov.uk/government/news/mhra-approves-taletrectinib-taldroz-for-the-treatment-of-advanced-lung-cancer) | keyword rule |
| 2 | medium | revised | UK MHRA | [Clinical investigations for medical devices](https://www.gov.uk/guidance/notify-mhra-about-a-clinical-investigation-for-a-medical-device) | keyword rule |
| 2 | medium | new | UK MHRA | [MHRA Advice to parents: Do not use heated or frozen tummy belts on babies](https://www.gov.uk/government/news/mhra-advice-to-parents-do-not-use-heated-or-frozen-tummy-belts-on-babies) | keyword rule |
| 2 | medium | new | UK MHRA | [Do not use heated or frozen tummy belts for baby colic: risk of serious burns (DSI/2026/017)](https://www.gov.uk/drug-device-alerts/do-not-use-heated-or-frozen-tummy-belts-for-baby-colic-risk-of-serious-burns-dsi-slash-2026-slash-017) | keyword rule |
| 2 | medium | new | Spain AEMPS | [La AEMPS participa en la conferencia de clausura del proyecto CHESSMEN en Lisboa](https://www.aemps.gob.es/informa/la-aemps-participa-en-la-conferencia-de-clausura-del-proyecto-chessmen-en-lisboa/) | keyword rule |
| 2 | medium | new | Spain AEMPS | [El Consejo de la UE respalda el texto de compromiso para simplificar los reglamentos de productos sanitarios e impulsar la competitividad y la innovación](https://www.aemps.gob.es/informa/el-consejo-de-la-ue-respalda-el-texto-de-compromiso-para-simplificar-los-reglamentos-de-productos-sanitarios-e-impulsar-la-competitividad-y-la-innovacion/) | keyword rule |
