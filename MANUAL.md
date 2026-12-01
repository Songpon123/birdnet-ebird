# BirdNET → eBird clipper — User manual

This app takes long field recordings, lets BirdNET find the birds, cuts each detection into a clip, and has you review the clips one by one.
Clips you confirm are gathered in a **Ready** folder, sorted by eBird checklist and species, ready to upload to eBird / Macaulay Library.

> **Every species name the AI suggests is a candidate to check by ear, not an answer.** Listen before you approve.
> All the helpers in the app (Second opinion, the sound comparer, sound type guesses and so on) are hints; your ears make the final call.

Every picture in this manual was taken from the real app running on **sample data**: 6 minutes of audio from a Zoom recorder
and a made-up checklist called *Demo Wetland Park* (S123456781) placed in central Wuhan.
Your screen will show your own data. A technical overview is in [README.md](README.md); the full technical reference is [README.th.md](README.th.md) (in Thai).

---

## Contents

1. [Getting started](#1-getting-started)
2. [A field day at a glance](#2-a-field-day-at-a-glance)
3. [The main window](#3-the-main-window)
4. [The Settings tab, field by field](#4-the-settings-tab-field-by-field)
5. [Link recordings to eBird checklists (Field logs)](#5-link-recordings-to-ebird-checklists-field-logs)
6. [Analyze recordings](#6-analyze-recordings)
7. [Review clips (Review clips tab)](#7-review-clips-review-clips-tab)
8. [Listen closely: Listen tools (Prism sound view)](#8-listen-closely-listen-tools-prism-sound-view)
9. [Compare with reference sounds: Compare Hz…](#9-compare-with-reference-sounds-compare-hz)
10. [Add a clip yourself: Add clip yourself…](#10-add-a-clip-yourself-add-clip-yourself)
11. [Find more sounds: the Find sounds ▾ menu](#11-find-more-sounds-the-find-sounds--menu)
12. [Progress and accuracy: Review progress…](#12-progress-and-accuracy-review-progress)
13. [Upload to eBird / Macaulay Library](#13-upload-to-ebird--macaulay-library)
14. [Merge clips: the Merge clips tab](#14-merge-clips-the-merge-clips-tab)
15. [What the app does in the background](#15-what-the-app-does-in-the-background)
16. [Your data, moving files and sharing](#16-your-data-moving-files-and-sharing)
17. [Troubleshooting](#17-troubleshooting)
18. [Glossary](#18-glossary)

---

## 1. Getting started

### 1.1 What you need

| | Requirement |
|---|---|
| Mac | Apple Silicon (M1 or later) and macOS Sequoia 15.2 or later (Intel Macs are not supported) |
| Windows | Windows 10/11 64-bit, using the Windows zip |
| Disk space | About 700 MB for the app and 300 MB for the BirdNET models. Downloaded reference sounds can grow to several GB |
| Internet | Analysis works offline. Only the helpers that fetch data from xeno-canto and eBird need a connection |
| Installing | Nothing to install: Python, ffmpeg and the BirdNET models are already in the program folder (zip release) |

### 1.2 Opening the app

**Mac**
1. Double-click `BirdNET-eBird.command` in the program folder (or the `BirdNET eBird.app` launcher on the Desktop, if you have one)
2. The first time on a new Mac, macOS may refuse to open it because the app is not signed with Apple.
   Go to **System Settings › Privacy & Security**, scroll down, click **Open Anyway**, then open the app again
3. After that, a double-click is enough

**Windows**
1. Right-click the zip › Properties › tick **Unblock**
2. Unzip to a short path such as `C:\BirdNET-eBird-win`
3. Double-click `Create desktop shortcut.bat` once, then open the app from the Desktop icon
   (details are in `README-Windows.txt` inside the zip)

**Code from GitHub**: the repository holds only the code, without Python, ffmpeg or the BirdNET models.
Unless you are developing the app, use the zip release. Developers: see Development in [README.md](README.md).

### 1.3 API keys (optional, but they help a lot)

The app analyzes without any key, but several helpers need your own key (both are free).

| Key | Where to get it | Used for |
|---|---|---|
| xeno-canto API key | xeno-canto.org/account (sign up, then look on your account page) | Reference sounds…, Second opinion, finding references in the sound comparer, song/call guesses, Auto-checks |
| eBird API key | ebird.org/api/keygen (sign in to eBird) | Fetching data from checklist links, the eBird line (reports near the recording spot and in past years) |

How to add one: **Settings** tab › **API keys** › paste the key › click **Save key** (one field at a time)

Keys are stored only on your computer, in `data/settings.json`. **Never send this file to anyone.**
To share the app with a friend, use the zip script, which leaves this file out (section 16).

### 1.4 Organize your folders (recommended)

The app works with any folder, but with this layout it finds the recordings and photos of the same day by itself
and keeps the results with that day.

```
Birding/
└── 2026/
    └── Nov/
        └── 20261113/
            ├── Pictures/        ← that day's photos (may be sorted by species, e.g. Pictures/Done/Great Egret/)
            └── Sounds/
                ├── Raw/         ← recordings from the recorder (a Zoom's one-subfolder-per-file layout is fine)
                └── Done/        ← created by the app: that day's results and Ready folder
```

- The month folder can be `Nov` or `NOV`
- For recordings outside this layout, results go to the Output folder (default `~/BirdNET_eBird`)

---

## 2. A field day at a glance

After a day in the field:

1. Sort your photos
2. Make the checklist on eBird
3. Add photos to the checklist
4. **Process the sounds with this app**
5. Back up the photos to Google Drive

Step 4 in this app:

```
① Link recordings to checklists   Settings › Field logs › paste checklist link › Add link   (section 5)
          ▼
② Analyze                         ▶ Analyze › choose Sounds/Raw › Start analysis             (section 6)
          ▼
③ Review clips                    Review clips: listen › fix the species if wrong › rate ›
                                  Approve / Reject                                           (sections 7–9)
          ▼
④ Find missed sounds (optional)   ✚ Add clip yourself… / Find sounds ▾                       (sections 10–11)
          ▼
⑤ Upload                          Upload sheet… › upload the Ready files to eBird,
                                  one checklist at a time                                    (section 13)
```

> Step ① works best before you analyze, because the app gives the checklist's coordinates to recordings without their own.
> If you forget, do it later: the app moves the clips in Ready to the right checklist.

---

## 3. The main window

![Main window, Settings tab](docs/images/settings.png)

The main window has four parts, top to bottom:

**① Top bar (always visible)**

| Button | What it does |
|---|---|
| **Choose audio file** | Pick one recording, then the Recording details window opens |
| **Choose audio folder** | Pick a whole folder (including subfolders). The app skips earlier results (`Done`, `Ready`) and hidden files |
| **▶ Analyze** | Always available. Nothing chosen yet = opens a folder picker at the day's `Sounds/Raw`; something chosen = analyzes that file/folder again with the current settings |
| **Open output folder** | Opens the results folder in Finder |

Below the buttons: the chosen file, the date/time and location the app read (*Detected: …*) and the model in use (orange text on the right)

**② Tabs** — in the order you work: **Settings** › **Review clips** › **Merge clips**

**③ The tab's content**

**④ Status bar (bottom, always visible)**

| Part | What it does |
|---|---|
| **Show details ▴** | Opens the job log (drag the divider to resize). Use it to see what a job is doing or where it failed |
| Progress bar + message | e.g. `Analyzing 261113_123302_TrMic.WAV · 00:06` or `Auto-checks: 14 clip(s) … · 1 queued` |
| **■ Stop** | Stops the running job safely. Finished files stay; running it again continues with what is left |
| **Jobs…** | Shows running and queued jobs (section 6.4) |
| **Shut down when done** | When all jobs finish, the app counts down 60 seconds (Cancel is possible) and shuts the computer down. Applies once and is not remembered |

- You can close the app while it analyzes: it asks first, then stops safely as if you pressed Stop
- Cmd+Q and shutting the computer down also stop jobs safely

---

## 4. The Settings tab, field by field

The tab has five sections. Most settings are set once and left alone.

### 4.1 Field logs

| Field / button | What it does |
|---|---|
| **eBird checklist link** + **Add link** | Paste a checklist link (several at once is fine) and fetch it from eBird (needs an eBird API key) |
| **Match recordings…** | Opens the window where you choose which checklist each recording belongs to |
| Grey text | A summary of the checklists you added |

Details and steps are in section 5.

### 4.2 Recording

| Field | Default | Meaning |
|---|---|---|
| **Output folder** + Choose… | `~/BirdNET_eBird` | Where results go. When you pick audio inside `<YYYYMMDD>/Sounds`, the app switches to that day's `Sounds/Done`. You can choose another folder after picking the audio |
| **Coordinates or Google Maps link** | empty | Coordinates like `13.75633,100.50177`, or paste a Google Maps link |
| **Date if no metadata (YYYYMMDD)** | empty | The recording date |
| **Start time (HHMM)** | empty | The time the recording started |

> Fill the last three **only to override what the file and the field log say**. When filled, ▶ Analyze uses them for every file in that run.
> They clear when you pick new audio. Normally leave them empty and fill only what is missing in the Recording details window.

### 4.3 BirdNET

| Field | Default | Meaning |
|---|---|---|
| **Place** | empty | Place name, stored in summary.xlsx |
| **min_conf** | 0.5 | Lowest BirdNET score that becomes a clip. Lower gives more clips but many more wrong IDs |
| **BirdNET model** | 3.0-preview | `3.0-pruned` = the smaller model, for comparison only (results go to a separate `_v3pruned` folder). In tests it missed more correct clips than the full model |
| **Site habitat** | unticked | The habitat of the recording spot (Forest, Field / farmland, Marsh / lake, River / stream, Sea / coast). When ticked, birds that do not fit, such as waterbirds in a forest, need a score of 0.8 or more to show, with a warning |
| **Analysis presets…** | | Save and load settings you use often (section 4.6) |

### 4.4 Clips

| Field | Default | Meaning |
|---|---|---|
| **occurrence gap (s)** | 5.0 | Sounds of the same species no further apart than this are joined into one clip |
| **lead / tail (s)** | 3.0 / 3.0 | Padding before the first and after the last sound of a clip |
| **normalize dBFS** | −3.0 | Peak level of each clip |
| **analysis overlap (s)** | 1.5 | BirdNET listens 3 seconds at a time and moves on by (3 − this value) seconds |
| **also keep out-of-area ≥** | off (0.7) | Also keep species not expected at that place and time if their score reaches this value. Useful for vagrants (more false IDs) |
| **to mono** | off | Convert clips to mono (off = keep stereo as recorded, as Macaulay Library recommends) |
| **mel-spectrogram** | on | Make a .png of each clip with boxes around what BirdNET heard (used by the BirdNET boxes ↗ button) |
| **alt species** | on | Record other species BirdNET heard at the same time |
| **cut unknown** | off | Cut sounds scoring below min_conf into an `_Unknown/` folder |
| **force redo** | off | **Careful**: analyzes again even if done before, and **resets every clip's review to Pending** (clips you added yourself are not deleted) |
| **use file time** | off | Force the recorder's file time (without checking whether it can be trusted) |
| **Keep first-to-last call continuous…** | off | Join a species' sounds into one long span. Use only when you are sure it is the same individual |
| **Second look at near misses (3.0)** | on | Sounds scoring 0.2 to min_conf for species expected here are listened to again with the window centred on the sound. If they pass, they become clips, marked *(2nd look)* in the table |

### 4.5 API keys

**xeno-canto API key** and **eBird API key** each have a **Save key** button and a note on where to get the key (section 1.3)

### 4.6 Analysis presets…

![Analysis presets window](docs/images/analysis-presets.png)

Keep settings you use often, such as "Hills" (Forest, min_conf 0.5) and "Wetland" (Marsh / lake).

| Button | What it does |
|---|---|
| **Save current…** | Save the current Settings as a new preset |
| **Apply selected** | Use the selected preset (does not start an analysis) |
| **Export… / Import…** | Export or import as a JSON file to use on another computer |
| **Include coordinates and place when saving** | Also store the coordinates and place name (a preset for one site) |

Presets never store API keys, files, dates and times, the Output folder or force redo.

---

## 5. Link recordings to eBird checklists (Field logs)

**What you get**
- Recordings without a geotag use the checklist's coordinates, so you do not type them file by file
- The Review tab shows which checklist a clip belongs to, and whether the species is already on it
- Clips in Ready are sorted into one folder per checklist, so you can upload one checklist at a time
- The Upload sheet lists the species you need to add to a checklist before uploading

### 5.1 Add an eBird checklist link

1. In **Settings › Field logs**, paste a link such as `https://ebird.org/checklist/S123456781` into **eBird checklist link**
   - You can paste several links at once (separated by spaces or new lines)
2. Click **Add link** (needs an eBird API key)
3. The app fetches: species and counts, the number of photos/sounds already attached, start date and time, duration, location and coordinates
   - This also works for checklists at a personal location (not a hotspot)
4. If you edit the checklist on eBird later (for example, add a species), click Add link with the same link again to fetch the update

### 5.2 The Match recordings window

It opens by itself after you add a link, or from **Settings › Field logs › Match recordings…**

![Match recordings to checklists window](docs/images/match-recordings.png)

| Part | Meaning |
|---|---|
| **Day** | The day shown (every day that has a checklist) |
| Each row | One recording of that day: recording time span, file name, checklist used, coordinates to use |
| **drop-down** | Choose that recording's checklist. The app saves as soon as you choose |
| **by time** | Not chosen by you yet; the app guessed from the recording start time |
| **No checklist** | The recording belongs to no checklist; its clips go to `Ready/No checklist/` |

- **Closing the window** makes the app move the reviewed clips of the day you viewed into the right checklist folders (as a queued job)
- Scrolling the mouse over a drop-down does not change it (so scrolling the window cannot pick the wrong one)

> **How the app guesses by time**: a recording that starts from 15 minutes before the checklist start until the checklist end uses that checklist.
> If the checklist has no duration, the app allows up to 6 hours after the start. Recordings outside this get no guess (no coordinates):
> choose in the drop-down or enter coordinates when analyzing. **On days with several checklists, check every row.**

---

## 6. Analyze recordings

### 6.1 Choose files

- Click **▶ Analyze** (nothing chosen yet = the app opens a folder picker at the day's `Sounds/Raw`)
- Or use **Choose audio file** / **Choose audio folder**
- You can choose the whole `Sounds` or `Raw` folder: the app finds files in subfolders and skips what is already analyzed in `Done` / `Ready`
- Supported: WAV, MP3, FLAC, M4A, OGG, AIFF

### 6.2 The Recording details window

It appears before every analysis, shows what the app read, and asks only for what is missing.

![Recording details window](docs/images/recording-details.png)

- **Date/time** with its source in brackets: *embedded metadata* (inside the file), *filename*, *file times* (the recorder's file times)
- **Location** with its source, e.g. *checklist S123456781, by time* = the coordinates of the checklist the app matched by time
- Missing fields appear for you to fill: a date like `20261113`, a start time like `1233`, coordinates like `13.75633,100.50177` or a Google Maps link
- **Site habitat** (optional): tick the habitat of the recording spot; several are allowed, e.g. Forest + Marsh / lake
- For a whole folder, what you enter fills only the files that lack it; files with their own data keep it
- Click **Start analysis** to begin, or **Cancel**

### 6.3 While it analyzes

![While analyzing](docs/images/analyzing.png)

- The bottom bar shows the current file, its number, the time taken and how many jobs are queued
- The Output folder switches to that day's `Sounds/Done` by itself (see the picture)
- You can pick more files while it runs; new jobs are queued
- Time: a one-hour file takes a few minutes, depending on the computer

### 6.4 The Jobs window

![Jobs window](docs/images/jobs.png)

| Button | What it does |
|---|---|
| **Stop running job** | Stops the running job (safe; it can continue later) |
| **Remove from queue** | Removes the selected job from the queue |
| **Stop all** | Stops the running job and clears the queue |

Jobs you start (analysis, adding clips, merging clips) always come before background jobs. A running background job stops safely and continues later.

### 6.5 When it finishes

- The app opens the **Review clips** tab on the first result. Other results appear in the **Results** menu right away; no need to press Refresh list
- Next time you open the app, it returns to the latest result without analyzing again
- Choosing a file you already analyzed with the same settings opens the earlier result instead of analyzing again (use force redo if you really want to)

### 6.6 What BirdNET does with a file (summary)

1. Listens 3 seconds at a time, moving on 1.5 seconds each step
2. Drops species not expected at that spot in that week (range/season filter from the coordinates and date)
3. Checks the habitat (if Site habitat is ticked)
4. Listens again to sounds that nearly passed (Second look)
5. Joins sounds of the same species no more than 5 seconds apart into one clip, cut from the original file with 3 seconds of padding on each side, keeping the recorded quality
6. Writes the results to `summary.xlsx` (one row per clip) and a spectrogram image of each clip

**The original files are never changed.**

---

## 7. Review clips (Review clips tab)

### 7.1 The screen

![Review clips tab with a clip selected](docs/images/review-clip.png)

**Top row**

| Part | What it does |
|---|---|
| **Show** | Filter by status: All, Pending (not reviewed), Approved, Rejected, Not sure, Check (has a warning), Near a flag (near a MARK you pressed) |
| **Species** | Show one species of this result (All = every species) |
| **Results** | Every result from every folder you have used, newest first, e.g. *2026-11-13 12:33 · 261113_123302* |
| **Refresh list** | Re-read the list of results (normally not needed) |
| **Open other results…** | Open a `summary.xlsx` stored elsewhere |
| **✚ Add clip yourself…** | Add a clip of a sound BirdNET missed (section 10) |
| **Review progress…** | Progress and accuracy (section 12) |
| **Find sounds ▾** | Tools to find more sounds (section 11) |
| **Upload sheet…** | The list of files to upload for that day (section 13) |

**Clip table** — columns: Time (real time the sound starts), Clip (clip file), Species (eBird name), Confidence (BirdNET score),
Flag (near a MARK), Check (a reason to listen carefully), Status
- Click a column header = sort ascending ▲, click again = descending ▼ (time sorts by real time, correctly across midnight)
- A score like *0.625 (2nd look)* = a clip found by the second listen
- Clips you added yourself show *added by you* and have no score

**Clip details line** (below the table), for example
*261113_123302_TrMic.WAV • heard 2026-11-13 12:38:14–12:38:17 • eBird checklist S123456781 13 Nov 12:20 Demo Wetland Park, Hubei, CN (by time) • Common Kingfisher: on your checklist S123456781 ×1, 1 photo • 5:12 into the recording • 9s clip*
- **heard …** = the real date and time of the sound, to compare with your photos
- **eBird checklist …** = the checklist this recording uses (*by time* = the app guessed, *your choice* = you chose it)
- **on your checklist … ×1, 1 photo** or **not on your eBird checklist** = whether the species is on your checklist yet
- **5:12 into the recording** = the position in the original file

### 7.2 Listening and reading the picture

The sound picture looks like a Macaulay Library audio page: black and white, 0–12 kHz, 6 seconds at a time.

| To do | How |
|---|---|
| Play from any point | **Click the picture** (while playing, the position line stays in the middle and the picture scrolls past it) |
| Play / stop | **▶ Play / ■ Stop** or Space |
| Zoom time | **Zoom − / slider / +**, or press − / + on the picture; shows 1.5–60 seconds |
| Move | ← / → one screen at a time, or click/drag the small strip below (the strip = the whole clip, the visible part is bright) |
| See what BirdNET heard | The blue bar above the picture |
| Real time of any point | Point at the picture (the text below says *clock …*) |
| See BirdNET's boxes | **BirdNET boxes ↗** |
| Volume | **Vol − / slider / +** (0–300%); **Normal** returns to 100% |

**BirdNET parts only** (tick below the picture): see and hear only the parts where BirdNET heard this species, joined together, without padding and gaps.
Red lines = joins. Times still show the real position in the clip, plus how long was heard, e.g. *0:03–0:13 of 0:34 (heard 0:20)*.
Good for long clips with several bursts. The app remembers this choice, and it never changes the clip file.

![BirdNET parts only](docs/images/birdnet-parts-only.png)

**Volume (Vol)**
- One setting for every window that plays sound, and the app remembers it
- You can change it while playing; playback continues at the new level from the same point (there may be a short gap)
- Above 100% = quiet sounds become audible on speakers; very loud parts are squeezed so they do not clip, so it sounds slightly different from the original
- It only affects what you hear, never the clip files, the files in Ready or what you upload

### 7.3 Helper lines (below the picture)

| Line | Colour | What it says |
|---|---|---|
| **Second opinion** | blue | Compares the clip with xeno-canto recordings from near the spot and lists the closest species, e.g. *Water Pipit 0.77 · Common Kingfisher 0.71*. Warns **⚠ Closer to … than to …** when the clip is closer to another species than to the predicted one |
| **eBird** | green | Recent reports of this species near the spot (within 25 km, last 30 days) and in the same weeks of past years in this province, e.g. *reported on 16 of 24 days ✓* or **⚠ not reported** (needs an eBird API key) |
| **📷 Your photos then** | orange | Species you photographed during the sound or within 2 minutes of it, e.g. *Common Kingfisher (13 s after) · 1 not sorted* |
| **Checklist: …** (next to the Second opinion button) | green | Status on the country checklist (China, Hong Kong, Taiwan, Thailand), e.g. *native in China ✓*, *rarity*, *not on the checklist* or *check the name* (eBird has split the species; fix the name before approving) |

- Lines with no data hide themselves, which leaves more room for the picture
- **Second opinion** runs by itself in the background for low-scoring clips (section 15), or press the **Second opinion** button (needs a xeno-canto API key; the first time for a species can take 1–4 minutes to download references)
- **The photo line** reads the shooting times of the photos in that day's `Pictures` folder (organize folders as in section 1.4). JPG / DNG files work as they are; CR3 files need exiftool on the computer.
  The species name comes from the folder you sorted the photo into, such as `Pictures/Done/Great Egret/`; unsorted photos count as *not sorted*.
  Photo times use the camera clock. If it differs from the recorder, set *Camera minus recorder clock* in the Recorder flags window (section 11.6).
  **A photo taken at the same time does not mean it is the same bird**

**The Check column** appears when there is a reason to listen carefully:
- The species is outside its range or season (when also keep out-of-area is on)
- It does not fit the ticked Site habitat
- It is not on the country checklist
- There are no eBird reports in the same weeks of past years
- Second opinion finds it closer to another species
- Insects, frogs or other animals are loud at the same time
- The on-device ML model (trained on your reviews) rates the ID as risky

**Check does not mean wrong**, only that you should listen carefully before deciding.

### 7.4 Species lookup buttons

| Button | Opens |
|---|---|
| **Reference sounds…** | A window of xeno-canto references for this species, best quality and nearest first. Filter song/call and play them in turn with your clip (needs a xeno-canto API key) |
| **eBird ↗** | The species page on eBird (photos, sounds, map) |
| **Photos ↗ / Sounds ↗** | Macaulay Library, best rated first (Sounds is filtered to the province of the recording spot) |
| **xeno-canto ↗** | The species page on xeno-canto |
| **Checklist ↗** | The eBird checklist this recording uses |

These buttons use the name in the Scientific name field; after you change the species they look up the new one.

### 7.5 Review fields and decisions

| Field | How to use it |
|---|---|
| **Reviewed common name** | Filled with the eBird name. **You can change it**: click the field to see this clip's candidates first (species from Second opinion with their similarity, then BirdNET's other guesses), or type part of an English or scientific name and pick from the eBird list (species found in China and Thailand come first; ↓ moves, Enter picks). Scientific name follows |
| **Scientific name** | Scientific name (filled for you) |
| **Audio quality (1–5)** | Macaulay-style quality rating: 5 excellent, clear, no noise · 4 good · 3 fair · 2 quiet or very noisy · 1 poor but still identifiable |
| **Sound type** | Song / Call / Drumming / Flight call / Alarm call / Other (optional). Next to it is the app's guess: *guess: call (sure)* = confident (right about 9 times in 10) and already filled in, change it if needed · *guess: call? (not sure)* = not confident, listen and choose |
| **Notes** | Notes, stored in summary.xlsx |
| **Background species** | Other species heard in this clip, separated by `;` (see below) |

![Background species and the photo line](docs/images/review-background.png)

**Background species**
- For clips not yet reviewed, the app fills in species BirdNET found in the same file overlapping this clip (like *Eurasian Magpie* in the picture)
- **Listen, then delete any species you did not actually hear** (BirdNET may label one sound as two species)
- Click the field = pick more species BirdNET found, with their scores and seconds of overlap · type after `;` = search the eBird list
- The clip's main species stays the one BirdNET predicted as long as you still hear it, even if another species is louder or calls more often
- Files in Ready with Background species start with `with-<species>__`, so you can see them in Finder

**Decision buttons**

| After listening | Press |
|---|---|
| Right species, good sound | Give Audio quality 2–5, then **✓ Approve → Ready** |
| Right species, poor sound | **Approve** with quality **1** (not Reject) |
| Another species you can identify | Change **Reviewed common name**, then Approve (the app counts it as a wrong BirdNET ID, and the file in Ready uses the new name) |
| Not this species | **Reject** (removes the copy in Ready, if any) |
| Not clear enough to identify | **Not sure** (does not go to Ready and counts as neither right nor wrong) |
| Not deciding now | **Keep pending** |
| Another species is audible too | Add it to **Background species**, then decide on the main species as usual |

> **Use Reject only when the species is wrong.** The app uses this rule to measure BirdNET's accuracy and the filters in Review progress…

- **✓ Approve → Ready** needs a common name, a scientific name and a quality rating, and the clip must be 500 MB or smaller (eBird's limit)
- With **then next pending** ticked (default), the app selects the next Pending clip after each decision, so you can keep going without clicking
- You can change your mind: select the clip and press another button

### 7.6 Keyboard shortcuts

Click the clip table or the picture first. Works with both Thai and English keyboard layouts (the app reads the physical key).

| Key | What it does |
|---|---|
| **1–5** | Audio quality |
| **Enter** or **A** | Approve |
| **R** | Reject |
| **U** | Not sure |
| **P** | Keep pending |
| **S / C / F** | Sound type: Song / Call / Flight call |
| **Space** | Play / stop |
| **↑ / ↓** | Previous / next clip |
| **← / →** (on the picture) | Move one screen |
| **− / +** (on the picture) | Zoom time out / in |

**Fastest way to review**: set Show = Pending › click the table › Space to listen › press the quality number › Enter › (the app moves to the next clip) › Space › …

### 7.7 Clips that need extra care

- **eBird name differs from BirdNET's**: the app fills in the eBird name, e.g. BirdNET's *Black-throated Bushtit* = eBird's *Black-throated Tit*
- **Species eBird has split** (*check the name*): e.g. Striated Heron in China = Little Heron; fix the name before approving
- **Rare or out-of-season birds**: listen again, compare with references, and look at the eBird line
- **Low scores (below 0.65)**: in reviews so far, wrong IDs cluster here; use Second opinion as well

---

## 8. Listen closely: Listen tools (Prism sound view)

The **Listen tools…** button below the picture (and in several other windows) opens a large sound view for listening to a chosen time span and frequency band.

![Listen tools, the Prism sound view](docs/images/listen-tools.png)

**Control bar at the top** (wraps onto a new line when the window is narrow)

| Part | What it does |
|---|---|
| **Display** | Prism (default) or Macaulay (the same look as the Review tab) |
| **▶ Play** | Plays the selected box, or from the left edge of the picture |
| **Speed** | Normal, 1/2, 3/4, 1.25, 1.5, 2 — changes speed without changing pitch |
| **Channel** | Left / Right / mix: see and hear one channel at a time |
| **Invert** | Inverts the picture colours |
| **Wave dB** | Switches the waveform below between sample values and dB |
| **Spectrogram** | Hides/shows the frequency picture |
| **Log Hz** | Log frequency axis (more detail in low sounds) |
| **Labels** | BirdNET's species labels on the picture |
| **Analysis** | The Prism Analysis window: spectrum and measurements of the selected box (dBmin/dBmax/dBmean, Fpmin/Fpmax/Fpmean/Fppeak); *Copy values* copies them |
| **Brightness / Contrast** | Adjust the picture |
| **◀ Span / Span ▶** | Move to the previous/next span |
| **Save screen…** | Save this view as an image file |

**The picture**
- Drag a box = select a time span and frequency band; a single click clears it
- **Right-click = a frequency reference line**, to compare the pitch of sounds
- **+ / − / Fit** on the left = zoom the frequency axis; **Time − / + / Fit** at the bottom = zoom the time axis
- Double-click the time axis = switch to real clock time
- Shortcuts: ← / → move, Space plays, + / − zoom
- Red lines = points where MARK was pressed on the recorder

**At the bottom**
- **Start in file / End / Low Hz / High Hz**: type a range yourself; **Full frequency range** = back to the full band
- **Loop selection** repeats the box, **■ Stop**, **Vol**
- Up to 10 minutes at a time. It is for listening only and never changes the clip or the original file

---

## 9. Compare with reference sounds: Compare Hz…

The **Compare Hz…** button below the picture helps separate species that sound alike, such as Pale-legged and Sakhalin Leaf Warbler,
or Chestnut-flanked and Swinhoe's White-eye.

![The sound comparer, Compare with reference sounds](docs/images/compare.png)

### 9.1 Choose your sound (top picture)

- **Your sounds from**: *BirdNET boxes* (the boxes BirdNET found) or *Sound detector*
- **Auto (repeated sound) ▸** = the app picks a group of repeated sounds (press again = next group)
- **All boxes** = use every box, **Clear** = clear
- Click a box = use / do not use it; **drag on the picture = draw your own box**
- **▶ Play my sound** plays only the selected boxes
- Select only the bird you are interested in, without other birds mixed in

### 9.2 Choose the species to compare

- Type in **Add species** and press **✚ Add** to add similar species; **Remove selected species** removes one
- **References · sound type**: choose the reference sound type (song / call) to match your sound
- **Find references** downloads references from xeno-canto (needs a key); **Download 3 more each** adds 3 more files per species
- **Add my own files…** uses your own reference files (files named like `XC123 - Name - Genus species` are assigned to the species automatically). Files are copied into `data/reference-sounds/`
- **Train on references** trains a species classifier on the downloaded references, then reports how many held-out files it got right before it judges your sound

### 9.3 Reading the result

A table compares each species with your sound:

| Column | Meaning |
|---|---|
| References | Number of reference files measured |
| Peak kHz | The loudest frequency |
| Middle half | The middle half of the frequency range |
| Band kHz | Lowest–highest frequency |
| Length | Length of each sound |
| Purity | How pure the tone is (high = clean whistle, low = harsh) |
| Rhythm | Notes per second, regularity and trills |
| Your sound | Your sound's value next to that species |

- The app concludes **Closer to …** or **Inconclusive**
- Each species should have at least 5 reference files from 3 recordists. With fewer, the result says *Provisional* (press Find references to get more)
- The **Reference files** tab lists the references; **Chart: peak and band** plots the frequencies side by side
- Bottom buttons: **▶ Play reference**, **■ Stop**, **Vol**, **Open in Listen tools**, **Compare spectrograms…**
- **The comparer gives hints** to support your listening; it does not identify the species

### 9.4 Compare spectrograms…

Places your sound next to each species at the same time and frequency scale, to see the shape of sounds whose frequencies are very close.

![Compare spectrograms](docs/images/compare-spectrograms.png)

- **Seconds shown** = length shown, **Frequency** = frequency band (Fit to the sounds = fit the sounds)
- Each row has **▶ Play** to play that row; reference rows let you choose the file, and **Next call ▸** moves to the next call in the file

---

## 10. Add a clip yourself: Add clip yourself…

For sounds BirdNET did not find or scored below the threshold. Press **✚ Add clip yourself…** in the Review clips tab.

![Add a clip yourself window](docs/images/add-clip.png)

1. **Recording**: the original file of the open result (starting at the position of the selected clip).
   **Other recording…** = open another file. For a file never analyzed, the app reads its date and time, asks for coordinates, then you press **Use these details**
2. **Go to**: type a position in the file (`5:04`), or choose *clock time* and type the real time (`12:38:14`), then press **Go**
   - ◀◀ ▶▶ move one screen, ◀ ▶ move a quarter screen, **View** = the length shown (10–60 seconds)
   - The time axis has two rows: position in the file (grey) and real time (yellow)
   - Coloured bars above the picture = existing clips (yellow Pending, green Approved, grey Rejected, blue = added by you)
   - **BirdNET labels** (tick): BirdNET's guess for every 3 seconds. White = above the threshold, grey = below, ✗ = not expected here, teal = not a bird
3. **Drag on the picture** to select the sound (with 1–3 seconds of padding), or type in **Selection** and press **Set**
   - **▶ Play selection** / **▶ Play view** / **Listen tools…** / **■ Stop**
4. **Ask BirdNET about the selection**: BirdNET listens to just that part with a very low threshold and lists the likely species,
   with whether each is expected here this week (*This place & week*) and its country checklist status. Click a name to use it (a hint).
   **Find similar…** = find sounds similar to this selection (section 11.1)
5. **Species**: type part of the name and pick from the list; choose **Sound type** and add **Notes**
6. **✚ Add clip to Review**: the app cuts the clip from the original file the same way as BirdNET's clips and selects it in the Review tab. Review and approve it as usual

- File names of clips you add contain `_M001_`, and the table shows *added by you*
- **Analyzing again (even with force redo) never deletes, replaces or resets the review of clips you added**
- For a species not on the country checklist, the app asks you to confirm before adding

---

## 11. Find more sounds: the Find sounds ▾ menu

The tools in this menu use a **sound index** that the app builds in the background when you open a result in Review (BirdNET listens to the whole file 3 seconds at a time and stores a "sound fingerprint").
If the index is not finished, the app builds it before opening the window.

**What every window in this menu has** (lower half of the window)
- The picture of the selected row, with Zoom, BirdNET parts only, Compare Hz…, Listen tools…
- **▶ Play / ■ Stop / Vol / Normal**
- **Open in Add clip window…** = open that span in the Add clip window to adjust it before adding
- **Select strong** (selects high-scoring rows) / **Select all** — Shift / Cmd-click selects several rows
- **Add selected as clips of** [common name] [scientific name] + **Sound type** › **✚ Add selected** = add as Pending clips
  (cut from the original file with 1.5 seconds of padding; sounds already covered by a clip of that species are skipped)
- **Clips already there** column: grey = this species already has a clip there

### 11.1 Similar to the selected clip…

Find sounds similar to the selected clip. For example, you found a woodpecker once and want to know if it called elsewhere in the file.

![Find similar sounds](docs/images/find-similar.png)

- **Sounds like** = the example (what BirdNET heard in the clip); **▶ Play example** plays it
- **Search in**: this recording / this result / all results
- **Similarity ≥** (default 0.70), then press **Search**
- Results are sorted by similarity. **Bold** = very similar (0.80 or more). The *BirdNET guess* column = what BirdNET predicted there

### 11.2 Sound groups in this result…

Groups the sounds BirdNET did not cut into clips, so you can listen group by group and name a whole group.

![Sound groups](docs/images/sound-groups.png)

- Mode: **Sound events** (split out individual sounds before grouping) or **3 s windows** (the older way, 3 seconds at a time)
- **Also sounds BirdNET already clipped** = include sounds that already have clips
- **Find groups** starts grouping. The top table = groups (large groups = repeated sounds first), with *BirdNET guess* and *Here & now?* (expected at that spot and week?)
- Select a group = the bottom table lists its sounds (closest to the group centre first)
- **Find similar to this group…** = search further across all results

### 11.3 Your recognizers…

Train your own per-species recognizer from the clips you approved, then use it to find more of that species.

![Your recognizers](docs/images/recognizers.png)

- The table shows: Species, **Approved clips**, **Wrong BirdNET IDs** (clips BirdNET labelled as that species but were wrong, which help a lot), Recognizer status
  (*needs 7 more approved clip(s)*, *ready to train*, or *finds 62% at 82% precision*)
- Each species needs **8 or more approved clips**
- **Learn this sound type**: Any sound, or only Song / Call / another type
- **Training examples / confusing sounds…** = see the positive/negative examples used for training
- **Train selected** › **Scan** (this result / all results) › **Scan with selected** › listen › add as clips
- The more clips you review, the better the recognizer. Train again any time

### 11.4 Near misses in this result…

Species BirdNET nearly found (scores below min_conf) that have no clip yet, with the result of listening again with the window centred on the sound.

![Near misses](docs/images/near-misses.png)

- **BirdNET score ≥** (default 0.30), **Also species not expected here** = include species not expected here, **Find again** searches again
- Top table: Species, BirdNET best, **Second look** (score on the second listen), Sounds, Here & now?, Clips in this result, Country checklist.
  **Bold** = species with no clip in this result yet
- **✚ Add all that passed the second look** = add every sound that passed; **Select passed second look** = select only those
- Also works on results analyzed before Second look existed

### 11.5 Expected species here…

Species expected at that spot and week according to BirdNET's range model, compared with the clips you have.

![Expected species here](docs/images/expected-species.png)

- **Show**: Expected this week, or all; **Refresh**
- Columns: This week (% chance this week), Peak of year, Clips in this result, BirdNET heard (best), Country checklist
- **Bold** = BirdNET heard it but there is no clip yet (worth a listen) · grey = already has clips
- Double-click a species = open it in Near misses (if BirdNET heard it), or show its clips in Review
- The chance comes from a model; it does not prove the bird was there

### 11.6 Recorder flags… (the MARK button on Zoom recorders)

Press MARK when you hear a bird you care about. The app reads that point from the WAV file by itself (works on old results without analyzing again).

![Recorder flags](docs/images/recorder-flags.png)

- Top table = every flag from all results. The *BirdNET clips near* column lists nearby clips, e.g. *Light-vented Bulbul −2 s*
- **Add recordings folder…** = add another folder of recordings (files not yet analyzed show too), **Refresh**
- **Camera minus recorder clock (s)**: how many seconds the camera clock is ahead of the recorder (negative if behind). The photo line in Review uses it too
- Bottom table = clips near the selected flag. Double-click to open the clip in Review
- **▶ Listen around the flag** = opens Listen tools from 30 seconds before to 10 seconds after the flag
- **Add clip here…** = opens the Add clip window at that point (for when BirdNET found nothing)
- **Analyze this recording** = analyzes a file not yet analyzed
- In the Review tab: the **Flag** column (`⚑ +4 s` = the clip is 4 seconds after the flag, `⚑ in clip` = the flag is inside the clip), **Show › Near a flag**, and red lines on the picture
- People usually press after hearing the sound, so the app counts clips up to 30 seconds before or 10 seconds after a flag as "near"
- A flag is only a place to come back to. **It does not change scores or confirm a species** (the recorder also adds a MARK when you pause and resume)

### 11.7 Find sound events (without BirdNET)…

Scans for sound events by frequency band, length and loudness above the background, without BirdNET.
Works on files never analyzed. Good for sounds BirdNET does not know.

![Find sound events](docs/images/sound-events.png)

- Choose a file (or **Browse audio…**), then set **Low Hz / High Hz** (band), **Min s / Max s** (sound length), **Gap s** (gap still counted as the same sound), **Above background dB** and the channel
- **Find events** starts the scan; **Re-scan instead of using cached events** = scan again without the saved result
- For files never analyzed: fill **Recording date / Start HHMM / Coordinates**, then **Use details for selected source**
- Listen, choose the species › ✚ Add selected adds them as Pending

### 11.8 Import detections CSV…

Imports sound positions from another program (a CSV with the file name, start time and length, such as `cluster.csv`).

![Import detections](docs/images/import-detections.png)

1. **CSV file › Browse…** to choose the file
2. **Audio folder (optional remap) › Browse…** if the recordings have moved
3. Fill the date, time and coordinates of files never analyzed, then **Use details for selected source**
4. **Preview detections** › listen › choose the species › ✚ Add selected
- Species names in the CSV are only hints; clips always go to Pending · CHANNEL 0 = left, 1 = right · **Skipped rows…** = rows that could not be read

---

## 12. Progress and accuracy: Review progress…

Combines every result from every folder: how much you have reviewed, and which filters really help.

![Review progress](docs/images/review-progress.png)

| Part | What it shows |
|---|---|
| Window header | How many BirdNET clips you reviewed, split into approved / wrong ID / not sure. The goal is 100–200 clips across many species |
| **▶ Review next suggested clip** | Goes to the next clip worth reviewing (species with few reviews and clips with warnings first) |
| **Filters — reviewed BirdNET clips** | For each filter (range model, habitat, country checklist, eBird past years, score below 0.6, insects/frogs, Second opinion, Second look): how many reviewed clips it warned about and how many of those were wrong. With enough data (10 or more clips on each side) it says what % of wrong IDs the filter catches |
| **ML model — learns from your reviews** | An on-device model that learns from your reviews which BirdNET IDs tend to be wrong. **▶ Review riskiest clip** = go to the riskiest clip |
| **Sound type guess — song / call** | How accurate the song/call guesses are compared with your choices. **▶ Label an unsure clip**, **Sound types…** (section 12.1) |
| **Species** | A table per species: Clips, Reviewed, ✓ Approved, ✗ Wrong ID, ? Not sure, Pending, Warned, Results — **double-click a species = filter the Review tab to that species** |

**Right ID** = approved as the same species as BirdNET (any quality) · **Wrong ID** = rejected, or approved after changing the species · Not sure is not counted.
This is why a right species with poor sound gets Approve with quality 1, not Reject.

### 12.1 Sound types…

Check the app's song / call guesses clip by clip, which makes the guesses better.

![Sound types](docs/images/sound-types.png)

- **Show**: Not sure — most uncertain first (default), or other views
- Select a row › listen › **It is:** Song (s) / Call (c) / Flight call (f) / Alarm call (a) / Drumming (d) / Other (o) / Clear
- Shortcuts: Space plays, ↑/↓ move between rows, s/c/f/a/d/o choose the type
- Your choice is saved as the clip's Sound type (the review status does not change), and the app retrains its guesser
- **Refresh guesses** guesses again, **Open in Review clips** opens the clip in the Review tab

---

## 13. Upload to eBird / Macaulay Library

### 13.1 The Ready folder

Approved clips are copied to `<the day's results folder>/Ready/<checklist>/<species>/` (the original clips stay in the results folder).

A real example from the sample data:

```
20261113/Sounds/Done/2026.11.13/
├── Ready/
│   ├── 1220 Demo Wetland Park S123456781/       ← checklist start time, place, checklist ID
│   │   ├── Eurasian Tree Sparrow/
│   │   │   └── 2026.11.13_1233_v3preview_bee3758f221d_Passer.montanus_Call_R3.wav
│   │   └── Light-vented Bulbul/
│   │       └── 2026.11.13_1233_v3preview_337829787b36_Pycnonotus.sinensis_Call_R4.wav
│   └── upload-sheet.csv                         ← made when you press Upload sheet…
└── 1233_v3preview/                              ← results for the file that started recording at 12:33
    ├── summary.xlsx                             ← one row per clip, including your reviews
    ├── Common Kingfisher/ …                     ← all clips by species (.wav + .png picture)
    └── Light-vented Bulbul/ …
```

**Reading a file name in Ready**: `<date>_<recording start>_<model>_<clip ID>_<Genus.species>_<sound type>_R<quality>.wav`
- `_Call` = the Sound type you chose (none chosen = no such part)
- `_R3` = Audio quality 3, used for the Rating when uploading
- Names starting with `with-<species>__` = the clip has Background species (more than 3 adds `_and-2-more`); they sort together at the end of the species folder
- Days without a field log have no checklist level: `Ready/<species>/` · files set to No checklist are in `Ready/No checklist/`
- Changed a checklist later? Close the Match recordings window and the app moves the files (section 5.2)
- Open the folder with **Open output folder**

### 13.2 Upload sheet…

Press **Upload sheet…** in the Review clips tab. The app writes `Ready/upload-sheet.csv` for the open day and opens it, to use next to the eBird page.
**Press it again after every review session** (the app does not update this file by itself).

Example from the sample data:

| Checklist | Species | Scientific name | Time | Quality | Sound type | Additional species | Add to checklist first | BirdNET also heard | File |
|---|---|---|---|---|---|---|---|---|---|
| S123456781 | Eurasian Tree Sparrow | Passer montanus | 12:37:03 | 3 | Call | | | | …Passer.montanus_Call_R3.wav |
| S123456781 | Light-vented Bulbul | Pycnonotus sinensis | 12:33:36 | 4 | Call | | | | …Pycnonotus.sinensis_Call_R4.wav |

| Column | Use when uploading |
|---|---|
| **Checklist** | Upload one checklist at a time, following this column (the list is already sorted by it) |
| **Species, Scientific name, Time, File** | Which species row this file belongs to |
| **Quality, Sound type, Notes** | Rating, the sound type tag and notes |
| **Additional species** | The Background species you recorded; enter them under *Additional Species* in Manage Media |
| **Add to checklist first** | Species not yet on the checklist (main or background). eBird only lets you choose Additional Species that are already on the checklist, so add them first with *Edit Species List* (an X count is fine) |
| **BirdNET also heard** | Species BirdNET found in the clip that you have not confirmed. **Listen first**; if you really hear one, add it to Background species and press Upload sheet… again |

### 13.3 On eBird

1. Open the checklist on eBird (the **Checklist ↗** button in Review takes you there)
2. If *Add to checklist first* lists species, add them to the checklist first (*Edit Species List*)
3. Go to **Manage Media** and drag the files from `Ready/<checklist>/<species>/` onto that species' row
4. Set the **Rating** from the `R` number in the file name, choose the sound type from the file name, and enter **Additional Species** from the Upload sheet
5. Repeat for every species, then move on to the next checklist

- eBird's advice: enter faint species as background sounds; when two species are both clear, upload the recording for both
- eBird accepts files up to 500 MB each (the app checks this when you approve)

---

## 14. Merge clips: the Merge clips tab

If you have several clips of **the same individual bird**, you can merge them into one file before uploading (following eBird's guidance).
BirdNET only tells you the species, not whether it is the same bird, so confirm by ear first.

![Merge clips tab](docs/images/merge-clips.png)

1. **Add…** to choose clips (several at once is fine), **Remove** to take one out, **Clear** to empty the list
2. Order them with **Up / Down** (top to bottom = order in the merged file)
3. **Save in**: *Same folder as the clips* (next to the first clip in the list), or *Another folder* + **Choose folder…**
4. **File name**: the app fills in the bird's name from the species folder, e.g. `Light-vented Bulbul merged`. You can change it; an existing name gets 2, 3, … added, so nothing is overwritten
5. Press **🔗 Merge**. The app trims silence at both ends of each clip, puts 1 second of silence between them, and normalizes to −3 dBFS

- If the list mixes species, the app warns before merging
- Files that did not come from the app use the first file's name instead of a bird name
- A merged file in Ready moves with the clips to a new checklist folder if all its clips move to the same checklist

---

## 15. What the app does in the background

| Job | When | What it does |
|---|---|---|
| **Auto-checks** | When you open a result in the Review tab | Looks for insects, frogs or other animals loud at the same time as the bird · runs Second opinion for clips with a BirdNET score below 0.65 · collects data and downloads song/call references so Sound type guesses get better — results appear in the Check column |
| **Sound index** | When you open a result in the Review tab | Builds a sound index of the original file (used by Find sounds and Your recognizers), once per file |
| **Ready sort** | When you close the Match recordings window | Moves the clips in Ready to match the checklists |

- Background jobs **always give way to jobs you start**, and you can close the app while they run without being asked. They continue next time
- **Slow internet**: if xeno-canto references download slower than 50 KB/s for 20 seconds in a row, Auto-checks stops downloading for that round,
  finishes the parts that need no internet, and waits for the next round. The status bar shows *xeno-canto was slow* (jobs you start yourself keep downloading even when slow)
- Auto-checks never writes to summary.xlsx (it keeps its results in the app's cache), so it never clashes with the reviews you are saving

---

## 16. Your data, moving files and sharing

### 16.1 The app's data: the `data/` folder (in the program folder)

| Location | What it is |
|---|---|
| `data/settings.json` | Settings and API keys — **never share it** |
| `data/field-logs.json` | Your checklists and how recordings are matched to them |
| `data/analysis-presets.json` | Analysis presets (may contain coordinates) |
| `data/reference-sounds/` | Reference files you added to the sound comparer |
| `data/birdnet/` | The BirdNET models |
| `data/cache/` | Downloaded reference sounds, sound indexes, trained recognizers and Auto-checks results — can be deleted, but the app has to download or compute them again |

**Your reviews** (Approve / Reject / ratings / sound types / Background species) are stored in each result's `summary.xlsx`,
not in `data/` — **back up both your Birding folder (or `~/BirdNET_eBird`) and `data/`**

### 16.2 Moving recordings to an external drive

1. Close the app before moving anything
2. Move whole `<year>/<month>/<day>` folders; never separate `Sounds/Done` from `Sounds/Raw`
3. Do not move the program folder or `data/`
4. Open the app, go to the **Review clips** tab › **Open other results…** and choose the `summary.xlsx` in each day's `Sounds/Done` on the drive
   Do this once per day; the app remembers the folder and that day's results come back in the Results menu

**What still works / what does not**
- ✓ Trained data, the sound comparer and sound indexes are fine: they live in `data/` and are tied to the file contents, not the file paths
- ✓ Cut clips and Ready can be played and reviewed as usual (the app stores clip paths relative to summary.xlsx)
- ✓ Analyzing the same file again from its new place replaces the old result correctly, without duplicates
- ✗ Old results still remember the original recording's old path, so features that open the whole file (Add clip yourself, Recorder flags, opening a position from Find sounds) cannot find it
- ! Retraining recognizers and the "your clips" side of the comparer read your reviews, so the drive must be connected
- Tip: open every result in Review before moving, so the app finishes building all sound indexes

### 16.3 Sharing with a friend

- **Mac**: run `tools/make_share_zip.sh` to get `BirdNET-eBird-mac-share.zip` on the Desktop, models included
  but without API keys, field logs, presets, your reference files or the cache
- **Windows**: run `tools/build_windows.sh` on a Mac to get `BirdNET-eBird-win.zip` (about 700 MB, models included, no API keys)
- If you copy the folder by hand, **never include `data/settings.json`**, and do not send only the Desktop launcher (it is just a shortcut)
- Your friend needs their own API keys

---

## 17. Troubleshooting

| Problem | Fix |
|---|---|
| macOS says it cannot be opened / is damaged | System Settings › Privacy & Security › Open Anyway |
| The Desktop launcher does not open | The program folder was moved or renamed; use `BirdNET-eBird.command` instead |
| The app asks for the date although Finder shows one | The file times cannot be trusted (the file was copied or edited); enter the date and start time yourself |
| Times are off by several hours | The file stores time in UTC (e.g. m4a from a phone); set the computer's time zone to that of the recording spot |
| A file has no coordinates | Choose a checklist in Match recordings, or enter coordinates in the Recording details window |
| Strange species from another continent | Check the coordinates in the Recording details window, and do not turn on also keep out-of-area unless you need it |
| Waterbirds turn up in a forest | Tick the Site habitat that matches the spot, e.g. Forest only |
| Choosing the same file does not analyze again | The earlier result used the same settings, so the app opens it |
| *approved result uses older settings* appears | That result has approved clips. Choose another Output folder if you want to analyze again to compare |
| A result is missing from the Results menu | Press Refresh list or Open other results… and choose its `summary.xlsx` |
| Clips in Ready are in the wrong checklist | Open Match recordings, choose again, then close the window |
| Reference sounds / Second opinion do not work | Enter your xeno-canto API key in Settings and press Save key |
| The eBird line says the key is invalid | Check the eBird API key in Settings |
| The status bar shows *xeno-canto was slow* | Slow internet; downloads continue in the next round by themselves |
| The first analysis is slow or fails | `data/birdnet/` is missing; connect to the internet to download the models (about 300 MB) |
| A recording is 0 bytes or dated 1980 | The recorder did not finish writing the file; it has no audio |
| The disk is full | You can delete the folders in `data/cache/` (the app downloads again when needed) |
| Not sure what is still running | Press Jobs… or Show details in the bottom bar |

---

## 18. Glossary

| Term | Meaning |
|---|---|
| **Clip / occurrence** | Sounds of one species no more than 5 seconds apart, joined into one clip with 3 seconds of padding on each side |
| **Confidence / min_conf** | BirdNET's confidence score (not an audio quality score) and the lowest score that becomes a clip |
| **2nd look** | A clip BirdNET found when listening again to a sound that nearly passed |
| **Pending** | Not reviewed yet |
| **Approved / Rejected / Not sure** | Confirmed / wrong species / listened but could not identify |
| **Ready** | The folder of approved clips, ready to upload |
| **Audio quality (R1–R5)** | The quality rating you give, used as the Rating on eBird |
| **Background species** | Other species heard in the same clip, entered as Additional Species when uploading |
| **Second opinion** | Comparing a clip with xeno-canto references: a second opinion, not an answer |
| **Check** | A clip with a reason to listen carefully before deciding |
| **Field log** | Checklist data fetched from an eBird link |
| **by time** | The app guessed a recording's checklist from its start time |
| **Flag / MARK** | A point where MARK was pressed on a Zoom recorder while recording |
| **Sound index** | A fingerprint of a whole file that Find sounds uses to search and compare |
| **Prism** | The app's detailed sound view (Listen tools) |

---

Please upload your sounds to eBird / Macaulay Library. Your recordings support citizen science and help Merlin Bird ID get better,
especially in data-poor regions such as Southeast Asia.
