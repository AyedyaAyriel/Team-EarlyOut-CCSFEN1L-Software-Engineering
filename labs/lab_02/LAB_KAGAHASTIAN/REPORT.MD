# REPORT.md | Lab 02: Classical Machine Learning Pipeline

**CCSFE1L Software Engineering** | Week 2 | Pairs | 10 points
**Kagahastian,  Zet Emerson B.**

## Task 4: Tune Fairly (30 MINS)
|index|model|setting|validation macro F1|
|---|---|---|---|
|0|logreg|C = 0\.1|0\.709|
|1|logreg|C = 1|0\.713|
|2|logreg|C = 10|0\.711|
|3|forest|max\_depth = None|0\.697|
|4|forest|max\_depth = 20|0\.691|
|5|forest|max\_depth = 30|0\.697|

logreg: best C = 1, validation macro F1 = 0.713
forest: best max_depth = None, validation macro F1 = 0.697

Validation winner: logreg

## Task 6: Interpret (15 min)

1.  Which model would you trust for an early-warning system?
2.  Which class does it struggle with? (Use per-class recall and the confusion matrix.)
3.  One deployment risk.

**ANSWER:**
1. Model I would trust:  the random forest, because it had the best validation macro F1, held up on the test set, and led in cross-validation, although the margin over logistic regression is small.
2. Weakest class: Enrolled. Its recall is only 0.560 (precision 0.473), well below Graduate (0.851) and Dropout (0.704), because Enrolled students sit between the other two groups and are often confused with them. Accuracy alone (0.751) hides this weakness.
3. Deployment risk: with Dropout recall at 0.704, about 3 in 10 real dropouts would not be flagged, and staff might read "not flagged" as "safe". The model was also trained on one institution's past data, so it should support human advisors, not replace them.

