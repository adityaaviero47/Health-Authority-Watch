# Health Authority Watch: run 2026-12-18T19:12Z

Classifier: `rules` · items tracked: 354

## Source health

| Source | Authority | Items | Time (s) | Status |
|---|---|---|---|---|
| fda_recalls | US FDA | 100 | 0.1 | OK |
| fda_medwatch | US FDA | 0 | 0.3 | FAIL (collect failed: https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/medwatch/rss.xml: HTTP 401; only 0 items (min 5)) x1 |
| mhra_govuk | UK MHRA | 50 | 0.3 | OK |
| aemps_es | Spain AEMPS | 30 | 1.3 | OK |
| cdsco_notices | India CDSCO | 0 | 60.6 | FAIL (collect failed: TimeoutError: Page.goto: Timeout 60000ms exceeded.
Call log:
  - navigating to "https://cdsco.gov.in/opencms/opencms/en/Notifications/Public-Notices/", waiting until "networkidle"
; only 0 items (min 5)) x49 |

## New and revised (5)

| Severity | Relevance | Status | Authority | Title (English) | Why |
|---|---|---|---|---|---|
| 2 | medium | new | UK MHRA | [Eat, drink and be wary: stay safe this festive season](https://www.gov.uk/government/news/eat-drink-and-be-wary-stay-safe-this-festive-season) | keyword rule |
| 2 | medium | new | Spain AEMPS | [La AEMPS informa de la implementación de la primera fase de la información eléctronica de producto (ePI) en la UE](https://www.aemps.gob.es/informa/la-aemps-informa-de-la-implementacion-de-la-primera-fase-de-la-informacion-electronica-de-producto-epi-en-la-ue/) | keyword rule |
| 2 | medium | new | Spain AEMPS | [La AEMPS actualiza la HIGEA (Herramienta de Información Farmacogenómica)](https://www.aemps.gob.es/informa/la-aemps-actualiza-la-higea-herramienta-de-informacion-farmacogenomica/) | keyword rule |
| 3 | low | new | UK MHRA | [National Patient Safety Alert: Class 1 Medicines Recall Notification: Recall of two batches of UNIPHYLLIN 200mg prolonged release tablets, manufactured by Ennogen IP Ltd due to faster than expected drug release, NatPSA/2026/008/MHRA](https://www.gov.uk/drug-device-alerts/national-patient-safety-alert-class-1-medicines-recall-recall-of-two-batches-of-uniphyllin-200mg-prolonged-release-tablets-manufactured-by-ennogen-ip-ltd-due-to-faster-than-expected-drug-release-natpsa-slash-2026-slash-008-slash-m) | keyword rule |
| 3 | low | new | UK MHRA | [Two batches of asthma medicine, Uniphyllin 200 mg recalled as a precaution](https://www.gov.uk/government/news/two-batches-of-asthma-medicine-uniphyllin-200-mg-recalled-as-a-precaution) | keyword rule |
