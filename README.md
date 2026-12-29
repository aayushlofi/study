# PDF Classroom — Smart Board Edition v2

## Features in this build
- Upload PDFs on the device currently using the website.
- Persistent local PDF library using IndexedDB (Dexie).
- PDF.js page-by-page viewer, zoom and full-screen teaching mode.
- Touch/stylus annotation: pen, highlighter, eraser, rectangle, ellipse and arrow.
- Per-page annotation persistence in IndexedDB; undo/redo during the current open page session.
- Export a flattened annotated PDF.
- Add a blank page, delete current page, move current page up/down, and rotate current page.
- Phone-to-board transfer via QR pairing and PeerJS WebRTC data channel. The phone opens a one-time URL, selects a PDF and sends it directly to the board. Both devices need internet access and the public PeerJS signalling service must be reachable.
- Multiple-choice quiz bank, automatic score calculation and named result submission.
- Manual student rows, percentage/rank calculation, CSV export.
- Quiz/leaderboard JSON backup download.
- GitHub Pages deployment workflow.

## Local run
Node.js 20+:
```bash
npm install
npm run dev
```
Production check:
```bash
npm run build
```

## GitHub Pages
Push the project to the `main` branch. In repository Settings → Pages, choose **GitHub Actions**. The included workflow builds and deploys the `dist` folder.

## Important technical notes
- PDFs and ink are stored in the current browser's IndexedDB. They do not automatically sync across browsers/devices. Use the QR transfer to send a PDF from phone to board.
- QR transfer uses PeerJS public cloud signalling and a direct WebRTC connection. It is not an authenticated school cloud; only share the temporary pairing URL with the intended device. Do not transfer highly confidential documents over an untrusted network.
- Quiz/leaderboard data is stored in localStorage. Full backup/restore exports a ZIP containing PDFs, annotations, quiz questions and leaderboard records.
- Page reordering/deletion rebuilds the PDF and clears saved annotations for that document because page indices may change.
- The browser can deny fullscreen until a user gesture; use the Teaching Mode button.
- Exported annotations are flattened images on each page, not editable vector objects.
