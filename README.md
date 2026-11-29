# SALT VSD TIPS TRACKER

A static web app (one `index.html`) backed by Firebase Authentication + Firestore. No build step. Hosted free on GitHub Pages.

Files: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `firebase-rules.txt`, `README.md`.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com → **Add project** (Analytics not needed).
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable.**
3. **Build → Firestore Database → Create database** → production mode → choose a region close to you (e.g. `asia-south1` Mumbai).

## 2. Publish the security rules
Firestore → **Rules** tab → replace everything with the contents of `firebase-rules.txt` → **Publish**.

What the rules enforce:
- Only the Cashier (`role: "admin"`) can read tips, create entries, or reverse entries.
- Staff can create only their own profile, and only with `role: "staff"` (nobody can self-promote).
- Staff can read only ledger rows where `staffUid` is their own UID. They cannot write anything except their profile.
- Nothing can be deleted. Existing records can only be changed to mark them *reversed* (amounts/dates are immutable).
- Audit logs are append-only.

## 3. Add the Firebase config to the app
Project settings (gear) → **Your apps → Web (`</>`)** → register app → copy the `firebaseConfig` object into the top of the script in `index.html`
(search for `PASTE YOUR FIREBASE WEB CONFIG`). These values are public identifiers, not secrets; security comes from the rules.
**Never** put a service-account key in this project.

## 4. Create the Cashier (admin) account – one time
1. Open the app, choose **Create staff account**, register the Cashier's name/email/password.
2. Firebase console → Firestore → `users` → open that user's document → change field `role` from `staff` to `admin`. (Done in the console on purpose; the app and rules cannot create admins.)
3. Sign out and back in. The Cashier now sees Dashboard / Online Tips / Advances / Backup.
4. Each staff member registers themselves the same way. They appear in the Cashier's *Staff name* dropdown automatically.

## 5. Deploy to GitHub Pages
1. Create a GitHub repository and upload all 6 app files to the root (README optional).
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. Your site: `https://<username>.github.io/<repo>/`.
4. Firebase → Authentication → **Settings → Authorized domains → Add** `<username>.github.io`. (Sign-in will fail without this.)
5. On Android: open the site in Chrome → menu → **Install app**.

When you update the app, bump `CACHE` in `service-worker.js` (e.g. `v2`).

## 6. Automated backups
Scheduled Firestore backups need the **Blaze (pay-as-you-go)** plan and the `gcloud` CLI (or Cloud Shell):
```
gcloud config set project YOUR_PROJECT_ID
gcloud firestore backups schedules create --database='(default)' --recurrence=daily --retention=14w
gcloud firestore databases update --database='(default)' --enable-pitr     # optional 7-day point-in-time recovery
```
List backups: `gcloud firestore backups list`.
Restore into a NEW database: `gcloud firestore databases restore --source-backup=BACKUP_PATH --destination-database=restored-db`
then point `firebaseConfig`/export from that database, or copy data back.

## 7. Manual export and recovery
- **Export:** Backup tab → *Download full backup (JSON)*. Do this at least weekly. Monthly Excel exports are on the Online Tips and Advances tabs.
- **Recovery:** Backup tab → *Restore* → choose the JSON file. Missing tip/ledger records are re-created; existing ones are untouched.
- If the app is lost, your data is still in Firestore: redeploy the files and reconnect.

## How the accounting works
- Tips = Actual Paid − Bill Amount (rejects negatives).
- Closing Outstanding = Opening + New Advances − Actual Adjustments.
- Opening for any month = all non-reversed entries dated before that month, so balances carry forward automatically and never reset. A new month's report simply appears when the calendar month changes; the month picker shows any past month.
- "Edit" is done as **Reverse (with reason) + re-enter**, so history stays auditable. Reversed rows stay visible, struck through.
- Duplicate protection: each form submission has a unique ID (double taps cannot create two rows), and the same bill number on the same date is rejected.
- The header shows ✔ Synced / ⏳ Syncing / ⚠ Offline. A save is confirmed only after Firebase acknowledges it.

## Known limits
- The Cashier's browser loads the whole ledger to compute balances; fine for a restaurant's volume, revisit if it reaches tens of thousands of rows.
- Anyone can self-register, but a new account has no access to any financial data until the Cashier records entries for them.
