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
- `const DEBUG=true;` boots into the Debug Room. Its pads are grouped in labelled rows (`DBG_CATS`: Game, Buffs, Story,
  then the warps by region). The same actions are in a pop-up Debug menu (DEBUG button at the top, or the ` / M key;
  Esc closes): a warp drop-down, buff toggles that show their state, and story skips (incl. "Scarecrow fight").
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
  wild (Wild Cliffs, double-jump climb), ridge (Sundown Ridge, sunset into memory), meadows (Astral Islands; the id stays `meadows` so saves keep working), debug.
- Scenes / dialogue: `startScene([...steps])`. A step can have `say`, `who` (speaker; omit for Porridge),
  `f` (function to run), `w` (wait seconds), `lock` (can't be skipped).
- Sound effects: `sfx('name')` - a synthesizer switch statement (`case 'bark'` etc.).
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
  (roof top and a shaded right side; `fw` is the front's width, used for collisions), and the farm buildings get moonlight shading and an eastward shadow.
  Music: Journey. Enemy: `class MoonCrow` (sunglasses; looks up, gathers moonlight, aims, fires a beam; 3 hp; one at `MM_CROW`) and `class BoxBobcat` (boxing gloves; bounces, hops in zig-zag inside `BOB_AGGRO`, winds up crouched with a "!", then lunges with a jab and always a follow-up cross (`ext()` is arm reach); one at `MM_BOB`). Both show the usual red health pips above them once hurt; the bobcat has 4 hp.
  The map extends north (`MM_NY`): the first islands sit at the south, and walkways lead up to a farmstead island and two more islands beyond it.
  On the farmstead island, buildings have raised decks that Porridge can Borji Jump up to and between (`MM_ST`: granary, barn loft, shed roof, lookout tower, and a balcony on the north-east island).
  The buildings are staggered, not in a row. Each has a deck (grid value 3), a front wall facing south (4, `MM.face`; landing on it slides her down via `MM.faceDrop`),
  low side walls or a railing (5) and what's left of a back wall (6, its ragged top is `mmWallTop`); `mmPaintST` paints them. Treats and crates sit on top.
  `MM.jumpBlock` keeps leaps honest: a jump can't pass through a farmhouse (`mmTall`), a closed arena gate, or another building's rim or back wall;
  a leap that starts or ends on a deck may cross that deck's own rim from any side (`MM.leapThru` lets midair steering sail over low rims and back walls),
  and a leap aimed at a rim or back wall lands on the nearest bit of deck (`MM.aimFix`). The engine's `bjAim` applies `M.jumpBlock` to the leap and to midair steering, and aims a leap that would land just
  off solid ground at the spot it settles on (no snap on landing). `MM.aimFix` turns a leap that would hit a building's front wall into a landing:
  going up, onto the roof if she nearly made it (else on the ground in front); going down, straight onto the ground (no slide).
  In the last half of any leap, steering eases toward where she will really land; steering clamps use `kMax` (smooth, by halving),
  and the midair wall test ignores the solid margin beside a face, which used to make her stall mid-jump near buildings. It does stop steering at colliders
  (houses, trees), so she no longer lands inside one and gets shoved out.
  The farmhouses have add-ons drawn in the margins of `makeFarmhouse` (lean-to and woodpile, weathervane and cart wheel, well, outhouse and silo ladder).
  An aurora ripples through the sky below the islands (`MM_AUR`, in `MM.back`). A second bobcat guards the north-west island (`MM_BOB2`);
  two more crows and two more bobcats sit on emptier islands (pushed after `MM_SC` in `MM.enemies`). The four farmhouses (`MM_HOUSES`) sit clear of the paths.
  Farmstead arena: stepping into the middle of the farmstead island (`MMA.inArena`) raises crystal gates on every walkway (`MMA.gates`, found from `MMP`;
  `mmGateHit` makes them solid; Porridge is eased out of one if she is knocked into it) and wakes the mini-boss `class Scarecrow` (`MM_SC`, 10 hp, pips only):
  a pumpkin-headed scarecrow that pogo-hops toward her, then rotates spin attack (ends dizzy, the time to hit him), tossing burning straw at ringed spots,
  and burrowing to pop up under her. Beating him sets `MM.arenaDone` (saved), shatters the gates and drops treats.

## Still to build
- The rest of the Astral Islands: more of the north (the north-west island's track at the top is the way on) and the way to the final fight.
  The Astral Islands lead up to the Meadows of Memory, where Bryn says Porridge must face the Wild Spirit (keep Bryn's line saying "Meadows of Memory").
- Wild Spirit final boss: huge sprite filling much of the screen, platforms around it; Porridge can only
  hurt the head while powered up by random beef-liver pickups. Before the fight, the forest friends (Bryn,
  Gigi, Greg, Keem, Loki) rally behind her.
- Ending: Porridge wakes on her dog bed in the living room with her two dads.
- Optional upgrades: charged bark, stronger swipe.
- Before sharing: set DEBUG to false, then make a minified version.

## Conventions
- Keep everything in `index.html` (single self-contained page).
- Keep the pixel-art look: no anti-aliasing, whole-pixel positions.
- Placeholder dialogue is written as `[Name: placeholder ...]`; the owner writes the real lines.
