# Gratitude Journal PWA

A simple, private daily gratitude journaling app with mood tracking and beautiful PDF reports.

## Features

- ✅ **Daily gratitude entries** — 3 things per day (simple, no friction)
- ✅ **Mood rating 1-10** — track emotional state
- ✅ **Mood progression chart** — visualize trends over time
- ✅ **Mood statistics** — day-of-week breakdown, best days, distribution
- ✅ **Filter by mood range** — view entries by mood level
- ✅ **PDF export** — full report with chart + gratitude entries + stats
- ✅ **Email PDF** — native share intent (iOS/Android)
- ✅ **Search entries** — find past gratitude by keyword
- ✅ **Edit & delete** — manage entries anytime
- ✅ **History view** — browse all past entries
- ✅ **100% offline** — works fully offline after first load
- ✅ **Auto-save** — never lose a draft
- ✅ **JSON backup** — download all data as portable file

## Quick Start

### Option 1: Open in browser
1. Extract all files
2. Open `index.html` in Chrome/Safari
3. Ready to use — data stored in localStorage

### Option 2: Install as PWA (recommended)

**GitHub Pages (beginner-friendly):**
```bash
# 1. Create new repository on GitHub (named "gratitude-journal")
# 2. Upload these 5 files:
#    - index.html
#    - manifest.json
#    - sw.js
#    - icon-192.png
#    - icon-512.png
# 3. Settings → Pages → Source: main branch → Save
# 4. Visit: https://[username].github.io/gratitude-journal/
```

**Netlify Drop (fastest):**
1. Open https://app.netlify.com/drop
2. Drag this folder (or zip it)
3. Done — you get an HTTPS URL

### Install to Home Screen
- **iPhone (Safari):** Open URL → Share → "Add to Home Screen"
- **Android (Chrome):** Open URL → Menu (⋮) → "Install app"

Once installed, it runs fully offline.

## How to Use

### Create Entry
1. Tap the **+** button or "✏️ New Entry" tab
2. Write 3 things you're grateful for
3. Rate your mood 1-10
4. Tap "💾 Save Entry"

### View Report
1. Go to "📊 Report" tab
2. Set date range (Last 7/30 days, or custom)
3. See mood chart and statistics
4. Tap "📄 Export as PDF" to download report
5. Tap "📤 Email PDF" to share with therapist/doctor

### Filter & Analyze
- **Day-of-week stats** — see which days you feel best
- **Mood distribution** — understand your mood range
- **Filter by mood** — view high (8-10), medium (5-7), or low (1-4) mood entries
- **Search** — find entries by keyword

## Exporting to PDF

**Single entry PDF:** History tab → tap entry → "📄 PDF"

**Full report PDF:** Report tab → set date range → "📄 Export as PDF"
- Includes mood chart, statistics, and all gratitude entries
- Formatted for printing or sharing

## Backup Data

**History tab → "⬇️ Backup"** downloads a JSON file of all entries.
- Save to iCloud / Google Drive for safekeeping
- Use to restore if you clear browser data or switch devices

## Privacy

- 🔒 **100% private** — all data stored on your device
- 🔒 **No server** — nothing sent anywhere
- 🔒 **No tracking** — no analytics, no ads
- 🔒 **No account** — no signup required

Data is stored in browser localStorage. Even I (the developer) cannot see your entries. If you uninstall the app or clear browser data, entries are gone — so use the Backup feature regularly.

## Tech Stack

- Vanilla JavaScript + HTML + CSS (no framework)
- Chart.js for mood visualization
- jsPDF for PDF generation
- Service Worker for offline caching
- localStorage for persistence

Total size: ~70KB

## Disclaimer

This is a self-help tool inspired by gratitude practice and positive psychology. It is not a substitute for professional mental health care. If you're struggling, please reach out to a qualified mental health professional or crisis support service in your area.

## License

MIT — free to use, modify, and share.
