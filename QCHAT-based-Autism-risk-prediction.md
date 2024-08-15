**Introduction**

In this project, we used the QCHAT (Quantitative Checklist for Autism in Toddlers) scores along with other general and behavioral information to predict the risk of autism spectrum disorder (ASD). The dataset includes various features such as age, birthweight, presence of siblings, and responses to behavioral questions. We trained a logistic regression model to assess the risk of ASD using these features.

**Methodology**

* **1. Data Preprocessing**

  * Handling Missing Values: Missing values in the dataset were handled using appropriate imputation techniques to ensure data completeness.
  * Binary Encoding: Categorical variables were encoded using binary encoding to convert them into a numerical format suitable for model training.
  * Standard Scaling: Features were scaled to have zero mean and unit variance to standardize the input data.
  * Feature Extraction: The QCHAT score, denoted as Sum_qchat, was included as an additional feature to capture the behavioral responses of the child.

* **2. Model Training**
  * **Model:** We trained a logistic regression model to predict the risk of ASD.
*   **K-Fold Cross-Validation:** We employed a 10-fold cross-validation technique to evaluate the model's performance. This technique helps in assessing the model's accuracy and stability by training and validating it on different subsets of the dataset.

**Results**

The logistic regression model demonstrated robust performance in predicting the risk of autism, achieving an overall average accuracy of 87%. This high accuracy indicates that the model effectively differentiates between the risk levels based on the features provided.

**Conclusion**

The QCHAT-based risk prediction approach utilizes essential features from general and behavioral data to assess ASD risk efficiently. The logistic regression model, augmented with QCHAT scores, provides a reliable tool for early risk assessment. Future work may involve exploring additional features, refining preprocessing steps, and validating the model on more diverse datasets.