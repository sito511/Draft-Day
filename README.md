# Draft Day — your own website with Google sign-in

Total cost: $0. You need a Google account and a free GitHub account. A computer makes this much easier (about 20–30 minutes).

## Part 1 — Firebase (sign-in and saved records)
1. Go to https://console.firebase.google.com and sign in with Google.
2. Click **Create a project**, name it `draft-day`, turn Google Analytics off, and finish. It starts on the free Spark plan; no card needed.
3. On the project home page, click the **</>** (Web) icon. Nickname: `Draft Day`. Leave "Firebase Hosting" unchecked. Click **Register app**.
4. You'll see a `firebaseConfig` block. Keep that page open; you'll copy six values from it in Part 2.
5. Left menu: **Build → Authentication → Get started → Sign-in method → Google → Enable**. Pick your email as the support email and **Save**.
6. Left menu: **Build → Firestore Database → Create database**. Choose a location near you, start in **production mode**, and create it.
7. In Firestore, open the **Rules** tab, delete what's there, paste everything from the `firestore.rules` file, and click **Publish**. (This makes sure each player can only see and change their own records.)

## Part 2 — Add your settings to the game
8. Open `firebase-config.js` in any text editor (Notepad, TextEdit).
9. Replace each `PASTE_...` value with the matching value from step 4 (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId). Keep the quotes. Save the file.
   (These values aren't passwords; they're meant to be in the page.)

## Part 3 — Put the site online with GitHub Pages
10. Make a free account at https://github.com.
11. Click **+ → New repository**. Name it `draft-day`, set it to **Public**, and click **Create repository**.
12. Click **uploading an existing file**, drag in ALL the files from this folder (index.html, every .js file, firestore.rules, README.md), and click **Commit changes**.
13. In the repository, go to **Settings → Pages**. Under "Build and deployment", Source: **Deploy from a branch**, Branch: **main**, folder **/(root)**, then **Save**.
14. Wait 1–2 minutes and refresh. The page shows your link: `https://YOUR-GITHUB-NAME.github.io/draft-day/`

## Part 4 — Let Google sign-in work on your site
15. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain**, and add `YOUR-GITHUB-NAME.github.io` (no https://, no /draft-day).
16. Open your link, tap the menu (☰) → **Account → Sign in with Google**, choose a name, and play a draft. Your record should show up under Account.

## Updating the game later
When Claude gives you changed files, open the repository on GitHub, click **Add file → Upload files**, drop in the new files (they replace the old ones), and commit. The site updates in a minute or two. Keep your edited `firebase-config.js` — don't overwrite it with the blank one.
