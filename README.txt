KAIZEN — your own training & nutrition app
==========================================

Kaizen is a website that installs on your iPhone as an app. Once it's set up:
- it never connects to Claude;
- your data stays on your phone;
- it works offline;
- the optional AI runs on the phone itself.

You only need somewhere free to host these 6 files. It stays yours, and nobody else needs to be involved.

OPTION A — GitHub Pages (free, can be done from your iPhone)
1. Unzip kaizen.zip in the Files app.
2. Create a free account at github.com.
3. Tap "+" → New repository, name it "kaizen", choose Public, then Create.
4. Tap "Add file" → "Upload files", then select all 6 files in the kaizen folder. Commit.
5. Go to Settings → Pages. Set Source to "Deploy from a branch", Branch to "main" and folder to "/ (root)". Save.
6. After about a minute your app is live at:  https://YOUR-USERNAME.github.io/kaizen/

OPTION B — Netlify Drop (free, from a computer)
1. Go to app.netlify.com/drop and drag the whole "kaizen" folder onto the page.
2. Create a free account so the site is kept. You get a link like https://something.netlify.app

INSTALL ON IPHONE
1. Open your link in Safari.
2. Tap Share → "Add to Home Screen". Keep "Open as Web App" on.
3. Open Kaizen from the home screen icon. Its data is stored inside that app.

MOVE YOUR DATA FROM THE CLAUDE VERSION
1. In the Claude version: Settings → Download backup file (or Copy data).
2. In your new Kaizen: Settings → Restore from file (or paste into "Restore from text").

ON-DEVICE AI (optional)
- Go to Settings → On-device AI → Download and turn on. Use Wi-Fi: the download is about 0.25–1.1 GB, depending on the model you choose.
- Needs iOS 26 or later and an iPhone 15 Pro or newer.
- After the download it runs offline, and nothing is sent anywhere.
- It's a small model, so treat its answers and food estimates as rough guidance.

KEEP YOUR DATA SAFE
- Home-screen apps keep their data, but if you delete the app its data goes with it.
- Every few weeks, go to Settings → Download backup file and save it to Files or iCloud Drive.

UPDATES
- To update the app, replace index.html with the new version (GitHub: upload it again; Netlify: drag the folder again).
- Your data stays on the phone through updates.
