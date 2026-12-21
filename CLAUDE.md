# Porridge Adventures

A pixel-art, Zelda-style action RPG about Porridge, a real white fluffy dog (she/her), made for close friends.
Story theme: found family, "your family is where the people who love you are". The friends in the forest are
manifestations of real friends. The antagonist is the Wild Spirit (the forest itself). The game ends with
Porridge waking on her dog bed in the living room with her two dads.

## Where it lives
- GitHub: https://github.com/heitorcmoura/porridge_adventures (branch `main` is the master copy).
- Work happens from the Claude desktop app and Claude on the owner's phone. Commit finished changes to `main`;
  if a session works on another branch, merge it into `main` when the owner is happy.
- GitHub Pages serves `main`, so pushing to `main` updates the playable link.

## Files
- `index.html` - the entire game: one HTML file with one big script. All art, maps, characters, sound
  effects and dialogue are drawn or synthesized in code. There are no image files.
- `music/` - background music (MP3). `music/README.txt` lists which file plays where. These are
  placeholder tracks; replace a file with one of the same name to swap it.

## Running it
- Double-clicking `index.html` works, but music will not load from a `file://` page.
- To hear music, serve the folder: `python -m http.server` then open http://localhost:8000
  (or VS Code's Live Server).
- `const DEBUG=true;` boots into the Debug Room, where the Debug menu opens by itself: one clickable dropdown per group
  (`DBG_CATS`: Game, Buffs, Story, then the warps by region). Opening a group closes the others; buff toggles show their state;
  story skips include "Scarecrow fight". Elsewhere the DEBUG button at the top or the ` / M key opens it; Esc closes.
  Set DEBUG to `false` for real play. Press 9 to return to the Debug Room.

## Controls
- Move: arrows / WASD. J = jump (Borji Jump; press again in midair for the double jump once learned).
- K = swipe / talk / confirm. L = bark (Borji Bark once upgraded).
- Touch buttons map to the same keys (.a -> K, .b -> L, .s -> J).

## How the code is organized (search for these names)
- `newMap('id')` creates a map. Each map can define: `solid(x,y)`, `pit(x,y)`, `face(x,y)` + `faceDrop`
  (cliff faces you slide down), `level`, `surface`, `spawn`, `paths`, `exits`, `focus` (camera),
  `back` (drawn behind the world), `post` (drawn over it), `update`, `talk`, `onEnter`, `name`.
  Maps can have their own size (`W`/`H`); `useMap()` sets `WORLD_W`/`WORLD_H`.
- Map ids: forest (start, "Whispering Wood"), river, cave (Gigi's Hollow), cave2, climb, cliff (Greg,
  Waterfall Ledge), bluffs, crag, oak (Lone Oak, Bryn the owl), frost, hearth, ice (Icefloe River), den
  (Keem's Treehouse), rivers (Snapjaw Shallows), outcrop (The Lookout), arena (Frozen Hollow, Loki boss),
  wild (Wild Cliffs, double-jump climb), ridge (Sundown Ridge, sunset into memory), meadows (Astral Islands; the id stays `meadows` so saves keep working), wander (The Wandering Isles), debug.
- Scenes / dialogue: `startScene([...steps])`. A step can have `say`, `who` (speaker; omit for Porridge),
  `f` (function to run), `w` (wait seconds), `lock` (can't be skipped).
- Sound effects: `sfx('name')` - a synthesizer switch statement (`case 'bark'` etc.).
- Dialogue blips: each letter that types out plays a blip in the speaker's voice (`VOICES`, `voiceOf(who)`, `blip(V)` near `updateIntro`):
  Porridge, Gigi (sleepy), Greg, Bryn (gentle), Keem, Loki, the Wild Spirit (deep, echoing), the dads, and a default. Tune a voice by editing its entry (`v` is its volume). Music dips to 60% while a line is on screen (`duck` in `musicUpdate`).
- Music: `MUSIC` and `MAP_MUSIC` near "==== music ====". `musicTargets()` decides which track plays.
- Saving: `saveGame()` / `loadGame()` (localStorage, autosaves on map change and every 8 s).
  A title screen (Continue / New Game) appears only when a save exists and DEBUG is off.
- Sprites: `sprite(g,x,y,flip,outline,fn(R,E),tint)`; always use whole-number coordinates or pixels blur.
- Loki boss: `class LokiBoss`, `arMemory()` (the dads' memory scene), `arWin()` and `brynScene()`.
- Sundown Ridge: `rgK()` is progress west (0 day .. 1 end). Phases: sunset (`K_SET`), dissolve,
  aurora + crystal bridge (`RG_XB`..`RG_XE`), memories in the sky (`MEM_ART`, `rgMemories`), then the
  illusion ends into a natural night (`K_RET`). The west end leads to the Astral Islands. Near each end of the bridge
  the clifftop narrows smoothly to the bridge's width (`rgTap`, `RG_TAPER`, `rgLandS`; the untapered rim is `rgRim0`).
- Critters: the Wild Cliffs and Sundown Ridge have rabbits, birds, butterflies, hedgehogs (and squirrels on the cliffs) for life; the Hearth Tree has extra acorns.
- Wild Spirit, first appearance: just past the west end of the crystal bridge, at night, he materializes close behind the cliff edge near Porridge (`WS_X`, `WS_GY`)
  (`rgSpirit`; his look, a spined wolf-beast face on, no mouth, a dark jawline, a wreath of leaves around his neck, fading below the waist, is
  `spirit` inside `wsPaint`; breathing idle) and speaks (`RG_SPIRIT_TALK`, `rgSpiritScene`). `RG.spiritMet`
  is saved; at the end of the scene he scatters into a flock of birds (`wsBurst`, `WS_BIRDS`) and the "Journey" track
  starts (`RG.journey`, saved; `music/journey.mp3`). His speech box sits beside him (`WS.sky` in `drawDialogue`).

- Astral Islands (`MM`): islands of meadow with four abandoned farmsteads, each different (`makeFarmhouse(v)`: 0 farmhouse, 1 barn, 2 stone cottage, 3 leaning house + silo; `MM_HOUSES`) joined by crystal floors
  over a night sky (`MMI` islands, `MMP` paths, `mmG` 0 sky / 1 grass / 2 crystal). Night tint is in `MM.post`.
  The crystal walkways have jagged, shard-like edges (`mmJag`: the width along each side jumps every 7 px, precomputed in `MJ_D`/`MJ_W`; the plaza is the
  polygon `MM_PLAZA`), are painted as faceted shards (`mmFacet`, seeds every `MM_FS` px), and glow and shimmer in `MM.post` (the mask `MM_CMASK`,
  sweeping bands drawn through `MM_SHIM`, twinkling glints `MM_GLINT`). Each island hangs over a deep, layered rock underside with roots and glowing
  crystal tips; the grass has glowing starbloom flowers (`MM_BLOOM`) and mossy stones. The farmhouses are extruded into 3D in `makeFarmhouse`
  (roof top and a shaded right side; `fw` is the front's width, used for collisions).
  Music: Journey. Enemy: `class MoonCrow` (sunglasses; looks up, gathers moonlight, aims, fires a beam; 3 hp; one at `MM_CROW`) and `class BoxBobcat` (boxing gloves; bounces, hops in zig-zag inside `BOB_AGGRO`, winds up crouched with a "!", then lunges with a jab and always a follow-up cross (`ext()` is arm reach); one at `MM_BOB`). Both show the usual red health pips above them once hurt; the bobcat has 4 hp.
  The map extends north (`MM_NY`): the first islands sit at the south, and walkways lead up to a farmstead island and two more islands beyond it.
  The middle of the farmstead island has a pond (`MM_POND`, grid value 7, solid water with lily pads, reeds and a moving moon reflection in `MM.post`)
  ringed by trees on its far side. `MM.jumpBlock` stops a leap passing through a farmhouse (`mmTall`) or a closed arena gate.
  Engine notes for Borji Jump (all maps): `bjAim` applies `M.jumpBlock` to the leap and to midair steering, and aims a leap that would land just off solid
  ground at the spot it settles on. In the last half of any leap, steering eases toward where she will really land; steering clamps use `kMax`
  (smooth, by halving); the midair wall test ignores the solid margin beside a cliff face and stops steering at colliders. Optional map hooks:
  `M.aimFix`, `M.leapThru`, `M.faceDrop`.
  The farmhouses have add-ons drawn in the margins of `makeFarmhouse` (lean-to and woodpile, weathervane and cart wheel, well, outhouse and silo ladder).
  An aurora ripples through the sky below the islands (`MM_AUR`, in `MM.back`). A second bobcat guards the north-west island (`MM_BOB2`);
  two more crows and two more bobcats sit on emptier islands (pushed after `MM_SC` in `MM.enemies`). The four farmhouses (`MM_HOUSES`) sit clear of the paths.
  Farmstead arena: stepping into the middle of the farmstead island (`MMA.inArena`) raises crystal gates on every walkway (`MMA.gates`, found from `MMP`;
  `mmGateHit` makes them solid; Porridge is eased out of one if she is knocked into it) and wakes the mini-boss `class Scarecrow` (`MM_SC`, 10 hp, pips only):
  a pumpkin-headed scarecrow that pogo-hops toward her, then rotates spin attack (ends dizzy, the time to hit him), tossing burning straw at ringed spots,
  and burrowing to pop up under her. The burning straw has flickering flames, glowing embers (`this.embers`) and small fires where it lands (`this.fires`),
  all drawn in his `glow()`. Beating him sets `MM.arenaDone` (saved), shatters the gates and drops treats.

- The Wandering Isles (`WI`, map id `wander`): north of the Astral Islands (the north-west island's track runs off the top, `MM.exits`). Grid `wiG`:
  0 sky, 1 grass, 2 crystal, 3 ghost crystal, 4 hidden bridge, 7 star pool. Three puzzles, south to north:
  - Singing walkway (`WI_GP`): faint ghost crystal that is a pit until lit. A bark near it (`WI.onBark`; the engine calls `M.onBark()` on every bark)
    lights a patch (`WI.lights`, radius `WI_LR`, `WI_LIT` seconds, blinking at the end); the lit look is `WI_GLIT`, shown through the faint ground in `WI.back`.
    If the light runs out under her she falls and wakes at `WI.safe`. First visit shows a hint scene (`WI_HINT`).
  - Loop island: each way off it (west, east, north) ends in mist (`wiMist`). The right way at each step is marked by something from home
    (`WI_SEQ` / `WI_HOME`: sock, tennis ball, rubber duck, leash), the wrong ways by wild lures (`WI_LURE`: a rabbit that bounds off, a feather,
    mushrooms, a pinecone); all drawn by `class WiSlot`. A right turn lights a lantern (`WI_LANT`) and brings her back to the start a step on;
    a wrong one sends her back to step 0 (`wiChoose`). The last step is north, which clears the mist (`WI.mazeDone`, saved).
    Home's scent drifts down the right way, strongly for a few seconds after a bark (`WI.sniff`). The Wild Spirit speaks unseen (`who:'wsvoice'`)
    after the first and third loops (`WI_LOOP1`, `WI_LOOP3`).
  - Star stones (`WI_ST`): six stones round a star pool that shows their constellation, the next star twinkling. Stepping on them in order
    (`wiStep`) draws the dads' house in the sky north of the island with its window lit (`WI_STARS` scene; the camera looks up via `WI.look`),
    then a crystal bridge grows north through the window (`WI.starsDone`, saved; ground `WI_GA` without it, `WI_GB` with it). The bridge ends in mist for now (`WI_END`).

## Still to build
- The way on from the Wandering Isles' bridge (it ends in mist at the top of the map) to the final fight.
  The Astral Islands and the Wandering Isles lead up to the Meadows of Memory, where Bryn says Porridge must face the Wild Spirit (keep Bryn's line saying "Meadows of Memory").
- Wild Spirit final boss: huge sprite filling much of the screen, platforms around it; Porridge can only
  hurt the head while powered up by random beef-liver pickups. Before the fight, the forest friends (Bryn,
  Gigi, Greg, Keem, Loki) rally behind her.
- The Wandering Isles' dialogue is placeholder (`WI_HINT`, `WI_LOOP1`, `WI_LOOP3`, `WI_STARS`, `WI_END`).
- Ending: Porridge wakes on her dog bed in the living room with her two dads.
- Optional upgrades: charged bark, stronger swipe.
- Before sharing: set DEBUG to false, then make a minified version.

## Conventions
- Keep everything in `index.html` (single self-contained page).
- Keep the pixel-art look: no anti-aliasing, whole-pixel positions.
- Placeholder dialogue is written as `[Name: placeholder ...]`; the owner writes the real lines.
