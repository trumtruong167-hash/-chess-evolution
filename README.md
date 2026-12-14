# Chess Evolution

Chess Evolution is a Vietnamese-first, mobile-friendly chess web app MVP.

## Current features
- Play chess against a basic built-in minimax opponent (six selectable difficulty settings).
- Local two-player mode on one device.
- Legal move validation, move history, undo, board flip, promotion selection, check/checkmate/draw status.
- Introductory learning-topic cards.
- Installable PWA shell (manifest, icon, service worker).

## Run locally
Open `index.html` through a local static web server. The chess rules library is loaded from cdnjs, so an internet connection is required for the first load and for chess.js.

## Deploy
Import this public repository into Vercel or another static hosting provider. Framework preset: **Other**. Build command: leave empty. Output directory: `.`.

## Limitations
This is an early MVP, not a production chess platform. The AI is a lightweight minimax implementation, not Stockfish; it does not provide reliable Elo calibration, cloud accounts, online multiplayer, full curriculum lessons, or professional game analysis. The current service worker caches the app shell only.

Repository: https://github.com/trumtruong167-hash/-chess-evolution
