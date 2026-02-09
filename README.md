```md
# SkillSwap MVP

SkillSwap is a React Native (Expo) mobile application prototype for a peer-to-peer skill exchange platform. Users can view skill offers, create posts, and manage a basic profile. This project is built as an MVP (Minimum Viable Product) based on the provided SRS.

## Features (MVP)

- Login / Signup screen 
- Home Feed showing skill offers
- Create Post screen to add a new skill offer (logs data and returns to feed)
- Profile screen showing user info, skills, and bio
- Basic navigation between screens

## Dummy Login Credentials

- Email: `test@student.com`  
- Password: `12345`

## Tech Stack

- React Native
- Expo
- JavaScript
- React Navigation (if used in your project)

## Folder Structure (Example)

```

SkillSwapMVP/
├── App.js
├── package.json
├── app.json
├── assets/
└── screens/
├── LoginScreen.js
├── HomeScreen.js
├── CreatePostScreen.js
└── ProfileScreen.js

````

## How to Run the Project

### 1. Prerequisites

Make sure you have these installed:
- Node.js
- npm or yarn
- Expo CLI

Install Expo CLI (if not installed):
```bash
npm install -g expo-cli
````

### 2. Install Dependencies

In the project folder, run:

```bash
npm install
```

or

```bash
yarn install
```

### 3. Start the App

Run:

```bash
expo start
```

Then:

* Press `a` to run on Android emulator, or
* Scan the QR code using Expo Go app on your phone.

## Project Purpose

This project is created as part of Assignment 1 for Mobile App Development. It demonstrates:

* Basic React Native UI
* Navigation between screens
* Handling forms and lists
* Using dummy data for an MVP
* Following the SkillSwap SRS requirements (without backend integration)

## Notes

* No real backend or database is connected (dummy data only).
* No payments or in-app messaging are included (as per SRS scope).
* UML diagrams and SRS are included separately in the A1 folder.

## Author

Babar Naeem
Reg No: 8963

```
