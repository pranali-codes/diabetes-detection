# 🏥 AI-Powered Healthcare Assistant

An intelligent healthcare assistance application built using **Python, Streamlit, Scikit-learn and Google Gemini API**. It combines machine learning-based diabetes risk prediction with personalized healthcare recommendations and an AI-powered chatbot.

## 🚀 Key Features

### 1. Diabetes Prediction
- Predicts diabetes risk using a Logistic Regression machine learning model.
- Uses health parameters such as glucose, blood pressure, BMI and other relevant metrics.
- Uses the Pima Indians Diabetes Dataset.

### 2. Personalized Healthcare Recommendations
- Provides lifestyle-based suggestions.
- Offers recommendations based on user-provided symptoms and lifestyle information.

### 3. AI Healthcare Chatbot
- Integrated with Google Gemini API.
- Allows users to ask health-related questions.
- Generates interactive AI-powered responses.

### 4. Interactive User Interface
- Developed using Streamlit.
- Custom CSS styling and background images.
- Responsive and user-friendly interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Streamlit | Web application |
| Scikit-learn | Machine Learning |
| Pandas & NumPy | Data processing |
| Logistic Regression | Diabetes prediction |
| Google Gemini API | AI chatbot |

## 📂 Project Structure

```text
diabetes-detection/
│
├── data/
├── app.py
├── diabetes_model.pkl
├── scaler.pkl
├── img4.avif
└── README.md
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/pranali-codes/diabetes-detection.git
```

**2. Navigate to the project directory**

```bash
cd diabetes-detection
```

**3. Install dependencies**

```bash
pip install streamlit numpy pandas scikit-learn google-generativeai
```

**4. Configure your Gemini API key**

Set your API key securely using an environment variable or Streamlit secrets. Never upload your API key to GitHub.

**5. Run the application**

```bash
streamlit run app.py
```

## 🎯 Project Objective

The objective is to demonstrate how machine learning and generative AI can be combined to develop an interactive healthcare assistance application.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes only. Its predictions and AI-generated recommendations are not a substitute for professional medical diagnosis or treatment.

## 👩‍💻 Author

**Pranali**

Computer Science Graduate | Aspiring Data Analyst & Python Developer

GitHub: [pranali-codes](https://github.com/pranali-codes)
