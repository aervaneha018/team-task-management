## 🚀 Getting Started

Follow these steps to set up and run the project locally.

### 1️ Clone the Repository

```sh
cd team-task-managment-ai
npm install
npm run dev  


#install the dependencies 
yarn install

#run the development server 
yarn dev 


#if that still fails:
#if yarn dev still gives an error after installing, it's possible the project uses npm instead. Try these two commands in order:

npm install

npm run dev
```

### 2 Firebase Setup

1. Create a **Firebase project** at [Firebase Console](https://console.firebase.google.com/)
2. Enable **Firestore & Authentication**
3. Add your Firebase config to `src/lib/firebase.ts`:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 3️ Run Locally

```sh
npm start
```

### 4 Build for Deploy

```sh
npm build
```

### 5 Deploy to Firebase

```sh
firebase deploy
```

---

## ⚡ Tech Stack

- **React** – Frontend framework 🖥️
- **Firebase** – Authentication, Firestore, and Hosting 🔥
- **Bolt.new** – AI-powered code generation 🤖
