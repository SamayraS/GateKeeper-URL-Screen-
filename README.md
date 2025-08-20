# GateKeeper URL Screen 
The gate between you and malicious websites.

GateKeeper URL Screen is a **real-time phishing detection system** that leverages **machine learning** to protect users from malicious websites. Unlike traditional blacklist-based methods that struggle against zero-hour phishing attacks, GateKeeper analyzes the **lexical, structural, and domain-based features of a URL** to make intelligent, adaptive decisions.

Built with **CatBoost** as the final classifier and deployed with a **Streamlit interface**, GateKeeper provides a user-friendly, interactive platform where URLs can be checked instantly for legitimacy. The tool is suitable for **individual users, organizations, and browser integration**, making phishing protection both **accessible and effective**.

## 🚀 Key Features

- **Real-time URL Analysis**: Instant phishing detection for any website URL
- **Machine Learning Powered**: Uses advanced CatBoost algorithm for superior accuracy
- **Batch Processing**: Upload CSV files to check multiple URLs at once
- **Adjustable Sensitivity**: Customize detection thresholds based on your security needs
- **Transparent Results**: SHAP-powered explanations for model decisions
- **Comprehensive Visualizations**: Understand the data and model performance
- **User-Friendly Interface**: Streamlit web app accessible to technical and non-technical users

## 📊 Dataset

GateKeeper is trained on the **"Phishing Websites Dataset" (Kaggle)** containing **11,430 URLs** with **30 engineered features**.

Features span multiple categories:

- **Address bar-based** – e.g., IP usage, length of URL, presence of subdomains
- **Abnormal-based** – e.g., external requests, suspicious anchors, form handling
- **HTML & JavaScript-based** – e.g., pop-ups, iFrames, right-click disabling
- **Domain-based** – e.g., DNS record presence, domain age, Google index

Labels:
- **Phishing (1)**
- **Legitimate (-1)**

For robustness, highly correlated features (correlation > 0.9) were dropped, improving generalization.

## ⚙️ System Workflow

1. **Preprocessing**
   - Cleaning null and noisy values
   - Feature redundancy reduction
   - Scaling for distance-based models (KNN, SVC)

2. **Training and Validation**
   - Train/test split with stratification
   - Cross-validation for stable performance metrics
   - Model comparison across multiple classifiers

3. **Deployment**
   - Final model integrated into a **Streamlit web app**
   - Real-time URL input and prediction
   - Batch CSV upload for multiple URL checks
   - Clear user output:
     - ✅ "Website is safe to use"
     - ❌ "Website is not safe to use"

## 🤖 Algorithms Implemented

For comparative analysis, the following models were trained and benchmarked:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbor (with scaling)
- Support Vector Classifier (with scaling & tuning)
- Naïve Bayes
- Multi-Layer Perceptron
- Gradient Boosting
- XGBoost
- **CatBoost** 🏆

After extensive evaluation, **CatBoost consistently outperformed all others**, delivering the highest **F1-score, accuracy, and stability**. Thus, **CatBoost was selected as the final training model** for deployment.

## 📈 Visualization Enhancements

To ensure transparency and trust, GateKeeper integrates **powerful visualization tools** that are not just cosmetic, but highly insightful:

- **Feature Correlation Heatmap** – Reveals redundancy, guiding feature pruning
- **Distribution Plots** – Help understand how key features differ across classes
- **Class Balance Chart** – Shows the ratio of phishing vs legitimate URLs
- **Confusion Matrix Heatmaps** – Clearly visualize false positives and false negatives
- **ROC Curves & AUC Scores** – Benchmark model discriminative power
- **Train vs Test Performance Charts** – Detect overfitting at a glance

These visualizations provide **actionable insights** for analysts and enhance **user confidence** by making the decision-making process more transparent.

## 🏆 Why CatBoost?

CatBoost emerged as the best classifier because it:

- Achieved the **highest F1-score** across validation runs
- Balanced accuracy with **low false positive rates**
- Required minimal feature engineering while handling categorical-like URL features effectively
- Generalized better on unseen test data compared to Gradient Boosting and Random Forest

This makes CatBoost not just an experimental success but a **practical production-ready choice**.

## 🌐 Streamlit Interface

To maximize accessibility, GateKeeper is deployed with **Streamlit**, offering:

- A clean web-based interface
- Instant **URL check** functionality
- **Feature importance visualization (via SHAP)** for explainability

This ensures that GateKeeper is not only accurate but also **easy and engaging to use**, making the tool accessible and trustworthy for non-technical users.

## 🔮 Future Enhancements

- Browser extension for real-time protection
- API endpoint for integration with other services
- Expanded feature set including page content analysis
- Real-time learning from new phishing examples
- Multi-language support
