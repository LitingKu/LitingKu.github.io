---
title: "Deep Learning vs. Machine Learning on Patient-Tracked Data: TabNet and Random Forest"
excerpt: "Course project (Deep Learning in Biomedical Informatics, UTHealth Houston). Predicting treatments and conditions from symptoms logged by patients with autoimmune and invisible illnesses, comparing a deep learning model for tabular data (TabNet) with a random forest.<br/><img src='/images/projects/flaredown-thumb.jpg'>"
collection: portfolio
kind: project
permalink: /projects/tabnet-vs-random-forest/
---

<a href="https://github.com/LitingKu/BMI-6334-Deep-Learning-in-Biomedical-Informatics-BMI6334_FA24-/tree/main/Final_Project" target="_blank">Code on GitHub</a> · <a href="/files/Flaredown_TabNet_RF_report.pdf" target="_blank">Report (PDF)</a>

*Course project, BMI 6334 Deep Learning in Biomedical Informatics, UTHealth Houston, Fall 2024.*

## Question

People with autoimmune and "invisible" illnesses, such as fibromyalgia, lupus and rheumatoid arthritis, live with symptoms that flare up unpredictably, and treatment is usually adjusted only after things get worse. This project asked whether the symptoms patients log in a tracking app carry enough signal to predict:

1. **which treatment** a patient uses, from their symptoms and conditions, and
2. **which condition** a patient has, from their symptoms alone.

It also asked a methods question: on this kind of tabular health data, does a **deep learning model built for tables (TabNet)** beat a **classic machine learning model (random forest)**?

## Data

- **Source:** the Flaredown Autoimmune Symptom Tracker dataset (Kaggle), with more than 350,000 check-ins from more than 16,000 patients. Each check-in records symptoms, conditions, treatments and possible triggers such as weather and food.
- **Analysis cohort:** users in the United States (most of the app's users) aged 18–60, who logged symptoms, conditions and treatments.
- **Features:** the 100 most frequent symptoms, conditions and treatments, one-hot encoded.
- **Split:** 70% training, 15% validation and 15% test, stratified to handle class imbalance.

<img src="/images/projects/flaredown-dataset.jpg" alt="Flaredown dataset overview: users by country, and the most common conditions, symptoms and treatments">
<span style="font-size:0.85em;color:#7a7a7a;">Dataset overview: (a) users by country in North America, and the most frequently logged (b) conditions, (c) symptoms and (d) treatments.</span>

## Models

- **TabNet:** a deep learning model for tabular data. It works through a series of decision steps, and at each step an attention mechanism picks out a small set of features to use. That makes the model's reasoning easier to inspect than a typical neural network's. I tuned its hyperparameters (batch size, decision-layer width, number of decision steps, sparsity settings and learning rate) with **Optuna** over 50 trials.
- **Random forest:** an ensemble of 100 decision trees, used as the machine learning baseline. Feature importance came from the decrease in Gini impurity.

Both models used exactly the same features and data splits, so the comparison is direct.

## Results

| Task | TabNet (validation / test accuracy) | Random forest (validation / test accuracy) |
|---|---|---|
| Treatment from symptoms and conditions | 86.5% / 86.0% | **88.3% / 88.0%** |
| Condition from symptoms | 88.1% / 88.2% | **89.1% / 89.2%** |

- **The random forest slightly outperformed TabNet on both tasks**, by about 1–2 percentage points. This matches a common finding that tree ensembles remain very strong on tabular data, even against deep models designed for it.
- **TabNet still separated classes well:** its one-vs-rest ROC curves reached AUCs of about 0.99 for treatments such as acetaminophen, and 0.98 for adult ADHD and 0.97 for acne in condition prediction.
- **Tuning mattered for TabNet:** batch size was the most influential hyperparameter in both tasks. The next most important was the decision-layer width for treatment prediction and the number of decision steps for condition prediction.
- **The top predictors** in the random forest were headache, fatigue and joint pain, along with anxiety for treatment prediction.

<img src="/images/projects/flaredown-tabnet-training.jpg" alt="TabNet training loss, training and validation accuracy, and multi-class ROC curves for treatment prediction">
<span style="font-size:0.85em;color:#7a7a7a;">TabNet for treatment prediction: loss curve, training and validation accuracy, and one-vs-rest ROC curves for selected treatments.</span>

## Limitations and what I would try next

- **Class imbalance:** some symptoms, conditions and treatments are rare, which makes them harder to predict. Accuracy also hides how the model does on rare classes, so per-class metrics would give a fuller picture.
- **Time:** patients check in at irregular intervals. I also tried an LSTM to model the sequence of check-ins, but it did not work well with the data available. Better handling of irregular time series could make *forecasting* future treatments realistic.
- **Self-reported data:** patients log symptoms in different ways and with different accuracy, which can bias the results.
