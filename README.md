# Denise

A minimalist campus assistant that runs in the browser. Sign in, chat with Denise in English or Taglish, and keep your tasks, reminders, class schedule and map pins in sync across devices. Includes a shared chat room for everyone using the app.

Denise started as a C++ console program (CampusBuddy) and was rebuilt as a web app with HTML, CSS and JavaScript on top of Firebase.

**Live site:** https://princeconol.github.io/campus-denise/

## Features

| Tab | What it does |
| --- | --- |
| **Chat** | Ask Denise for the date and time, your next class, math answers, tasks, reminders and places. Teach her facts and she remembers them. |
| **Tasks** | A to-do list with optional due dates, plus reminders that ring while the page is open. |
| **Schedule** | Add your classes by day, time, subject and room. Denise uses them to answer "next class". |
| **Map** | A sketch map you draw yourself. Name a place, tap the map to drop a pin, and ask "where is the library?" to highlight it. |
| **People** | A live public chat room with an online count. |

Other details:
- Email/password and Google sign-in.
- Your private data follows you across devices.
- Light and dark mode follow your device settings.
- Responsive layout for phones and desktops.

## Talking to Denise

| Say | What happens |
| --- | --- |
| `help` | Lists what Denise can do |
| `time` or `date` | Shows the current date and time |
| `next class` | Tells you your current or next class |
| `add task Read chapter 3` | Adds a task |
| `tasks` | Lists your tasks |
| `done 1` | Marks task 1 as done |
| `remind me to submit the form in 30 minutes` | Sets a reminder (units: seconds, minutes, hours, days) |
| `12 * (3 + 4)`, `2^10`, `sqrt 144`, `sin 30`, `log 100` | Math, using degrees for `sin`, `cos` and `tan` |
| `where is the library?` | Highlights the pin on the Map tab and gives any fact you taught her |
| `the library closes at 8 PM` | Teaches Denise a fact |
| `what time does the library close?` | Answers from what she learned |
| `forget library` | Deletes a fact |

## How it works

- **Frontend:** a single `index.html` with no build step. It uses the Firebase JavaScript SDK loaded from Google's CDN.
- **Backend:** Firebase Authentication and Cloud Firestore, protected by security rules.
- **Hosting:** GitHub Pages (any static host works).

### Data model

```
users/{uid}/tasks/{id}        private to that user
users/{uid}/reminders/{id}    private to that user
users/{uid}/schedule/{id}     private to that user
users/{uid}/places/{id}       private to that user
users/{uid}/facts/{id}        private to that user
messages/{id}                 shared chat, readable by any signed-in user
presence/{uid}                online heartbeat, written only by its owner
```

### Security

The Firebase config in `index.html` is meant to be public. Your data is protected by `firestore.rules`:
- Each person can only read and write their own private data.
- Chat messages can only be posted under your own account, with limits on message and name length.
- Each person can only write their own online heartbeat.
- Everything else is denied.

## Project files

```
index.html                 the whole app: markup, styles and logic
firestore.rules            Firestore security rules
firestore.indexes.json     Firestore indexes (none needed yet)
firebase.json              Firebase CLI config (only needed if you deploy with the CLI)
README.md                  this file
```

## Set up your own copy

### 1. Create the Firebase project
1. Go to https://console.firebase.google.com and create a project.
2. Add a **Web app** and copy its `firebaseConfig` values.
3. Open **Authentication → Sign-in method** and enable **Email/Password** and **Google**.
4. Open **Firestore Database**, create a database in production mode, then open the **Rules** tab, paste the contents of `firestore.rules`, and click **Publish**.

### 2. Add your config
Open `index.html`, find `const cfg=` near the bottom, and replace the values with yours:

```js
const cfg={
  apiKey:"YOUR_API_KEY",
  authDomain:"YOUR_PROJECT_ID.firebaseapp.com",
  projectId:"YOUR_PROJECT_ID",
  appId:"YOUR_APP_ID"
};
```

### 3. Host it on GitHub Pages
1. Create a public repository and upload these files, with `index.html` at the root.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. Your site appears at `https://YOUR_USERNAME.github.io/YOUR_REPO/` after a minute or two.

### 4. Authorize your domain
In Firebase, open **Authentication → Settings → Authorized domains**, click **Add domain**, and enter `YOUR_USERNAME.github.io`. Without this, Google sign-in is blocked.

### Optional: deploy with the Firebase CLI
Put `index.html` in a `public` folder, then run `firebase deploy --only hosting,firestore` from the project folder.

## Known limitations

- **Reminders only ring while the page is open.** Phone push notifications would need Cloud Functions, which require Firebase's paid Blaze plan.
- **Map is a hand-drawn sketch,** not real street data. Each user places their own pins.
- **The People chat is one public room.** Anyone who signs up can read and post. There are no private messages yet.
- **Sign-in is open.** Anyone with the link can create an account.
- **Old presence records are not cleaned up,** though they don't affect the online count.

## Ideas for later

- A shared campus map and facts that only an admin can edit
- Private messages between two users
- An invite code or school-email restriction
- Cloud Functions for push reminders

## Made by

[PrinceConol](https://github.com/PrinceConol)
