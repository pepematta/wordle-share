# Wordle Share

Compare your daily Wordle results with friends — leaderboard, streaks, word ratings.

## Setup (5 minutes)

### 1. Create a Firebase project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → give it a name (e.g. `wordle-share`) → Continue
3. Disable Google Analytics (not needed) → **Create project**

### 2. Create a Firestore database

1. In the left sidebar → **Build → Firestore Database**
2. Click **Create database**
3. Choose **Start in test mode** → Next → pick any region → **Done**

### 3. Get your web app config

1. In the left sidebar → click the ⚙️ gear → **Project settings**
2. Scroll to **Your apps** → click **</>** (Web)
3. Register the app (any nickname) → **Register app**
4. Copy the `firebaseConfig` object shown

### 4. Paste config into `index.html`

Open `index.html` and replace the `FIREBASE_CONFIG` block near the top:

```js
const FIREBASE_CONFIG = {
  apiKey:            "your-api-key",
  authDomain:        "your-project.firebaseapp.com",
  projectId:         "your-project-id",
  storageBucket:     "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123"
};
```

### 5. Deploy to GitHub Pages

1. Go to your repo on GitHub → **Settings → Pages**
2. Source: **Deploy from a branch** → branch: `main` / folder: `/ (root)` → **Save**
3. Your app will be live at `https://your-username.github.io/wordle-share/`

Share that URL with your friends and you're done.

---

## How it works

- **Submit**: After playing NYT Wordle, tap "Share" in the app → copy → paste into this app with ⌘V. Or manually select your try count.
- **Rate**: Score the word difficulty 1–10. Friends' ratings reveal after you rate (blind first).
- **Leaderboard**: Streak (consecutive days played), avg tries, and today's results.

## Data & privacy

All data is stored in your own Firebase project. No third parties. The app works for any size friend group — just share the URL.

## Firestore security (optional hardening)

The default "test mode" rules expire after 30 days. To keep it open for your friends indefinitely, set these rules in Firestore → Rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

For better security (optional), you can restrict writes per document ID so users can only write their own data.
