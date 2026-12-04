# Family Christmas List

One HTML page. Anyone with the link can add their wish list, claim gifts for others, and leave secret ideas. There are no logins. Your own list never shows what's been claimed.

Hosting: GitHub Pages (free). Data: Firebase Firestore (free tier).

## One-time Firebase setup (about 5 minutes)

1. Go to https://console.firebase.google.com and click **Create a project**. Any name works. You can turn off Google Analytics.
2. In the left menu: **Build → Firestore Database → Create database**. Pick a location near you, then choose **Start in production mode**.
3. Open the **Rules** tab, replace everything with the contents of `firestore.rules` in this folder, and click **Publish**.
4. Click the gear icon → **Project settings**. Under **Your apps**, click the **</>** (Web) icon, give it a nickname, and skip Firebase Hosting.
5. Copy the `firebaseConfig = { ... }` block it shows and paste it over the placeholder at the top of the script in `index.html`. These values are safe to be public; they're meant to live in web pages.
6. Commit and push. The page updates on GitHub Pages in about a minute.

## Heads-up

- Anything in the list, including mailing addresses, can be read by anyone who has the link.
- To start fresh next year, change `LIST_ID` in `index.html` (for example `christmas-2027`).
