# PDF Classroom — Smart Board Edition

A browser-based personal PDF teaching workspace. Built with React, TypeScript, Vite, PDF.js, pdf-lib and IndexedDB (Dexie).

## Included in this build
- Dark responsive dashboard and PDF library
- Upload PDFs from the current device and persist them in IndexedDB
- PDF rendering with page navigation and zoom
- Touch/stylus annotation overlay: pen, highlighter, eraser, rectangle, ellipse and arrow
- Undo/redo for the current page session
- Export annotated PDF (annotations are flattened into the exported PDF)
- Quiz question bank with four-option MCQs and automatic scoring
- Manual student leaderboard, percentage calculation, ranking and CSV export
- Full-screen teaching mode (browser requires a user gesture)
- GitHub Pages deployment workflow

## Run locally
Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To make a production build:

```bash
npm run build
npm run preview
```

## Publish with GitHub Pages
1. Create a new GitHub repository and upload/push all files in this folder to the `main` branch.
2. In repository Settings → Pages, set Build and deployment source to **GitHub Actions**.
3. Push to `main`. The included workflow installs dependencies, builds the site and deploys `dist`.

## Phone-to-smart-board transfer
The app currently supports importing PDFs from the device on which it is open. Cross-device transfer needs a secure signaling/file relay service; a static GitHub Pages site cannot receive a file directly from a phone by itself. The “Receive from phone” dialog is intentionally a clearly marked placeholder, not a working QR transfer feature. Do not put private school material in a public repository. A future transfer service should use short-lived pairing tokens, HTTPS, file-size limits and automatic expiry.

## Storage and privacy
PDFs are stored in IndexedDB in the current browser profile. Quiz and leaderboard records are stored in localStorage. Browser data can be cleared by the user or browser; export/backup important work. Local records do not sync between devices. No account or backend is configured in this build.

## Current limitations
- Page insert/delete/reorder and merge/split are not implemented yet.
- The drawing overlay is saved per page in browser localStorage; very large annotated pages may exceed browser storage limits.
- Text insertion and freehand selection are not implemented yet.
- The quiz runner uses the local question bank and records a single named result in the leaderboard.
- QR phone transfer is not implemented until a secure relay/signaling service is connected.
