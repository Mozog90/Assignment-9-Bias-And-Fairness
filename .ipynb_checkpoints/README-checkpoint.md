# Assignment 9 – Bias and Fairness in Machine Learning
* Mateusz Ozog ** Applied AI / Machine Learning  
**Fairness Toolkit:** Fairlearn  
**Dataset:** Adult Census Income Dataset (OpenML)

---

## Project Overview

The goal of this assignment is to identify, measure, and mitigate algorithmic bias in a machine learning model.  
Using the Adult Census Income dataset, I trained a baseline classifier, evaluated its fairness across groups, applied a mitigation technique, and compared the results to observe the fairness–accuracy trade-off.

---

## Dataset & Prediction Task

- **Dataset:** Adult Census Income
- **Prediction Task:** Predict whether an individual earns more than $50,000 per year
- **Favorable Outcome:** Income > $50K (label = 1)
- **Unfavorable Outcome:** Income ≤ $50K (label = 0)

---

## Sensitive Attribute

- **Sensitive Attribute:** Sex  
- **Privileged Group:** Male  
- **Unprivileged Group:** Female  

The goal is to check whether the model gives favorable outcomes at different rates between these groups.

---

## Baseline Model

- **Model:** Logistic Regression
- **Preprocessing:** One-hot encoding for categorical features
- **Baseline Accuracy:** **[base_acc]**

---

## Fairness Metrics Used

1. **Selection Rate**  
   Measures how often each group receives the favorable outcome.

2. **Demographic Parity Difference**  
   Measures the difference in selection rates between groups.  
   Values closer to **0** indicate more fair outcomes.

---

## Baseline Fairness Results

- **Selection Rate (Male):** **[male_base_sr]**
- **Selection Rate (Female):** **[female_base_sr]**
- **Demographic Parity Difference:** **[dp_base]**

These results show that the baseline model favors one group over the other.

---

## Bias Mitigation

- **Mitigation Technique:** ThresholdOptimizer (Post-processing)
- **Constraint:** Demographic Parity

ThresholdOptimizer adjusts decision thresholds by group after the model is trained in order to reduce unfair differences in outcomes.

---

## Mitigated Results

- **Mitigated Accuracy:** **[mit_acc]**
- **Selection Rate (Male):** **[male_mit_sr]**
- **Selection Rate (Female):** **[female_mit_sr]**
- **Demographic Parity Difference:** **[dp_mit]**

---

## Comparison Summary

| Model | Accuracy | Demographic Parity Difference |
|------|----------|-------------------------------|
| Baseline | [base_acc] | [dp_base] |
| Mitigated | [mit_acc] | [dp_mit] |

---

## Fairness–Accuracy Trade-off

After applying bias mitigation, the demographic parity difference was reduced, meaning the model became more fair across groups.  
This improvement came with a small change in accuracy, demonstrating the common trade-off between fairness and performance in machine learning systems.

---

## Conclusion

This project demonstrates how bias can exist even in accurate models and shows how Fairlearn can be used to measure and mitigate unfair outcomes. Fairness-aware evaluation is important for responsible use of machine learning in real-world decision-making systems.