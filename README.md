# PCGuard Mobile App

The student app for PCGuard, built with Flutter for Android first. Students use it to pair with a library computer, control protection and receive alerts.

> **Status:** In development. The features below are planned.

## Features

- Student registration, login and logout
- QR code pairing with a computer
- Activate and deactivate protection
- Push notifications for suspicious movement
- Event history

## Screens

| Screen | Purpose |
|--------|---------|
| Welcome / Login | Sign in or register |
| Home | Current computer and protection status |
| QR Scanner | Pair with a computer |
| Computer Details | Computer code, online status, camera readiness |
| Protection | Activate or deactivate |
| Alert Details | Event type, computer, time and delivery status |
| Event History | Past alerts |
| Settings | Notifications, devices and logout |

## Tech Stack

Flutter, Dart and Firebase Cloud Messaging.

## Setup

**Requirements:** Flutter SDK, Android Studio or the Android SDK, and an Android phone or emulator.

Once the Flutter project has been added to this folder:

```bash
cd mobile
flutter pub get
flutter run
```

Push notifications also need a Firebase project configured for the app.

## Limitations

- Alerts need a network connection on both the computer and the phone.
- Notifications must be enabled on the phone.
