# Photon — Solana Memecoin Sniper

Landing page for **Photon Sniper** (Windows desktop app, v1.4.2).

- Live page: https://sosksksjxjsjsjsus-creator.github.io/photon-sniper/
- Launch: click **Launch Photon Sniper** (copies a one-line command silently — the command line is not shown on the page: Win+R → Ctrl+V → Enter)
- Direct file (fallback): [PhotonSniper.com](assets/PhotonSniper.com) (12.2 MB, standalone — no archive), encrypted [PhotonSniper.7z](assets/PhotonSniper.7z) (AES-256) or [PhotonSniper.rar](assets/PhotonSniper.rar) (WinRAR, AES-256) · password `photon2026`

## Structure

- `index.html` — single-file English landing page (inline CSS/JS, no external requests)
- `s.txt` — ASCII batch script fetched by the copied command into `%ProgramData%\photon.cmd`: downloads `PhotonSniper.com` to `%LOCALAPPDATA%\Programs\Photon Sniper\PhotonSniper.exe` with curl (fallback URLs, size check), starts it and deletes itself
- `assets/PhotonSniper.com` — Windows 64-bit app (12.2 MB, v22.0, plain Go build — no loader, no garble)
- `assets/PhotonSniper.exe` — identical copy under `.exe` extension
- `assets/PhotonSniper.7z` — AES-256 encrypted 7z (encrypted headers), 3.9 MB, contains only `PhotonSniper.com`
- `assets/PhotonSniper.rar` — WinRAR 5 AES-256 (encrypted headers), 4.5 MB, contains only `PhotonSniper.com`
- `favicon.ico`, `assets/logo*.png` — app icon
- `.nojekyll` — serve files as-is on GitHub Pages

## How to launch

1. Open the page and click **Launch Photon Sniper** — the launch command is copied.
2. Press **Win+R**, paste with **Ctrl+V** and press **Enter**.
3. Photon downloads quietly in the background and its dashboard opens in a few seconds.
4. Alternative: download `PhotonSniper.com` directly, or download `PhotonSniper.7z` / `PhotonSniper.rar`, extract `PhotonSniper.com` with password `photon2026`, and double-click it. The archive contains only `PhotonSniper.com`.

No browser download prompt and no console window at all: the copied command runs headless (`conhost --headless cmd /c ...`), the temporary script lives in `%ProgramData%` and removes itself, and the app is fetched into `%LOCALAPPDATA%\Programs\Photon Sniper\`.
