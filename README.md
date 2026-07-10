# NariGuard

## 🚨 The Idea

**NariGuard** is an intelligent personal safety platform designed specifically for women as a solution for **Track 1 – SafeSphere: Tech for Women's Safety & Security**.

In emergencies, every second matters. Unlocking a phone, searching for an app, or typing a message can waste valuable time. NariGuard eliminates these delays with **hands-free emergency assistance**, **automatic safety monitoring**, **anonymous incident reporting**, **safe navigation**, and a **community-powered safety network**.

By combining voice activation, real-time location tracking, automation, and crowd-sourced safety data, NariGuard transforms an ordinary smartphone into a proactive personal safety companion.

---

# 🔗 Important Links

* **Live Demo:** [https://nariguard.vercel.app](https://nariguard.vercel.app)
* **Demo Video:** [https://youtube.com/watch?v=nariguard-demo](https://youtube.com/watch?v=nariguard-demo)

---

# ✨ Features

## 1. Hands-Free Emergency SOS

When a user is in danger, NariGuard can trigger an emergency response instantly.

### 🎤 Voice Activation

* Continuously listens for the emergency keyword **"HELP"** using the **Web Speech API**.
* Works without requiring the user to unlock or navigate the phone.

### 👆 One-Tap SOS

* Manual emergency button for situations where speaking isn't safe.

### 📞 Multi-Channel Emergency Alerts

Using the **Twilio API**, NariGuard simultaneously:

* Places emergency phone calls with a recorded distress message
* Sends SMS alerts
* Shares the user's live Google Maps location
* Notifies every registered emergency contact

### ✅ Delivery Confirmation

Users receive a live status showing:

* Which contacts received the SMS
* Which calls were successfully placed
* Failed deliveries (if any)

This removes uncertainty during emergencies.

---

## 2. Smart Geofencing

NariGuard can automatically detect when a user leaves a predefined safe area.

Using the **HTML5 Geolocation API (`watchPosition`)**, the app:

* Continuously tracks the user's location
* Compares it with a predefined Safe Zone
* Automatically triggers the SOS system if the user exits the configured radius

No manual action is required.

---

## 3. Anonymous Harassment Reporting

Users can securely report incidents while protecting their identity.

Each report includes:

* Time of incident
* GPS location
* Incident category
* Description

An **Anonymous Mode** removes all personally identifiable information before storing the report in the database.

---

## 4. Nearby Safe Places

NariGuard helps users quickly locate safe public facilities nearby.

Using the **OpenStreetMap Overpass API**, it displays nearby:

* 🚓 Police Stations
* 🏥 Hospitals

These locations are shown as interactive map markers based on the user's current GPS location.

---

## 5. Community Safety Feed

Anonymous reports contribute to a community-driven safety network.

The application displays localized safety information such as:

> "3 incidents reported near your location this week."

This helps users stay informed about potentially unsafe areas before traveling.

---

## 6. Fake Incoming Call

For uncomfortable or potentially unsafe social situations, NariGuard can simulate a realistic incoming phone call.

Features include:

* Realistic incoming call screen
* Custom caller name
* Authentic ringtone playback

This provides a discreet way to leave uncomfortable situations without confrontation.

---

# 🛠 Tech Stack

### Frontend

* React 18
* Vite
* React Router
* Tailwind CSS
* Custom Glassmorphism UI

### Backend

* Node.js
* Express.js

### Database

* MongoDB Atlas
* Mongoose ODM

### APIs & Web Technologies

* Twilio API (Voice + SMS)
* OpenStreetMap Overpass API
* Web Speech API
* HTML5 Geolocation API

### Deployment

* Vercel (Frontend)
* Render (Backend)

### AI Tools

* Claude 3.5 Sonnet
* OpenAI GPT-4o

Used for:

* Architecture planning
* Twilio integration logic
* Code optimization
* Rapid backend scaffolding

---

# 🏗 System Architecture

NariGuard follows a **decoupled client-server architecture** designed for reliability, scalability, and low response time.

### Client (React + Vite)

Responsible for:

* Voice keyword detection
* Continuous GPS tracking
* User interface
* Map rendering
* SOS activation

The application continuously runs:

* Speech Recognition
* GPS monitoring (`watchPosition()`)

---

### Backend (Node.js + Express)

Handles:

* Authentication
* REST APIs
* SOS requests
* Harassment reports
* Communication with third-party services

Main endpoints include:

* `/api/sos`
* `/api/reports`

---

### Messaging Layer (Twilio)

When an SOS request is received:

1. Emergency contacts are fetched.
2. SMS alerts are sent.
3. Voice calls are initiated.
4. All requests execute **in parallel**, ensuring one failed request doesn't delay others.

---

### Database (MongoDB)

Stores:

* User profiles
* Emergency contacts
* Safe Zones
* Anonymous harassment reports

Reports are indexed for efficient location-based searches.

---

# 🤖 AI Integration

AI played a significant role during the 36-hour hackathon.

### Intelligent Feature Design

AI assisted in designing the asynchronous SOS workflow, ensuring:

* Parallel Twilio requests
* Faster emergency notifications
* Better fault tolerance

---

### Rapid Development

AI accelerated development by generating:

* Express route templates
* MongoDB/Mongoose schemas
* Backend boilerplate
* API integration patterns

This reduced development time, allowing the team to focus on testing, optimization, and improving user experience.

---

# 🌟 Why NariGuard?

Unlike traditional emergency apps that rely solely on manual interaction, NariGuard provides a **proactive safety ecosystem** by combining:

* 🎤 Hands-free voice activation
* 📍 Automatic geofencing alerts
* 📞 Instant multi-channel SOS notifications
* 🗺 Nearby safe-place navigation
* 🛡 Anonymous incident reporting
* 🤝 Community-driven safety awareness
* 📲 Fake call simulation for de-escalation

Together, these features create a comprehensive, intelligent, and responsive safety solution designed to protect women before, during, and after emergency situations.
