# AMME Platform — Setup Guide

## What this is
A real-time workload coordination platform for the Asset Management & Maintenance Engineering
department at University of Twente. Replaces the physical sticky-note canvas.

## Files included

| File | Purpose |
|------|---------|
| `amme-platform.html` | **Production version** — requires Firebase + Microsoft Azure AD setup |
| `amme-platform-demo.html` | **Preview version** — standalone, uses localStorage, no backend needed. Open directly in your browser to test the UI. |
| `AMME-Setup-Guide.md` | This guide |

---

## Step 1 — Create a Firebase project (free)

1. Go to https://console.firebase.google.com
2. Click **Add project** → name it `amme-platform`
3. Disable Google Analytics (not needed) → **Create project**

---

## Step 2 — Enable Authentication (Microsoft / Azure AD)

1. In Firebase console → **Authentication** → **Get started**
2. Under **Sign-in method** → enable **Microsoft**
3. You'll need to register an application in the **Azure Portal** (https://portal.azure.com) — ask your IT admin or follow these steps:
   - Go to **Azure Active Directory** → **App registrations** → **New registration**
   - Name: `AMME Platform`
   - Redirect URI: Web → `https://amme-platform.firebaseapp.com/__/auth/handler`
   - Register and note the **Application (client) ID**
   - Under **Certificates & secrets**, create a new client secret
   - Copy the **Tenant ID** from the Azure AD overview page
4. Back in Firebase: paste the **Client ID** (Application ID) and **Client Secret**, and enter the **Tenant ID** (for UT, this could be `utwente.nl` or a specific tenant GUID)
5. Add your support email
6. Under **Authorized domains** → add your deployment domain

> ⚠️ The `amme-platform.html` file is already configured for Microsoft auth.  
> Open the file and find the section with `new OAuthProvider('microsoft.com')` — replace `utwente.nl` with the actual Azure AD tenant ID if needed.
---

## Step 3 — Enable Firestore

1. Firebase console → **Firestore Database** → **Create database**
2. Choose **Start in production mode** → pick a region (europe-west1 for Netherlands)
3. After creation, go to **Rules** tab and paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /amme_cards/{cardId} {
      allow read, write: if request.auth != null
                         && request.auth.token.email.matches('.*@utwente\\.nl');
    }
  }
}
```

This restricts access to @utwente.nl Microsoft 365 accounts only.

---

## Step 4 — Get your Firebase config

1. Firebase console → Project settings (gear icon) → **Your apps** → **Add app** → Web (</>)
2. Register app as `amme-platform-web`
3. Copy the `firebaseConfig` object — it looks like:

```js
const firebaseConfig = {
  apiKey:            "AIzaSy...",
  authDomain:        "amme-platform.firebaseapp.com",
  projectId:         "amme-platform",
  storageBucket:     "amme-platform.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123"
};
```

4. Open `amme-platform.html`, find the section marked `/* ── FIREBASE CONFIG ──` and replace the
   placeholder values with your actual values.

---

## Step 5 — Deploy to GitHub Pages (free hosting)

Option A — GitHub Pages (simplest, free forever):
```bash
# Create a new repo on GitHub called amme-platform
git init
git add index.html README.md
git commit -m "Initial AMME platform"
git remote add origin https://github.com/Faazil-jpg/amme-platform.git
git push -u origin main

# Then in GitHub repo Settings → Pages → Source: main branch, / (root)
# Your URL: https://faazil-jpg.github.io/amme-platform
```

Option B — Firebase Hosting (also free, custom domain possible):
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Select your amme-platform project
# Public directory: .  (current folder)
# Single page app: No
firebase deploy
# Your URL: https://amme-platform.web.app
```

---

## Firestore data structure

```
amme_cards/{cardId}
  title:     string       — card title
  body:      string       — description
  domain:    string       — "collaborating" | "academic" | "strategic"
  layer:     string       — "blocks" | "vision" | "actions"
  owner:     string       — name or email of responsible person
  status:    string       — "todo" | "progress" | "done" | "blocked"
  createdAt: timestamp
  createdBy: string       — email of creator
  updatedAt: timestamp
```

---

## Features built in v1

- [x] Real-time sync via Firestore (all users see changes instantly)
- [x] Microsoft Azure AD Auth (UT accounts only)
- [x] Apple-inspired light UI (Inter font, frosted glass nav, pill buttons)
- [x] 3×3 Workload Canvas (drag-and-drop between cells)
- [x] Card status (To do / In progress / Done / Blocked)
- [x] Meeting Mode (auto-pulls in-progress + blocked items as agenda)
- [x] Action items tracker in Meeting Mode
- [x] Meeting summary export (.txt)
- [x] Canvas data export (.json)
- [x] Strategic Roadmap view

## Roadmap — future additions

- [ ] File attachments per card
- [ ] Comments / discussion thread per card
- [ ] Email notifications on status changes
- [ ] Canvas versioning / history
- [ ] UT theme / branding customisation
- [ ] Admin panel (manage users, archive canvases)
