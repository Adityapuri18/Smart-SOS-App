# 🚨 Smart SOS App

A smart emergency response mobile application built using React Native and Node.js. It helps users send SOS alerts, share their location, manage emergency contacts, and trigger emergency assistance using voice commands.

## 📱 Screenshots

![Home Screen](screenshots/Home.png)
![Login Screen](screenshots/Login.png)
![Profile Screen](screenshots/profile.png)
![History Screen](screenshots/history.png)
![Settings Screen](screenshots/settings.png)



## ✨ Features

- User registration and login.
- Secure authentication using JWT.
- One-tap SOS emergency alerts.
- 5-second countdown to cancel false alarms.
- Voice-activated SOS using the command **"HELP HELP HELP"**.
- Emergency contact management.
- Live location tracking and map integration.
- Emergency SMS notifications using Twilio.
- Real-time communication using Socket.IO.
- Emergency alert history.
- User profile and settings.

## 🛠️ Tech Stack

### Frontend
- React Native
- TypeScript
- React Navigation
- React Native Maps
- Socket.IO Client
- React Context API

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JWT Authentication
- Twilio

## 📂 Project Structure

```text
Smart-SOS-App/
│
├── Backend-SOS/
│   └── backend/
│       └── src/
│           ├── middleware/
│           ├── models/
│           ├── routes/
│           ├── services/
│           ├── config.js
│           └── server.js
│
├── SOSApp/
│   ├── android/
│   ├── ios/
│   └── src/
│       ├── context/
│       ├── navigation/
│       ├── screens/
│       ├── services/
│       ├── theme/
│       ├── types/
│       └── utils/
│
├── screenshots/
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Adityapuri18/Smart-SOS-App.git
cd Smart-SOS-App
```

### 2. Backend Setup

```bash
cd Backend-SOS/backend
npm install
```

Create a `.env` file and configure the required environment variables.

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd SOSApp
npm install
```

Start Metro:

```bash
npx react-native start
```

Run the Android application in another terminal:

```bash
npx react-native run-android
```

## 🔐 Environment Variables

Configure the following variables in your backend `.env` file:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
```

Use your own credentials. Never commit your actual `.env` file.

## 🚨 SOS Alert Workflow

1. User activates the SOS button or the configured voice command.
2. The application starts a 5-second cancellation countdown.
3. The user can cancel the alert during this period.
4. If not cancelled, the emergency alert is processed.
5. The backend handles the alert and notification process.
6. Emergency contacts receive the configured SMS notification.

## 👨‍💻 Developer

**Aditya Puri**

GitHub: [Adityapuri18](https://github.com/Adityapuri18)

---

⭐ If you find this project useful, consider giving it a star!