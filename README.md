# GrammarQuest – Master English Grammar

A responsive, browser-based English grammar learning application built with React, TypeScript and Vite. It includes an 80-topic curriculum, lesson pages, quizzes, local progress, bookmarks, notes, revision flashcards, dictionary and GitHub Pages deployment.

## Requirements
- Node.js 20 or newer
- npm

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages
1. Create a GitHub repository named `grammarquest` (or another name).
2. Push the contents of this project to the `main` branch.
3. Open **Settings → Pages** in the repository.
4. Select **GitHub Actions** as the build and deployment source.
5. The included workflow installs dependencies, builds the site and deploys `dist`.
6. Open the published URL shown in the Actions deployment summary.

The workflow sets `GITHUB_PAGES=true`; Vite uses a relative base path so repository subpaths are supported. The app uses hash-based routing, so direct navigation and refresh work on GitHub Pages without a server-side rewrite.

## Data and privacy
Progress is saved in browser LocalStorage on the current device. There is no account or cloud synchronisation. Clearing browser data removes locally stored progress. Export/import support is planned for a future release.

## Offline support
A service worker caches the app shell and same-origin resources after the first successful load. The initial app shell can be reopened offline after it has been cached. External font requests require connectivity on first use.

## Current scope and limitations
- All 80 curriculum topics have individual lesson routes and topic summaries.
- Six priority modules include additional rule notes.
- Question bank contains original practice items; questions are not represented as verified past-paper questions.
- The checker is not an AI service. This release focuses on lessons and quizzes rather than claiming broad automated grammar correction.
- This is a first functional foundation release. Advanced custom exam composition, drag-and-drop tasks, detailed IndexedDB migration, complete export/import UI, and 20+ fully bespoke questions for every topic remain future expansion work.
