---
title: "Confusion Matrix, Precision, Recall & F1: Formulas and a Worked Example"
date: "2026-12-10"
categories: [Machine Learning, Fundamentals]
tags: [classification, confusion-matrix, accuracy, precision, recall, f1-score, metrics, cheat-sheet]
description: A reference guide for classification model evaluation—covering the confusion matrix, compact formulas, a worked defect-detection example, and common pitfalls.
math: true
mermaid: false
image:
  path: https://github.com/user-attachments/assets/b7d52b67-2a51-44fb-a689-dd13f59828be
  alt: "Confusion matrix showing TP, FP, FN and TN, titled Precision, Recall and F1"
  
---

# Classification Evaluation Metrics Cheat Sheet & Guide

Look, I can't claim you'll become an ultra pro max ML Engineer just by skimming this post—but if you open your eyes, grab a notebook, and work through the numbers yourself, these metrics may click. If you've got an exam or technical interview coming up, bookmark this page!

---

## 1. The Confusion Matrix (Predicted on Left, Actual on Top)

Before memorizing any formulas, lock in the layout of the **Confusion Matrix**. It compares what your model **predicted** against what is **actually true** in reality.

In this layout, **Predicted labels** sit on the left (rows) and **Actual labels** sit on the top (columns):

```
                    ACTUAL VALUE
               Positive (P)   Negative (N)
             ┌──────────────┬──────────────┐
  Positive   │      TP      │      FP      │  ──> Predicted Positives (P̂)
 PREDICTED   ├──────────────┼──────────────┤
  Negative   │      FN      │      TN      │  ──> Predicted Negatives (N̂)
             └──────────────┴──────────────┘
                    │              │
                    v              v
              Actual P (P)   Actual N (N)
```

| | **Actual Positive ($P$)** | **Actual Negative ($N$)** | **Row Total (Predicted)** |
| :--- | :---: | :---: | :---: |
| **Predicted Positive ($\hat{P}$)** | **True Positive ($TP$)** | **False Positive ($FP$)** *(Type I Error)* | **$\hat{P} = TP + FP$** |
| **Predicted Negative ($\hat{N}$)** | **False Negative ($FN$)** *(Type II Error)* | **True Negative ($TN$)** | **$\hat{N} = TN + FN$** |
| **Column Total (Actual)** | **$P = TP + FN$** | **$N = TN + FP$** | **Total $= P + N$** |

### Understanding the Four Outcomes

Think of a medical test where **Positive** means "has the condition" and **Negative** means "healthy":

* **True Positive ($TP$):** Model predicted **Positive**, patient **actually has** the condition. *(Correct hit)*
* **True Negative ($TN$):** Model predicted **Negative**, patient is **actually healthy**. *(Correct rejection)*
* **False Positive ($FP$) — Type I Error:** Model predicted **Positive**, patient is **actually healthy**. *(False alarm)*
* **False Negative ($FN$) — Type II Error:** Model predicted **Negative**, patient **actually has** the condition. *(Missed detection)*

### Summary Totals

* **$P$ (Actual Positives):** Total real positive cases ($TP + FN$, down the first column).
* **$N$ (Actual Negatives):** Total real negative cases ($TN + FP$, down the second column).
* **$\hat{P}$ (Predicted Positives):** Total positive alerts raised by the model ($TP + FP$, across the top row).
* **$\hat{N}$ (Predicted Negatives):** Total negative predictions made by the model ($TN + FN$, across the second row).
* **$P + N$:** Total number of samples evaluated ($TP + TN + FP + FN$).

---

## 2. Core Metrics & Compact Formulas

### A. Overall Performance: Accuracy & Error Rate

These two metrics evaluate the entire dataset ($P + N$) as a single whole.

#### 1. Accuracy
* **What it asks:** Out of *every single prediction* made, what fraction was correct?
* **Formula:**

$$
\text{Accuracy} = \frac{TP + TN}{P + N}
$$

> **Code & Plain-Text Tip:** Always wrap sums in parentheses so order of operations doesn't betray you: `(TP + TN) / (P + N)`.
{: .prompt-tip }

#### 2. Error Rate (Misclassification Rate)
* **What it asks:** Out of *every single prediction* made, what fraction was wrong?
* **Formula:**

$$
\text{Error Rate} = \frac{FP + FN}{P + N} = 1 - \text{Accuracy}
$$

---

### B. Positive Class Focus: Precision & Recall

When positive cases are rare or critical, we zoom in on how well the model handles the positive class.

#### 3. Precision (Positive Predictive Value)
* **What it asks:** When the model *claims* something is Positive (top row, $\hat{P}$), how often is it actually right?
* **Intuition:** Measures **trustworthiness of positive alerts**. High precision means very few false alarms ($FP$).
* **Formula:**

$$
\text{Precision} = \frac{TP}{TP + FP} = \frac{TP}{\hat{P}}
$$

