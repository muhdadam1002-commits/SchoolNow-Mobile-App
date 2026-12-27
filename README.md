# SchoolNow – Automated School Bus System (ASBS)

A Flutter-based mobile application developed to improve school bus transportation management through digital booking, QR code attendance, and real-time bus tracking.

## Project Overview

SchoolNow is an Automated School Bus System (ASBS) designed to improve communication and coordination between school bus drivers, students, parents, and administrators.

The application provides a centralized platform for managing student registration, bus bookings, attendance records, bus routes, and journey monitoring.

## Technologies Used

- **Flutter & Dart** – Mobile application development
- **Firebase Cloud Firestore** – Real-time database
- **Supabase** – Backend services and data management
- **Google Maps API** – Bus location and tracking
- **Mobile Scanner** – QR code scanning
- **QR Flutter** – QR code generation

## Key Features

### Admin
- Manage bus information
- Manage driver information
- Manage bus routes
- View and manage booking records

### Driver
- View assigned trip information
- Scan student QR codes
- Record student attendance
- Update trip status

### Student
- Register student information
- Generate QR code for identification
- Book school bus services
- View trip and attendance status

### Parent
- Monitor student trip status
- Track bus location
- View journey information


## System Screenshots

### Login Screen
![Login Screen](Screenshot/login.png)

### Admin Dashboard
![Admin Dashboard](Screenshot/admin-dashboard.png)

### Add Bus Route
![Add Bus Route](Screenshot/add-bus-route.png)

### Student QR Pass
![Student QR Pass](Screenshot/student-qr-pass.png)

### Trip Status
![Trip Status](Screenshot/trip-status.png)

### Live Bus Tracking
![Live Bus Tracking](Screenshot/live-bus-tracking.png)

## Project Structure

```text
afc/
├── android/
├── ios/
├── lib/
│   ├── screens/
│   ├── firebase_options.dart
│   └── main.dart
├── web/
├── windows/
├── pubspec.yaml
└── pubspec.lock
```

## Installation and Setup

1. Install Flutter SDK and Android Studio.
2. Clone this repository.
3. Open the project folder named `afc`.
4. Run the following command to install dependencies:

   ```bash
   flutter pub get
   ```

5. Configure Firebase and Supabase credentials.
6. Connect an Android device or start an emulator.
7. Run the application:

   ```bash
   flutter run
   ```

## Project Information

- **Project Name:** SchoolNow – Automated School Bus System
- **Course:** Automated Fare Collection Technology (ISB46903)
- **Institution:** Universiti Kuala Lumpur (UniKL MIIT)
- **Project Type:** Academic Group Project
- **Platform:** Mobile Application

## Contributors

- Muhammad Adam Mustafa Kamal
- Muhammad Akmal Akif Bin Abdul Rahman
- Iman Zulhakim Bin Roslan

---

*This project was developed for academic purposes as part of the Automated Fare Collection Technology course.*