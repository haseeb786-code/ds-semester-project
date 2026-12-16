# Executed initial dataset audit

Input: user-uploaded UCI archive autism+screening+adult.zip. SHA-256: c57b29866c9715ff49ff4cce52228e6c460bdce3f615000c33b4d53df99d6d09.

Python scipy.io.arff and pandas successfully loaded Autism-Adult-Data.arff: 704 rows, 21 columns. Archive also contains dataset description DOCX. Missing markers '?' normalized to NaN. Missing: age 2, ethnicity 95, relation 95; all other columns 0. Exact duplicates: 5. Target NO 515, YES 189. Age range 17–383; investigate invalid ages and population eligibility.

| Score | NO | YES |
|---|---:|---:|
|0|14|0|
|1|33|0|
|2|74|0|
|3|110|0|
|4|131|0|
|5|83|0|
|6|70|0|
|7|0|57|
|8|0|55|
|9|0|47|
|10|0|30|

All 704 item sums match recorded result. Target equals score >= 7 on every record. This is deterministic screening-label circularity, not evidence of clinical diagnosis. Exclude result from learned models and distinguish questionnaire reproduction from background-only prediction. No model trained yet. Raw archive identity against remote checksum not independently confirmed; dataset description still to be reviewed.
