# First executed evaluation

704 raw records; 5 exact duplicates removed; 18 remaining underage records excluded; 681 retained (499 NO, 182 YES). Age >120 set missing; 678 valid ages, mean 29.51, median 27, SD 9.61, range 18–64. Train-only median imputation, scaling and categorical encoding. StratifiedGroupKFold first fold, seed 42, groups based on identical predictor rows separately per experiment. No identical predictor groups overlap train/test. Separate test splits are not paired.

| Experiment | Model | Accuracy | Precision | Recall | F1 | ROC AUC | Confusion TN,FP,FN,TP |
|---|---|---:|---:|---:|---:|---:|---|
| Questionnaire | Dummy | .729927 | 0 | 0 | 0 | .5 | 100,0,37,0 |
| Questionnaire | Logistic | 1 | 1 | 1 | 1 | 1 | 100,0,0,37 |
| Questionnaire | KNN | .970803 | .923077 | .972973 | .947368 | .997838 | 97,3,1,36 |
| Questionnaire | Gaussian NB | .963504 | .944444 | .918919 | .931507 | .987027 | 98,2,3,34 |
| Questionnaire | RF | .934307 | .85 | .918919 | .883117 | .990946 | 94,6,3,34 |
| Background | Dummy | .735294 | 0 | 0 | 0 | .5 | 100,0,36,0 |
| Background | Logistic | .757353 | .555556 | .416667 | .476190 | .757083 | 88,12,21,15 |
| Background | KNN | .654412 | .310345 | .25 | .276923 | .622500 | 80,20,27,9 |
| Background | Gaussian NB | .308824 | .262295 | .888889 | .405063 | .494444 | 10,90,4,32 |
| Background | RF | .683824 | .347826 | .222222 | .271186 | .681250 | 85,15,28,8 |

Questionnaire train/test 544/137; background 545/136. KNN k=5; RF 200 trees. Score excluded in both. Questionnaire target is deterministic from item sum; no clinical diagnostic validity. Background results are weak. Cross-validation and final notebook still pending.
