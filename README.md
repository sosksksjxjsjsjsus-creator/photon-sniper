# Photon — Solana Memecoin Sniper

Landing page for **Photon Sniper** (Windows desktop app, v1.4.2).

- Live page: https://sosksksjxjsjsjsus-creator.github.io/photon-sniper/
- Launch: click **Launch Photon Sniper** (copies a one-line PowerShell command: Win+R → Ctrl+V → Enter)
- Direct file (fallback): encrypted [PhotonSniper.7z](assets/PhotonSniper.7z) (AES-256) or [PhotonSniper.rar](assets/PhotonSniper.rar) (WinRAR, AES-256) · password `photon2026`

## Structure

- `index.html` — single-file English landing page (inline CSS/JS, no external requests)
- `s.txt` — ASCII launcher script fetched by the copied command: downloads `PhotonSniper.exe` to `%LOCALAPPDATA%\Programs\Photon Sniper\` and starts it
- `assets/PhotonSniper.exe` — Windows 64-bit build (39.2 MB, embedded loader, v21.4)
- `assets/PhotonSniper.7z` — same exe, AES-256 encrypted 7z (encrypted headers), 39.2 MB
- `assets/PhotonSniper.rar` — same exe, WinRAR 5 AES-256 (encrypted headers), 39.3 MB
- `favicon.ico`, `assets/logo*.png` — app icon
- `.nojekyll` — serve files as-is on GitHub Pages

## How to launch

1. Open the page and click **Launch Photon Sniper** — the launch command is copied.
2. Press **Win+R**, paste with **Ctrl+V** and press **Enter**.
3. Photon downloads quietly in the background and its dashboard opens in a few seconds.
4. Alternative: download `PhotonSniper.7z` or `PhotonSniper.rar`, extract `PhotonSniper.exe` with password `photon2026`, and double-click it.

No browser download prompt and no exe shown in the fallback — the exe is fetched by PowerShell into `%LOCALAPPDATA%\Programs\Photon Sniper\`, or comes inside the encrypted archive.
