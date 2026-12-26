TRANSPORT HISAB PRO — SETUP GUIDE
==================================

Included files:
- index.html       Web app
- firestore.rules  Database access rules

IMPORTANT
This is a Firebase-connected web app template. It will sync across two
phones only after you create your own Firebase project, add its web config,
enable Email/Password Authentication, and publish the Firestore rules.
No Firebase password or private service key is included in this package.

A) Create Firebase project
1. Open https://console.firebase.google.com/
2. Create a project (Google account required).
3. Add a Web App in Project Overview.
4. Copy the Firebase config shown for the web app.
5. Open index.html in a text editor and replace:
   PASTE_API_KEY
   PASTE_PROJECT_ID
   PASTE_APP_ID
   and set authDomain to YOUR_PROJECT_ID.firebaseapp.com

B) Turn on login
1. Firebase Console > Build > Authentication > Get started.
2. Sign-in method > Email/Password > Enable > Save.
3. In Authentication > Users, create the two accounts, or use the app's
   Create account button after rules are published.

C) Create database
1. Firebase Console > Build > Firestore Database > Create database.
2. Choose production mode.
3. Choose a nearby supported region and finish setup.
4. Open Firestore > Rules.
5. Copy firestore.rules into the Rules editor.
6. Replace BROTHER_EMAIL@example.com and YOUR_EMAIL@example.com with
   the exact two authorized login emails.
7. Publish the rules.

D) Run the app
1. Upload index.html to a static HTTPS host (for example Firebase Hosting),
   or use a local development web server while testing. Do not rely on
   opening the file directly with file:// because browser module imports
   and Firebase authentication need a web origin.
2. Open the hosted HTTPS address on both phones.
3. Create/login with the two authorized email accounts.
4. Both phones will see the same live cloud data.

E) Daily use
1. Add each customer once.
2. Add a trip: customer, date, number of trips, rate per trip.
3. Record each installment under Receive Payment.
4. Dashboard shows total trips, bills, payments, and outstanding balance.
5. Ledger tab shows customer history. Print / Save Customer PDF creates a
   printable statement; choose "Save as PDF" in the browser print dialog.
6. Monthly overview can be printed as a monthly PDF.

FREE PLAN NOTES
Cloud Firestore has a no-cost quota (currently 1 GiB stored data,
50,000 document reads/day, 20,000 writes/day, 20,000 deletes/day,
10 GiB/month outbound transfer). If a Spark-plan quota is exceeded,
that product can be paused for the rest of the billing period. Review
Firebase's current pricing and quotas before production use:
https://firebase.google.com/docs/firestore/quotas
https://firebase.google.com/docs/projects/billing/firebase-pricing-plans

SECURITY / DATA NOTES
- The rules file restricts access to the two exact email addresses.
  Do not publish rules with placeholder emails.
- Never share Firebase passwords.
- Do not store bank PINs, card details, Aadhaar numbers, or other secrets.
- Keep regular exports/records. Firebase Spark does not include paid
  Firestore backup/restore features; export important statements yourself.
- This starter app intentionally has no delete buttons for ledger records,
  reducing accidental removal of financial history.
- Test with sample customers and sample trips before entering real accounts.
