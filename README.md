# ✈️ Flight Delay Prediction System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![ZenML](https://img.shields.io/badge/ZenML-0.60.0-orange.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.45.0-red.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-yellow.svg)

A production-ready machine learning system for predicting flight departure delays, built with **ZenML** for MLOps orchestration and **Streamlit** for an intuitive user interface.

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [What is ZenML?](#-what-is-zenml)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

This system leverages machine learning algorithms to predict flight departure delays with high accuracy. Built with modern MLOps practices using **ZenML**, it ensures reproducibility, scalability, and easy deployment of ML pipelines.

The project uses the NYC Flights Dataset and implements a complete ML workflow from data preprocessing to model deployment, all orchestrated through ZenML pipelines.

---

## ✨ Features

- 🎯 **Accurate Predictions** - ML-powered flight delay forecasting
- 🚀 **Fast & Efficient** - Optimized for quick response times
- 🎨 **User-Friendly UI** - Clean Streamlit interface for easy interaction
- 🔄 **MLOps Ready** - Complete pipeline orchestration with ZenML
- 📊 **Model Tracking** - Experiment tracking and versioning
- 🔧 **Reproducible** - Consistent results across environments

---

## 🔮 What is ZenML?

**ZenML** is an open-source MLOps framework that helps you build production-ready machine learning pipelines. It provides:

- **Pipeline Orchestration** - Define, version, and run ML workflows
- **Experiment Tracking** - Track experiments, models, and artifacts
- **Model Registry** - Centralized model versioning and management
- **Reproducibility** - Ensure consistent results across environments
- **Integration** - Works with popular ML tools (scikit-learn, TensorFlow, PyTorch, etc.)
- **Dashboard** - Visual interface for monitoring pipelines and experiments

In this project, ZenML orchestrates the entire ML workflow:
1. Data ingestion and validation
2. Feature engineering and preprocessing
3. Model training and evaluation
4. Model deployment and serving

Learn more at [zenml.io](https://zenml.io)

---

## 📦 Prerequisites

- Python 3.8 or higher
- pip package manager
- Git (for version control)

### Dataset

Download the **NYC Flights Dataset** from Kaggle:

📥 [NYC Flights Dataset - Kaggle](https://www.kaggle.com/varunmarvah/nyc-flights-dataset-exploratory-analysis)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/anubhavJhanwar/Flight-Delay-Prediction.git
cd Flight-Delay-Prediction
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

**Activate the environment:**

- **Windows:**
  ```bash
  .\venv\Scripts\activate
  ```

- **Mac/Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. Install Dependencies

**Option A: For Full ML Pipeline with ZenML**

```bash
pip install -r requirements.txt
pip install "zenml[server]"
pip install scikit-learn
```

**Option B: For Streamlit App Only**

```bash
pip install streamlit joblib scikit-learn pandas numpy
```

---

## 💻 Usage

### Running the ML Pipeline

Execute the main training pipeline:

```bash
python main2.py
```

### Starting ZenML Dashboard

Launch the ZenML dashboard to monitor your pipelines:

**Windows:**
```bash
zenml up --blocking
```

**Mac/Linux:**
```bash
zenml up
```

Access the dashboard at `http://localhost:8237` with username **"default"**

### Running the Streamlit App

Launch the web interface:

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

### Jupyter Notebook

Explore the analysis and model development:

```bash
jupyter notebook notebooks/flightrecommend.ipynb
```

---

## 📁 Project Structure

```
Flight-Delay-Prediction/
│
├── app.py                      # Streamlit web application
├── main2.py                    # Main ML pipeline script
├── flight_model.pkl            # Trained model file
├── encoders.pkl                # Feature encoders
├── flight_data.csv             # Dataset
├── requirements.txt            # Project dependencies
├── README.md                   # Project documentation
│
├── notebooks/
│   ├── flightrecommend.ipynb   # Jupyter notebook for analysis
│   ├── data.csv                # Training data
│   ├── flight_model.pkl        # Model checkpoint
│   └── encoders.pkl            # Encoder checkpoint
│
└── venv/                       # Virtual environment (not tracked)
```

---

## 📸 Screenshots

### Streamlit Application Interface

![Flight Delay Prediction Demo](https://github.com/ayush9h/Flight-Delay-Prediction-System/blob/main/notebooks/Screenshot%202024-06-28%20121823.png)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- NYC Flights Dataset from Kaggle
- ZenML team for the amazing MLOps framework
- Streamlit for the intuitive UI framework

---

<div align="center">

**Made with ❤️ for better flight predictions**

⭐ Star this repo if you find it helpful!

</div>
