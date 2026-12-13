# SLEEPER: Update notes

Every version of SLEEPER, newest first. The desktop game updates itself when you launch it, and the browser version updates when the site does.

**Play:** [in your browser](https://lysitt.github.io/sleeper-updates/) · [downloads (Mac / Windows)](https://github.com/Lysitt/sleeper-updates/releases/latest)

---

## v0.12.0 (2026-12-12): Walk around your garage
- **Your garage is a real place now.** Load your save and you're standing in it, first person, with your own car parked in the bay exactly as you built it. WASD to walk, mouse to look, E to use things, Ctrl to crouch.
  - **Sofa:** sleep, save, or quit your job once the car pays enough.
  - **Laptop:** cars for sale, parts stores, photos, sponsors, online and money.
  - **Garage door:** go to work, head out for the night, race, deliver or book the dyno. The button beside it opens the door so you can walk out to the driveway.
  - **Your car:** check it, service it, fit parts, set up the suspension and paint it, with the paint preview on the real car.
  - **Lift:** raise the car and crouch underneath for a proper look.
  - Prefer the old menus? Settings > Classic garage.
- **One car inside, one on the driveway.** You can drive either one, but you can only work on the car that's inside. Swap them whenever you like. The bigger unit has three bays inside.
- **New night look.** Wet asphalt with puddles that catch the lights, sodium street lamps along the back road and the pass, haze in the headlight beams, and a properly lit meet lot and drag strip. The Graphics setting controls the expensive effects. The browser version gets the wet road and the lamps, without the haze and reflections.
- **Every car reworked.** The fenders cover the tires now, the black slivers around the arches are gone, and the stock exhaust, mud flaps and door mirrors are redone. The rear-view mirror and dashcam are mounted to the windshield instead of floating.
- **Real undercarriages.** Stamped floor pans, frame rails, brake lines, oil pan and filter, catalytic converter, resonator, strapped fuel tank and spare wheel well, with a driveshaft and diff on the Kestrel.
- **New music** in the menu, in the garage and during races.
- **Balance:**
  - One outing a night: a night run, a race or a delivery. Online sessions don't count.
  - Each race can be run once a night, and race winnings count toward independence after the entry fee.
  - Two paid photos a night, and they pay more as your reputation grows. Photo rep only comes from shots that sell.
  - The sleeper bonus compares your car to its own stock power, so a cheap car built up beats a quick car built a little.
  - The top rivals run turbos now.
- **Fixes:** tier-locked parts can't sneak in on a car from the market, winning a race no longer blocks the night run's rival pot, and the day's car listings stay put when you're promoted.

## v0.11.0 (2026-12-06): Turbos, superchargers, ITBs, launch tuning and a full sound pass
- **The game has sound now, not just engines.** Night ambience on every road (crickets and wind on the back road, owls and gusts up the pass, floodlight buzz at the strip), a chatting crowd at the meet that cheers your revs and burnouts, gravel crunch when you run wide, crash and bump sounds, the starter when you set off, the blow-off valve, belt snaps and blown engines. In the garage: room tone and lo-fi music, air tools and ratchets when parts go on, the cash register, spray guns and wrap squeegees, a camera shutter in photo mode. Race countdown beeps, win/lose stingers and a fanfare when you move up a rep tier. The menu has its own night-drive track.
- **New engine sound.** Every car's engine was rebuilt from scratch: four cylinders firing with the uneven lope of a real I4, exhaust pipe resonance, muffler body, flow rasp, intake roar and valvetrain tick, recorded at ten rpm points on and off throttle, low and high cam. The stock exhaust hums, the resonated cat-back is clean and sings up top, the straight pipe roars and crackles on overrun. Idle is a smooth, quiet burble instead of a sputter. Turbo whistle, blower whine, blow-off, pops, ITB howl and tire squeal still ride on top.
- **Less lag.** Engines used to be calculated sample by sample in script for every car on the road and in the meet lot; now they're mixed by the engine's native audio code.
- **Dyno pulls sound like dyno pulls:** you hear your own engine (turbo, blower or ITBs included) idle, sweep to the limiter, lift and coast down. Pulling again cuts the last pull off.
- **A proper mix.** Every sound is levelled to the same loudness and mixed under the engine, with a limiter so nothing can ever blast. The meet crowd only cheers for you (your check-in and burnouts), at most every 12 seconds; the other cars' revs just turn heads.
- **New volume sliders** in Settings: Music, Ambience and Effects, next to Master and Engine.
- **Turbo and supercharger kits for every engine, swaps included.** Every engine family gets four kits (Shop, "forced"): KZ-FE, the KZ-GE swap, the H-series (HR22-S through the Red Top), the KR20 K-swap, AG16, the RS20 swap and TD18/TD18R. The kits are a small **Hayate HT-25 street turbo** (7 psi, spools early, up to 15 psi), a **Hayate HT-40 big turbo** (9 psi, laggy down low, up to 24 psi), an **Ironlung roots blower** (boost right off idle, that whine) and a **Cyclone centrifugal blower** (boost climbs with rpm). Kits come with the intercooler, blow-off valve and fuel system. Turbos really lag: boost builds over time and dumps through the blow-off valve when you lift. A boost gauge shows up on the tach.
- **ITBs for every engine, swaps included.** Kurogane 45 mm individual throttle bodies: sharper throttle, more power up top and an intake howl. They want a standalone ECU (half the gain on the factory one) and can't run with a turbo or supercharger.
- **Boost control.** Fit an electronic boost controller (any ECU) or a standalone ECU and set the boost target in the Dyno tab, up to what the kit makes. Every psi over the spring eats timing margin: pull timing and run it richer or the dyno reports knock. Past what the engine's internals take (about 7-10 psi stock) it wears fast; **forged pistons + rods** add ~12 psi of headroom (they stay with that engine).
- **Launch electronics** (Dyno tab, tuning laptop):
  - **2-step:** hold the brake (or handbrake, or stage at the drags) and floor it. The engine sits on your launch rpm, popping and spitting flames, and builds boost. Let go and it leaves from there.
  - **3-step (flat shift):** upshift a manual without lifting. Quicker shifts and the turbo stays spooled.
  - **Launch control:** traction control off the line, so the tires hook instead of going up in smoke.
  - **Anti-lag:** keeps the turbo lit off-throttle, with bangs and flames. Instant boost out of corners, hard on the engine.
  - A cheap **two-step launch module** gives any car the 2-step and 3-step; launch control and anti-lag need a standalone ECU. The **Linkx standalone now runs every engine in the game**, including the Kestrel and Rally.
- **Steering is heavier and smoother.** Much less lock at speed (about 12° at 45 mph instead of 18°), a slower rack that eases in instead of snapping, and it self-centers when you let go. You have to work a corner now instead of holding a key. Power steering delete is heavier still.
- Kits are made for an engine: swap the engine and a kit for the old one has to come off (the car tells you) before it runs. H-series kits carry over between H-series engines.
- Some wild builds on the market now show up boosted.
- **Your photos are easy to find now.** Every shot is also saved to your **Pictures\SLEEPER** folder (Mac: Pictures/SLEEPER). Photos you took before this update are copied there automatically the first time you launch it. The Inventory tab has a photo gallery (click a shot to open it full size) and an "Open photos folder" button.

## v0.10.0 (2026-12-03): Car meets are here
- **Car meets (phase 4 is done).** Every night on the back road, other people's builds roll into the meet lot: stance cars, track builds, sleepers, show cars, dailies. They park up, blip the throttle now and then, and some head out later. A crowd stands around the lot and cheers revs and burnouts.
- **The crowd rates your car (0-100):** drop, camber, wheels, lip, exhaust, brakes, paint or wrap, power and sleeper cred, minus damage. Roll into the lot to see your rating, then stop at the lit spot to check in. You're ranked against the lot and earn rep (more for a fresh build and for winning the lot). The Day / Night tab previews tonight's meet.
- **Shoot other people's builds.** In photo mode (F), press Tab to switch to a meet car within 40 m. A good shot sells, once per car per night; better builds pay more.
- **Kestrel pop-up headlights.** The Kestrel's lamps now live in pop-up pods that swing up out of the hood when the lights come on. It also gets slim park/turn lamps across the nose and rectangular fog lamps in the bumper, the classic 80s hatch look.
- **Headlights toggle with H** on every car (pop-ups fold away when they're off).
- **Stripped interiors look right.** With the rear seats stripped you now see bare floor and a rear bulkhead instead of a hole into the body.
- **Kestrel and Rally have their clutch pedal.** Both left the factory as manuals, so they come with a clutch pedal and drive out of the box. No pedal box needed (and they no longer get stuck on "Manual transmission but no clutch pedal").
- **No more red glow inside the car.** The taillight glow lit up the cabin; it now only lights the road behind you.

## v0.9.3 (2026-12-03): Every car model rebuilt
- **No more glass roofs or see-through gaps.** Windshield and rear-window glass used to spill onto the roof (the Kestrel's roof was mostly glass). Roofs are solid now and glass only sits where windows are.
- **Real pillars.** A-, B- and C-pillars and the roof edge are part of the body, not paint strips floating on top of the glass (no more stripe across the Corsa's rear window).
- **Clean window edges.** Side glass follows the A-pillar down, with the black panel by the mirror that real cars have. The glass sits slightly inside the body under a proper shoulder line.
- **Smooth lights and grilles.** Headlights, taillights, grilles and intakes have clean curved edges instead of stair-steps, and nothing creeps onto the hood anymore (that's where the odd dots on the hoods came from).
- **Rally is a real hot hatch.** Shorter roof, raked hatch glass, thick rear pillar and a roof spoiler. It no longer looks like a wagon.
- **Details that sit on the car:** continuous door shut lines, mirrors on the doors, wipers on the glass, a black cowl at the base of the windshield, one-piece side moldings and rub strips. Corsa has a taller nose so its headlights fit; Overture's front plate no longer hangs under the bumper.

## v0.9.2 (2026-12-03): Sponsors without the nagging
- **Sponsors are optional bonus money now.** Hit a sponsor's weekly deliverables and they pay on rent day like before. Miss a week and they simply don't pay that week: no strikes, no "one more strike" warnings, and nobody drops you.
- **Full downloads moved to GitHub Releases.** The Mac and Windows installs now live on the [latest release](https://github.com/Lysitt/sleeper-updates/releases/latest) page. The game still updates itself the same way.

## v0.9.1 (2026-12-03): Car shopping, alignment, new wheels
- **Go see cars in person.** On the Market tab, "Go see the cars in person" (or "See it" on a listing) opens a full-screen view of each car for sale. Drag to walk around it, scroll to zoom. Where it sits depends on the seller: beaters at **Rusty's Salvage & Parts** (a junkyard at dusk), dailies in the seller's driveway (an online **Marketplace** ad), built and wild cars on the turntable at **Kansei Motor Gallery** (a dealership). Look it over and buy it right there.
- **Alignment shop** (top of the Suspension tab): free camber and toe readings, and an $80 alignment that straightens out a car that pulls. Even without coilovers the shop can set your toe: Sharp, Factory or Stable.
- **Dyno sessions:** pay $60 once and every pull the rest of that day is free. Tune, pull, tweak, pull again without paying each time.
- **New wheels:** every rim was redesigned (star 5-spoke, split 5-spoke, 6-spoke forged, Y-spoke mesh, 2-piece cross-spoke, turbofan, slotted dish), plus 5 new wheels in the shop.
- **Lowered cars finally look lowered.** Coilovers and lowering springs dropped the car physically but the body didn't move on screen. Now it sits as low as you set it, and slammed cars tuck their tires.
- **Real fender liners:** black plastic liners now curve over each tire instead of a flat grey wall deep in the wheel well.
- **Corsa VE reshaped:** longer cabin, shorter hood and a full-size rear door that wraps around the wheel arch. It looks like an actual 4-door sedan now.

## v0.9.0 (2026-12-02): Suspension and damage
- **New Suspension tab.** With coilovers fitted you can set ride height, spring rate, bump and rebound damping, sway bars, front and rear camber, and front toe. Changes are free and apply on your next drive. Hover any setting to see what it does.
- **Three coilover brands for every car**, each with its own look (spring, collar and top-hat colours) and its own ranges:
  - **Sentra Street:** the all-rounder.
  - **Kaze Track** (Known tier): firm, the most grip, camber plates.
  - **Lowkey Static:** up to 100 mm of drop and 10 degrees of camber. It looks amazing and scrapes everything.
- **Camber you can see:** the tops of the wheels lean in. Around -2.5 degrees is the sweet spot for cornering. Past that you lose braking and launch grip and chew through the inside of your tires.
- **Scraping:** drop it too far and the body hits the road on dips and crests, with sparks, a grinding sound, drag and damage. A front lip sits even lower.
- **Damage:** hard hits dent the front or rear and can knock the alignment out (the car pulls and wears tires). Scraping wears the underbody and can tear your lip clean off. A smashed nose leaks coolant and a torn-up underbody leaks oil. Fix it all in the Maintenance tab: DIY is cheaper but takes time, and alignment is a shop job.
- Stock suspension and lowering springs drive exactly as before.
- **Fix:** the paved meet lot counted as off-road, so cars lost grip and dragged there, and it could cost you the clean-driving bonus. It's proper pavement now.

## v0.8.1 (2026-12-02): Bug-fix pass
- **Deliveries rebalanced:** delivery jobs were paying more than a full shift at the day job, so you could quit your job in a week on pizza runs alone. Pay is now roughly halved: still good side money, but you'll need races and sponsors to go independent.
- **Exhaust no longer drags:** the stock and cat-back exhausts (and the pipe under the car) hung almost to the ground behind the rear bumper. They're tucked up under the car now.
- The test-day line in the activity log now uses your speed setting (km/h or mph) instead of always mph.

## v0.8.0 (2026-12-02): Real progression
- **Own more than one car.** The new **Market** tab shows your garage bays (2 to start; rent the bigger unit for 4) and lets you switch which car is in the work bay, or sell one.
- **Used-car market:** five new listings every morning, from $500 beaters to finished builds. Condition is hidden until you spend an hour looking a car over. Better builds show up as your rep grows; wild builds need Known.
- **Two new cars (market only):**
  - **1989 Akagi Kestrel GT-S** (AK8): a light RWD liftback with a rev-happy 1.6. Swap in the 20-valve AG16-S, or go all the way with the RS20 2.0 (gearbox, ECU and conversion harness).
  - **1996 Ostra Rally 1.8** (OR3): a FWD hot hatch. The swap everyone wants is the TD18-R high-cam engine from the homologation car (cam switch at 6,100, 8,400 rpm), plus the close-ratio LSD gearbox.
- **Job ladder:** Lube tech → Service tech → Mechanic → Shop foreman, each paying more. Promotions come from shifts worked, repairs you did yourself, and (for the top two) your rep. Ask on the Day / Night tab.
- **Delivery runs:** three delivery jobs a night on the back road. Late costs you, and on fragile loads every hit costs you. Delivery pay counts toward quitting your job.
- **Under the car:** wheel wells are proper lined pockets now (no more seeing daylight through them). Every corner has its rotor or drum, caliper, knuckle, control arms, tie rod, sway-bar link and CV axle. The Corsa and Rally use struts, the Overture double wishbones, the Kestrel a RWD driveshaft and rear diff. Plus subframes, oil pan, gearbox, mid-pipe, catalytic converter and fuel tank underneath.
- **New parts:** coilovers for every car (adjustable look, coloured springs and collars) and a **big brake kit** (red 4-piston calipers, slotted rotors, brakes 25% harder, needs 15" wheels).
- **New Corsa front end:** wrap-around headlights with amber corners, slim chrome grille, a proper bumper intake and corner markers.
- **Fix:** you could see the taillights glowing through the side windows. Taillights now sit flush on the body, and the third brake light has a proper housing.

## v0.7.2 (2026-12-02): Better cars, visible parts, dyno tuning
- **Cars look more real:** see-through tinted glass with a full interior behind it (seats, dash, steering wheel, mirror), proper windshield pillars, hood, trunk and bumper shut lines, a cowl panel, fuel door, emblems and a lower grille. The Corsa gets mud flaps.
- **Suspension and brakes you can see:** brake discs and calipers behind the spokes, struts, coil springs and control arms in the wheel wells. They turn with the steering. Lowering springs are red, so you can tell from outside.
- **Mods show on the car:** stock, cat-back (polished tip + resonator) and straight-pipe (burnt slash-cut tip) exhausts each look different; a fitted front lip follows the bumper; the dashcam sits behind the mirror; LED bulbs light whiter; stripping the interior really removes the back seat.
- **Shop pictures:** every part in the shop and inventory has its own picture.
- **Dyno tuning:** buy the **tuning laptop** ($180, Shop tools) and rewrite the ECU's ignition timing and fuel mixture on the Dyno tab. Standalone/socketed ECUs also unlock the cam switch point and rev limiter. Your previous pull stays on the graph, faded, so you can compare. Push timing too far and the engine knocks (less power, and heavy knock damages it); run it lean and it runs hot. Worn engines knock sooner.
- Rims are open behind the spokes now, and chrome/metal parts reflect light instead of looking black.

## v0.7.1 (2026-12-02): Garage makeover
- **New garage look:** darker, cleaner screen with rounded cards, pill-shaped tabs (the open one glows orange), rounded buttons and orange progress bars. Every tab gets it.
- **New top bar:** a bold SLEEPER logo, and your day, time, money, energy, rep tier and pay laid out in separate slots.
- **Car tab redesign:** big car name and paint, stat tiles (power, weight, drive, grip, sleeper bonus), Specs and Condition side by side, the car's description, and a big **Night Run** button right on the Car tab.
- **Car preview** gets the maker name and a FWD/RWD badge.
- **Activity log** is easier to read: timestamps in grey, money earned in green, money spent in red.

## v0.7.0 (2026-12-02): Reputation tiers
- **Five tiers:** Nobody, Local, Known, Respected, Legend. Your tier and progress show on the garage top bar and at the top of the Races tab.
- **Promotion races:** once you have the rep for the next tier, a promotion race opens at the top of the Races tab. Win it to move up: Marcus on the pass (Local), Nash's highway roll (Known), lead/chase with Saya (Respected), and The Ghost (Legend).
- **Three new rivals:** Nash (a full-build Corsa that looks like a rental), Saya (the best driver on the pass) and The Ghost (a primer-grey Overture nobody can identify). New races: Quarter mile vs Nash, Touge vs Saya, Roll race vs The Ghost.
- **Top parts are tier-locked:** the Red Top, the LSD gearbox and the tuned ECU need Known; the remanufactured KZ-GE, the Linkx standalone and the whole K-swap need Respected. Junkyard swaps stay open to everyone.
- **Rivals play by the same rules:** they never bring parts your tier can't buy, and they drive a little sharper as you climb.
- **Races and sponsors unlock by tier** instead of by a raw rep number.
- **Clean driving pays:** finish a run or race with no hits, no resets and no off-roading for bonus rep. Hard hits into walls, rails or cliffs cost a little rep.
- **Meets:** park at the lit meet spot for a few seconds to check in (rep once a night, more if the car's look or build changed since last time).
- Losing a race now costs 1 rep, and bailing mid-race costs 3, but **rep never drops below your tier**, so you can't lose a tier.
- Old saves land straight in the tier your rep has earned.
- **Fix:** in roll races your car coasted during the 40 mph cruise and reached the line about 40 m behind the rival. Roll races start even now.

## v0.6.1 (2026-12-02): Handbrake, neutral, grounded scenery
- **Handbrake feels right:** it now builds up as you hold it instead of locking the rear wheels instantly. A quick tap nudges the tail out without killing your speed; hold it to really slide.
- **Neutral gear:** press **N** (B on a controller) to drop into neutral and coast or rev freely, press N again to go back in gear. Manual shifting now goes R - N - 1 - 2.
- **No more floating scenery:** power poles, trees, rocks and signs now sit on the ground you actually see, even on slopes.

## v0.6.0 (2026-12-02): Hills, dyno, fair rivals
- **Real terrain:** every map now has hills. The back road rolls up and down, **Kurotani Pass climbs about 110 m** with rock walls on one side and cliffs on the other, and the airfield sits in a valley.
- **Guardrails** on drop-offs and around sharp bends (you can hit them), curve warning signs, chevrons on the hairpins.
- **Scenery** (all off the track): mountains on the horizon, distant town lights, farms with barns, silos and yard lights, a power line, boulders on the pass, hangars, a control tower and blue edge lights at the airfield.
- **Maintenance, simplified:** the old puzzle repairs are gone. Your car now has normal upkeep: oil, plugs, air filter, coolant, brake pads, tires, battery, timing belt, clutch and engine. Inspect it, then service each item DIY (time) or at the shop (money). Worn parts cost power, brakes or grip, and the dash warns you. Ignore it long enough and the belt snaps or the engine seizes.
- **Dyno tab:** dyno pulls ($60) draw your power and torque curves. **Test day** ($20) on the strip gives your 0-60, quarter mile and top speed.
- **Power you can see:** a bone-stock car shows its factory hp. Once you modify it, it shows **Unknown hp** until you dyno it.
- **Fair rivals:** rivals build their cars from the same parts you can buy, at a level close to yours. Some nights they're faster, some nights slower, and the results show what they brought.
- **Difficulty** in Settings: Easy, Normal or Hard.
- **Drag staging:** hold Space to stage (you can rev on the line), let go on the green. Let go early and you red-light.
- **Lead/chase touge** against Kaito: two runs, you lead one and chase one, total time wins.
- **No more cutting:** leaving the road to skip a section disqualifies you in races and voids free-roam runs.
- Rivals that crash or get stuck get put back on the road. Races time out after 5 minutes.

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
