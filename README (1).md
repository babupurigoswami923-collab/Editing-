# ClipForge — browser-based video editor

A static GitHub Pages starter project for a Capish-inspired video editing experience. It is an original interface and does not use Capish branding or proprietary code.

## Features
- Upload a local video and preview it in a vertical 9:16 canvas
- Edit caption text and add/delete caption segments
- Caption presets: classic, outline, neon, highlight and creator pop
- Change font size, text color and caption position
- Browser microphone dictation where supported
- Export a rendered video as WebM in browsers that support MediaRecorder and canvas capture

## Important limitations
This is a client-side starter editor, not a full hosted AI service:
- Microphone dictation uses the browser Speech Recognition API. It does **not** automatically transcribe the uploaded video's audio.
- Real automatic transcription of uploaded media, cloud project saving, user accounts, team workspaces, AI voice cleanup, licensed sound-effect libraries and server-side MP4 rendering require a backend and/or paid APIs.
- Export is WebM and browser support varies. For best results use desktop Chrome/Edge. Export audio passthrough depends on browser support for `HTMLMediaElement.captureStream()`.
- Projects and uploaded video files are not uploaded to a server.

## Publish on GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Your URL will look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

No build step or environment variables are required.

## Run locally
Open `index.html` in a modern browser. For microphone permissions, browsers may require localhost or HTTPS (GitHub Pages is HTTPS).
