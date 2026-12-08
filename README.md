# AdShield

A lightweight ad blocker for Microsoft Edge (and Google Chrome). Built with plain HTML, CSS and JavaScript using Manifest V3. No server, no Node.js, no accounts, no data collection.

## Install in Microsoft Edge (step by step)

1. **Unzip** the downloaded `AdShield.zip`. You will get a folder called `AdShield`. Put it somewhere permanent (for example `Documents`). Edge reads the extension from this folder, so don't delete or move it later.
2. Open Edge and type `edge://extensions` in the address bar, then press Enter.
3. Turn on **Developer mode** (toggle in the left sidebar or bottom-left corner).
4. Click **Load unpacked**.
5. Choose the **AdShield** folder (the one that contains `manifest.json`) and click **Select Folder**.
6. AdShield now appears in your extensions list. Click the puzzle-piece icon in the toolbar and choose **Show in toolbar** (eye icon) next to AdShield so it is always visible.

Protection starts automatically. For Chrome, do the same at `chrome://extensions`.

If Edge shows "Errors" on the extension card, click it and send me the message.

## Using it

- **Big ON/OFF toggle**: turns all protection on or off. The state is remembered after you restart the browser.
- **Pause here / Resume here**: switches protection off for just the current website (the page reloads). Use it if a site breaks.
- **Settings**: turn individual categories on or off and manage the list of paused websites.
- **Counters**: blocked requests and blocked pop-ups.

## What it does

| Category | How |
|---|---|
| Ad networks | Network-level blocking (declarativeNetRequest) of well-known ad servers |
| Trackers | Blocks common analytics and tracking requests |
| YouTube | Blocks YouTube ad requests, hides banner/sponsored elements, mutes and skips in-video ads when they appear |
| Prime Video | Blocks Amazon ad-server requests; optional experimental ad speed-up |
| Pop-ups | Blocks `window.open` calls made without a real click, known pop-up ad networks, and invisible click-catching overlays |
| Redirects | Blocks navigation to known pop-up/redirect ad networks |
| Banners and overlays | Hides common banner ad elements and removes full-page ad overlays |

## Honest limitations

**YouTube.** YouTube often inserts video ads on its own servers as part of the video stream, and it changes this regularly. AdShield blocks the requests it can and hides ad elements. When an ad still plays, the ad skipper mutes it and jumps to the end or clicks Skip. This is not guaranteed: some ads will get through, and YouTube may show an "ad blockers are not allowed" message. If playback acts strangely, turn off "YouTube ad skipper" in Settings or use "Pause here". Blocking ads may also go against YouTube's terms of service.

**Amazon Prime Video.** Prime Video ads are usually stitched into the video stream itself, so no browser extension can reliably block them. AdShield only blocks Amazon's separate ad-server requests (which affects banner and page ads, not the ads inside your show). The "Prime Video ad speed-up" option (off by default) tries to fast-forward detected ads but is experimental and may break when Prime Video changes its player.

**Other sites.**
- Pop-up blocking uses a click check, so a pop-up opened by a real click on a page can still get through unless it goes to a known ad network.
- Redirects to ad domains that are not on AdShield's built-in lists cannot be stopped.
- The built-in lists are small on purpose to stay fast. Manifest V3 limits how large and dynamic a blocklist can be.
- Hiding rules use common patterns, so a few ads may remain and, rarely, a harmless element may be hidden. Use "Pause here" if a site looks wrong.

**Counters.** The blocked-request counter uses a Chromium feature that works for extensions loaded unpacked (as in these instructions). If you ever publish AdShield to a store, that counter would need to be changed.

## Privacy and permissions

AdShield sends nothing anywhere and has no server. Settings and counters are stored only in your browser.

- `declarativeNetRequest`: block requests.
- `declarativeNetRequestFeedback`: count blocked requests.
- `storage`: remember your settings.
- `activeTab`: read the address of the current tab when you open the popup, to show the website name and the Pause button.

## Project files

```
AdShield/
  manifest.json      extension definition (Manifest V3)
  background.js      service worker: applies settings, counts blocks
  shared.js          settings helpers used by every part
  content.js         hides ads, removes overlays, YouTube/Prime handling
  inject.js          guards window.open inside the page
  popup.html/css/js  toolbar popup
  options.html/css/js  settings page
  rules/*.json       network blocking rules
  icons/             16, 32, 48, 128 px icons
```

## Troubleshooting

- **A site looks broken**: click AdShield, then **Pause here**.
- **Nothing is blocked**: check the popup says "Protection Active" and that the extension is enabled at `edge://extensions`.
- **After editing any file**: click the reload icon on the AdShield card at `edge://extensions`.
  i used claude to make this project cause im a beginner and i just made this for my personal use.
