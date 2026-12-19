# REPORT.md | Lab 02: Classical Machine Learning Pipeline

**CCSFE1L Software Engineering** | Week 2 | Pairs | 10 points **Kagahastian, Zet Emerson B.**

## Task 4: Tune Fairly (30 MINS)

|index|model|setting|validation macro F1|
|---|---|---|---|
|0|logreg|C = 0\.1|0\.709|
|1|logreg|C = 1|0\.713|
|2|logreg|C = 10|0\.711|
|3|forest|max\_depth = None|0\.697|
|4|forest|max\_depth = 20|0\.691|
|5|forest|max\_depth = 30|0\.697|
logreg: best C = 1, validation macro F1 = 0.713 forest: best max_depth = None, validation macro F1 = 0.697 Validation winner: logreg

## Task 6: Interpret (15 min)

1.  Which model would you trust for an early-warning system?
2.  Which class does it struggle with? (Use per-class recall and the confusion matrix.)
3.  One deployment risk.

**ANSWER:**

1.  I would choose the Random Forest (max_depth = 20) because it achieved the highest validation macro F1 (0.726), a test macro F1 of 0.704, and performed slightly better than Logistic Regression in 5-fold cross-validation (0.720 vs. 0.702).
2.  Weakest class: The model has the most difficulty identifying Enrolled students, with a recall of 0.560 and precision of 0.473. This is lower than Graduate (0.851 recall) and Dropout (0.704 recall), meaning Enrolled students are often misclassified.
3.  Deployment risk: With a Dropout recall of only 0.704, the model may fail to identify around 3 out of 10 actual dropouts. This could cause at-risk students to be overlooked and prevent them from receiving timely support.
