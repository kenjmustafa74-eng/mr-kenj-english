# Your English Study Guide with Mr. Kenj

A General English study app for students: flashcards, word games, pronunciation practice and progress tracking, built on the Level A, B and C course material.

## Use it
The public site is https://kenjmustafa74-eng.github.io/mr-kenj-english/

Students sign in, or create an account, with an email and password. They must confirm that email, and then Mr. Kenj has to approve the account before any lessons open. Signed-out and unapproved people only see the sign-in screen.

The teacher address is `tchmk9@gmail.com`. After that address is confirmed, it can approve students and change class level locks. Confirming an email does not, by itself, approve a student or make someone the teacher.

On a phone, choose **Add to Home Screen** (Safari) or **Install app** (Chrome) to use it like a regular app. After the first visit, pages already stored on the device can open offline, but sign-in and live class settings need a connection.

## Publishing (GitHub Pages)
Pushes to `main` run `.github/workflows/pages.yml`. That workflow copies only the study app (the page, its scripts, the web-app manifest, the service worker and the icons) and publishes that folder with GitHub’s Pages actions. It does not upload tests, dependencies or the lock file.

GitHub still requires a repository admin to turn Pages on once: **Settings → Pages → Build and deployment → Source → GitHub Actions**. The workflow cannot grant that setting by itself. After the first successful run, the public address is shown on that same settings page.

## Notes
- After approval, a student's game progress is saved in their own browser on their own device, and in the class Firebase project when they are signed in, so Mr. Kenj can see it.
- Homework hand-in, the teacher dashboard, and "Ask Mr. Kenj" sentence checks need the signed-in class features. They stay hidden or inactive on a guest copy of the page.
- Level locks are one setting for every approved student. The app reads them from the General English Firebase project. Until the teacher saves a lock, every level stays open for approved students. A lock closes a level inside the app; this public page is not a copy-protection system. See `docs/level-access.md`.

## Files
- `index.html` — the whole app
- `level-access.js` — shared rules for level locks and sign-in
- `level-access.config.js` — public Firebase web settings for level locks
- `manifest.json`, `icon*.png`, `icon.svg` — home-screen install
- `sw.js` — offline support
