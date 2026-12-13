# Long Distance (repo folder still called Crossy Road)

A game for guyerez.org, title **"Long Distance"** (named by Claude because Guy said to pick one; Guy may rename it via `GAME_TITLE`). Built by Guy. **The design is open again: Guy reset the project to a blank skeleton to make something different. Ask Guy what it should be before building anything big.** Pixel-art look, works at phone and desktop widths and on touch.

The previous version (a 3D voxel Crossy Road clone with a Roblox-style camera, a secret SUPER mode, cinematic lighting and water, an endless world and a train easter egg) is preserved in git under the tag `crossy-road-v1` (`git show crossy-road-v1:index.html`, and its CLAUDE.md with all the notes: `git show crossy-road-v1:CLAUDE.md`). Reuse pieces from it only if Guy asks.

## The new game (decided by Guy)
- A **week-long Gartic Phone**: one public game per week on guyerez.org. Play phase Sunday 00:00 UTC to Saturday 00:00 UTC (Sun..Fri), then a reveal day; old weeks stay viewable. No daily steps and no deadline besides the end of Friday: anyone can **start a chain with a phrase** or **continue a random chain** (phrase -> picture -> phrase -> ...). **A player may appear only once per chain** (this is Guy's rule: you can't take a turn after you acted and someone else did). Picture steps can be a **drawing** (base tools) or an **uploaded image (PNG/JPEG/WEBP/GIF) or video (MP4/WebM/MOV)**.
- Backend: the **site backend** (the site chat builds it, spec in the notes folder `telephone-api-spec.md`). Cloud must stay TINY (Guy's decision): **drawings are saved as stroke data (JSON text, `DrawPad.toData`, replayed with `renderOps`/`replay`, always sanitised with `cleanOps`)**, uploaded images are shrunk to 800 px and capped at 2 MB (GIF included), videos 3 MB / 10 s (`LIMITS`), and each finished week is archived to Guy's flash drives then purged from the cloud (spec has a mod-only `purge` op). **Flash-drive archive**: Guy runs a script on his PC that downloads each finished week to a flash drive (later task, `tools/` script, not part of the site).
- The front end has `LocalBackend` (in-browser fake with IndexedDB, for testing: `?mock` seeds fake players, `?now=ISO` fakes the clock) and `RemoteBackend` (the real API). Title is "Long Distance" (`GAME_TITLE`). **Guy decided: cloud only for now, no flash-drive archive and no purge** (keep the tiny limits anyway).
- Public uploads need moderation: report button on reveal entries, mod-only remove. Always use `textContent`, never innerHTML, for anything user supplied.

## Hosting and structure
- A single static file **`index.html`** (HTML, CSS, JS inline). No framework, bundler, package.json or build step. Use relative asset paths: the game is served under the `/crossyroad/` prefix through a rewrite in the site repo (Petri Planet `vercel.json`, owned by the site/menu chat).
- Repo slug `crossy-road`: GitHub `guy3r3z/crossy-road`, Vercel project `crossy-road` (preset Other, no build command), site path `/crossyroad`. Not created yet (needs Guy to sign in). Do not push until Guy says.
- Windows, PowerShell. Node not installed; Python is. Local server: `python -m http.server 3003` (also in `.claude/launch.json` as `crossy-road`).
- Git identity is local config `guy3r3z` / `guy3r3z＠users.noreply.github.com`.

## Shared site rules (match Petri Planet / Dungeon Runner / Cube Party)
- Font **Press Start 2P** everywhere, one weight.
- Settings are written by the site menu into localStorage; the game only reads them at load: `pp-theme` (absent = system, else light|dark), `pp-ratio` (absent = auto, else 16:9|9:16|6:5), `pp-pixel` ('0' = pixel filter off), `pp-pixsize` (1-10), `gz-halloween` ('0' = off).
- Halloween theme automatically Oct 20-31 (local date); `?halloween=1|0` forces.
- Site login `fetch('/api/auth',{credentials:'same-origin'})` works only on the deployed site; fail quietly. Leaderboards `POST /api/scores` and cloud saves `/api/save` need the site chat to add a board / game id first. Ask Guy before using any of these.
- When live, message the site/menu chat to add the menu tile (needs a pixel icon) and the `/crossyroad` rewrite.
