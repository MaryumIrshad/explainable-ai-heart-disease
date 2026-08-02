# Learning SHAP with the UCI Heart Disease Dataset

<p align="center">
  <img src="figures/workflow.png" alt="Overview of the explainable AI heart disease project" width="100%">
</p>



I created this project as a practical way to explore the ideas presented in the NeurIPS paper:

> Lundberg, S. M. and Lee, S.-I.  
> *A Unified Approach to Interpreting Model Predictions*  
> NeurIPS, 2017

The paper is mathematically dense, so this repository is my small practical example of the ideas I learned from it.

## The main idea

Complex models such as Random Forests, XGBoost, and neural networks can make useful predictions, but their internal decision process is difficult to follow.

SHAP explains a prediction using an additive model:


  ```math
  \text{prediction}
  =
  \text{baseline}
  +
  \text{feature contributions}

Each feature receives a SHAP value.

For this binary heart-disease model:

- positive SHAP values push the prediction toward heart disease,
- negative SHAP values push the prediction toward no heart disease.

Importantly, a SHAP value is not simply the difference between a feature value and its average. It represents the contribution of that feature to the model's output.

## What the NeurIPS paper explains

The paper discusses several earlier explanation methods:

- **LIME** finds a simple local model that approximates the original prediction.
- **DeepLIFT** propagates the change in prediction relative to a reference input.
- **Layer-wise Relevance Propagation** propagates the prediction backward as relevance.
- **Shapley value sampling** calculates average marginal contributions across feature coalitions.

The authors show that these methods can all be viewed as additive feature-attribution methods:

$$
g(z') = \phi_0 + \sum_i \phi_i z_i'
$$

They differ mainly in how they calculate the feature contributions $\phi_i$.

SHAP uses Shapley values and satisfies three important properties:

- **Local accuracy:** the contributions add up to the prediction.
- **Missingness:** an absent feature receives zero attribution.
- **Consistency:** if a feature becomes more influential in the model, its attribution should not decrease.

## What I did in this project

I used the UCI Heart Disease dataset, which contains 303 patients and 13 clinical features.

The original target ranges from 0 to 4. I converted it into:

- `0` — no heart disease
- `1` — heart disease present

After removing six rows containing missing values, I:

1. explored the dataset,
2. trained Random Forest and XGBoost classifiers,
3. evaluated both models,
4. compared their built-in feature importance,
5. calculated SHAP values,
6. created SHAP beeswarm and global importance plots,
7. interpreted how feature values pushed predictions toward either class.

## Model results

| Model | Accuracy | Precision | Recall | F1 score | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.850 | 0.880 | 0.786 | 0.830 | 0.941 |
| XGBoost | 0.867 | 0.885 | 0.821 | 0.852 | 0.892 |

The two models were fairly comparable. XGBoost performed slightly better on accuracy, recall, and F1 score, while Random Forest had the stronger ROC AUC.

Because the test set contains only 60 patients, I do not treat this as a serious model-comparison study.

## Why use SHAP if the models already have feature importance?

Random Forest and XGBoost already provide built-in feature importance.

Those scores tell us which features were useful while building the trees, but they do not tell us:

- whether a feature increased or decreased the prediction,
- how much it mattered for one patient,
- or why two patients received different predictions.

SHAP provides this extra information.

For example, in the XGBoost beeswarm plot:

- higher `thal` values generally pushed predictions toward heart disease,
- lower `thal` values generally pushed predictions toward no disease,
- higher `oldpeak` values often pushed predictions toward disease,
- and higher `thalach` values often pushed predictions toward no disease.

These statements describe the behavior of the trained model. They should not be interpreted as proof of medical causation.

## Repository contents

```text
.
├── shap_heart_disease.ipynb
├── README.md
├── requirements.txt
└── figures/