# 💱 Currency Analytics Dashboard

An AI-powered **Currency Analytics Dashboard** that provides real-time currency conversion, trend analysis, financial news, and machine-learning-based exchange rate predictions.

Built using **React, Node.js, MongoDB, and Python (Prophet ML model).**

---

## 🚀 Features

### 💱 Currency Converter
- Real-time currency conversion
- Supports multiple currencies
- Accurate exchange rates using API

### 📈 Trend Analysis
- Visualize historical exchange rate trends
- Interactive charts
- Multiple time ranges

### 🤖 AI Currency Prediction
- Machine Learning model using **Facebook Prophet**
- Predicts **7-day exchange rate forecast**
- Integrated with Node.js backend

### 📰 Financial News
- Displays latest financial and currency market news
- Helps users understand market trends

### 📜 Conversion History
- Stores conversion history in **MongoDB**
- Scrollable table with timestamps

---

## 🏗️ Project Architecture

```
Frontend (React)
        ↓
Node.js Backend (Express API)
        ↓
Python ML Model (Prophet)
        ↓
MongoDB Database
```

---

## 🛠️ Tech Stack

### Frontend
- React
- Chart.js
- Axios
- TailwindCSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### Machine Learning
- Python
- Prophet
- Pandas
- NumPy
- Scikit-learn

---

## 📂 Project Structure

```
currency-analytics-dashboard
│
├── frontend          # React UI
├── backend           # Node.js API
├── currency-ml       # Python ML model
│
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/currency-analytics-dashboard.git
```

---

### Backend Setup

```bash
cd backend
npm install
npm start
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

### Machine Learning Setup

```bash
cd currency-ml
python -m pip install pandas prophet scikit-learn matplotlib numpy
```

Train the model if needed:

```bash
python train_model.py
```

---

## 🔑 Environment Variables

Create a `.env` file inside the **backend** folder.

Example:

```
PORT=5000
MONGO_URI=your_mongodb_connection
NEWS_API_KEY=your_news_api_key
```

---

## 📊 API Endpoints

### Currency APIs

```
/api/currency/convert
/api/currency/convert-multiple
/api/currency/trends
```

### History

```
/api/history
```

### News

```
/api/news
```

### AI Prediction

```
/api/predict/predict-ml
```

---

## 🧠 Machine Learning Model

- Model: **Facebook Prophet**
- Predicts **7-day exchange rate forecast**
- Uses historical exchange rate data

---

## 🌐 Running the Project

Start backend:

```bash
npm start
```

Start frontend:

```bash
npm start
```

Open browser:

```
http://localhost:3000
```

---

## 📌 Future Improvements

- Multi-currency ML predictions
- Automated model retraining
- User authentication
- Portfolio tracking

---

## 👨‍💻 Author

**Abitha Shiny**

---

## ⭐ If you like this project

Give the repository a **star ⭐ on GitHub**