#### 4. Recall / True Positive Rate ($\text{TPR}$) / Sensitivity
* **What it asks:** Out of *all actual Positives* in the dataset (first column, $P$), what fraction did the model successfully catch?
* **Intuition:** Measures **completeness or coverage**. High recall means very few missed detections ($FN$).
* **Formula:**

$$
\text{Recall} = \text{TPR} = \frac{TP}{P}
$$

---

### C. Negative Class & Error Rates: Specificity, FPR, and FNR

#### 5. Specificity / True Negative Rate ($\text{TNR}$)
* **What it asks:** Out of *all actual Negatives* in the dataset (second column, $N$), what fraction did the model correctly clear as Negative?
* **Intuition:** Recall, but for the Negative class.
* **Formula:**

$$
\text{Specificity} = \text{TNR} = \frac{TN}{N}
$$

#### 6. False Positive Rate ($\text{FPR}$)
* **What it asks:** Out of *all actual Negatives* ($N$), what fraction triggered a false alarm?
* **Formula:**

$$
\text{FPR} = \frac{FP}{N} = 1 - \text{Specificity}
$$

#### 7. False Negative Rate ($\text{FNR}$)
* **What it asks:** Out of *all actual Positives* ($P$), what fraction slipped past the model undetected?
* **Formula:**

$$
\text{FNR} = \frac{FN}{P} = 1 - \text{Recall}
$$

---

### D. Balancing Precision and Recall: F1 Score

#### 8. F1 Score
* **What it asks:** How do we combine Precision and Recall into one score without letting a great number hide a terrible one?
* **Intuition:** F1 is the **harmonic mean** of Precision and Recall. Unlike a regular arithmetic average, a harmonic mean drops sharply if *either* Precision or Recall is near zero.
  * *Quick sanity check:* If $\text{Precision} = 1.0$ and $\text{Recall} = 0.02$, the regular average is $0.51$, whereas $\text{F1} \approx 0.039$—accurately warning you that your model is barely catching anything.
* **Formula:**

$$
\text{F1} = 2 \cdot \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}
$$

> **Need asymmetric weighting?** Use the generalized $\text{F}_\beta$ score:  
> $$\text{F}_\beta = (1 + \beta^2) \cdot \frac{\text{Precision} \times \text{Recall}}{(\beta^2 \cdot \text{Precision}) + \text{Recall}}$$  
> Set $\beta > 1$ to favor **Recall**, or $\beta < 1$ to favor **Precision**.
{: .prompt-info }

---

## 3. Quick-Reference Cheat Sheet

| Metric | Compact Formula | Denominator Meaning | Optimize When... |
| :--- | :---: | :---: | :--- |
| **Accuracy** | $\frac{TP + TN}{P + N}$ | All samples | Classes are balanced & errors cost the same |
| **Error Rate** | $\frac{FP + FN}{P + N}$ | All samples | Tracking overall mistake rate |
| **Precision** | $\frac{TP}{TP + FP}$ | Predicted Positives ($\hat{P}$) | False alarms ($FP$) are costly (e.g., spam filters) |
| **Recall ($\text{TPR}$)** | $\frac{TP}{P}$ | Actual Positives ($P$) | Missing positives ($FN$) is dangerous (e.g., cancer screening) |
| **Specificity ($\text{TNR}$)** | $\frac{TN}{N}$ | Actual Negatives ($N$) | Correctly clearing normal cases is critical |
| **$\text{FPR}$** | $\frac{FP}{N}$ | Actual Negatives ($N$) | Limiting false alarms among negative cases |
| **$\text{FNR}$** | $\frac{FN}{P}$ | Actual Positives ($P$) | Limiting missed detections among positive cases |
| **F1 Score** | $\frac{2TP}{2TP + FP + FN}$ | Harmonic balance | Classes are imbalanced & both $FP$ and $FN$ matter |

---

## 4. Worked Example: Defective Product Detection

Suppose a factory uses a vision model to inspect **$1,000$ smartphone screens** coming off the production line:
* **Positive ($P$):** Defective screen
* **Negative ($N$):** Good screen

### Step 1: Build the Confusion Matrix

| | **Actually Defective ($P$)** | **Actually Good ($N$)** | **Row Total (Predicted)** |
| :--- | :---: | :---: | :---: |
| **Predicted Defective ($\hat{P}$)** | $TP = 40$ | $FP = 30$ | **$\hat{P} = 70$** |
| **Predicted Good ($\hat{N}$)** | $FN = 10$ | $TN = 920$ | **$\hat{N} = 930$** |
| **Column Total (Actual)** | **$P = 50$** | **$N = 950$** | **$P + N = 1,000$** |

---

### Step 2: Calculate Every Metric

#### 1. Accuracy
$$
\text{Accuracy} = \frac{TP + TN}{P + N} = \frac{40 + 920}{50 + 950} = \frac{960}{1000} = 0.96 \quad (\mathbf{96.0\%})
$$
- **Takeaway:** Overall, $96.0\%$ of all screens were classified correctly.

