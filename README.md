# 🌿 Access Health App – Full Stack Setup

## 🧠 Overview
**Access Health App** is a smart health assistant designed to improve healthcare accessibility, especially for rural and underserved communities.  
The app integrates **voice-based health guidance**, **anonymous access**, **location-aware hospital information**, and **financial aid services** — making healthcare simpler, safer, and more inclusive.

🔗 **Figma Design:** [View Prototype]((https://www.figma.com/make/M0rYnW3cw5IUL4jt3Oqh1P/Access-Figma-Site?node-id=0-1&p=f&t=4rsEJZEHH0SAOtQY-0&fullscreen=1))

---

## 🩻 Features

| No | Feature | Description |
|----|----------|-------------|
| 1 | **Login Page** | Secure login using phone number and password. |
| 2 | **Create Account** | Signup using name, phone number, gender, and password. |
| 3 | **Anonymous Account** | Access app services without sharing personal details. |
| 4 | **Voice Health Assistant** | AI-enabled voice assistant that provides medical guidance through speech. |
| 5 | **Profile Management** | Users can update profile (e.g., pregnant, child); app sends health tips & vaccination reminders. |
| 6 | **Location & Disease Info** | Connects to nearby hospitals using Google Maps and shows distances. |
| 7 | **Emergency Help** | Dedicated button for instant medical emergency support. |
| 8 | **Financial Aid Request** | “Gupon Shohayta” option for requesting financial assistance. |
| 9 | **Health Data Storage** | Secure storage of user health records and information. |
| 10 | **Seasonal Alerts** | Automatic alerts for seasonal health issues (e.g., dengue, flu). |
| 11 | **Personal Health Tracker** | Tracks daily metrics like steps, sleep, and heart rate. |
| 12 | **Health Community & Info** | A space to share experiences, advice, and verified health info. |
| 13 | **Mental Health Support** | Awareness content and access to professional resources. |

---

## 🧩 High Level Design (HLD)

🔗 [View HLD Diagram (Eraser link)](https://app.eraser.io/)  
*(Add your public Eraser diagram link here)*  

**System Architecture Overview:**
👤 User
│
▼
🌐 Frontend (React / Next.js)
│
▼
🧠 Backend (Node.js / Express)
│ │
│ ├──> 🗄️ MongoDB (User & Health Data)
│ │
│ └──> 🎤 Voice Assistant API (Speech → Text → AI Response)
│
▼
📱 Response shown to user (Text / Voice)


**Technology Stack**
- **Frontend:** React.js / Next.js  
- **Backend:** Node.js + Express.js  
- **Database:** MongoDB Atlas  
- **AI / Voice API:** Speech-to-Text + OpenAI API  
- **Authentication:** JWT  
- **Deployment:** Docker + Nginx (optional)

---

## ⚙️ API Specification

Documented via **Swagger / Scalar**.  
🔗 [API Documentation Link](#)

**Example Endpoints:**
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with phone/password |
| POST | `/api/auth/anonymous` | Access without credentials |
| GET | `/api/voice/analyze` | Voice assistant query |
| GET | `/api/hospitals/nearby` | Get nearby hospital info |

---
## 🧪 Postman Collection
🔗 [View Postman Collection](#)

This collection includes:
- Auth endpoints (login, signup, anonymous)  
- Voice Assistant API tests  
- Health data and hospital fetch APIs

  

