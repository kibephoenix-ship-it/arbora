# Arbora on Render

Arbora is a static site. Its `index.html` contains the complete app, so no npm
install or build step is required.

## Deploy with Render Blueprint

1. Commit and push the repository to GitHub.
2. In the [Render Dashboard](https://dashboard.render.com/), choose **New >
   Blueprint**.
3. Connect the GitHub repository that contains this project.
4. Render will detect `render.yaml` and create the `arbora` static site.
5. Wait for the deploy to finish, then open the generated `https://...onrender.com`
   URL.

You can also create a **Static Site** manually:

- Repository: your Arbora GitHub repository
- Branch: `main`
- Build command: leave blank (or use `echo "No build required"`)
- Publish directory: `.`

## Firebase setup

The app currently uses the Firebase configuration embedded near the bottom of
`index.html`. To use your own Firebase project, replace that fallback
configuration with the `firebaseConfig` object from Firebase Console > Project
Settings > Your apps.

In Firebase Console:

1. Enable **Authentication > Sign-in method > Anonymous**.
2. Create a **Firestore Database**.
3. Add the Render hostname (for example `arbora.onrender.com`) under
   **Authentication > Settings > Authorized domains**.
4. Use rules that allow signed-in users to read and write the Arbora document
   path:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/arbora_trees/{code} {
      allow read, write: if request.auth != null;
    }
  }
}
```

After changing Firebase configuration, commit and push the change. Render will
redeploy automatically because `autoDeploy` is enabled.
