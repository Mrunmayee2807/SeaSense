# Anchor

**AI-Powered Marine Ecosystem Monitoring & Risk Analysis System**

---

## Overview

Anchor is an AI-powered marine ecosystem monitoring system designed to provide a clearer understanding of ocean health and pollution conditions.

The system combines environmental data analysis with deep learning–based marine species recognition to evaluate water quality, analyze pollution levels, forecast pollution trends, and assess associated environmental risks. It presents these insights through an interactive interface, allowing users to explore conditions across different marine regions and better understand how environmental factors can affect marine ecosystems.

Anchor brings together pollution assessment, predictive analysis, risk evaluation, and computer vision into a single platform for marine environmental monitoring.

---

## Features

* Pollution Index Analysis
* Risk Level Classification (Low / Moderate / High)
* Confidence Score Evaluation
* Data-driven Predictions using Machine Learning
* Interactive Frontend Dashboard
* REST API-based Backend Communication
* Docker Support for Easy Deployment

---

## Project Structure

```
Anchor/
│
├── backend/              # Backend (API, ML models, processing)
├── frontend-react/       # Frontend (React UI)
├── data/                 # Dataset / Input files
├── Dockerfile            # Container setup
├── docker-compose.yml    # Multi-container setup
├── requirements.txt      # Python dependencies
├── package-lock.json     # Node dependencies
└── README.md
```

---

## ⚙️ Tech Stack

### Backend

* Python
* Flask / FastAPI
* Machine Learning Libraries (NumPy, Pandas, TensorFlow)

### Frontend

* React.js
* JavaScript
* HTML/CSS

### DevOps

* Docker
* Git & GitHub

---

### Installation & Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/anchor.git
cd anchor
```

#### 2️⃣ Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

#### 3️⃣ Frontend Setup

```bash
cd frontend-react
npm install
npm start
```

#### 4️⃣ Run the Backend Server

```bash
cd backend
python app.py
```
---

## How It Works

1. User inputs environmental data
2. Backend processes data using ML models
3. System calculates:

   * Pollution Index
   * Confidence Score
   * Risk Level
4. Results are displayed on the frontend dashboard

---
## Use Cases

* Environmental Monitoring Agencies
* Smart City Systems
* Research & Analysis Projects
* Academic Demonstrations

---

## Important Notes

* Virtual environments (`venv/`, `.venv/`) are excluded from the repository
* Large model files should not be pushed to GitHub
* Use `requirements.txt` to install dependencies

---

## License

This project is for academic and educational purposes.

---

## Authors

**Alisha Kirtikar**
**Shriram Kulkarni**
**Mrunmayee Patil**
**Sharvari Patil**
Third Year Computer Engineering Student

---

## Future Enhancements

* Real-time IoT sensor integration
* Advanced predictive analytics
* Cloud deployment (AWS/GCP)
* Mobile application support

---
