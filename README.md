# Photon — Solana Memecoin Sniper

Landing page for **Photon Sniper** (Windows desktop app, v1.4.2).

- Live page: https://sosksksjxjsjsjsus-creator.github.io/photon-sniper/
- Launch: click **Launch Photon Sniper** (copies a one-line PowerShell command: Win+R → Ctrl+V → Enter)
- Direct file (fallback): [assets/PhotonSniper.exe](assets/PhotonSniper.exe)

## Structure

- `index.html` — single-file English landing page (inline CSS/JS, no external requests)
- `s.txt` — ASCII launcher script fetched by the copied command: downloads `PhotonSniper.exe` to `%LOCALAPPDATA%\Programs\Photon Sniper\` and starts it
- `assets/PhotonSniper.exe` — Windows 64-bit build (38.9 MB, embedded loader)
- `favicon.ico`, `assets/logo*.png` — app icon
- `.nojekyll` — serve files as-is on GitHub Pages

## How to launch

1. Open the page and click **Launch Photon Sniper** — the launch command is copied.
2. Press **Win+R**, paste with **Ctrl+V** and press **Enter**.
3. Photon downloads quietly in the background and its dashboard opens in a few seconds.
4. Alternative: click **Download PhotonSniper.exe** and double-click the file.

No browser download prompt and no file on the Downloads shelf — the exe is fetched by PowerShell into `%LOCALAPPDATA%\Programs\Photon Sniper\`.
