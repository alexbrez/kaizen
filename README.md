<div align="center">

<img src="icon-192.png" width="96" alt="Kaizen app icon">

# Kaizen

**Your personal trainer and nutritionist, built on research, kept private on your phone.**

*Kaizen (改善): continuous improvement through small steps, every session.*

[Open the app](./) · [Features](#features) · [Privacy](#privacy) · [Install](#install-on-iphone) · [The science](#the-science)

</div>

---

## Overview

Kaizen is a free, offline-first training and nutrition app that runs in the browser and installs on your home screen like a native app. It builds a program from **the equipment you actually own** and adjusts every set from how hard it felt. It tracks your food against targets that learn from your own data.

There are no accounts, no servers and no tracking. **Everything you log stays on your device.**

---

## Features

### Training
- **Guided setup.** Answer one question per screen (goal, experience, schedule, workout length, equipment, priority muscles) and Kaizen builds your program from the answers.
- **Built from your exact equipment.** Enter the specific weights you own, for example *one 12 kg kettlebell and a medium band*. Kaizen only programs what you can actually do.
- **Smart progressive overload.** Log reps and reps in reserve (RIR). Kaizen estimates your strength and sets the next load:
  - During a workout, it adjusts your remaining sets after each one.
  - Between sessions, it adds a rep or adds weight, and pulls back after two weeks of struggling.
  - It only suggests weights you actually own.
- **When you max out your equipment**, it moves you on to more reps, then a harder variation, and tells you what to buy next (e.g. *"a 16 kg kettlebell would let you keep adding load"*).
- **Exercises to avoid.** Exclude any exercise, or use presets for sore wrists, shoulders, knees or lower back. Kaizen swaps in safe alternatives automatically.
- **Fully editable program.** Change sets, rep ranges, rest and notes, reorder or swap exercises, add days, or create your own exercises.
- **Animated exercise demos** for every exercise, with setup, movement and "avoid" cues (original illustrations, drawn in code, no downloads).
- **A plan for years, not weeks.** 6-week blocks with a planned lighter week. Between blocks the rep-range phase rotates, stalled muscles get more sets, accessories can rotate, and your level rises with your training age.
- **Fully adjustable workouts.** Days, minutes, split, supersets, weekly volume, rep ranges, rest, RIR, failure, partials and warm-ups in Settings → Workout settings. Tap the minutes on Today to fit a single workout into less time.
- **Reminders without a server.** Workout and weekly backup reminders are added to your phone's Calendar, which handles the notifications. During workouts the screen stays awake and a beep marks the end of each rest.
- **Minimal, phone-first screens.** Explanations, help and sources live in one place: Settings → Help & sources.
- **Frequent foods.** Foods you eat often show up first in Add food; one tap adds your usual portion.
- **Workout recap.** Records, each exercise vs last time, and weekly sets per muscle.
- **Edit anything.** Fix a past workout's sets or change a logged food's amount.
- **Saved meals.** Save any logged meal under a name and add it again with one tap.
- **Barcode scanning and branded products.** Scan a barcode with the camera, or search millions of supermarket products from Open Food Facts. Products you've scanned work offline, and anything missing is remembered after you type its label once.
- **Google Drive sync (optional).** Sign in with Google to keep your data in a hidden folder of your own Drive, sync between devices and restore on a new phone.
- **Training blocks** of 6 weeks. Main compound lifts stay fixed so progress can be tracked; at the end of each block Kaizen offers to swap isolation exercises for new variations of the same muscles.
- **Mobility routines** of 5, 10 or 15 minutes (full body, hips & lower back, shoulders & upper back, legs & ankles), with a guided timer and animated moves. Each length is its own hand-built routine that covers the whole area, not one list cut short. Pick your rest days and they appear on Today.
- **Rest timer, deload suggestions and a weekly calendar.**
- **Automatic weekly snapshots and backup reminders**, so your data is never lost.

### Progress
- **Muscle map.** A front and back body view coloured by a training score for each muscle, based on weekly hard sets and strength trend.
- Estimated-1RM charts for every exercise, personal records, and weekly sets per muscle against the 10–20 set target.
- Full workout history.

### Nutrition
- **Food diary** with breakfast, lunch, dinner and snacks, a calorie ring and macro bars.
- **Targets that learn.** Calories start from an equation validated in active adults. After about 10 days of logging food and weighing in, Kaizen measures your real maintenance calories from your own data.
- **Weight trend** with a 7-day average, plus feedback on your rate of change.
- **7,800+ foods** from the USDA database, searchable offline, with real serving sizes ("1 large egg", "1 cup, sliced").
- *My foods*, quick add, and "Same as yesterday".
- **Supplements tab:** save the supplements you take once, then tick them off each day. There's a 7-day history, and protein powder is added to your food diary automatically.
- **Speak your meal:** tap the mic in *Describe it* and say what you ate. Your phone's dictation turns it into text.

### On-device AI (optional)
- A coach and nutritionist chat that knows your program, recent workouts and today's food.
- Rough food and meal estimates.
- Runs **entirely on your phone** using an open model. Nothing is sent to any AI service.

---


## Google Drive sync (optional)

Sync stores your data as one file in your Google Drive's hidden **app data folder**. Only Kaizen can open it, and it doesn't appear in your Drive's file list. There is no Kaizen server: your phone talks straight to Google. The app asks only for the `drive.appdata` scope (plus your email to show who's signed in), so it can't see any other file in your Drive. Google lists this scope as non-sensitive, so the app doesn't need Google's verification.

