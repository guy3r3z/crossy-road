# Crossy Road?

A game for guyerez.org, exact title **"Crossy Road?"** (with the question mark). Built by Guy. Design not decided yet: ask Guy before building anything big. Pixel-art look, works at phone and desktop widths and on touch.

## Hosting and structure
- A single static file **`index.html`** (HTML, CSS, JS inline). No framework, bundler, package.json or build step. Use relative asset paths: the game is served under the `/crossyroad/` prefix through a rewrite in the site repo (Petri Planet `vercel.json`, owned by the site/menu chat).
- Repo slug `crossy-road`: GitHub `guy3r3z/crossy-road`, Vercel project `crossy-road` (preset Other, no build command), site path `/crossyroad`. Not created yet (needs Guy to sign in). Do not push until Guy says.
- Windows, PowerShell. Node not installed; Python is. Local server: `python -m http.server 3003` (3000 Petri Planet, 3001 Dungeon Runner, 3002 Cube Party probably).
- Git identity is local config `guy3r3z` / `guy3r3z＠users.noreply.github.com`.

## Shared site rules (match Petri Planet / Dungeon Runner / Cube Party)
- Font **Press Start 2P** everywhere, one weight.
- Settings are written by the site menu into localStorage; the game only reads them at load: `pp-theme` (absent = system, else light|dark), `pp-ratio` (absent = auto, else 16:9|9:16|6:5), `pp-pixel` ('0' = pixel filter off), `pp-pixsize` (1-10), `gz-halloween` ('0' = off).
- Halloween theme automatically Oct 20-31 (local date); `?halloween=1|0` forces.
- Site login `fetch('/api/auth',{credentials:'same-origin'})` works only on the deployed site; fail quietly. Leaderboards `POST /api/scores` and cloud saves `/api/save` need the site chat to add a board / game id first. Ask Guy before using any of these.
- When live, message the site/menu chat to add the menu tile (needs a pixel icon) and the `/crossyroad` rewrite.

## Design (decided by Guy, first version)
- **3D voxel Crossy Road clone** with three.js r128 (cdnjs). Camera is Roblox-style (Guy asked for exactly that): hold the RIGHT mouse button and drag to orbit the chicken (cursor hidden via pointer lock only while dragging, `CAM_SENS`), mouse wheel zooms, moving the mouse without the button does nothing. WASD / arrows hop relative to the camera (view snapped to quarter turns); W = away from the camera. Touch: tap = forward, swipe = turn/back, camera fixed. Space = forward / retry. Twist (the "?") not decided yet.
- Endless lanes generated ahead (`makeLane`, `ensureLanes`, `pruneLanes`): grass with trees, road with cars/trucks, river with logs (ride them, water = death), rail with a warning light then a train. No eagle (Guy removed it); standing still is safe. Score = furthest row, best in `localStorage cr-best`.
- Rendering at low res scaled up pixelated (`fit`, `pp-pixsize` / `pp-pixel` / `pp-ratio` respected), dark/light/Halloween palettes. `?debug` exposes `window.__cr`.
- Not done yet: leaderboard, cloud save, coins, characters, music.
- Sound: only tiny reactions to what the player does (hop, bump into a tree, landing on a log, death). Guy did NOT want sounds that play for no reason (train warning beeps and rumble were removed). Mouse look while locked is direct 1:1 (no smoothing, 0.0025 rad per pixel).