#### 2. Error Rate
$$
\text{Error Rate} = \frac{FP + FN}{P + N} = \frac{30 + 10}{50 + 950} = \frac{40}{1000} = 0.04 \quad (\mathbf{4.0\%})
$$
- **Takeaway:** $4.0\%$ of all screens were misclassified ($1 - 0.96 = 0.04$).

#### 3. Precision *(Top row: $\hat{P} = 70$)*
$$
\text{Precision} = \frac{TP}{TP + FP} = \frac{40}{70} \approx 0.5714 \quad (\mathbf{57.14\%})
$$
- **Takeaway:** Whenever the model flags a screen as defective, it really is defective $57.14\%$ of the time (the remaining $42.86\%$ are good screens wrongly pulled from the line).

#### 4. Recall / True Positive Rate ($\text{TPR}$) *(First column: $P = 50$)*
$$
\text{Recall} = \text{TPR} = \frac{TP}{P} = \frac{40}{50} = 0.80 \quad (\mathbf{80.0\%})
$$
- **Takeaway:** Out of $50$ truly defective screens, the model caught $80.0\%$ ($40$ screens).

#### 5. Specificity / True Negative Rate ($\text{TNR}$) *(Second column: $N = 950$)*
$$
\text{Specificity} = \text{TNR} = \frac{TN}{N} = \frac{920}{950} \approx 0.9684 \quad (\mathbf{96.84\%})
$$
- **Takeaway:** Out of $950$ good screens, $96.84\%$ passed inspection without being flagged.

#### 6. False Positive Rate ($\text{FPR}$) *(Second column: $N = 950$)*
$$
\text{FPR} = \frac{FP}{N} = \frac{30}{950} \approx 0.0316 \quad (\mathbf{3.16\%})
$$
- **Takeaway:** $3.16\%$ of good screens were wrongly rejected, which means wasted product ($1 - 0.9684 \approx 0.0316$).

#### 7. False Negative Rate ($\text{FNR}$) *(First column: $P = 50$)*
$$
\text{FNR} = \frac{FN}{P} = \frac{10}{50} = 0.20 \quad (\mathbf{20.0\%})
$$
- **Takeaway:** $20.0\%$ of defective screens slipped through and would reach customers ($1 - 0.80 = 0.20$).

#### 8. F1 Score
$$
\text{F1} = 2 \cdot \frac{0.5714 \times 0.80}{0.5714 + 0.80} = \frac{2(40)}{2(40) + 30 + 10} = \frac{80}{120} \approx 0.6667 \quad (\mathbf{66.67\%})
$$
- **Takeaway:** The harmonic balance between Precision ($57.14\%$) and Recall ($80.0\%$) is $66.67\%$.

---

## 5. Common Pitfalls & Exam Traps

> **Crucial Warning on Matrix Orientation:** Libraries like `scikit-learn` place **Actual** on the rows and **Predicted** on the columns, whereas many textbooks and business dashboards place **Predicted** on the rows and **Actual** on the columns (as shown here). Flipping the axes swaps $FP$ and $FN$—always read the axis labels before plugging numbers into formulas!
{: .prompt-warning }

1. **The Accuracy Paradox on Imbalanced Data:**
   - Suppose only $10$ out of $1,000$ screens are defective ($P = 10, N = 990$). A dummy model that predicts "Good" for everything scores $\text{Accuracy} = \frac{0 + 990}{1000} = 99.0\%$, while catching **zero** defects ($\text{Recall} = 0\%$). Never trust Accuracy alone on skewed datasets.
2. **Swapping Precision and Recall Denominators:**
   - **Precision** divides across the **Predicted Positive row** ($\hat{P} = TP + FP$).
   - **Recall ($\text{TPR}$)** divides down the **Actual Positive column** ($P = TP + FN$).
3. **Ignoring the Precision–Recall Trade-Off:**
   - Lowering your classification threshold catches more positives (higher Recall) at the cost of more false alarms (lower Precision). Choose your threshold based on real-world error costs ($FP$ vs. $FN$).
4. **Overlooking True Negatives ($TN$) in F1:**
   - Because $\text{F1} = \frac{2TP}{2TP + FP + FN}$ ignores $TN$, two models can share the exact same F1 score while performing very differently on the negative class. Pair F1 with **Specificity ($\text{TNR}$)** or **MCC** when both classes matter equally.

---

## Key Takeaways

1. **Accuracy & Error Rate** measure overall correctness across $P + N$, but fail badly on imbalanced datasets.
2. **Precision** answers *"How reliable are positive alerts?"* ($\frac{TP}{\hat{P}}$), while **Recall ($\text{TPR}$)** answers *"How many real positives did we catch?"* ($\frac{TP}{P}$).
3. **Specificity ($\text{TNR}$)** is simply Recall for the negative class ($\frac{TN}{N}$).
4. **F1 Score** balances Precision and Recall using the harmonic mean, punishing models whenever either metric collapses.

---

### Disclaimer
If you find any issues or typos in this article, please feel free to reach out or leave a message!
