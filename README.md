<div align="center">

<img src="assets/banner.svg" alt="SMS Spam Detection: logistic regression on 5,169 text messages" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3-0F172A?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Logistic_Regression-0D9488?style=for-the-badge&logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-Logit-334155?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google_Colab-Notebook-EA580C?style=for-the-badge&logo=googlecolab&logoColor=white)

**Can a handful of simple, explainable signs tell a spam text from a real one?**<br/>
We turned 5,169 SMS messages into seven numeric features, tested our hypothesis,<br/>and trained a logistic regression model that classifies new messages with **98.7% accuracy**.

[About](#about-this-project) · [Method](#method) · [Findings](#key-findings) · [Model](#model-results) · [Run it](#run-it-yourself)

</div>

---

## About this project

| | |
|---|---|
| **Question** | What characteristics make spam text messages different from legitimate ("ham") messages? |
| **Data** | [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (UCI): 5,572 labelled messages, **5,169** after removing 403 duplicates |
| **Approach** | Feature engineering, descriptive statistics, a two-sample t-test and multiple logistic regression |
| **Context** | Team project (Milestone 3), University at Albany |
| **Notebook** | [`notebooks/sms_spam_detection.ipynb`](notebooks/sms_spam_detection.ipynb) |

## Method

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#F0FDFA','primaryTextColor':'#0F172A','primaryBorderColor':'#0D9488','lineColor':'#64748B','fontSize':'14px'}}}%%
flowchart LR
    A["📥 Load<br/>5,572 messages"] --> B["🧹 Clean<br/>drop 403 duplicates"]
    B --> C["🔢 Engineer<br/>7 features"]
    C --> D["📊 Explore<br/>stats + charts"]
    D --> E["🧪 Test<br/>Welch t-test"]
    E --> F["🤖 Model<br/>logistic regression"]
    F --> G["✅ Evaluate<br/>75 / 25 split"]
```

The dataset only contains raw text, so we wrote our own Python functions to turn every message into numbers:

| Feature | What it measures |
|---|---|
| `char_len` | Length of the message in characters |
| `digit_count` | How many digits (0–9) the message contains |
| `exclaim` | Number of exclamation marks |
| `has_currency` | 1 if it contains a money symbol (£, $, €) |
| `has_link` | 1 if it contains a web link (`http`, `www`, `.com`) |
| `has_phone` | 1 if it has 5 or more digits in a row (phone number or short code) |
| `promo_words` | Count of promotional words such as *free, win, prize, claim, cash, urgent, txt* |

## Key findings

<p align="center">
  <img src="assets/spam_signs_chart.svg" alt="Share of ham and spam messages containing each sign" width="88%"/>
</p>

- **Spam is built from a small set of signs.** 85% of spam has a promotional word and 77% has a phone number or short code, compared with 8% and 0.1% of real messages.
- **Spam is longer.** The average spam message has 138 characters against 71 for ham. A Welch two-sample t-test confirms the gap (t = 46.4, p < 0.001).
- **The data is imbalanced.** Only 12.6% of messages are spam, so we report precision and recall, not just accuracy.

## Model results

Multiple logistic regression with all seven features (statsmodels, pseudo R² = **0.835**), then a scikit-learn model trained on 75% of the data and tested on the remaining 25%.

<table>
<tr>
<td width="50%" valign="top">

**What drives the odds of spam**

| Feature | Odds ratio | p-value |
|---|---:|---:|
| `has_link` | **62.2×** | < 0.001 |
| `has_phone` | **25.0×** | < 0.001 |
| `has_currency` | **8.6×** | < 0.001 |
| `promo_words` (each) | **5.7×** | < 0.001 |
| `digit_count` (each) | 1.48× | < 0.001 |
| `exclaim` (each) | 1.46× | < 0.001 |
| `char_len` (each) | 1.00× | 0.188 (n.s.) |

</td>
<td width="50%" valign="top">

**How well it classifies new messages**

| Metric (test set) | Ham | Spam |
|---|---:|---:|
| Precision | 0.99 | 0.96 |
| Recall | 0.99 | 0.93 |
| F1-score | 0.99 | 0.94 |

| | Predicted ham | Predicted spam |
|---|---:|---:|
| **Actual ham** | 1,132 | 6 |
| **Actual spam** | 11 | 144 |

Train accuracy **97.8%** · Test accuracy **98.7%**

</td>
</tr>
</table>

> [!TIP]
> **The surprise:** message length looked like a strong sign in the t-test, but once links, phone numbers and promo words are in the model it stops mattering (p = 0.19). A few yes/no features do most of the work.

> [!NOTE]
> Accuracy flatters an imbalanced dataset: a model that always guessed "ham" would already score about 88%. Ours missed 11 spam messages but wrongly flagged only 6 real ones, which is the safer way for a spam filter to be wrong.

## Run it yourself

1. Download the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) and unzip it to get the `SMSSpamCollection` file.
2. Open [`notebooks/sms_spam_detection.ipynb`](notebooks/sms_spam_detection.ipynb) in [Google Colab](https://colab.research.google.com/) or Jupyter.
3. Upload `SMSSpamCollection` to `/content/` (or change the path in the second cell) and run all cells.

**Libraries:** pandas · NumPy · Matplotlib · seaborn · SciPy · statsmodels · scikit-learn

## Possible next steps

- Raise `max_iter` or scale the features to clear the solver's convergence warning.
- Compare with a text-based model (bag of words or TF-IDF) to see how much accuracy the seven hand-made features leave on the table.
- Use cross-validation instead of a single split.

---

<div align="center">
<sub>Dataset: Almeida, T. A. & Gómez Hidalgo, J. M., <i>SMS Spam Collection</i>, UCI Machine Learning Repository.</sub>
</div>