## SUPER MODE (secret, type S U P E R on the keyboard; typing it again turns it off)
- Chicken looks exactly like the normal one (same size), but glows (point light + soft emissive) and in `bodyG` leans forward while running with the head (`headG`) kept upright and the wings swept back. Hold WASD/arrows to run smoothly (continuous `P.rz`/`P.x`, `SUPER_SPEED` 9.5, `superMove`), camera-relative (view axis assist within 0.45 rad). Swims in rivers (slower, half sunk), rides logs when standing on one. Cars and trains still kill. Touch devices can't activate it.
- **E punches** (`punch`/`punchHit`): trees in front (up to 2.1 away) are knocked over in the facing axis (`knock`, `updateFalling`, 0.55 s fall, ~2.4 long). On landing (`treeLand`) any car under the trunk is destroyed (`destroyCar`: wreck, smoke, gone after 14 s).
- **Traffic** (`updateRoad`): each car brakes for a slower/stopped car or wreck ahead (cars in a lane are sorted along the travel direction); a car that comes to a stop has a 3% chance (once per stop) to crash into the car in front: both become wrecks. Stopped cars are not lethal, only cars faster than v>1.
- Dying ends SUPER mode (`die` calls `toggleSuper(true)`); type SUPER again to get it back. Held keys are cleared on blur/visibilitychange so a run can't get stuck.
- **Space jumps** in SUPER mode (`jump`, `P.jy`/`P.vy`, 11.5 up, g 27.5, apex ~2.4, air time ~0.83 s): cars are harmless while `P.jy`>1.0, trains >1.3, trees don't block above 1.2 (landing inside a tree pushes you out). Can jump out of water. Space no longer runs forward in super mode.
- **Fallen trees are obstacles**: a tree that lands across a road or river lane registers `L.obst` (x range, `FALLEN_LIFE` = 720 s = 12 minutes) and stays visible that long (then shrinks away; also gone when its lane is pruned far behind you). Cars (`updateRoad`) and logs (`updateRiver`) brake and queue behind it like behind a stopped car (`obstGap`); only cars can crash into each other (3%), never into a tree. Logs now have `v` and queue too.

## Lighting (realistic)
- Linear colour workflow: `renderer.outputEncoding=sRGB`, ACES filmic tone mapping, every colour goes through `C(hex)` (sRGB to linear) including Basic materials, fog and lights. Materials are `MeshStandardMaterial` (`M(color,roughness,metalness)`; water/glass/rails/cars are glossy), headlights/signal use unlit Basic.
- Sun (`sun`, offset `SUNOFF`) casts soft 2048 PCF shadows over +-18 units and follows the chicken, snapped to shadow texels; a cool fill light; hemisphere light; image-based ambient + reflections from a generated sky (`scene.environment`, PMREM, with a sun blob) so water and cars reflect the sky. Gradient sky background and fog share `PAL.hor`. `PAL` has day / night (dark theme, moonlight) / Halloween palettes. Endless meadow `ground` plane under the lanes. CSS vignette `#vig`. The old blob shadow is invisible now.
- Perf notes: 3.6k+ small meshes are shadow-casting; if it gets slow lower the shadow map size or the tree range (`for x=-30..30` in `makeLane`).

## Cinematic lighting + water (supersedes the simple lighting above)
- **HDR pipeline** (`FX`, needs WebGL2 and the jsdelivr three@0.128.0 `examples/js` scripts: CopyShader, LuminosityHighPass, EffectComposer, RenderPass, ShaderPass, UnrealBloomPass; falls back to plain ACES renderer output if missing or with `?nofx`): scene renders to a half-float target, then god-rays pass (radial blur of the bright SKY only; the dome writes alpha 0, geometry alpha 1, so objects occlude rays), bloom, and a grade pass (ACES, teal shadows / warm highlights, saturation, contrast, light vignette, sRGB (no grain or colour fringing: it looked like a CRT)). `render()` is called from `frame`.
- **Time of day** (`updateSky`): sun elevation `s` and azimuth `phi`; light-theme visitors get a slow sunrise<->sunset swing (`PERIOD` 300 s, starts in golden hour), dark theme = fixed moonlit night, Halloween = fixed orange dusk, `?tod=0..1` freezes a time (0.25 noon, 0.5 sunset .. 0.75 midnight). Everything derives from `s`: sky colours, fog, sun colour/intensity, moon, hemisphere/fill, exposure, headlight pools (`glowMat`), god-ray strength.
- **Sky dome** (`SKYF` shader, follows the camera): gradient, sun glow + disc (HDR for bloom), moon, stars, fbm clouds lit by the sun. The same material renders `envScene` into a PMREM environment map (`regenEnv`, refreshed when the sun moves) so every Standard material gets matching ambient light and reflections. NaN gotcha: never call `smoothstep` with edge0 > edge1 in GLSL, it blacks the whole HDR/bloom chain.
- **Water** (`makeWater`): MeshStandardMaterial patched with `onBeforeCompile`: 5 analytic travelling waves + ripple noise perturb the normal in world space (`waterN`), caustic brightening, very low roughness so sun glints and sky reflections (fresnel via PBR) shine and bloom; foam rings under logs (`foamMat`). Cars have bright HDR headlights/taillights and a light pool on the road at dusk/night.
- Render scale is a WHOLE number of device pixels per rendered pixel (`ds` in `fit`), otherwise the pixelated upscale is uneven and looks like a CRT.
