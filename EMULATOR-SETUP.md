<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛠️ Local Development Environment — VaulTau Emulator Setup</h1>
<blockquote>
<p><strong>Purpose:</strong> Establish a safe, repeatable, production-like local stack for exambank development — without risking live student data or analytics.</p>
</blockquote>
<hr>
<h2>Prerequisites</h2>
<p>Before you begin, make sure the following tools are installed on your machine:</p>

Tool | Why it's needed | Where to get it
-- | -- | --
Node.js | Runs the project and CLI tools | nodejs.org
Java JDK 11+ | Required for Firebase Emulator | adoptium.net — Temurin 21 LTS recommended
Firebase CLI | Initializes and runs Firebase locally | npm install -g firebase-tools
Netlify CLI | Runs local Netlify functions and site | npm install -g netlify-cli


<p>Inspect local Firestore documents at: <a href="http://127.0.0.1:4000/firestore">http://127.0.0.1:4000/firestore</a></p>
<hr>
<h2>Stopping &amp; Resuming</h2>
<p>Press <code>Ctrl+C</code> in the emulator terminal to stop.</p>
<p>State is saved in <code>emulator-data/</code>, so the next emulator run automatically restores your previous session. No re-seeding required unless you want a fresh state.</p>
<hr>
<p><em>Internal developer documentation — VaulTau Engineering</em></p></body></html><!--EndFragment-->
</body>
</html># 🛠️ Local Development Environment — VaulTau Emulator Setup

> **Purpose:** Establish a safe, repeatable, production-like local stack for exambank development — without risking live student data or analytics.

---

## Prerequisites

Before you begin, make sure the following tools are installed on your machine:

| Tool | Why it's needed | Where to get it |
|------|----------------|-----------------|
| **Node.js** | Runs the project and CLI tools | [[nodejs.org](https://nodejs.org/)](https://nodejs.org) |
| **Java JDK 11+** | Required for Firebase Emulator | [[adoptium.net](https://adoptium.net/)](https://adoptium.net) — Temurin 21 LTS recommended |
| **Firebase CLI** | Initializes and runs Firebase locally | `npm install -g firebase-tools` |
| **Netlify CLI** | Runs local Netlify functions and site | `npm install -g netlify-cli` |

> **⚠️ Windows users:** After installing Java, **restart your computer** before running `java -version`.

---

## Part 1 — Installation

> Run these steps **once**, in order, on a new machine.

### 1. Verify Java

```bash
java -version
```

If Java is not recognized, restart and try again.

### 2. Install Firebase CLI

```bash
npm install -g firebase-tools
```

### 3. Install Netlify CLI

```bash
npm install -g netlify-cli
```

### 4. Log in to Firebase

```bash
firebase login
```

Use the Google account that has access to the **eaxmbank** project.

### 5. Initialize the emulators

```bash
firebase init emulators
```

Answer the prompts as follows:

| Prompt | Answer |
|--------|--------|
| Ready to proceed? | `Y` |
| Select project | Use an existing project → **eaxmbank** |
| Which emulators? | **Authentication, Firestore, Storage** |
| Auth port | Accept default `9099` |
| Firestore port | Accept default `8080` |
| Storage port | Accept default `9199` |
| Enable Emulator UI? | `Y` |
| Emulator UI port | Enter to auto-assign |
| Download emulators now? | `Y` |

This generates `firebase.json` with the emulator configuration.

### 6. Log in to Netlify

```bash
netlify login
```

Make sure your user has access to the **exam-bank** Netlify team.

### 7. Link the local repo to the site

```bash
netlify link
```

Select **"Use current git remote origin"**.

### 8. Pull environment variables

```bash
netlify env:list --plain > .env
```

✅ **Installation complete.** Daily work from here on is just starting the emulator, seeding data when needed, and running Netlify Dev.

---

## Part 2 — Daily Startup

> Use this flow **every time** you need to work locally. The first run includes one extra seeding step.

### Step 1 — Open two terminals in the project root

You'll run the emulator in one terminal and the local site in the other.

### Step 2 — Start the Firebase Emulator

```bash
npm run emulator
```

Wait until you see:

```
✔ All emulators ready! It is now safe to connect your app.
```

The Emulator UI is available at: [http://127.0.0.1:4000/](http://127.0.0.1:4000)

### Step 3 — Seed the emulator *(first time only)*

```bash
npm run seed
```

> **Note:** This is the updated flow — seeding is now part of setup, not optional. Run it after `npm run emulator` completes and before starting the app. It copies the required dataset into the local emulator so the environment starts with real, usable data.

### Step 4 — Start Netlify Dev

```bash
npm run dev
```

Wait for the local site URL — typically: [http://localhost:8888/](http://localhost:8888)

### Step 5 — Create a local admin user *(if Auth emulator is empty)*

1. Open [http://127.0.0.1:4000/auth](http://127.0.0.1:4000/auth)
2. Click **Add user**
3. Use an email that appears in the `ADMIN_EMAILS` array in `firebase-config.js`
4. Set any password and save

### Step 6 — Open the admin panel

Navigate to: [http://localhost:8888/admin.html](http://localhost:8888/admin.html)

You should see the orange development banner confirming emulator mode is active.

---

## What Lives Where

| Action | Where it happens |
|--------|-----------------|
| Create or edit courses and exams | Local Firestore emulator |
| Upload PDFs | Local Storage emulator |
| Login and logout | Local Auth emulator |
| Run parsing / AI flows | Local app and functions, isolated from production data |

Inspect local Firestore documents at: [http://127.0.0.1:4000/firestore](http://127.0.0.1:4000/firestore)

---

## Stopping & Resuming

Press `Ctrl+C` in the emulator terminal to stop.

State is saved in `emulator-data/`, so the next emulator run automatically restores your previous session. No re-seeding required unless you want a fresh state.

---

*Internal developer documentation — VaulTau Engineering*