# SLEEPER: Update notes

Every version of SLEEPER, newest first. The desktop game updates itself when you launch it, and the browser version updates when the site does.

**Play:** [in your browser](https://lysitt.github.io/sleeper-updates/) · [downloads (Mac / Windows)](https://github.com/Lysitt/sleeper-updates/tree/main/full)

---

## v0.5.1 (2026-12-01): Your saves are safe
- **Automatic save backups:** the game keeps your last 12 saves (one per in-game day, plus one every 10 minutes of play).
- **Saves & backups** on the main menu: see every backup (day, car, money, rep) and restore any of them. Restoring backs up your current save first, so it's always undoable.
- **Crash-proof saving:** the game writes and checks a temporary file before replacing your save, so a crash or power cut mid-save can't wipe it. A damaged save is recovered from the newest backup automatically.
- **New Game asks first** if you already have a save, and backs the old one up before replacing it.

## v0.5.0 (2026-12-01): Racing
- **Races tab in the garage:** real AI opponents with their own builds, entry fees, purses and rep. Bigger races unlock as your rep grows.
- **Drag racing:** a quarter mile on the old airfield strip with a real start tree. Leave on the green; jump it and you red-light. You get a timeslip with reaction time, 60 ft, ET and trap speed.
- **Roll racing:** cruise side by side at 40 mph, floor it at the line, half mile.
- **Touge:** 1v1 down the new **Kurotani Pass** mountain road.
- **Time trial:** run the pass alone against a target time.
- **Five rivals:** Tanner (stock Corsa), Marcus (KZ-GE Corsa), Dee (VTS Overture), Kaito (Red Top Overture, touge specialist) and Rook (K-swap Overture).
- **Physics fix:** cars were getting twice their real engine force. Acceleration is now realistic (a stock Corsa runs about 18 s in the quarter mile). The night-run rival time still fits.

## v0.4.2 (2026-11-30)
- Update links moved to the renamed GitHub account (**Lysitt**). Installed games switch over automatically.
- Build output is no longer scanned by the editor (fixes stray files in the browser build).

## v0.4.1 (2026-11-30): Browser version
- **Play SLEEPER in your browser:** https://lysitt.github.io/sleeper-updates/ (solo play; saves stay in your browser).
- Fixed symbols (arrows, checkmarks, boxes) that showed as empty squares.
- Graphics default to Medium in the browser. The Online tab explains that online play needs the downloaded game.

## v0.4.0 (2026-11-30): Auto-updates
- **The game now updates itself:** on launch it checks GitHub, downloads the new version (about 2 MB), verifies it and restarts. No reinstalling.
- If an update ever needs a full reinstall, the game shows a download link instead.
- Safety: a broken download is rejected, and an update that won't start falls back to your installed version.

## v0.3.1 (2026-11-30): Pause menu & settings
- **Esc** opens a pause menu: Resume, Settings, Back to garage. Online, your car holds its brakes instead of pausing everyone.
- **Settings** (also on the main menu): master and engine volume, graphics Low/Medium/High (Low helps older computers), fullscreen, VSync, mph or km/h, FPS counter.

## v0.3.0 (2026-11-30): Multiplayer & burnouts
- **Online multiplayer:** one player hosts, friends join by IP, and **Mac and Windows play together**. You see each other's real builds, paint, engine sound and burnout smoke. The host presses **T** to start a race with a countdown and a shared results board.
- **Burnouts:** hold Space + W (FWD) or S + W (RWD) from a stop. Stock cars just bog; you need more power or slicker tires. Tire smoke, squeal and limiter bounce, plus rep for a good one at the meet.
- New part: **bald junkyard tires** (terrible grip, great burnouts).
- Tires now squeal when you slide.

## v0.2.0 (2026-11-30): Second car, paint & wraps
- **Pick your starting car:** the 1998 Kanto Corsa (sedan) or the new **1993 Hoshi Overture** (sport coupe).
- Overture swap path: HR22-S → HR23 → **HR22-V with VTS** → Red Top → **KR20 K-swap**. Four-wheel steering (with a delete kit), H-series oil burning, LSD gearboxes.
- **Paint shop:** respray or wrap. Gloss, metallic, pearl, satin, matte, chrome; racing stripes, two-tone, side stripe, sponsor liveries. Loud looks hurt your sleeper bonus but sell photos.
- Fixed a crash when closing the custom color picker.

## v0.1.2 (2026-11-30): Mac & Windows builds
- macOS version (Apple Silicon + Intel) alongside Windows.
- Trackpad support in photo mode (two-finger scroll and pinch to zoom).

## v0.1.1 (2026-11-30): Real car model
- The box car is replaced by a modeled sedan: proper body, glass, lights, trim, door seams, and real wheels that change with the parts you buy.
- Fixed the car glitching out when leaving photo mode.

## v0.1.0 (2026-11-30): First playable
- Garage, diagnostics with real-style trouble codes, parts shop with strict fitment, DIY or shop installs.
- Corsa swap path: KZ-FE → **KZ-GE with Lift** (cam switch at 6,200 rpm), ECU/harness/trans/pedal-box integration, rod bearing wear.
- Night back road with a rival time, procedural engine sound, tach with a LIFT light.
- Photo mode with a real exposure triangle; sponsors; win by replacing your job income.
