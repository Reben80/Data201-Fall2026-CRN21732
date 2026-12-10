# Final Project: Models in Practice

**DATA 201: Statistical Methods in Data Science**

**Course grade weight: 20%.** The project is graded out of 100 points using the rubric below.

Choose a real dataset, predict an outcome, compare models fairly, and explain your findings to a general audience.

**Choose one model path: neural network, decision tree, or random forest.** You do not have to fit all three. Every path uses the same evaluation standards and grading rubric.

[Download the complete project PDF](Final_Project_Model_Options.pdf) · [Week 15 presentation checklist](../week-15/)

## Presentation and deadlines

- **Slides due:** Wednesday, December 16, 2026, by **11:59 PM ET**.
- **Presentations:** Thursday, December 17, 2026, **6:00–9:00 PM ET**, via **Microsoft Teams**.
- **Each student:** **5–6 minutes**, with **4 slides maximum**. You will be stopped at 6 minutes.
- **Final project due:** Week 15, December 17. Check Blackboard for the final-project cutoff time and repository-link submission location.

## 1. Find and introduce your dataset

- Use a reputable public source, such as the UCI Machine Learning Repository, Data.gov, or a government or university site. **Kaggle is not permitted.** Include a direct link to the original source.
- Use **at least 1,000 observations and 4 predictors**. Choose classification (a category) or regression (a number).
- Use **tabular data only**: no image or text inputs, and no project primarily about time-series forecasting.
- Describe what each row represents, the prediction question, the predictors, and why the problem matters.
- Report rows, columns, features, target, and missing values. Explain removed rows or columns. For classification, show class counts and discuss imbalance.

## 2. Prepare the data without leakage

Separate predictors `X` from target `y`. Use a fixed **60% training / 20% validation / 20% test** split with `random_state=0`:

1. Reserve 20% of all observations for the test set.
2. Take 25% of the remaining observations for validation. This produces 60% training, 20% validation, and 20% test overall.
3. For classification, stratify both split steps to maintain similar class proportions.

Fit missing-value handling and categorical encoding on training data only, then apply the fitted steps to validation and test data. Keep the target and information unavailable at prediction time out of `X`.

Use `StandardScaler` for logistic regression and neural networks, fitting it on training data only. Decision trees and random forests do not require scaling. Apply the same fitted preprocessing to every split used by a model.

Explain the roles: **training changes the model; validation chooses settings; test evaluates the finished choice**. Explain what data leakage is.

## 3. Fit a baseline and complete one model path

**Common baseline:** `LogisticRegression` for classification, or `LinearRegression` for regression. Use the same target, predictors, and data splits as the chosen model. Report baseline training and validation performance.

Before tuning, choose and justify a primary metric: accuracy or recall for classification, or RMSE for regression. Select all candidate settings using validation performance, never test performance.

### Path A: Neural network

Fit `MLPClassifier` or `MLPRegressor` with one hidden layer, `activation="relu"`, `solver="adam"`, and `random_state=0`. Allow enough iterations for learning and discuss convergence warnings.

- **Investigation 1:** at least four hidden-layer sizes, such as **1, 5, 20, 50**.
- **Investigation 2:** at least four initial learning rates, such as **0.0001, 0.001, 0.01, 0.1**. Plot training loss curves.
- Count the final model's weights and biases using `coefs_` and `intercepts_`. Explain what the investigations taught you.

### Path B: Decision tree

Fit `DecisionTreeClassifier` or `DecisionTreeRegressor` with `random_state=0`.

- **Investigation 1:** at least four `max_depth` settings, such as **2, 4, 8, None**. `None` means no explicit depth limit.
- **Investigation 2:** at least four `min_samples_leaf` settings, such as **1, 5, 10, 20**.
- Show a readable tree plot limited to the top three levels. Explain one split, and report the fitted depth and number of leaves.

### Path C: Random forest

Fit `RandomForestClassifier` or `RandomForestRegressor` with `random_state=0`.

- **Investigation 1:** at least four `n_estimators` settings, such as **50, 100, 200, 400**.
- **Investigation 2:** at least four `max_depth` settings, such as **3, 6, 12, None**.
- Show a labeled feature-importance plot and discuss at least two predictors. Importance describes model behavior; it does not establish causation.

### Evidence required for every path

Vary one setting at a time while holding other settings fixed. Select the first setting using validation data, then hold it fixed while investigating the second. Show training and validation results in a table or graph for **each investigation**, and explain your final settings.

A two-dimensional decision-boundary plot is **optional**, not required.

## 4. Evaluate the finished models

After choosing settings, fit the final model on the training set and compare it with the baseline using the **same untouched test observations**. Do not change settings after seeing test results. Clearly label training, validation, and test results.

- **Classification:** report test **accuracy and recall** for both models, plus a labeled confusion matrix for the final chosen model. State the positive class for binary tasks. For multiclass tasks, use **macro recall** (average recall across classes) and explain it.
- **Regression:** report test **RMSE**, in the target's units, for both models. Include a predicted-versus-actual or residual plot for the final chosen model. Lower RMSE is better.
- Include a final comparison table naming both models, final settings, and test metrics. Summarize the training and validation evidence behind your choice.

Explain in 2–3 sentences whether the chosen model improved on the baseline and whether the difference matters in practice. A more complex model does not have to win for the project to succeed.

Discuss costly mistakes: false positives versus false negatives for binary classification; an important class confusion for multiclass classification; or costly prediction errors for regression.

## 5. Interpret and submit

Write a **6–8 sentence conclusion** addressing:

- What did you predict, and why does it matter?
- Which model would you use, and what evidence supports it?
- What did both tuning investigations teach you?
- What is one limitation, and what further data or information would you need before real-world use?

Submit a separate GitHub repository, such as `Data201-Final-Project`, containing:

- A completed notebook with code, saved outputs, readable graphs, and written answers. It should run in order.
- The dataset CSV, a direct source link, and an explanation of cleaning.
- A `README.md` with the project title, prediction question, source, data description, chosen model path, main finding, and final comparison table.

Check that notebook and README results agree and identify which settings were chosen using validation data. The [GitHub repository setup guide](../Github%20Project%20Repo.pdf) can help with organization; use this page and the current project PDF for the final-project requirements.

## 6. Present in four slides

1. **The problem:** prediction question, users, importance, and the cost of mistakes.
2. **The data:** source, size, predictors, and one meaningful visualization.
3. **The results:** baseline versus chosen model, with one graph supporting the main result.
4. **The decision:** model choice, tuning lesson, limitation, and what is needed before real-world use.

Use plain language. Define technical terms. **No code and no screenshots of output on slides.** Use clean graphs and tables, practice with a timer, and be ready for one or two questions.

## Grading: 100 points

- **50:** implementation and tuning — data preparation, baseline, chosen model, and both investigations.
- **25:** results and interpretation — fair evaluation, meaningful comparison, and a justified conclusion.
- **10:** GitHub repository and documentation.
- **15:** Microsoft Teams presentation.

The same rubric applies to all three paths. Code alone does not earn full credit; interpret the results.

---

[Course schedule](../README.md) · [Week 14 lecture and guided lab](../week-14/) · [Week 15 checklist](../week-15/)
