❤️ CardioXAI — AI-Powered Cardiovascular Risk Assessment & Clinical Intelligence Platform

An Explainable AI-Based Clinical Decision Support System for Cardiovascular Risk Assessment

CardioXAI is an intelligent, Streamlit-based clinical decision-support platform designed to estimate cardiovascular disease risk using machine learning and explainable artificial intelligence (XAI). It combines predictive analytics, patient health assessment, model interpretability, and interactive clinical dashboards into a unified application.

The platform enables users to evaluate cardiovascular risk factors, understand the model's predictions, explore patient-specific insights, and generate structured assessment reports.

«⚠️ Medical Disclaimer

CardioXAI is developed strictly for educational, academic, and research prototyping purposes. It is not a certified medical device and has not been clinically validated for medical decision-making. Its predictions must not be considered medical diagnoses or treatment recommendations. Always consult qualified healthcare professionals for clinical evaluation.»

---

🚀 Key Features

1. Cardiovascular Risk Prediction Dashboard

- Machine learning-based cardiovascular risk estimation.
- Interactive risk score visualization.
- Risk-tier classification.
- Patient-specific assessment summaries.
- Real-time prediction updates based on patient inputs.

2. Patient Health Assessment Workspace

Collects and processes structured patient health information, including:

- Age and demographic information.
- Blood pressure measurements.
- Body Mass Index (BMI).
- Cholesterol levels.
- Blood glucose levels.
- Smoking habits.
- Physical activity.
- Other relevant cardiovascular risk indicators.

3. Patient Cohort Presets

Provides predefined patient profiles for demonstration and testing:

- High-risk patient profile.
- Borderline-risk patient profile.
- Optimal-health patient profile.

4. Personalized Patient Action Plan

- Risk-aware health insights.
- Patient-specific recommendations.
- Preventive-care guidance.
- Suggested next steps for professional consultation.

5. AI Clinical Copilot

An integrated conversational assistant designed to:

- Answer contextual questions about the current patient assessment.
- Explain cardiovascular risk factors.
- Interpret prediction summaries.
- Provide educational health information.
- Support interactive exploration of assessment results.

6. Doctor Workspace

A dedicated clinician-oriented interface featuring:

- Patient assessment review.
- Health information summaries.
- Risk assessment context.
- Patient record access when database persistence is configured.

7. Advanced Analytics & Explainable AI

Integrates explainability and visualization techniques to improve model transparency.

Explainability technologies:

- SHAP (SHapley Additive exPlanations).
- LIME (Local Interpretable Model-Agnostic Explanations).

Analytics capabilities:

- Feature importance visualization.
- Individual prediction explanations.
- Risk-factor contribution analysis.
- Interactive statistical visualizations.

8. PDF Clinical Report Generation

- Generate downloadable patient assessment reports.
- Display patient information and predicted risk.
- Include assessment summaries and relevant insights.
- Export reports using the "fpdf2" library.

9. Optional MySQL Database Integration

- Save patient assessment records.
- Retrieve previously stored assessments.
- Maintain structured assessment history.
- Support persistent data storage when MySQL is configured.

---

🛠️ Technology Stack

Category| Technologies
Programming Language| Python
Frontend / Application| Streamlit
Machine Learning| Scikit-learn
Data Processing| NumPy, Pandas
Explainable AI| SHAP, LIME
Data Visualization| Plotly, Matplotlib, Seaborn
PDF Generation| fpdf2
UI Components| streamlit-option-menu, streamlit-lottie
Database| MySQL (Optional)
Model Storage| Pickle (.pkl)

---

📂 Project Structure

CardioXAI/
│
├── app1.py
├── config.py
├── requirements.txt
│
├── heart_disease_model (3).pkl
├── scaler (2).pkl
│
├── train_model.py
├── test_prediction.py
│
├── components/
│   ├── header.py
│   ├── sidebar.py
│   └── copilot.py
│
├── views/
│   ├── dashboard.py
│   ├── predict.py
│   ├── analytics.py
│   ├── action_plan.py
│   └── doctor_workspace.py
│
├── services/
│   ├── ml_service.py
│   ├── database.py
│   ├── report_service.py
│   └── copilot_service.py
│
├── styles/
│   └── custom.css
│
├── web_ui/
│   └── Static UI assets
│
├── .streamlit/
│   └── config.toml
│
└── README.md

Note: The structure above represents the documented project organization. Individual filenames may vary depending on the repository implementation.

---

💻 System Requirements

Before installing CardioXAI, ensure that your system meets the following requirements:

Requirement| Specification
Operating System| Windows 10/11, Linux, macOS
Python| 3.10 or later
Python Version Tested| Python 3.11
Package Manager| pip
RAM| 8 GB recommended
Storage| Sufficient space for dependencies and model files
Database| MySQL (Optional)
Internet| Required for online integrations, if configured

---

⚙️ Installation & Setup

Step 1: Clone the Repository

git clone <YOUR_REPOSITORY_URL>

Navigate into the project directory:

cd AI-HEALTHCARE-CARDIOVASULAR-RISK-master

Step 2: Create a Virtual Environment

python -m venv .venv

Step 3: Activate the Virtual Environment

.\.venv\Scripts\Activate.ps1

For Windows Command Prompt:

.venv\Scripts\activate.bat

Step 4: Upgrade pip

python -m pip install --upgrade pip

Step 5: Install Dependencies

