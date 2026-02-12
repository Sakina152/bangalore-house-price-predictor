
<div align="center">

# 🏠 Bangalore House Price Predictor
### Machine Learning Powered Real Estate Estimator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://bangalore-house-price-predictor-477b.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1.2-green?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-purple?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.1-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

</div>

---

## 📖 Overview

**Bangalore House Price Predictor** is a sophisticated web application that leverages machine learning to provide accurate real estate price estimates for properties in Bangalore, India. Built with a robust Flask backend and a modern, glassmorphism-inspired frontend, this tool assists buyers and sellers in making informed decisions based on key property features.

The core prediction engine is powered by a **Ridge Regression model**, trained on a comprehensive dataset of Bangalore housing prices (`Bengaluru_House_Data.csv`), ensuring reliability and precision handling of varied property characteristics.

## ✨ Key Features

*   **🎯 High Precision**: Advanced Ridge Regression algorithm for accurate price estimation.
*   **🎨 Glassmorphism UI**: A visually stunning, modern user interface designed with transparency and blur effects.
*   **📱 Fully Responsive**: Optimized experience across mobile, tablet, and desktop devices.
*   **⚡ Instant Analysis**: Real-time processing for immediate price feedback.
*   **🌍 Extensive Coverage**: Supports a wide range of locations across Bangalore.

## 🚀 Live Demo

Experience the application live: 
👉 [**Bangalore House Price Predictor on Render**](https://bangalore-house-price-predictor-477b.onrender.com)

## 🛠️ Technology Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript | Built with **Bootstrap 5** for responsiveness and custom CSS for glassmorphism effects. |
| **Backend** | Python, Flask | secure and lightweight web server handling API requests. |
| **ML Engine** | Scikit-Learn | **Ridge Regression** model pipeline with OneHotEncoding and Scaling. |
| **Data Processing** | Pandas, NumPy | Efficient data manipulation and preprocessing of real estate data. |

## 💻 Installation & Setup

Get the project running on your local machine in minutes.

### Prerequisites

*   Python 3.8 or higher
*   Git

### Step-by-Step Guide

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Sakina152/bangalore-house-price-predictor.git
    cd bangalore-house-price-predictor
    ```

2.  **Install Dependencies**
    It is recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the Application**
    ```bash
    python app.py
    ```

4.  **Access the Dashboard**
    Open your browser and navigate to:
    `http://127.0.0.1:5000`

## 📂 Project Structure

```bash
bangalore-house-price-predictor/
├── 📄 app.py                  # Main Flask application entry point
├── 📄 requirements.txt        # Python dependencies list
├── 📄 README.md               # Application documentation
├── 📂 templates/
│   └── 📄 index.html          # Frontend template with Glassmorphism UI
├── 💾 Bengaluru_House_Data.csv# Original raw dataset
├── 💾 Cleaned_data.csv        # Preprocessed dataset for the model
├── 🧠 RidgeModel.pkl          # Serialized Ridge Regression model
└── 📓 Untitled.ipynb          # Model training and data analysis notebook
```

## 🧠 Model Details

The model was developed using a rigorous process:
1.  **Data Cleaning**: Handling missing values and removing outliers based on square footage and BHK logic.
2.  **Feature Engineering**: Dimensionality reduction for location stats (grouping rare locations as 'other').
3.  **Pipeline Construction**: Integrating `OneHotEncoder` for categorical location data and `StandardScaler` for numerical uniformity.
4.  **Algorithm Selection**: `Ridge Regression` was chosen for its ability to handle multicollinearity and prevent overfitting.

## 🤝 Contributing

We welcome contributions!
1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## � License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  <p>Made with ❤️ by Sakina</p>
</div>
