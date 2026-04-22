# 🥗 Foodlytics — Nutrient Analysis Made Easy

> A smart mobile application that simplifies food label reading and empowers users to make healthier dietary choices through OCR, AI/ML, and gamification.

---

## 📌 About the Project

**Foodlytics** is a final year B.Tech project developed by students of the Department of Computer Science & Engineering at the **Institute of Engineering & Technology, Dr. APJ Abdul Kalam Technical University, Uttar Pradesh (June 2025)**.

With the growing consumption of packaged foods, most people struggle to decode complex nutritional labels. Foodlytics addresses this by combining OCR-based label scanning, AI-powered health analysis, personalized recommendations, and gamified engagement — all in one cross-platform mobile app.

### Authors
| Name | Roll No. |
|------|----------|
| Ayush Dixit | 2100520100021 |
| Kalpana Bharti | 2100520100034 |
| Lalit Kumar Singh | 2100520100044 |

**Supervisors:** Prof. M.H. Khan & Mr. Raghvendra Singh  
**Department:** Computer Science & Engineering, IET Lucknow

---

## ✨ Features

- **Barcode Scanner** — Scan packaged food barcodes instantly using the phone camera
- **OCR-based Label Reading** — Extract nutritional text from food packaging using Tesseract OCR + OpenCV preprocessing
- **AI Health Scoring** — ML-based health score assigned to each product (0–100)
- **Personalized Recommendations** — AI-driven suggestions powered by Google Gemini 2.0 Flash, tailored to user goals, allergies, and dietary needs
- **Nutrition Dashboard** — Visual analytics including macro distribution, calorie trends, and allergen tracking
- **Gamification & Leaderboard** — Earn health points, climb leaderboards, unlock badges for healthy choices
- **AI Nutrition ChatBot** — Conversational health assistant (Google Gemini) for real-time dietary queries
- **User Profiles & History** — Secure authentication with scan history and account management

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Flutter (Android & iOS) |
| Backend | Node.js + Express.js |
| Database | MongoDB |
| OCR | Tesseract OCR + OpenCV |
| AI/ML | Google Gemini 2.0 Flash (`google-genai`) |
| Auth | JWT (JSON Web Tokens) + bcrypt |

---

## 📁 Repository Structure

```
Foodlytics/
├── android/           # Android platform files
├── ios/               # iOS platform files
├── lib/               # Flutter source code (UI + logic)
├── web/               # Web platform files
├── test/              # Unit and widget tests
├── pubspec.yaml       # Flutter dependencies
├── pubspec.lock       # Locked dependency versions
├── analysis_options.yaml
├── commit.sh
└── .gitignore
```

> The backend (Node.js/Express) and AI service code are maintained separately. Key backend modules include user authentication, barcode/product lookup, analytics schema, and the AI chatbot service.

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install) (stable channel)
- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- Google Gemini API key ([get one here](https://ai.google.dev/))

### 1. Clone the Repository

```bash
git clone https://github.com/Kalpana-18/Foodlytics-Nutrient-analysis-made-easy-.git
cd Foodlytics-Nutrient-analysis-made-easy-
```

### 2. Flutter Frontend Setup

```bash
flutter pub get
flutter run
```

### 3. Backend Setup

```bash
cd backend   # navigate to your backend folder
npm install
```

Create a `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_google_gemini_api_key
PORT=5000
```

Start the server:

```bash
node server.js
```

---

## 📱 App Screens

| Screen | Description |
|--------|-------------|
| Register / Login | Secure user onboarding with JWT auth |
| Home Dashboard | Daily scans, calories, avg health score, recent scan history |
| Barcode Scanner | Camera-based barcode & OCR scanning |
| Product Details | Full nutrition breakdown + AI-generated health score + alternatives |
| Analytics | Macro distribution charts, calorie trends, allergen breakdown |
| Leaderboard | Ranked gamification board with health points |
| AI ChatBot | Real-time nutrition assistant powered by Gemini |
| Profile | User identity, scan history, settings, logout |

---

## 🧠 System Architecture

```
User scans food packet
        ↓
App sets up personalized user profile
        ↓
Fetches data from backend (barcode DB / OCR)
        ↓
Generates health report & score via custom algorithms
        ↓
User gains health points → placed on leaderboard
        ↓
Recommends healthier alternatives
        ↓
Users interact with personalized AI chatbot
```

---

## 📊 Turnitin Similarity Report

- **Overall Similarity:** 8%
- **Integrity Flags:** 0
- **No suspicious text manipulations found**

---

## 🔮 Future Scope

- Real-time recognition of fresh/unpackaged foods via camera AI
- Multi-language support
- Wearable device integration (fitness bands, smartwatches)
- Community food reviews and social goal-setting
- AI-based personalized meal planning

---

## 📄 License

This project was developed for academic purposes as part of the B.Tech final year curriculum at IET Lucknow, Dr. APJ Abdul Kalam Technical University, Uttar Pradesh.

---

## 🙏 Acknowledgements

Special thanks to **Prof. M.H. Khan**, **Mr. Raghvendra Singh**, **Dr. Pawan Kumar Tiwari**, and the Project Evaluation Committee for their invaluable guidance throughout this project.