python -m pip install -r requirements.txt

Step 6: Launch CardioXAI

python -m streamlit run app1.py

Once the application starts successfully, open the following URL in your browser:

http://localhost:8501

---

📖 Application Workflow

The CardioXAI assessment workflow follows these steps:

1. Launch Application: Open the CardioXAI dashboard.
2. Enter Patient Information: Navigate to the prediction workspace.
3. Load Patient Profile: Enter health information manually or select a predefined cohort.
4. Generate Prediction: Run the machine learning model.
5. Review Risk Assessment: Explore the estimated cardiovascular risk and classification.
6. Understand Predictions: Use SHAP and LIME explanations to examine contributing features.
7. Explore Clinical Insights: Review the AI Clinical Copilot and Patient Action Plan.
8. Doctor Review: Access the clinician-oriented workspace.
9. Export Report: Generate a downloadable PDF assessment report.
10. Save Assessment: Store patient records when MySQL integration is configured.

---

🧠 Machine Learning Architecture

CardioXAI uses a pre-trained machine learning classification model and a corresponding feature scaler.

Core components:

- Pre-trained classification model: "heart_disease_model (3).pkl"
- Pre-fitted scaler: "scaler (2).pkl"
- Feature definitions: "config.py"
- Model training script: "train_model.py"
- Prediction testing: "test_prediction.py"

Feature Engineering

The application uses an engineered feature set defined through "FEATURE_NAMES" in "config.py".

Depending on the configured model schema, derived features may include:

- Body Mass Index (BMI).
- Pulse pressure.
- Blood pressure ratios.
- Other cardiovascular indicators.

Model Training

To retrain or experiment with the machine learning pipeline:

python train_model.py

Prediction & Explainability Testing

Run the inference and explainability smoke test:

python test_prediction.py

Important: Prediction quality depends on the training dataset, feature engineering, preprocessing, model validation, and calibration. A predicted probability or risk score should not be interpreted as a clinically validated estimate without appropriate validation.

---

🗄️ Optional MySQL Database Configuration

CardioXAI supports optional MySQL persistence through:

services/database.py

To enable database functionality:

1. Install MySQL Server.
2. Create the required database.
3. Configure database credentials according to the application's database service.
4. Install the MySQL connector:

python -m pip install mysql-connector-python

5. Restart the application.

Security recommendation: Never hardcode database credentials in publicly accessible source code. Use environment variables or secure secrets management.

---

🔧 Troubleshooting

Problem| Suggested Solution
ModuleNotFoundError| Install dependencies using "pip install -r requirements.txt".
Model file not found| Run the application from the project root directory.
Port already in use| Start Streamlit using another port.
SHAP installation issues| Upgrade pip and reinstall compatible dependencies.
MySQL connection error| Verify database credentials and server availability.
Application fails to launch| Check Python version and dependency compatibility.

Run on an Alternative Port

python -m streamlit run app1.py --server.port 8502

---

🔐 Security & Privacy Considerations

Because CardioXAI handles potentially sensitive health information, the following practices are recommended:

- Protect patient information from unauthorized access.
- Avoid storing identifiable patient data unnecessarily.
- Secure database credentials.
- Implement appropriate authentication and authorization before deployment.
- Use encrypted communication for network-based deployments.
- Apply appropriate data retention and deletion policies.
- Avoid exposing patient information in application logs.

The current prototype should not be assumed to provide production-grade healthcare data security.

---

🔬 Future Enhancements

Potential areas for further research and development include:

- Integration of additional validated machine learning algorithms.
- Deep learning-based cardiovascular risk research.
- Improved model calibration and external validation.
- More advanced SHAP and LIME visualizations.
- Secure role-based access control.
- Enhanced patient history management.
- Integration with authorized healthcare data sources.
- Multilingual patient education support.
- Deployment with production-grade infrastructure.

These are potential enhancements and should not be interpreted as currently implemented functionality.

---

⚠️ Limitations

- The platform depends on the quality and representativeness of its training dataset.
- Model predictions are not equivalent to clinical diagnoses.
- Explainability outputs describe model behavior, not necessarily causal medical relationships.
- Optional database functionality requires separate configuration.
- Clinical validation and regulatory approval have not been established.
- AI-generated content may contain inaccuracies and requires professional review.

---

📜 License

Copyright © 2026 Karthikeya Pudipeddi.

This project is licensed under the Apache License, Version 2.0.

You may obtain a copy of the license at:

https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, this software is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

---

👨‍💻 Author

Karthikeya Pudipeddi

AI/ML Developer | Engineering Student

---

🤝 Contributions & Project Maintenance

CardioXAI is an independently developed and maintained project by Karthikeya Pudipeddi.

All development activities, including feature implementation, code modifications, bug fixes, testing, documentation, and future enhancements, are managed by the project author.

Project Maintainer: Karthikeya Pudipeddi

All project-related changes and development decisions remain under the responsibility of the author.
---

🙏 Acknowledgements

CardioXAI is built using the open-source Python scientific computing and machine learning ecosystem.

Special thanks to the developers and communities behind:

- Streamlit
- Scikit-learn
- NumPy
- Pandas
- SHAP
- LIME
- Plotly
- Matplotlib
- Seaborn

---

<p align="center">
  <b>CardioXAI — Making Cardiovascular Risk Assessment More Explainable.</b>
  <br>
  Built with Python, Machine Learning, and Explainable AI.
</p>
