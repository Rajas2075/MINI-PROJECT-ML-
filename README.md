# AI-Powered Inventory Management System (IMS)

A professional web application for retail inventory management featuring **Deep Learning (LSTM)** forecasting and a real-time **QR-based POS system**.

## 🌟 Core Features
* **AI-Driven Forecasting:** Utilizes an LSTM model to predict future sales based on historical trends.
* **Festival & Seasonal Intelligence:** Automatically adjusts predictions for major Hindu festivals (Diwali, Ganesh Chaturthi, Holi, etc.) and Indian seasons.
* **DMart-Style POS System:** Desktop billing interface that updates in real-time when products are scanned via mobile devices.
* **Inventory Health Monitoring:** Real-time tracking of low stock, total revenue, and product expiration dates.
* **Confidence Scoring:** Every prediction includes a confidence level (e.g., 96.8%) to assist in decision-making.

## 🛠️ Tech Stack
* **Backend:** Python / Flask
* **Machine Learning:** TensorFlow, Keras, Scikit-Learn
* **Frontend:** HTML5, CSS3 (Premium UI/UX), JavaScript
* **Database:** CSV (for scalability and ease of deployment)

## 🚀 Getting Started
1. Clone the repo: `git clone https://github.com/Rajas2075/MINI-PROJECT-ML-.git`
2. Install requirements: `pip install -r requirements.txt`
3. Start the server: `python app.py`
4. Visit `http://127.0.0.1:5000` in your browser.

## 📈 Prediction Logic
The system applies a dynamic multiplier to baseline sales if a target date falls within a festive window (e.g., +40% increase for Diwali/Christmas).
