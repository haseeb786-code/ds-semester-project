# Verification and robustness

Original run.py rerun from uploaded archive; all ten holdout metric rows reproduced. Included author DOCX confirms AQ-10 Adult, 704 records, 21 attributes, missing values, Fadi Fayez Thabtah. Five-fold StratifiedGroupKFold, seed 42, separate groups by experiment, preprocessing inside each fit. 50 additional fits completed.

| Experiment | Model | Mean accuracy | Mean F1 | Mean AUC | F1 SD |
|---|---|---:|---:|---:|---:|
| Questionnaire | Dummy | .732750 | 0 | .5 | 0 |
| Questionnaire | Logistic | 1 | 1 | 1 | 0 |
| Questionnaire | KNN | .936808 | .884080 | .970896 | .064016 |
| Questionnaire | Gaussian NB | .961818 | .926472 | .990999 | .032669 |
| Questionnaire | RF | .932450 | .866727 | .983872 | .042192 |
| Background | Dummy | .732744 | 0 | .5 | 0 |
| Background | Logistic | .735739 | .405306 | .754624 | .039463 |
| Background | KNN | .691718 | .311729 | .664362 | .046558 |
| Background | Gaussian NB | .317214 | .420750 | .515673 | .016828 |
| Background | RF | .731306 | .404250 | .714131 | .080191 |

CV includes prior holdout fold; not external validation. Different experiment partitions are not paired. No clinical diagnosis claim. Final portable notebook, report and demo remain pending. Instructor requirements reviewed against original guidelines; individual exception reported approved by student.
