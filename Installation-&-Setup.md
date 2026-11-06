# 💻 Installation & Setup

This guide will help you run the Emaar Tasks application on your local machine for development and testing.

## Prerequisites
Before you begin, ensure you have the following installed:
*   [Node.js](https://nodejs.org/) (For Firebase CLI)
*   [Python](https://www.python.org/) (For running a local server)
*   A modern web browser (Chrome, Edge, or Safari)

## Step 1: Clone the Repository
Open your terminal (Command Prompt or Git Bash) and run:
`git clone https://github.com/HazemYT55/Emaar-Apps-by-hzm.x.git`

## Step 2: Start a Local Server
Because this app uses ES6 Modules and Firebase, it **must** run on a local server. Navigating to `file:///` will not work.

Navigate to the project folder:
`cd Emaar-Apps-by-hzm.x`

Start a Python server:
`python -m http.server 8000`

*(If you don't have Python, you can use the "Live Server" extension in VS Code).*

## Step 3: Access the App
Open your browser and go to:
[http://localhost:8000](http://localhost:8000)

## Step 4: Firebase Setup (If you are the Admin)
If you are setting up a new environment, you need to connect to Firebase:
1.  Create a project in [Firebase Console](https://console.firebase.google.com/).
2.  Enable **Authentication** (Email/Password, Google, GitHub).
3.  Enable **Firestore Database** (Start in Test Mode).
4.  Copy your Firebase config keys and paste them into `firebase-config.js`.

---
*[Back to Home](Home)*