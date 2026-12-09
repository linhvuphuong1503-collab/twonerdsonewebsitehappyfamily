# Write Together

IELTS / NEC writing practice for two people: peer review, private AI scores, Google sign-in.

## Setup (free)
1. Go to https://console.firebase.google.com, create a project.
2. Build > Authentication > Sign-in method: enable **Google**.
3. Build > Firestore Database: create a database, then open **Rules**, paste `firestore.rules`, Publish.
4. Project settings > Your apps > add a **Web app**, copy the config into `FIREBASE` near the top of `index.html`.
5. Authentication > Settings > Authorized domains: add `YOUR_USERNAME.github.io`.
6. Create a GitHub repo, upload `index.html` (and these files), then Settings > Pages > Deploy from branch `main` / root.
7. Both of you open the page, sign in with Google, click **Gemini key** and paste your own key from https://aistudio.google.com/apikey (kept only in your browser), and enter each other's Gmail under **Save partner**.

## Privacy
- Scores and history are in `users/{you}/hist`, readable only by you.
- A submission or review can be read only by its author and by the Gmail address it was sent to.
