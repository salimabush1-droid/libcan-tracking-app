# LIBCAN Equipment Tracking — Operator Guide

A one-page cheat-sheet for whoever runs the app day to day. Keep it simple:
almost everything happens **inside the app**. The only thing that lives
**outside** the app is the actual login (password), which is handled in the
Firebase Console.

---

## The one thing to remember

There are **two separate systems**:

1. **The app** — holds each person's *profile* (name, username, role, phone).
2. **Firebase Authentication** — holds each person's *login* (username + password).

Adding someone to the app does **not** create their login. You do both.
This is the #1 thing that trips people up, so it's the first thing below.

---

## Add a new staff member

Do **both** steps, or the person won't be able to sign in.

**Step 1 — Create their profile (in the app)**
1. Open the app and sign in as a manager/owner.
2. Go to **Settings → + Add user**.
3. Fill in their name; the username auto-fills (e.g. "Jane Smith" → `janesmith`).
4. Pick their **role** (see roles below) and **Save**.

**Step 2 — Create their login (in Firebase)**
1. Go to the [Firebase Console](https://console.firebase.google.com/) →
   project **libcan-tracking-program** → **Authentication → Users → Add user**.
2. **Email:** their username + `@libcan.app` — e.g. `janesmith@libcan.app`.
   (Managers/owners can use a real email address instead, if you prefer.)
3. **Password:** set a temporary one and give it to them.
4. Tell them to sign in with just their first name / username and that
   password, then change it under **Settings → Change password**.

> The username in Step 1 and the email prefix in Step 2 **must match**.
> `janesmith` in the app = `janesmith@libcan.app` in Firebase.

---

## Reset a forgotten password

There is no "forgot password" email link — a manager resets it by hand.

1. Firebase Console → **Authentication → Users**.
2. Find the person's row (`theirname@libcan.app`).
3. Use the **⋮** menu → **Reset password** (or delete + re-add with a new
   password), and give them the new password.
4. They can change it themselves afterward under **Settings → Change password**.

---

## Remove someone

1. **In the app:** Settings → open their user → set **Active** to No (or delete).
2. **In Firebase:** Authentication → Users → **⋮ → Disable / Delete** their row.

Disabling in Firebase is what actually stops them logging in, so don't skip it.

---

## Roles (what each level can do in the app)

From most to least access:

| Role | Who it's for |
|------|--------------|
| **Developer** | Full access (the owner login — `salim.libcan@gmail.com`). |
| **Admin / Owner** | Full management access. |
| **General Manager (gm)** | Manager dashboard, users, all equipment and jobs. |
| **Supervisor / PM (super)** | Manage jobs and equipment for their work. |
| **Staff** | Simplified home screen: scan, check gear out/in, report problems. |

> **Note:** roles control what each person **sees and can tap** in the app.
> They are *not* enforced by the database, so only give logins to people you
> trust with the data. (If you ever want the database itself to block staff
> from deleting users/equipment, that's a small change to
> `database.rules.json` — ask and it can be tightened.)

---

## Where the data lives

- **Firebase project:** `libcan-tracking-program`
- **Live data:** Firebase Realtime Database (auto-syncs to every device).
- **Offline:** the app keeps working with no signal and syncs when it's back.
- **No signal *and* first-ever load:** if the database URL isn't reachable,
  the app runs local-only and shows an amber "local only" banner — data stays
  on that one device until it reconnects.

---

## Install the app on a phone (staff)

It's a website that installs like an app — no App Store needed.

- **iPhone (Safari):** open the app's link → **Share → Add to Home Screen**.
- **Android (Chrome):** open the link → menu **⋮ → Install app** (or the
  "Add to Home screen" prompt).

Once installed it opens full-screen and works offline.

---

## Quick troubleshooting

| Problem | Fix |
|---------|-----|
| "Wrong username or password" | Check the username matches the Firebase email prefix exactly. Reset the password if unsure. |
| New person can't log in | You probably did the app step but not the Firebase step. Do Step 2 above. |
| Amber "local only" banner | No connection to the database — check internet; data will sync once it's back. |
| Someone left but can still log in | Disable/delete their row in **Firebase Authentication**, not just the app. |
| "Email/Password sign-in isn't enabled" | In Firebase Console → Authentication → Sign-in method, enable **Email/Password**. |
