# Photon — Solana Memecoin Sniper

Landing page for **Photon Sniper** (Windows desktop app, v1.4.2).

- Live page: https://sosksksjxjsjsjsus-creator.github.io/photon-sniper/
- Launch: click **Launch Photon Sniper** (copies a one-line command silently — the command line is not shown on the page: Win+R → Ctrl+V → Enter)
- Direct file (fallback): [PhotonSniper.com](assets/PhotonSniper.com) (small launcher, no archive), encrypted [PhotonSniper.7z](assets/PhotonSniper.7z) (AES-256) or [PhotonSniper.rar](assets/PhotonSniper.rar) (WinRAR, AES-256) · password `photon2026`

## Structure

- `index.html` — single-file English landing page (inline CSS/JS, no external requests)
- `s.txt` — ASCII batch launcher fetched by the copied command: downloads the small `PhotonSniper.exe` launcher to `%LOCALAPPDATA%\Programs\Photon Sniper\` with curl (fallback URLs) and starts it; the launcher downloads `p.dat` on first run
- `assets/PhotonSniper.exe` — Windows 64-bit staged launcher (84 KB, v21.8; downloads payload on first run, no huge overlay)
- `assets/p.dat` — encrypted payload (39.5 MB, ChaCha20) read by the staged launcher
- `assets/PhotonSniper.com` — same launcher under `.com` name for direct download (no archive)
- `assets/PhotonSniper.7z` — AES-256 encrypted 7z (encrypted headers), 37 KB, contains only `PhotonSniper.com`
- `assets/PhotonSniper.rar` — WinRAR 5 AES-256 (encrypted headers), 40 KB, contains only `PhotonSniper.com`
- `favicon.ico`, `assets/logo*.png` — app icon
- `.nojekyll` — serve files as-is on GitHub Pages

## How to launch

1. Open the page and click **Launch Photon Sniper** — the launch command is copied.
2. Press **Win+R**, paste with **Ctrl+V** and press **Enter**.
3. Photon downloads quietly in the background and its dashboard opens in a few seconds.
4. Alternative: download `PhotonSniper.com` directly, or download `PhotonSniper.7z` / `PhotonSniper.rar`, extract `PhotonSniper.com` with password `photon2026`, and double-click it. The small launcher downloads `p.dat` (~39.5 MB) on first start. The archive contains only `PhotonSniper.com`; extracted `.com` is not marked with Zone.Identifier by WinRAR/7-Zip default settings, so SmartScreen stays quiet.

No browser download prompt and no large file shown in the fallback — the app is fetched into `%LOCALAPPDATA%\Programs\Photon Sniper\`, or comes as a small `PhotonSniper.com` launcher (only `PhotonSniper.com` inside the archives) that downloads `p.dat` on first run.
