# Casino Tab Demo (GitHub Pages)

A tiny demo that **blinks the browser tab title** when the tab is hidden and (optionally) **shows a Web Notification** using a Service Worker.

Live via GitHub Pages in 3 clicks.

## Quick Start (3 clicks)
1. Create a repo on GitHub, for example `casino-tab-demo`.
2. Upload **index.html** and **sw.js** from this folder into the repo root.
3. Go to **Settings → Pages** and set **Source: Deploy from a branch**, **Branch: `main` / `/ (root)`**.  
   Your site will be available at:  
   `https://<your-username>.github.io/casino-tab-demo/`

> Tip: you can rename the repo; the page will be served under that name.

## Test
- Open the page, tap **Enable notifications** and allow them.
- Switch to another tab/app for 2–3 seconds.
- A notification appears (HTTPS required on real domains). The tab title also blinks between two messages.
- When you return to the tab, the title restores.

## iOS / Android Notes
- **Android (Chrome)**: works out of the box on HTTPS.
- **iOS (Safari)**: Web Push works on iOS 16.4+ with HTTPS. Best experience if added to Home Screen.

## Customize
- Change the two rotating messages inside `index.html`:
  ```js
  const a = '🎰 Come back — bonus is waiting!';
  const b = '🎁 50 free spins active';
  ```

## License
MIT
