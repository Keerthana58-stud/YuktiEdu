# EduMentor – Project Requirements

## 1. Functional Requirements

### 1.1 Authentication
- User registration and login
- JWT-based authentication
- Role-based access control (Admin / Student)
- Secure password hashing

### 1.2 Student Module
- View personalized dashboard
- View predicted risk level (Low / Medium / High)
- Access AI-generated topic summaries
- Attempt dynamically generated quizzes
- View quiz performance history

### 1.3 Admin Module
- View all registered students
- Monitor student risk levels
- Assign topics to students
- Track academic performance trends
- View quiz analytics

### 1.4 Risk Prediction Module
- Accept student academic data (scores, attendance, assignments)
- Process data using XGBoost classification model
- Generate probability-based risk prediction
- Store predictions in database

### 1.5 AI Quiz Generator
- Generate topic-based quizzes dynamically
- Evaluate quiz responses
- Store quiz attempts and results in database

---

## 2. Non-Functional Requirements

- Secure authentication and authorization
- Scalable cloud-based architecture
- Fast API response time
- User-friendly interface
- Modular and maintainable code structure

---

## 3. Technology Stack

### Frontend
- React / Streamlit
- HTML, CSS, JavaScript

### Backend
- FastAPI (Python)
- JWT Authentication

### Database
- MongoDB

### Machine Learning
- XGBoost Classification Model
- Label Encoding
- Risk Prediction Engine

### Development Tools
- VS Code
- GitHub
- Postman
- MongoDB Compass