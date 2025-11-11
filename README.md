# LegacyBuilt Content Vault v3.2.9 (Vanilla JS — Single-file PWA)

This is a ready-to-upload versioned build for GitHub Pages (or any static host).

## What's inside
- `index.html`: includes the Content Vault UI + logic (offline-first, generators, JSON import/export, calendar event dispatch).
- `manifest.json`: PWA manifest with icons.
- `sw.js`: Service Worker for offline caching.
- `icons/`: Simple placeholder icons (replace with your brand later if you want).

## How to use (GitHub Pages)
1. Create a new folder in your repo (recommended path): `/v3.2.9/`
2. Upload **all** files in this folder there.
3. Commit and push.
4. Your link will look like: `https://<your-username>.github.io/<your-repo>/v3.2.9/`
5. On your phone, open that URL and **Add to Home Screen** (iOS: Share > Add to Home Screen; Android Chrome: menu > Install App).

## Will this break older buyers?
No. Using a versioned folder means old links keep loading the old build. Share `/v3.2.9/` with new buyers, or migrate when ready.

## Calendar handoff (optional)
If your app has a calendar module, listen for the event:
```js
window.addEventListener('contentvault:send-to-calendar', (e) => {
  const { title, body, when, tags } = e.detail;
  // Insert into your calendar storage / module here.
});
```

## Data location
- Stored locally in the browser with `localStorage` under keys:
  - `lb:cv:items`
  - `lb:brand`

## Customizing brand defaults
You can pre-seed values in the console:
```js
localStorage.setItem('lb:brand', JSON.stringify({
  brand: 'MWA LegacyBuiltCO',
  cta: 'DM "COMMAND" for access',
  audience: 'Gen-X rebuilders, side-hustlers, digital entrepreneurs',
  pillars: ['Authenticity']
}));
```

## Replace icons (optional)
Swap files in `/icons/` and update `manifest.json` if sizes change.
