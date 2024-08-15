**Introduction**

Our web application, developed using Streamlit, provides two primary features to assist in the detection of autism spectrum disorder (ASD). The application integrates advanced machine learning models to analyze both eye-tracking data and behavioral questionnaires to predict the likelihood of ASD in children.

**1. Eye Tracking Feature**

**Overview**

The eye-tracking feature allows users to upload images of the child or use a live camera feed to monitor the child's eye movements. The captured data is analyzed using a custom-designed EfficientNetB0 model to predict whether the child is autistic or non-autistic.

**Functionality**

  **Image Upload:** Users can upload images of the child's eyes. The application accepts various image formats and ensures proper preprocessing before analysis.

  **Live Camera Feed:** Users can activate the live camera feed to capture real-time eye movements. The camera feed is processed to extract relevant frames for analysis.

**Model Prediction:** The captured image or video frames are processed by the EfficientNetB0 model. The model's output is used to predict the likelihood of ASD.

**2. Behavioral and General Health Questionnaire**

**Overview**

The second feature allows parents or caregivers to answer a series of behavioral and general health-related questions about the child. The responses, including the QCHAT score, are used to assess the risk of ASD.

**Functionality**

**Questionnaire Form:** Users complete a form with various questions regarding the child's behavior and health. The form collects responses and computes the QCHAT score based on the answers.

**Risk Prediction:** The QCHAT score and other collected features are used as inputs to the risk prediction model to determine the likelihood of ASD.

**Conclusion**

The Streamlit web application provides a comprehensive tool for early autism detection through two distinct features: eye-tracking analysis and behavioral questionnaires. By integrating advanced machine learning models and user-friendly interfaces, the application aims to assist in the early identification of ASD, facilitating timely intervention and support.