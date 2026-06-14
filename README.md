# EasyLearn — Project 2 (SDG 4: Quality Education)

**Matric No:** A208463
**Name:** Muhammad Danial Ihsan
**Course:** TK2323 / TM2213 — Mobile Application Programming
**Instructor:** Dr. Nazatul Aini

---

## 📖 Project Description

EasyLearn is a Jetpack Compose study planner app designed to help students manage their subjects, track academic progress, and stay motivated through built-in study sessions. This project upgrades the Project 1 study planner by integrating advanced data persistence, live internet data, hardware sensors, and cloud connectivity.

---

## 🎯 SDG Theme

**SDG 4 — Quality Education**

Many students struggle to organize their subjects, manage study time, and stay motivated throughout the semester. EduTrack provides a simple, all-in-one planner that helps students track assignments, monitor progress, and build consistent study habits — supporting better learning outcomes.

---

## 🧩 Features

- **Home Screen** — Dashboard showing overall progress, daily motivational quote, and completed study session count
- **Subjects** — Add, view, update status, and delete subjects (stored locally with Room)
- **Study Session** — Shake the phone to start a 25-minute Pomodoro study timer (Accelerometer sensor)
- **Leaderboard** — Public ranking of students by completed study sessions (synced via Firebase Firestore)
- **Profile** — Edit name and study goal, syncs with leaderboard
- **Bottom Navigation** — Quick access to Home, Subjects, Study Session, Leaderboard, and Profile

---

## 📱 Screens (7 total)

1. Home — Dashboard + motivational quote
2. Subject List — View all subjects
3. Add Subject — Form to add new subject
4. Subject Detail — View/update/delete subject
5. Study Session — Shake-to-start Pomodoro timer
6. Leaderboard — Public ranking (Firebase)
7. Profile — Edit name & study goal

---

## ⚙️ Setup Instructions

1. Clone this repository
2. Open the project in **Android Studio** (latest stable version recommended)
3. Ensure `google-services.json` is present in the `app/` folder (already included for this project)
4. Sync Gradle (Room, Retrofit, Firebase, and Navigation dependencies will be downloaded automatically)
5. Run the app on an emulator or physical device (minimum SDK 24)
6. Internet permission is required for Retrofit (Quotes) and Firebase (Leaderboard)

---
