# BirdNET → eBird clipper (macOS / Windows)

A desktop app for long field recordings. BirdNET finds the birds and cuts each detection into an upload-ready clip,
you review the clips one by one, and the clips you confirm are copied to a `Ready/` folder sorted by eBird checklist and species,
ready for eBird / Macaulay Library.

> Every species name the AI suggests is a candidate to check by ear, not an identification. Listen before you approve.

ภาษาไทย: [README.th.md](README.th.md) (full technical reference) · [คู่มือการใช้.md](คู่มือการใช้.md) (user manual)

## Download and manuals

| | |
|---|---|
| **App** | [Releases page](https://github.com/Songpon123/birdnet-ebird/releases/latest) — unzip and open. Python, ffmpeg and the BirdNET models are included; nothing to install<br>• `BirdNET-eBird-mac-arm64-….zip` — Apple Silicon Mac (M1 or later), macOS Sequoia 15.2 or later<br>• `BirdNET-eBird-win64-….zip` — Windows 10/11 64-bit (preview, not yet tested on a real Windows PC) |
| **User manual** | **[Read online](MANUAL.md)** · **[Download PDF](https://github.com/Songpon123/birdnet-ebird/releases/latest/download/BirdNET-eBird-manual-en.pdf)** — step by step in the order you work, with 24 screenshots |
| **คู่มือภาษาไทย** | **[อ่านบนเว็บ](คู่มือการใช้.md)** · **[ดาวน์โหลด PDF](https://github.com/Songpon123/birdnet-ebird/releases/latest/download/BirdNET-eBird-manual-th.pdf)** |

![Review clips tab: listen to a clip, read its spectrogram and decide](docs/images/review-clip.png)

## Quick start

1. Unzip and open the app — Mac: double-click `BirdNET-eBird.command` (the first time, System Settings › Privacy & Security › Open Anyway) · Windows: double-click `Create desktop shortcut.bat` once
2. Add your own API keys in the Settings tab (optional, both free: xeno-canto for reference sounds, eBird for checklist data)
3. Paste your eBird checklist link in Settings › Field logs › Add link — recordings then take the checklist's coordinates
4. Click **▶ Analyze**, choose the folder of recordings, then Start analysis
5. Review in the Review clips tab and approve the right clips — they are collected in `Ready/<checklist>/<species>/`, ready to upload to eBird

## Features

- **Runs offline**: BirdNET+ V3.0 analysis on your own computer; the original recordings are never changed
- **Field logs**: paste eBird checklist links, and recordings without a geotag use the checklist's coordinates. Choose each recording's checklist in the Match recordings window
- **Ready sorted by checklist, then species**, and an **Upload sheet** that lists what to fill in when uploading (Additional species, species to add to the checklist first)
- **Review clips**: Macaulay-style spectrogram, quality rating 1–5, sound type, Background species and keyboard shortcuts for fast review
- **Listen tools (Prism sound view)**: select a time span and frequency band, listen one channel at a time, slow down without pitch change, measure frequencies
- **Sound comparer (Compare Hz…)**: compare frequency, band, length, purity and rhythm with references of several species
- **Second look**: listens again to sounds that nearly passed, so you get more clips without lowering min_conf
- **Find sounds**: similar sounds, sound groups BirdNET did not clip, recognizers trained on your clips, near misses and expected species
- **Recorder flags**: reads the MARK points pressed on Zoom recorders and shows nearby clips
- **Background auto-checks**: finds insects/frogs competing with the bird, runs Second opinion for low-scoring clips, and guesses song / call
- **Review progress**: measures which filters really catch wrong IDs, with an on-device model that learns from your reviews

## Requirements

| Item | Requirement |
|---|---|
| Chip | Apple Silicon (M1 or later) — Intel Macs are not supported |
| macOS | Sequoia 15.2 or later (needed by LiteRT / ai-edge-litert) |
| Windows | Separate build: Windows 10/11 64-bit (x64) |
| Disk | App about 680 MB, BirdNET 3.0 models about 300 MB (`data/birdnet/`), cache may reach several hundred MB |
| Internet | Only for Second opinion, reference sounds and eBird (and to download the models if `data/birdnet/` is missing) |
| Installing | Nothing: Python and ffmpeg/ffprobe are in the program folder |

## How it works

```
Long recording (WAV/MP3/FLAC/M4A/OGG/AIFF)
  │  date/time and location: file metadata → file name → recorder file times → typed by you
  ▼
BirdNET 3.0 preview (or the smaller 3.0-pruned) listens 3 s at a time, stepping 1.5 s
  │  range/season filter (coordinates + week)    drops species not expected there at that time
  │  habitat filter (if ticked)                  waterbirds at a dry site need a high score
  │  Second look (3.0)                           near misses are heard again with the window centred on the sound
  ▼
sounds of one species ≤ 5 s apart = 1 occurrence → clip cut from the original file
  │  3 s padding on each side, recorded sample rate/bit depth/stereo kept, peak normalized to −3 dBFS
  ▼
<results>/<recording date>/<recording start>/<species>/*.wav + spectrogram .png + summary.xlsx
  │
  ▼
Review clips tab: listen, Macaulay-style spectrogram (6 s at a time), references, Second opinion, eBird line
  │  Approve (with your 1–5 quality rating) / Reject / Not sure / Keep pending
  ▼
<recording date>/Ready/<checklist>/<species>/…_R<rating>.wav  → upload to eBird / Macaulay Library
```

- **Date, time and location**: values you type always win, then file metadata (QuickTime creation date, BWF bext, `creation_time`, INFO/ICRD, XMP; GPS from ISO 6709 / XMP), then the file name, then the recorder's file times (used only when creation time + audio length ≈ modification time). Times with a time zone are converted to the computer's time zone, so set it to that of the recording spot. Coordinates are never guessed
- **eBird names**: BirdNET's labels use an older taxonomy, so the app converts them to eBird/Clements 2025 names offline (`app/species_names.py`). The original name is kept in the *BirdNET name* column
- **Range/season filter**: BirdNET's geo model gives each species a probability for the coordinates and week; species below 0.03 are dropped unless *also keep out-of-area* is set
- **Second look**: BirdNET's fixed 3-second windows can split a short sound in two. For species scoring 0.2 to min_conf that pass the range filter, the app finds the strongest sounds and asks BirdNET again with the window centred on each one. Passing sounds become clips, marked in the *Found by* column
- **Habitat filter (AVONET)**: land birds pass anywhere; wetland, riverine, coastal and marine species need a matching site habitat, or a score of 0.8 or more with a *Check* warning
- **Country checklists** (China, Hong Kong, Taiwan, Thailand; from Scythebill, eBird/Clements 2025 names): offline warnings only — rarities, species not on the list, and splits where the name should be checked
- **Re-runs and safety**: the same file with the same settings opens the earlier result; changed settings keep the reviews of byte-identical clips; *force redo* resets reviews. Stopping is safe at any time. Clips are written to a staging area first, and every clip and Ready copy carries a sha256, so files edited elsewhere are never overwritten

## Results and summary.xlsx

```
<day>/Sounds/Done/2026.11.13/
├── Ready/
│   ├── 1220 Demo Wetland Park S123456781/       ← checklist start time, place, checklist ID
│   │   └── Light-vented Bulbul/
│   │       └── 2026.11.13_1233_v3preview_<clip id>_Pycnonotus.sinensis_Call_R4.wav
│   └── upload-sheet.csv                         ← written by Upload sheet…
└── 1233_v3preview/                              ← one folder per recording (+ _v3preview = 3.0, _v3pruned = 3.0-pruned)
    ├── summary.xlsx                             ← one row per clip, including your reviews
    └── Light-vented Bulbul/
        ├── 2026.11.13_1233_1238_Pycnonotus.sinensis_<source id>_001_R0.wav
        └── 2026.11.13_1233_1238_Pycnonotus.sinensis_<source id>_001_R0.png
```

Recordings inside `<YYYYMMDD>/Sounds` keep their results in that day's `Sounds/Done`; other recordings use the Output folder (default `~/BirdNET_eBird`).
The Results menu, Review progress and the trainers read results from every folder you have used.

Main `summary.xlsx` columns: species (eBird and BirdNET names), occurrence number, start/end offset, clock time, duration, max confidence, *Found by*,
expected by location/date, habitat fit, country checklist, alternative species, peak dBFS / clipping / SNR / frequencies, detection boxes,
source file and ID, analysis settings, and your review (status, reviewed name, quality rating, notes, Ready file, sound type, Background species).

## Your data: the `data/` folder

Everything the app creates lives in `data/` inside the program folder.

| Location | Contents |
|---|---|
| `data/settings.json` | Your xeno-canto/eBird API keys and the last result opened (mode 600) — **private, never share it** |
| `data/field-logs.json` | The eBird checklists you added and the checklist chosen for each recording |
| `data/analysis-presets.json` | Named analysis presets (may contain coordinates) |
| `data/birdnet/` | BirdNET 3.0 models, the pruned model, geo model and taxonomy (about 370 MB) |
| `data/reference-sounds/` | Reference files you added yourself to the sound comparer |
| `data/cache/` | Downloaded references, Second opinion results, sound indexes, recognizers, eBird data — safe to delete; the app rebuilds it |

Results (clips, spectrograms, summary.xlsx) are not in `data/`; they are in the results folders. The share-zip script leaves out your keys, field logs, presets, reference files and cache.

## Command line

```bash
cd BirdNET-eBird-mac
./BirdNET-eBird.command ~/Recordings/REC-002.WAV --coords 30.5928,114.3055 --habitat forest --spectrogram
./BirdNET-eBird.command ~/Recordings/Sounds --date 20261006 --same-date-for-all --coords 30.5,114.4
./BirdNET-eBird.command --help
```

| Option | Default | Meaning |
|---|---|---|
| `audio` | – | File or folder |
| `-o, --output` | `~/BirdNET_eBird` | Results folder |
| `--coords LAT,LON` / `--lat` `--lon` | – | Coordinates (a Google Maps link also works) |
| `--date`, `--start-time` | – | `YYYYMMDD` / `HHMM` |
| `--same-date-for-all`, `--fill-missing-metadata` | off | Apply `--date` to every file / only to files missing it |
| `--model {3.0-preview,3.0-pruned,2.4}` | 3.0-preview | Acoustic model |
| `--min-conf`, `--overlap` | 0.5, 1.5 | Minimum score, window overlap |
| `--habitat forest,field,marsh,river,sea` | – | Site habitat |
| `--out-of-range-min-conf` | off | Keep out-of-area species at or above this score |
| `--occurrence-gap`, `--lead`, `--tail` | 5, 3, 3 | Seconds |
| `--mono`, `--spectrogram`, `--alt-species`, `--unknown`, `--keep-continuous` | see `--help` | Clip options |
| `--second-look / --no-second-look` | on | 3.0: listen again to near misses |
| `--force` | off | Analyze again and reset reviews |

Exit codes: `0` success, `1` some files failed, `2` missing or invalid input, `130` stopped.
The GUI also uses special modes (`--group`, `--sort-ready`, `--second-opinion`, `--auto-checks`, `--manual-clip`, `--sound-index`, `--recognizer` …), described in [README.th.md](README.th.md) section 10.

## Project layout

```
BirdNET-eBird-mac/
├── BirdNET-eBird.command      launcher (no arguments = GUI, arguments = CLI)
├── app/
│   ├── birdnet_app.py         entry point: GUI or CLI
│   ├── birdnet_gui.py         Tkinter UI, job queue, Review tab
│   ├── field_audio_to_ebird.py  the analysis pipeline: metadata, BirdNET, filters, clips, spectrograms, summary
│   ├── v3_model.py            BirdNET 3.0 preview + geo model
│   ├── review_store.py        reads/writes reviews in summary.xlsx, copies to Ready
│   ├── prism_view.py, listening_tools.py   Listen tools (Prism sound view)
│   ├── frequency_compare.py, pair_separator.py   sound comparer, Train on references
│   ├── sound_index.py, sound_search.py, near_misses.py, recognizers.py   Find sounds
│   ├── field_log.py, field_log_window.py, ready_folders.py, upload_sheet.py   checklists, Ready, Upload sheet
│   ├── second_opinion.py, xeno_canto.py, ebird.py   online helpers
│   ├── habitat.py, country_checklist.py, species_names.py   offline filters and names
│   ├── platform_tools.py      Mac/Windows differences (opening files, playback, stopping jobs)
│   └── assets/                icons, AVONET habitats, country checklists and borders
├── tests/                     automated tests
├── tools/                     ffmpeg build, share zip, Windows build, manual PDFs, checklist data
├── docs/images/               screenshots used by the manuals
├── LICENSES/, MODEL_CREDITS.txt   model licenses
├── MANUAL.md, คู่มือการใช้.md   user manuals (English, Thai)
└── README.md, README.th.md    this file and the full Thai reference
```

The repository holds the code only. Python, ffmpeg and the BirdNET models come with the release zips.
The GUI never loads the models itself: analysis, merging, spectrograms and Second opinion run as separate processes that report progress on stdout.

## Development

```bash
cd BirdNET-eBird-mac
PATH="$PWD:$PATH" ./python/bin/python3.12 -m unittest discover -s tests       # all tests
tools/build_ffmpeg.sh                                                          # rebuild ffmpeg
tools/make_share_zip.sh                                                        # Mac zip without your keys
tools/build_windows.sh                                                         # Windows build
./python/bin/python3.12 -I tools/build_country_checklists.py                   # rebuild checklist data
python3 tools/build_manual_pdf.py                                              # rebuild both manual PDFs (needs Google Chrome)
```

- Tests never call BirdNET, xeno-canto or eBird for real (they use stand-ins) except where noted
- Use `platform_tools` instead of calling `afplay` / `open` / `terminate()` directly, so the code runs on both systems
- Packages added for Windows go in `tools/windows/requirements-windows.txt`
- Code comments are in Thai; the user interface is in English

## Known limitations

- BirdNET gives only the species: not the sound type (song / call), and not which sound in its 3-second window belongs to that species
- Species BirdNET barely knows will be missed; lowering min_conf across the board adds many wrong IDs
- The range filter needs the correct time zone and coordinates
- AVONET gives one habitat per species and matches about 82% of the species list
- eBird has few reports in many areas: "not reported" does not mean "not there"
- Country checklists are national only (not by province) and cover only China, Hong Kong, Taiwan and Thailand
- xeno-canto references can contain other birds, and some species have few files
- Find sounds compares whole 3-second windows, which include background and other birds: "similar" is not "same species", so always listen

## Licenses and credits

- **BirdNET** (Cornell Lab of Ornithology & Chemnitz University of Technology) — Powered by BirdNET.
  The acoustic model BirdNET+ V3.0 Developer Preview 3.1 (and its pruned version, Zenodo record 20703646) is licensed CC BY-SA 4.0
  together with Terms of Use that prohibit poaching and military use; the BirdNET+ Geomodel V3.0 is Apache 2.0.
  Full texts are in `LICENSES/`, summarized in `MODEL_CREDITS.txt`
- **Kaleidoscope Pro** (Wildlife Acoustics): the original idea for the Prism sound view; the current design is the app's own and uses no code or files from that program
- **AVONET**: Tobias et al. 2022, *Ecology Letters*, doi:10.1111/ele.13898 — data CC BY 4.0 (doi:10.6084/m9.figshare.16586228)
- **FFmpeg 9.0.2** and **LAME**: LGPL — rebuild with `tools/build_ffmpeg.sh`. The Windows build uses BtbN's FFmpeg 9.0 LGPL (shared); license in `bin\FFMPEG-LICENSE.txt`
- **Microsoft Visual C++ runtime 14.44** (Windows build, from the `msvc-runtime` package): redistributed app-locally under the Visual Studio 2022 REDIST list — `python\MSVC-RUNTIME-LICENSE.txt`
- **Scythebill** (Adam Winer, https://bitbucket.org/scythebill/scythebill-birdlist): country checklists and split data — Apache License 2.0; details in `app/assets/country_checklists-NOTICE.txt`
- **Natural Earth** 1:10m admin-0 countries v5.1.2: borders — public domain
- **xeno-canto**: reference recordings belong to their recordists, under the licenses shown in the app
- **eBird / Macaulay Library**: used under the eBird API Terms of Use
- Other Python packages: see the licenses in `python/lib/python3.12/site-packages/*.dist-info`

Please upload your sounds to eBird / Macaulay Library. Your recordings support citizen science and help Merlin Bird ID get better,
especially in data-poor regions such as Southeast Asia.
