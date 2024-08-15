**Introduction**

In our study, we utilized heatmaps generated from images of both autistic and non-autistic individuals to analyze and differentiate between these two groups. The key features extracted from these heatmaps were used to train a classification model designed to detect autism spectrum disorder (ASD) based on visual markers.

**Methodology**

**1.	Image Preprocessing and Feature Extraction**

**Data Collection:** We gathered images of autistic and non-autistic individuals.

**Conversion to Heatmaps:** The collected images were converted into heatmaps to visualize areas of attention and fixation.

**Feature Extraction:** From the heatmaps, we extracted several features:

* num_fixations: The total number of fixations in the heatmap.
* fixation_density: The density of fixations across the heatmap.
* mean_intensity_heatmap: The average intensity of the heatmap.
* max_intensity_heatmap: The maximum intensity recorded in the heatmap.
* min_intensity_heatmap: The minimum intensity recorded in the heatmap.
* **Data Collection:** We gathered images of autistic and non-autistic individuals.

* **Conversion to Heatmaps:** The collected images were converted into heatmaps to visualize areas of attention and fixation.

* **Feature Extraction:** From the heatmaps, we extracted several features:

* * num_fixations: The total number of fixations in the heatmap.
* * fixation_density: The density of fixations across the heatmap.
* * mean_intensity_heatmap: The average intensity of the heatmap.
* * max_intensity_heatmap: The maximum intensity recorded in the heatmap.
* * min_intensity_heatmap: The minimum intensity recorded in the heatmap.

* **Storage: **The extracted features were stored in a MongoDB database for subsequent training and analysis.


**2.	Model Creation and Training**

* **CNN Model Creation:** We created a Convolutional Neural Network (CNN) based on EfficientNetB0 for feature extraction

* **Base Model:** EfficientNetB0 is used as the feature extractor, excluding the fully connected layers at the top and applying max pooling.

* **Additional Dense Layers:** Two dense layers are added to further process the extracted features.

* **Feature Model Creation:** We defined a separate model for processing additional features

* **Dense Layers and Batch Normalization:** Several dense layers with ReLU activations and batch normalization to stabilize training.

* **Model Integration:** We combined the CNN model and feature model into a unified architecture

* **Concatenation and Classification:** The outputs from both models are concatenated and passed through a final dense layer for binary classification.

* **Compilation:** The model is compiled using the Adam optimizer and binary cross-entropy loss function.

**3.	Training:** The model was trained for 10 epochs using the features extracted and stored in MongoDB.

**Results**

The model demonstrated commendable performance with an overall accuracy of 77%, indicating its capability to distinguish between 'Autistic' and 'Not Autistic' classes. The detailed metrics, as provided in Figure 6, further corroborate the model’s performance:

'Not Autistic' Class:
* Precision: 88%
* Recall: 63%

'Autistic' Class:
* Precision: 71%
* Recall: 91%

The precision, recall, and F1-scores for both classes provide a balanced view of the model's strengths and highlight areas for potential optimization.

**Conclusion**

This approach leverages advanced machine learning techniques and detailed feature extraction from heatmaps to support the early detection of ASD. Future work may include refining the feature set, exploring other model architectures, and validating the results on larger datasets.