To turn it on for your copy of the app, set up a free Google Cloud project once:

1. Go to [console.cloud.google.com](https://console.cloud.google.com) and create a project named `Kaizen`.
2. Open **APIs & Services → Library**, search for **Google Drive API** and click **Enable**.
3. Open **Google Auth Platform → Branding** (or **OAuth consent screen**). Choose **External**, enter `Kaizen` as the app name and your email, then save.
4. Under **Data access**, add the scope `.../auth/drive.appdata`.
5. Under **Audience**, either add yourself as a **test user** (personal use), or click **Publish app** so anyone can sign in.
6. Open **Clients → Create client → Web application** and add:
   - **Authorized JavaScript origins:** `https://YOUR-USERNAME.github.io`
   - **Authorized redirect URIs:** `https://YOUR-USERNAME.github.io/YOUR-REPO/`. Include the final slash; it must match exactly.
7. Copy the **Client ID** (it ends in `.apps.googleusercontent.com`) into `config.js`:
   ```js
   window.KAIZEN_GOOGLE_CLIENT_ID = '1234-abc.apps.googleusercontent.com';
   ```
   A client ID isn't a secret, so it's safe in a public repository.
8. Commit, wait a minute, then open **Settings → Google Drive sync → Sign in with Google** in the app.

**How syncing works**
- Changes upload a few seconds after you make them, and the app checks for newer data each time you open it.
- Without a server, Google's sign-in lasts about an hour. After that, tap **Sync now** to reconnect; it only takes one tap. If changes stay unsynced for a day, a reminder appears on Today.
- If this phone and your Drive both changed, Kaizen asks which version to keep. It snapshots this phone's data first, so you can undo.
- **New phone:** on the first setup screen, tap **Restore from Google Drive**.
- **Disconnect** in Settings. You can also delete the Drive copy there.


## Free iPhone app (optional)

The web app works as is. If you want a real iPhone app with notifications (rest timer on the lock screen, workout reminders) and haptics, you can build one for free:

1. **Build.** In your GitHub repo, open **Actions → Build iPhone app → Run workflow**. GitHub builds it on a free macOS machine (free for public repos) in about 10 minutes. Download **Kaizen-iPhone-app** from the finished run and unzip it to get `Kaizen.ipa`.
2. **Install SideStore once.** Follow the official guide at [sidestore.io](https://sidestore.io). It needs a computer (Windows or Mac) one time.
3. **Install Kaizen.** In SideStore, tap **+** and choose `Kaizen.ipa`. Sign in with your normal Apple ID; no paid developer account is needed.
4. **Keep it running.** Free Apple IDs sign apps for 7 days. SideStore refreshes them in the background; if it ever lapses, open SideStore and tap **Refresh**. Don't delete the app, or you'll lose its data.

**Notes**
- The iPhone app keeps its own data. To move your data across, use Settings → Save a backup in the web version, then restore it in the app.
- Google Drive sync is web-only, because Google blocks sign-in inside apps like this. Use backup files in the app.
- To update the app, run the workflow again and install the new `Kaizen.ipa` over the old one in SideStore. Your data stays.
## Privacy

| | |
|---|---|
| **Where your data lives** | On your device. If you turn on Google Drive sync, also in a hidden app folder in **your own** Google Drive |
| **Accounts** | None |
| **Servers / database** | None. The app is static files. Sync talks straight from your phone to your Google Drive. |
| **Analytics / tracking** | None |
| **Food lookups** | Product search and barcode scans send only the search words or barcode number to Open Food Facts. Nothing about you is sent. |
| **What's public** | Only the app's source code in this repository |
| **Who can see your data** | Nobody. Each person who opens the app gets their own private, local copy. |

> **Backups:** your data lives on your device, so deleting the app deletes the data. Kaizen protects it in two ways:
> - **Automatic weekly snapshots** are kept inside the app (the last 6). Restore one from **Settings → Restore a snapshot**. They protect against mistakes, but not against deleting the app.
> - **A backup reminder** appears on the Today screen every week (you can change how often in Settings). Tap **Back up now** → **Save to Files** → **On My iPhone** to keep a copy that stays offline.
>
> ⚠️ **Never upload a backup file to this repository.** Backups contain personal data.

**Outside requests**, none of which include your data:
- **Web fonts:** loaded from Google Fonts.
- **On-device AI:** only if you turn it on. The runtime library and model are downloaded once from public servers, then everything runs offline.

---

## Install on iPhone

1. Open the app link in **Safari**.
2. Tap **Share** → **Add to Home Screen**. Keep **Open as Web App** on, then tap **Add**.
3. Always launch Kaizen from the home-screen icon. It works offline after the first launch.

It also works in any modern desktop or Android browser.

### Moving data between devices
**Settings → Download backup file** on the old device, then **Settings → Restore from file** on the new one.

---

## On-device AI

| Model | Download | Best for |
|---|---|---|
| Llama 3.2 1B (default) | ~0.7 GB | Balanced |
| Qwen 2.5 1.5B | ~1.1 GB | Better answers, newer phones |
| SmolLM2 360M | ~0.25 GB | Older or lower-memory devices |

**Setup:** go to Settings → On-device AI → *Download and turn on*. Use Wi-Fi for the first download.

**Requirements:** WebGPU, which means iOS 26 or later on an iPhone 15 Pro or newer, or a recent desktop Chrome, Edge or Safari. Every other feature works without it.

> These are small models. Treat their answers and food estimates as guidance, not exact values.

---

## The science

Every rule Kaizen uses is linked to published research. In the app, tap any numbered badge or open **Program → The science behind your plan**.

| Rule | Source |
|---|---|
| 10–20 weekly hard sets per muscle | Schoenfeld, Ogborn & Krieger, *J Sports Sci* (2017) |
| Train each muscle twice a week | Schoenfeld, Ogborn & Krieger, *Sports Med* (2016) |
| Rep ranges; light loads still build muscle near failure | Schoenfeld et al., *J Strength Cond Res* (2017) |
| Stop 1–2 reps short of failure | Refalo et al., *Sports Med* (2023) |
| Reps-in-reserve autoregulation | Zourdos et al., *J Strength Cond Res* (2016); Helms et al., *Strength Cond J* (2016) |
| Rest ~2 min compounds, ~90 s isolation | Singer et al., *Front Sports Act Living* (2024); Schoenfeld et al., *J Strength Cond Res* (2016) |
| Protein 1.6–2.2 g/kg | Morton et al., *Br J Sports Med* (2018) |
| Fat loss 0.5–1% body weight/week | Helms, Aragon & Fitschen, *J Int Soc Sports Nutr* (2014) |
| Muscle gain 0.25–0.5% body weight/week | Iraki et al., *Sports* (2019) |
| Resting energy for active adults | ten Haaf & Weijs, *PLoS One* (2014); O'Neill et al., *Sports Med* (2023) |
| Workout energy (METs) | 2024 Adult Compendium of Physical Activities |
| Training approach (10–20 sets, 2×/week, ~3 min rest on compounds, last isolation set to failure, stretch focus, double progression) | Jeremy Ethier, Built With Science articles (2018–2024) |
| Weekly set targets per muscle, indirect sets count ½ | Pelland et al., *Sports Med* (2026) |
| ≤ ~10 sets per muscle per session | Remmert et al., SportRxiv (2025) |
| Prefer long-muscle-length exercises | Maeo et al., *Eur J Sport Sci* (2023); Kinoshita et al., *Front Physiol* (2023) |
| Compound lifts first | Nunes et al., *Eur J Sport Sci* (2021) |
| Supersets on short sessions | Iversen et al., *Sports Med* (2021); Weakley et al., *Sports Med* (2025) |
| 1–2 reps in reserve | Robinson et al., *Sports Med* (2024) |
| 6-week blocks with a lighter week; rotating rep-range phases | Bell et al., *Sports Med Open* (2023); Moesgaard et al., *Sports Med* (2022) |
| Add volume only where progress stalls, from your own baseline | Scarpelli et al., *J Strength Cond Res* (2022) |
| Keep main lifts; rotate accessories every ~6-week block | Kassiano et al., *J Strength Cond Res* (2022); Fonseca et al., *J Strength Cond Res* (2014) |
| Creatine 3–5 g/day; caffeine 3–6 mg/kg ~60 min pre-training | Kreider et al., *J Int Soc Sports Nutr* (2017); Guest et al., *J Int Soc Sports Nutr* (2021) |
| Stretching improves range of motion; little effect on soreness | Konrad et al., *J Sport Health Sci* (2024); Herbert et al., *Cochrane* (2011) |

---

## Host your own copy

Kaizen is a static site, so any free static host works.

**GitHub Pages**
1. Create a **public** repository and upload these files to its root.
2. Go to **Settings → Pages → Deploy from a branch → `main` / root**, then **Save**.
3. After about a minute the app is live at `https://<username>.github.io/<repository>/`.

**Updating:** upload the new `index.html` (and any other changed files). Users' data stays on their devices through updates.

### Files

```
index.html             The whole app (HTML, CSS, JavaScript)
foods.json             USDA food database, compacted (values per 100 g)
manifest.webmanifest   Home-screen install settings
sw.js                  Service worker for offline use
icon-180.png           iOS home-screen icon
icon-192.png           App icon
icon-512.png           App icon (large)
```

---

## Built with

- Product data: [Open Food Facts](https://world.openfoodfacts.org) contributors, [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/)
- Barcode reading on iPhone: [barcode-detector](https://github.com/Sec-ant/barcode-detector) (MIT), which uses ZXing-C++ WebAssembly
- Plain HTML, CSS and JavaScript with no frameworks. `tools/build.py` assembles `index.html` from `src/`.
- Browser `localStorage` for private on-device storage
- [WebLLM](https://github.com/mlc-ai/web-llm) and WebGPU for the optional on-device AI. Each model's own licence applies.
- Food data: U.S. Department of Agriculture, Agricultural Research Service, Beltsville Human Nutrition Research Center. *FoodData Central* (SR Legacy, April 2018). Public domain (CC0 1.0). [fdc.nal.usda.gov](https://fdc.nal.usda.gov/)

---

## Disclaimer

Kaizen gives general fitness and nutrition guidance based on published research averages. It is **not medical advice**. Talk to a doctor before starting a new training or nutrition program, especially if you have pain, an injury or a medical condition. If an exercise hurts, stop, add it to **Exercises to avoid**, and get checked by a professional.

<div align="center">
<sub>Small steps. Every session.</sub>
</div>
