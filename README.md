# SALT VSD Tips Tracker: setup

Files: `index.html`, `manifest.json`, `service-worker.js`, `firestore.rules`, plus `icon-192.png` and `icon-512.png` (keep your existing icons). Firebase config in `index.html` points to project `salt-vsd-tips`.

## 1. Firebase
1. Console → Authentication → Sign-in method → enable **Email/Password**.
2. Firestore Database → create (production mode) → Rules tab → paste `firestore.rules` → Publish.
3. Authentication → Settings → Authorized domains → add your hosting domain (e.g. `yourname.github.io`).

## 2. First Admin (no username/password is built in)
1. Authentication → Users → Add user (your email + a strong password). Copy the **User UID**.
2. Firestore → Start collection `users` → Document ID = that UID, fields: `name` (string), `email` (string), `role` = `admin`, `active` = true (boolean).
Rules only let an existing admin create staff, so this one document must be added by hand.

## 3. Staff accounts
1. Authentication → Add user (staff email + temporary password), copy UID.
2. In the app: Staff → paste name, email, UID → Add staff profile. Staff use "Forgot password?" to set their own password.
Self-sign-up is removed; a login without a profile cannot enter.

## 4. Deploy
GitHub Pages: push all files to a repo → Settings → Pages → deploy from main. Or `firebase deploy --only hosting,firestore:rules`. Open in Android Chrome → menu → Install app.

## 5. Backups (needs Blaze plan; cost is typically a few rupees a month at this data size, check current pricing)
- Daily scheduled backup: `gcloud firestore backups schedules create --database='(default)' --recurrence=daily --retention=14w`
- Restore: `gcloud firestore backups list`, then `gcloud firestore databases restore --source-backup=projects/salt-vsd-tips/locations/LOCATION/backups/BACKUP_ID --destination-database=restored-db`. Check the data, then point the app (or copy records) to it.
- Manual: Settings → Download full backup (JSON). Do this weekly and test a restore quarterly.
- Last manual backup time shows in Settings. Cloud backup status: Console → Firestore → Disaster recovery.

## 6. Known limits
- "Adjustment ≤ outstanding" is checked in the app, not in the security rules.
- Not yet tested against your live Firebase project: please run the checklist in your brief once deployed.
