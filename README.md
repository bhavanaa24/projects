# Intelligent Accident Detection System Using CNN & Flask

## 📌 Project Overview
The Intelligent Accident Detection System is a real-time AI-based safety solution designed to automatically detect road accidents from images or video footage. The system leverages Convolutional Neural Networks (CNN) and YOLOv8 for accident detection, a Flask backend for processing and report generation, and a Next.js frontend for visualization and monitoring. Upon detecting an accident, the system automatically generates a legal PDF report and sends alert emails with location details to registered authorities.

---

## 🎯 Problem Statement
To develop an AI-based system that revolutionizes accident detection and emergency response, enhancing road safety through real-time monitoring and instant alert notifications

---

## 🚀 Features
-Real-time accident detection using CNN and YOLOv8
-Image and video-based accident analysis
-Automatic accident severity classification (Minor / Moderate / Severe)
-Flask REST APIs for backend processing
-Secure user and admin authentication
-MongoDB-based storage of accident records
-Automatic legal PDF report generation
-Email alerts with PDF report and Google Maps location
-Responsive web dashboard using Next.js
-Cloud-based image/video storage (Cloudinary / Google Cloud)

---

## 🛠️ Technologies Used

### Frontend
 - Next.js (React Framework)
 - HTML5
 - CSS3
 - JavaScript
 - Axios

### Backend
 - Python
 - Flask
 - Flask-JWT-Extended
 - Flask-Mail

### AI & Computer Vision
 - Convolutional Neural Network (CNN)
 - YOLOv8
 - OpenCV
 - NumPy

### Database & Cloud
 - MongoDB
 - Cloudinary / Google Cloud Storage
 - Reporting & Alerts
 - ReportLab (PDF generation)
 - SMTP (Email notifications)

---

🗂️ Project Structure
Accident-Detection-Web-App/
│
├── server/
│   ├── app.py
│   ├── blueprints/
│   │   ├── auth/
│   │   ├── accident/
│   │   ├── public/
│   │   └── emails/
│   ├── static/
│   │   └── videos/
│   ├── templates/
│   ├── .env
│
├── client/
│   ├── pages/
│   ├── components/
│   ├── public/
│   └── package.json
│
├── model/
│   ├── cnn_model.py
│   └── yolo_model.py
│
├── README.md
└── requirements.txt

---

⚙️ How to Run the Project

1️⃣ Backend Setup (Flask)

# To train the model
cd server 
cd ml
python train.py

# To start the backend
cd server
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py

Backend runs at:
👉 http://127.0.0.1:8080


2️⃣ Frontend Setup (Next.js)
cd client
npm install
npm run dev

Frontend runs at:
👉 http://localhost:3000


3️⃣ Environment Variables (.env)
MONGO_URI=mongodb://localhost:27017/flask_database
JWT_SECRET_KEY=your_secret_key
EMAIL=your_email@gmail.com
PASSWORD=your_email_app_password
SENDTO=receiver_email@gmail.com
CLOUD_NAME=your_cloud_name
API_KEY=your_api_key
API_SECRET=your_api_secret

🔄 System Workflow
-> Camera or uploaded video captures road footage
-> CNN + YOLOv8 model detects accident patterns
-> Flask backend receives detection data
-> Accident details stored in MongoDB
-> Legal PDF report generated automatically
-> Email alert sent with PDF and Google Maps location
-> Admin views accident details via dashboard

---

✅ Testing
Unit testing of APIs
Model testing using accident and non-accident videos
Frontend-backend integration testing
Email and PDF generation testing
All major test cases were executed successfully.

---

📈 Feasibility Summary
Technical Feasibility: Uses reliable open-source AI and web technologies
Economic Feasibility: Minimal cost using free tools and cloud services
Operational Feasibility: Easy to use with minimal training
Time Feasibility: Completed within academic schedule

---

🔮 Future Scope
Integration with IoT sensors (GPS, accelerometers)
Mobile application for instant alerts
Improved accuracy using advanced deep learning models
Smart city and emergency service integration
Cloud analytics and multilingual support

---

📚 Conclusion
This project demonstrates the effective use of AI and computer vision for improving road safety. By automating accident detection, alerting, and reporting, the system reduces response time, minimizes human dependency, and supports emergency services with accurate real-time information.