# GhostGuard website: complete guide

## What is in this folder
- `index.html` the whole site (one file, no build step)
- `photos/` original camera photos, untouched
- `photos/web/` smaller copies for fast loading on phones (tapping a photo opens the original)
- `.nojekyll` tells GitHub Pages to serve files as they are

## 1. Put it on GitHub
Install Git (https://git-scm.com). In a terminal, inside this folder:

    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    git init -b main
    git add .
    git commit -m "GhostGuard website"

Option A, with the GitHub CLI (https://cli.github.com):

    gh auth login
    gh repo create ghostguard --public --source=. --remote=origin --push
    gh api -X POST repos/YOURUSERNAME/ghostguard/pages -f "source[branch]=main" -f "source[path]=/"

Option B, without it: create an empty public repository named `ghostguard` on github.com (no README), then:

    git remote add origin https://github.com/YOURUSERNAME/ghostguard.git
    git push -u origin main

Then open the repository, Settings, Pages, Deploy from a branch, `main`, `(root)`, Save.

## 2. Your link
`https://YOURUSERNAME.github.io/ghostguard/` (ready in about a minute).

## 3. Check on a phone
- Open the link on a real phone, on mobile data as well as Wi-Fi.
- Scroll the top: the signal lines should react and the screen should flip between IDLE and MOTION.
- Drag the idle/motion slider, tap the numbered markers, open a gallery photo.
- If it feels slow, wait for the photos to finish loading the first time; later visits are cached.

## 4. Changing things later
Edit `index.html`, then:

    git add .
    git commit -m "Update"
    git push

The credits are in the section with id `credits` and in the footer. Photos go in `photos/` (originals) and `photos/web/` (800 and 1600 px wide copies).

## 5. Troubleshooting
- 404 page: Pages is not switched on, or you are using the wrong address. Check Settings, Pages.
- Photos missing: file names are case sensitive on GitHub (`IMG_5349.jpg`, not `img_5349.JPG`).
- Push is slow: the folder is about 39 MB. Wait; do not cancel.
- Old version showing: hard refresh, or wait a minute after pushing.
- Login prompt asks for a password: use the browser sign-in or a personal access token, not your account password.

Built by Dipson Chhetri and Sushan KC. Sainik Awasiya Mahavidyalaya.
