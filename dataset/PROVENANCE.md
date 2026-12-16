# Dataset provenance

Selected: Autism Screening Adult, Fadi Thabtah (2017), UCI Machine Learning Repository. DOI: 10.24432/C5F019. License: CC BY 4.0.

Source: https://archive.ics.uci.edu/dataset/426/autism+screening+adult

UCI reports 704 records, 20 predictors and one binary target. Missing values are reported in age, ethnicity and relation. Published class counts: 515 negative and 189 positive (https://doi.org/10.1177/1460458218824711). These are source-reported, not locally measured.

Adult AQ-10 screening data, not toddler M-CHAT or confirmed clinical diagnosis. Adult population differs from pediatric FYP focus. Do not pool age-specific instruments.

Audit plan: download original archive, record checksum, inspect schema and missing markers, check duplicates and conflicting labels, compare item sums with result and target, investigate threshold and anomalies. Exclude result from ML predictors; compare questionnaire-only and background-only experiments. Questionnaire-only performance measures screening-label reproduction, not diagnostic validity. Group identical predictor rows across splits where feasible. No raw-file audit or execution completed yet.
