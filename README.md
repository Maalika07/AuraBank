# AuraBank - Secure Digital Banking Platform

A proof-of-concept next-generation digital banking platform with biometric (face/fingerprint) and password-based authentication.



## Overview

AuraBank is a secure, user-friendly digital banking application that integrates facial recognition biometric authentication alongside traditional password-based login. Users can register with biometric data, securely log in, and perform real-time banking operations such as deposits and withdrawals.

The platform is built with a Flask backend, SQLite for database management, and the face_recognition library for biometric processing, complemented by a modern dark-themed interactive UI across both web and mobile platforms.

---

## Features

- Dual Authentication - Password and Biometric (face/fingerprint) via Android BiometricPrompt API
- Android Mobile App - Multi-activity architecture with a dark-themed dynamic UI
- Real-time Transactions - Deposits, withdrawals, and money transfers with instant balance updates
- Transaction History - Color-coded history (sent in red, received in green) with formatted timestamps
- Facial Recognition - Powered by the face_recognition library for biometric enrollment and verification
- Supabase Backend - Backend-as-a-Service for scalable data management and authentication
- Session Management - SharedPreferences-based session tracking with secure logout flow

---

## Architecture

### Mobile Application (Android)

| Activity | Responsibility |
|---|---|
| MainActivity | Entry point and navigation |
| LoginActivity | Password and biometric login |
| RegisterActivity | User registration with biometric enrollment |
| DashboardActivity | Balance, account info, and transaction history |

All screens use Android's dark UI theme with AuraBackgroundView for dynamic visual effects. WindowInsetsCompat is used for status/navigation bar padding adjustments. RecyclerView and TransactionAdapter handle paginated transaction history.

### Backend

- Flask REST API handling login, registration, user data, and transaction endpoints
- Supabase as the primary Backend-as-a-Service platform
- SQLite for local and lightweight data management
- face_recognition library for biometric data processing

---

## User Flows

### Registration
1. User fills in name, username, email, phone, account number, and password.
2. Form validates completeness, email format, and password strength (minimum 8 characters, at least one letter and number).
3. BiometricPrompt is triggered - on success, data is sent via Retrofit API to the backend.

### Login
1. User enters username and password.
2. Biometric prompt is triggered for secondary verification.
3. On success, user is navigated to the dashboard with their account data.

### Transaction
1. User initiates a transfer by entering recipient account and amount.
2. A biometric prompt authorises the transaction before execution.
3. Balance and transaction history are refreshed instantly upon success.

---

## Security

| Layer | Mechanism |
|---|---|
| Biometric | Android BiometricPrompt - raw data never exposed in transit |
| Password | Strength-validated on client; hash-based verification on backend |
| Session | SharedPreferences-based; invalidated on logout |
| API | All sensitive operations gated behind biometric prompt before network request |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile Frontend | Android (Kotlin), BiometricPrompt API, Retrofit |
| Web Frontend | React |
| Backend | Python, Flask |
| Database | SQLite, Supabase |
| Biometrics | face_recognition library |

---

## Installation and Setup

### Backend (Flask)

```bash
git clone https://github.com/your-username/aurabank.git
cd aurabank/backend

pip install flask face_recognition sqlite3

python app.py
```

### Android App

1. Open the android/ folder in Android Studio.
2. Update the base URL in the Retrofit config to point to your Flask backend.
3. Build and run on a device or emulator with biometric hardware support.

---

## References

- Flask Documentation - https://flask.palletsprojects.com/
- face_recognition Library - https://github.com/ageitgey/face_recognition
- SQLite Documentation - https://www.sqlite.org/docs.html
- Android Biometric API Guide - https://developer.android.com/training/sign-in/biometric-auth
- React Official Documentation - https://reactjs.org/docs/getting-started.html

---

## License

This project is developed as an academic proof-of-concept for the course Introduction To Python (22AIE205). All rights reserved by the authors.
