<p align="center">
  <img src="icons/icon128.png" alt="Youtube Ads Skipper icon" width="128" height="128">
</p>

<h1 align="center">Youtube Ads Skipper</h1>

<p align="center">
  A lightweight browser extension for <b>Firefox</b> and <b>Chrome</b> that skips YouTube video ads in about a second and hides ads on the page. It uses no build tools, no trackers and no remote code.
</p>

<p align="center">
  <b>Version:</b> 3.7.1 · <b>License:</b> MIT
</p>

---

## Features

- **Fast ad skipping.** When an ad plays, the extension mutes it, speeds it up to 16x and jumps to the end. In testing, ads cleared in about **0.66 s** and videos started in about **1 s** (median 1.06 s).
- **Stall recovery.** If an ad gets stuck, the extension tries a 3-step recovery. It moves to the next step after 100 ms with no progress, or after 400 ms of slow progress.
- **Page ad hiding.** CSS removes feed ads, sidebar ads and ad end cards.
- **Auto mode.** Skips player ads on the page and removes feed ads without touching YouTube's player data, so YouTube's "Experiencing interruptions?" penalty and its slow starts are avoided from the first video.
- **Optional SponsorBlock.** Skips sponsor segments inside videos. It is off by default and uses a privacy-preserving lookup.
- **Results panel.** The popup shows how many ads were skipped and how long they took.

---

## How it works

The extension works in up to three layers.

| Layer | What it does | Where it runs |
|---|---|---|
| **Layer 1: Data stripping** | Removes ad fields (`adPlacements`, `adSlots`, `playerAds`, `adBreakHeartbeatParams`) and feed ad renderers from YouTube's JSON before the page reads them. It hooks `ytInitialPlayerResponse`, `JSON.parse`, `fetch`, `Response.json` and XHR. | `page-bridge.js` (MAIN world, `document_start`) |
| **Layer 2: Player skipping** | Mutes ads, plays them at 16x, seeks to the end, recovers from stalls and hides page ads with CSS. | `youtube-adblock.js` + `youtube-adblock.css` |
| **Layer 3: SponsorBlock** | Skips sponsor segments using SponsorBlock data. Off by default. | `background.js` |

### Why Layer 2 is the default in practice

Removing ad data from the player (Layer 1) triggers a YouTube penalty. Videos take **5–16 s** to start and an "Experiencing interruptions?" notice appears. Layer 2 alone avoids this and gives about 1 s starts. Auto mode is built around this finding.

### Why the extension doesn't click "Skip"

YouTube ignores clicks made by scripts (`isTrusted` is `false`), and Firefox has no API for trusted clicks. The extension skips ads by seeking to the end instead.

---

## Modes

Choose a mode from the popup.

| Mode | Behaviour |
|---|---|
| **Auto** (default) | Layer 2 only from the start, plus removal of feed ads and ad end cards. Player data is never modified, so YouTube has nothing to penalise. |
| **Layer 1 + 2** | Strips ad data and skips player ads. |
| **Layer 2 only** | Skips player ads without touching player data. Feed ads and ad end cards are still removed. |
| **Observe** | Blocks nothing and only logs ads. Useful for testing and comparison. |

---

## Installation

### From the stores

- **Firefox:** Firefox Add-ons (AMO). Listing coming soon.
- **Chrome:** Chrome Web Store. Listing coming soon.

### Load it manually (for testing)

**Firefox**
1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `manifest.json` from the Firefox build folder.

**Chrome**
1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the Chrome build folder.

**Requirements:** Firefox 140 or later (Firefox for Android 142 or later), or a current version of Chrome.

---

## Privacy

- The extension collects **no data** and has no analytics or tracking.
- Settings and results are stored locally in your browser.
- **SponsorBlock is off by default.** When you turn it on, the extension sends only the first 4 hex characters of a SHA-256 hash of the video ID to `sponsor.ajay.app`. This means the server never learns which video you are watching. Firefox asks for the optional `browsingActivity` permission before this feature can run.

See [PRIVACY.md](PRIVACY.md) for the full privacy policy.

---

## Project structure

```
├── manifest.json          # Extension manifest (separate Firefox and Chrome versions)
├── page-bridge.js         # Layer 1: strips ad data (MAIN world, document_start)
├── youtube-adblock.js     # Layer 2: player ad skipping, stall recovery, logging
├── youtube-adblock.css    # Hides page ads
├── background.js          # Only script that writes to storage; reset; SponsorBlock
├── metrics.js             # Timing and results
├── popup.html / popup.js  # Mode picker and results panel
├── icons/                 # Extension icons (16–128 px)
├── docs/
│   └── ARCHITECTURE.md    # Detailed design notes
├── EVALUATION.md          # Test method and results
├── PUBLISHING.md          # Store submission notes
├── STORE_LISTING.md       # Store description text
├── PRIVACY.md             # Privacy policy
├── CHANGELOG.md           # Version history
└── LICENSE                # MIT
```

### Firefox vs Chrome builds

The two builds share the same code. They differ only in:
- **manifest.json:** Firefox uses `background.scripts`, gecko ID `ad-skipper-for-youtube@addon`, `strict_min_version` 140 (Android 142) and `data_collection_permissions` (required: none; optional: `browsingActivity`).
- **background.js:** an `api = browser || chrome` alias.

The Firefox build passes Mozilla's `addons-linter` with 0 errors and 0 warnings.

---

## Logging notes

The log filters out noise from YouTube:
- the junk ID `"ux"`
- decoy player data that YouTube sends every ~5 s (a random 17-character title and 13-character channel name)
- hover previews, which are logged as `preview` and not counted as ads

---

## Contributing

Issues and pull requests are welcome. When you submit a change:
1. Update the version in `manifest.json` (required for every store update).
2. Add an entry to `CHANGELOG.md`.
3. Keep both the Firefox and Chrome manifests in sync.

---

## Contact

notimetoearnmoney@gmail.com

---

## License

MIT License. Copyright (c) 2026 Youtube Ads Skipper contributors. See [LICENSE](LICENSE).

> This project is not affiliated with or endorsed by YouTube or Google.
