# Transcribe & Translate Studio

Turns raw TurboScribe transcripts into clean, court-ready Word documents. It fixes wording, keeps speaker labels, flags uncertain passages, and produces a QC report. It also audits French translations. Download the .docx, or sign in with Google to save files to your own Drive.

**Open the tool:** https://USERNAME.github.io/REPO/

## How to use

1. Open the link above in Chrome.
2. Add your Gemini API key (the page explains how to get one).
3. Paste your transcript and timestamped cues, then tap **Generate Transcript + QC**.
4. Tap **Download .docx**, or **Save to my Google Drive**.

## Google sign-in (optional)

- Tap **Sign in with Google** to save documents privately in your own Drive.
- Files are saved in a folder called "Transcribe & Translate Studio".
- The tool only requests access to files it creates itself (`drive.file`). It cannot see your other files.
- You can open, download or delete saved files from **My saved documents**, and sign out at any time.
- Without signing in, the tool still works and you can download the .docx.

## Setup (for the site owner)

1. Host `index.html` on GitHub Pages (Settings > Pages > Deploy from a branch > main > / root).
2. In Google Cloud Console, create a project and enable the **Google Drive API**.
3. Configure the OAuth consent screen: add the `drive.file` scope and your test users, or publish the app.
4. Create an **OAuth client ID** of type **Web application**.
5. Add `https://USERNAME.github.io` to **Authorized JavaScript origins** (domain only, no repo name, no trailing slash). Leave redirect URIs empty.
6. Paste the Client ID into `GOOGLE_CLIENT_ID` in `index.html`.

## Troubleshooting

- **"Access blocked: Authorization Error"**: open the site in Chrome, not inside another app, and check that the origin above matches your page address exactly.
- **Sign-in works for you but not others**: add them as test users, or publish the consent screen.

## Licence

Copyright (c) 2026 ɨǟʍֆքɛƈȶʀǟǟռօռ. All rights reserved. This tool may not be copied, modified or redistributed without written permission. See the LICENSE file.
