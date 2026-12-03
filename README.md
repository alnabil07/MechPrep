# MechPrep 45 — Mechanical Engineering Job Preparation Tracker

A static, responsive web app for tracking a 45-day preparation plan based on the *Mechanical Engineering Job Preparation Notebook (2025)*.

## Features
- 45-day schedule with chapter names, notebook page references, and topic-level checklists
- Search topics and filter days
- Track daily status, study hours, attempted/correct problems, confidence, and notes
- Automatic progress dashboard
- Browser local storage (no account or backend required)
- Export/import JSON backups
- Mobile-friendly layout

## Deploy on GitHub Pages
1. Create a new GitHub repository (for example, `mechprep-45`).
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages section.

## Run locally
Open `index.html` in a modern browser. No build tools or dependencies are required.

## Data and privacy
Progress is stored in the browser's local storage on the device/browser where you use the app. It is not automatically synced across devices or browsers. Use **Export backup** to save your progress as a JSON file, and **Import backup** to restore it.

## Source scope
The chapter/topic labels and page ranges are transcribed and organized from the supplied contents/index of the *Mechanical Engineering Job Preparation Notebook (2025)*. The uploaded source exposed its contents/index rather than the full problem pages, so the app tracks topic coverage and study progress; it does not claim to reproduce individual exercises or solutions.
