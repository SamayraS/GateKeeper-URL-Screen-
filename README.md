# GateKeeper URL Screen: Real-Time Phishing Detection System

GateKeeper URL Screen is a **real-time phishing detection system** that leverages machine learning to protect users from malicious websites. Unlike traditional blacklist-based methods, this system analyzes the lexical, structural, and domain-based features of a URL to make intelligent, adaptive decisions. The final model, **CatBoost**, is deployed to provide a robust and user-friendly platform for instant URL checks.




## Technical Workflow & Methodology

### 1. Data Ingestion & Preprocessing

The project is built on the **"Phishing Websites Dataset"** from Kaggle, containing **11,430 URLs** and **30 engineered features**. The preprocessing pipeline was crucial for model training:

1.  **Data Cleaning**: Null values and noisy data were removed. The `Index` column was dropped.
2.  **Feature Redundancy Reduction**: Highly correlated features (correlation > **0.9**) were identified and dropped to prevent multicollinearity and improve model generalization.
3.  **Feature Scaling**: Standard scaling was applied to all features. This step was critical for distance-based models like **K-Nearest Neighbors (KNN)** and **Support Vector Classifier (SVC)**, which are sensitive to the magnitude of feature values.



### 2. Model Training and Evaluation

A rigorous benchmarking process was conducted by training a diverse set of classifiers to identify the most effective model. The dataset was split into training and validation sets using **stratified sampling** to maintain the original class distribution.

-   **Hyperparameter Tuning**: Key models, including the **Support Vector Classifier**, underwent hyperparameter tuning to optimize their performance and prevent overfitting, thereby ensuring robust predictions on unseen data.




## 3. Model Performance & Comparison

The following table presents the key performance metrics from the validation set for the trained classifiers. This benchmarking process was fundamental to selecting the final production model.

| Model | Accuracy | F1-Score | Precision | Recall |
| :--- | :--- | :--- | :--- | :--- |
| Logistic Regression | 92.4% | 92.2% | 95.8% | 88.8% |
| Decision Tree | 96.2% | 96.3% | 96.1% | 96.5% |
| Random Forest | 97.2% | 97.3% | 97.4% | 97.2% |
| **CatBoost** 🏆 | **97.3%** | **97.3%** | **97.3%** | **97.3%** |
| K-Neighbors | 95.9% | 95.7% | 96.1% | 95.3% |
| Gradient Boosting | 95.7% | 95.6% | 96.6% | 94.6% |




## 4. Conclusion & Key Learnings

This project successfully demonstrates an end-to-end machine learning pipeline for a practical cybersecurity application. The key learning points include:

-   **The Power of Preprocessing**: The project underscored that effective data cleaning, feature engineering, and scaling are foundational steps that have a profound impact on a model's performance and stability. A well-prepared dataset is often more critical than the choice of a complex algorithm.

-   **Model Benchmarking**: Training and comparing a diverse range of algorithms is essential to identify the most suitable one for the task. The project revealed that while simpler models perform well, advanced ensemble methods like CatBoost consistently provide superior accuracy and robust performance.

-   **Practical Application**: The project's outcome is a deployable system that can provide **real-time protection** against phishing attacks, a significant step up from traditional rule-based methods.
  
-   **Production-Ready Choice**:  The selection of CatBoost was not solely based on its slightly higher accuracy. Its ability to effectively handle categorical features without extensive manual preprocessing and its robust performance on unseen data made it a practical and production-ready choice for deployment. The project confirms that the final model choice should balance performance with practical considerations for real-world application.
