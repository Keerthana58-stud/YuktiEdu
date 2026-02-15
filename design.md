# EduMentor – System Design Document

## 1. System Overview

EduMentor is an AI-powered adaptive learning platform that analyzes student academic performance and predicts risk levels using machine learning. Based on these predictions, the system provides personalized mentoring, summaries, and quizzes.

---

## 2. System Architecture

The system follows a layered architecture:

Frontend Layer → Backend Layer → ML Layer → Database Layer

---

## 3. Architecture Components

### 3.1 Frontend Layer
- Student Dashboard
- Admin Dashboard
- Displays risk levels, summaries, quizzes, and analytics

### 3.2 Backend Layer (FastAPI)
- Authentication Module (JWT-based)
- Risk Prediction API
- Topic Assignment API
- Quiz Generation API
- Summary Generation API

### 3.3 Machine Learning Layer
- XGBoost Risk Classifier
- Feature Encoding (Label Encoding)
- Probability Output Engine
- Risk Classification (Low / Medium / High)

### 3.4 Database Layer (MongoDB)

Collections:
- Users
- Topics
- Assignments
- Risk Predictions
- Quiz Attempts

---

## 4. Data Flow

1. User logs in through frontend.
2. Student performance data is sent to backend.
3. Backend forwards data to ML model.
4. XGBoost predicts risk level with probabilities.
5. Prediction results stored in MongoDB.
6. AI mentor generates recommendations.
7. Dashboard displays personalized insights.

---

## 5. Security Design

- JWT-based authentication
- Role-based access control
- Encrypted password storage (bcrypt)
- Protected API endpoints

---

## 6. Scalability Design

- Cloud deployable architecture
- Stateless backend services
- Modular API structure
- MongoDB scalable database support

---

## 7. Future Enhancements

- Cross-subject performance analytics
- Career recommendation module
- Gamification features
- Offline accessibility support
