# EV: Zenith dev log

What went into the game, newest first: the same posts as the #devlog channel on the
[Discord server](https://discord.gg/2QEsyj9SAu). A build's number counts every change made to the game so
far; a download's is in its details (Get Info on a Mac, Properties on Windows).

## Build 216 · 14 December 2026

Five updates since the last dev log. 0.5.5 came out in between; these aren't in a download yet.

**1 · Two bugs from your reports, fixed** `22855be`
- Jumping into Kiln from Murmur or Spindrift could drop you so close to the Needle that it pulled you in before you could turn. Every ship coming out of hyperspace now turns aside just enough to arrive outside a wormhole's pull. The same is fixed for lanes into Fallow, Haar, Calve and Freshet.
- On some graphics cards a straight line showed through a star's glow. The same flaw was in Candor's glare and a flare star's pulse; all three are fixed.

**2 · Bug reports stay anonymous** `a10bb4c`
- A report sent with F1 no longer includes the name you gave your ship. It still sends your hull, credits and species, your computer's details (which help us find a bug), and the picture, which you can untick before sending.

**3 · Real space photographs** `0053496` `5a16a2f`
- NASA's Roman Space Telescope released its first images on 7 December. Three skies now hang one, softened to its colours and glow so ships stand out against it: the Orion Nebula over Kiln, the Carina Nebula over Lanthorn, and the galaxy cluster Abell 3128 over Fallow.
- Each galaxy's star map has one behind it, softened right down: the Milky Way's core behind the Vesper Spiral, the Large Magellanic Cloud behind the Skerry, the galaxy Fornax A behind the Floe and the Carina Nebula behind the Tarn.
- Plug-ins can hang their own pictures in any sky or behind any map, and choose how soft. NASA's pictures are credited in the game's credits.

**4 · A more realistic black hole** `5a16a2f`
- Undertow's black hole now bends light the way a real one does: a black shadow inside a thin, bright ring, the far side of its disc bent up over the top and under the bottom, the side turning toward you brighter and bluer, and the stars behind bent round it.
- At medium and low graphics it costs no more than before.

**5 · A map of all the galaxies** `5a16a2f`
- Once you know of more than one galaxy, the star map has an All galaxies tab: each galaxy drawn as its kind, in its own colours, joined by the wormholes you've crossed. Click one to open its map.
- Each galaxy's map has a sprinkle of faint background stars, there only for the look: you can't jump to them.

Also: notes, tests and tools.

## Build 198 · 9 December 2026

One update since the last dev log, not in a download yet.

**1 · Small, fast ships can be fought** `3a98824` `28c7de6`
- Light fighters were nearly impossible to hit, and their shots hardly ever missed. Now your bolts and beams hit anywhere within 20 units of a ship's centre, however small it is, so a fighter is as easy to hit as a mid-sized ship, at every zoom.
- Your fixed guns help you onto a ship: when it, or where it's heading, is within 15° of your nose, they fire where it will be when the shot gets there. It works without a target too, going for the ship fighting you nearest your nose.
- Raiders aim worse, so their shots no longer land so cleanly.
- In our test fights, the starting ship with its one gun lost to two raider fighters 11 times in 12. Now it's a fight you can win. Plug-ins can tune all of this in the rules' gunnery settings.

Also: notes, tests and tools.

## Build 193 · 9 December 2026

Three updates since the last dev log. 0.5.4 came out in between; these aren't in a download yet.

**1 · Sleeker ships, smoother asteroids** `ddad44b`
- Hulls curve smoothly from nose to stern instead of bending at every section. Human and Orrun hulls have rounded corners where they had flat cut ones, Kethra bodies swell smoothly along their ribs, and wings and fins have bevelled edges.
- Asteroids are finer and smooth, with proper craters, and the space junk's dishes, tanks and struts are rounder. The frame rate held steady in our tests.

**2 · Save backups** `d37d967` `6a7e0f1`
- Every save keeps the one before it: the last five ports you saved at, one for each stop. Backups… beside Delete in the main menu lists them, and Go back to this makes one your save again. The save it replaces is kept too, so you can change your mind.
- A pilot whose save goes missing or can't be read stays in the list while it has backups.

**3 · Plug-ins and games, switched in the game** `e71fc00`
- The main menu lists your games: EV: Zenith itself and each total conversion in your plug-ins folder. Pick one and play it, no restart needed.
- Settings → Plug-ins has a switch for each plug-in, remembered between runs, and a button that opens the plug-ins folder. A plug-in that won't load no longer stops the game: it's left off, and Settings says why.

Also: notes, tests and tools.

## Build 183 · 8 December 2026

Six updates since the last dev log. None are in a download yet.

**1 · Play with a controller, and change any key** `dc7750e` `59fc0d4` `0e7545e`
- Fly with an Xbox or PlayStation controller: the left stick points the ship, and the controller works every screen (the menus, the spaceport, the map, hails). The game asks keyboard or controller when it starts.
- Every key and button can be changed in Settings → Controls, with a warning when two clash.

**2 · Smoother on slower computers** `92b856d` `72e77c1` `efdb627`
- New graphics settings draw the scene at a share of the window's pixels, with the interface kept sharp, and turn the detail down.
- Landing no longer stutters while the port's view is drawn, and the loading bar never stands still.

**3 · What to do with a ship you've captured** `44e08ae` `f8172f6`
- Sell it at a shipyard, repaint it at the spray shop, or fly it yourself while your old ship joins your escorts. You can change ships in flight too, out of a fight: the command menu's Change ships (7 to 9) takes you across by shuttle.
- Your escorts' holds and berths count toward the jobs you can take.

**4 · Send an escort on a job** `80d6e27` `340783d`
- One job on each mission computer can go to an escort, where the port's government thinks well of you. She's gone a day a jump each way, then falls in with you at your next landing, bringing 15% of the pay: your profit after fuel and expenses.
- Escorts carry your trade goods too, in your hold first and then theirs. Goods aboard an escort that's away can't be sold until she's back.

**5 · Bounties left to you** `c118a69` `d4eb8b9`
- Patrols leave a bounty's quarry and its wing alone unless they're fired on, so the bounty is yours to collect.
- A ship turning to jump away can still be hit until it's gone, and one knocked out mid-jump drops out and drifts.

**6 · Clearer screens** `d92a5a3` `59fc0d4`
- When the map or a hail you made holds the game, it sits in the middle with the rest darkened and PAUSED at the top.
- The spaceport's tabs scroll within the screen, so a long Missions tab no longer runs off it.

Also: notes, tests and tools.

## Build 162 · 8 December 2026

Three updates since the last dev log, all for outfits in the builder (F2). None are in a download yet.

**1 · Make your own outfits** `63bb69a`
- Pick any outfit on the Ships and stations page, or make a new one, and see it fitted to the ship of your choice. Change its name, price, size and description, its weapon's damage, reload, range and shot colour, what it adds to a ship, and which outfitters sell it.

**2 · Draw them your way** `12bbfba`
- Build an outfit's look from pieces, then say how it sits on a ship: fixed guns along the sides, a turret on the back, a pod raised on a pylon, flush with the hull, or out of sight inside.

**3 · Hardpoints** `698240d`
- Place hardpoints on a hull, one or a mirrored pair, and say what each takes. Outfits fill them in turn, and your shots now fly from the guns where they're drawn, not from the nose. A ship made in Blender can mark its hardpoints too.

Also: notes, tests and tools.

## Build 157 · 8 December 2026

Five updates since the last dev log, all for the builder (F2). None are in a download yet.

**1 · Start clean** `07312f2`
- Begin your own game from nothing: an empty galaxy with one system, saved as a total conversion of its own. One click takes you back to the game's own.

**2 · Generate from a seed** `3c55cc9`
- Give a few inputs (how many systems, the shape of the galaxy, which stars, skies and worlds) and the builder rolls a galaxy's systems, or a system's star, sky and worlds. Reroll until you like it.

**3 · Ships and stations** `c3eb1dc`
- A new page shows a hull or station turning while you change its people, size, colours, parts and lamps.

**4 · Bring your ship to Blender and back** `cf54a43` `972f9e0`
- Export any ship or station as a model file, change it in Blender or any 3D program, and fly it. The game picks up each save as you work.

**5 · Design a ship piece by piece** `5d4b703`
- Place sections, wings, fins, engines, turrets, dishes, canopies and lamps by hand, then move, size, turn, mirror and paint each one. Add them to a ship the game built, or build a whole ship from pieces alone.

Also: notes, tests and tools.

## Build 150 · 7 December 2026

Eight updates since the last dev log. The first six went out in the 0.5.2 demo; the last two are in 0.5.3, out now.

**1 · Sides you join, and mercenary companies** `5097669`
- Rise through a government's ranks. An oath swears you to one side for good, and its enemies against you.
- Three mercenary companies hire out to anyone, with contracts, rivalries and wings to fly with or against.

**2 · Follow a fleeing ship into its jump** `d583164`
- When a ship you're fighting jumps away, press P (or J) to follow it down its trail and hunt it before it drops out.

**3 · A criminal record, and raiders you can join** `e295d52`
- Every government keeps a record of your crimes against its ships. Enough, and its ports turn you away and its warships hunt you.
- The Unlit raiders take on the bold: crews raiding in your name, raiders of note who team up with you or compete, and Pitch, their haven, where someone clears your record for a price.

**4 · The frontier** `896c78a`
- Star maps at the outfitter, three more systems in the Skerry, and two new galaxies: the Floe, of ice, and the Tarn, of water, where you dock under the sea. Worlds of fire glow from space.

**5 · Outsiders not welcome** `01c3c17` `e28ab8c`
- Some governments, systems and ports don't trust strangers: they turn you away, charge you more, keep their bars and yards shut, or warn you off and fire.

**6 · Total conversions, and The Orchard** `43c8db9` `5a3f599` `0ec4b9f` `ea2e00b`
- A plug-in can now replace the whole game, with its own logo and community link. The Orchard, a small game of its own, shows how, with a farm where you drive a tractor and shake apples off the trees.

**7 · Graphics that load on Windows again** `b45bce1`
- On many Windows PCs 0.5.2 stopped while getting its graphics ready. That's fixed, and the first start after an update takes about half as long on a Mac.

**8 · Fairer fights** `b8722c3`
- Asteroids stop bolts and beams, and missiles lose their lock among rocks. The Homing Jammer turns aside a third of the missiles fired at you.
- Stray shots hit whoever they meet. Your forward guns help onto a target's lead, the dearer ships come with turrets, and other ships miss more.

Also: notes, tests and tools.

## Build 123 · 6 December 2026

Eight updates since the 0.5.1 demo. All of them will be in the 0.5.2 demo, coming soon.

**1 · Chased through hyperspace** `0b9933c`
- Once you've made a name for yourself, raiders now and then follow you into the jump. The jump becomes a running fight among streaking stars: slide across the lane and drop forward or back to stay out of their sights, fire back, or just dodge until you drop out.
- Their aim is poor, so even a weak ship can get away. The fight has its own sea shanty.

**2 · Arrested, and an old friend** `21b7c59`
- Demand tribute from a port before it has reason to fear you, and it arrests you instead of laughing. A patrol tows you in, your ship is impounded, your hold is seized, a fine is taken, and you spend three days in the cells.
- The first time, someone you don't remember pays your bail. A short scene walks you out through the hangar to a badly worn ship and a job offer, the start of a storyline of its own. Your old ship can be bought back.

**3 · A government's service, and ships you earn** `75ede07`
- Each government has an officer in its bars with work for captains who take its side. Every job raises your standing with that government and lowers it with its enemies, and new arcs open as your standing rises.
- Yards now sell up to their port's tech level, and a government's warships are sold at its own yards to captains it trusts. A ship or outfit you can't buy yet says the standing it needs.

**4 · The builder lays out galaxies and designs systems by eye** `a6b3bd7`
- F2 now has a galaxy layout, to start a new galaxy, place and name systems, and draw lanes, and a system layout from above, to drag worlds round the star, size them, and pull the jump limit's ring in or out.
- 48 starting looks for stars, skies, worlds, stations and Dyson spheres, plus undo and redo.

**5 · Models and world maps for plug-in makers** `a7e6961` `4d0309b`
- Ships, stations and creatures can be models made in Blender or any 3D program (glTF), painted by the spray shop like the rest.
- Worlds can wear pictures wrapped round them: colour, night lights, heights, water and clouds.
- The plug-in guide has a part on each, step by step, and the example plug-in shows both.

**6 · Wormholes on the map** `8e6f50a`
- Go through a wormhole once and a soft blue swirl marks both its mouths on the star map from then on.

**7 · Why a ship won't sell** `3a44b6d`
- The shipyard says why you can't buy a ship, right beside its Buy button: a hold too small for your cargo, too few berths, or not enough credits. If your hold's too full, it offers a trip to the exchange.

**8 · Smaller things** `88be031` `8c90880`
- A price adjustment on an easter egg, so testers can try it.
- "Bought an Ice Cutter", not "a Ice Cutter".

## Build 93 · 4 December 2026

Four updates since the 0.5.0 demo.

**1 · A gentler start, bribes, and time to think** `edb587b`
- New pilots kept being disabled by raiders again and again. Raiders no longer come to the five systems where pilots start, and how often they turn up, and how strong they are together, now grows with your kills.
- Raiders who rob you take their prize and go, and the rest leave you alone for a while once your ship is going again.
- Hail a raider (H) and it names its price to leave you alone.
- Nothing moves while the star map is open, or while a hail you made waits for your answer.
- Still stars (Settings) leaves out the drifting dust and gas, for anyone the motion bothers. The keys list in Settings is up to date.

**2 · Sound on Linux** `625222d`
- The Linux build now has music and sound. It hasn't been tried on a real Linux PC yet: let us know here how it goes.
- For plug-in makers: a ship can play its own tune as it arrives in a system, trail a wake behind it wherever it flies, and pass straight through a system and out the far side.

**3 · Bounties stand and fight** `b9e13d7`
- A bounty's target used to run at the first real damage, climb out of reach and jump away faster than a starter ship could follow, so many bounties could never be collected. Now it stays and fights it out.

**4 · Jobs stay on their side of the wormhole** `3168c35`
- No job from the mission computer, a bar or a hail sends you through the wormhole: a job always goes somewhere in the galaxy you take it in. (It already worked that way; now it's checked.)
- For plug-in makers: a story mission can lead through a wormhole with `crosses_galaxies = true`, and `--check-data` warns about a mission that could only go to another galaxy without it.

## Build 81 · 4 December 2026

Three updates since the last post.

**1 · Escorts of your own, fighter bays, and Z for secondaries** `9a2330d`
- Hire a pilot in the bar for a fee and a daily wage, or take a disabled ship by boarding it with Shift+B, your crew against theirs. Escorts follow you through jumps and landings, fight for you, and what they knock out counts as yours. Up to six; one left disabled is lost, and one you can't pay leaves.
- Fighter bays: F launches your fighters, and they dock again when you call them back or as you leave. Some governments' carriers launch theirs in a fight, too.
- F fires the selected secondary weapon and Z picks the next one (Shift+Z the one before).
- Turrets now fire only at a target in reach; fixed guns always fire straight ahead.

**2 · Orders for your wing** `d557630`
- E opens the command menu: attack my target, defensive, aggressive, stand by, follow me, come back. Escorts and fighters take the same orders.
- Shift and a number sets what they do by default, which they go back to after an attack and whenever you land. On stand by or follow me, fighters stay in their bays.

**3 · For plug-in makers** `5038401`
- Plug-in files are checked as you type: editors that read a schema for TOML (VS Code's Even Better TOML, Zed, Neovim, Helix) flag misspelt fields and offer the ones that fit. It goes up with the next demo, with a new "Checked as you type" part of the guide.
- Resident ships: one named ship with its own captain, always circling a world or station. It can have a feud with certain other ships (now and then they fight, until one of them jumps away), fly over to hail you, and jam your radar for a while.
- Pilots for hire, fighter bays and secondary weapons are in the guide too. Sorrel, the example plug-in, gets a pilot for hire and an ice hauler that frosts your radar.
- Fix: a voice on the comm no longer stops a ship hailing you at the same moment.

## Build 73 · 4 December 2026

Two updates pushed today.

**1 · A reputation before tribute, and defence fleets in the builder** `2c0e1d7`
- Ports won't be dominated by just anybody. Demand tribute before you've taken out enough of that government's own ships and they laugh you off (about ten, more for the big ones). The target panel shows how far you've got.
- A port's defenders are now its own: its government's warships, or else the ships of the people who live there, with the waves getting bigger as you go.
- In the builder (F2), choose a port's defenders, set how many waves come, how many ships are in each wave and how many more each wave brings, and see a preview of every wave.
- Fix: a flare star's pulse no longer misses a ship crossing its front.

**2 · For plug-in makers: jump trails and switches** `3a05103`
- Any ship or outfit can now leave a trail as it jumps out: a broad ribbon in your own colours and pattern that hangs there a few seconds after the ship has gone.
- Put a switch out by any world or station, and pilots throw it by nudging it with their ship. It can pay credits, change standing or how a port feels about them, set story flags, send a hail or put a line in the news.
- Missions and hails can pay credits too, and a landing hail can be tied to one port.
- With the next demo, the plug-in guide gets the details, and the example plug-in, Sorrel, gets a Frost Streamer outfit (an icy striped trail) and a beacon to switch on.

## Build 65 · 4 December 2026

Three updates pushed today, oldest first.

**1 · Kills that count, and rocks that keep their place** `3ff85c4`
- Every ship you disable or destroy is now counted, by whose it was, and saved with your pilot. Captains and jobs notice a pilot with a fighting name.
- Asteroids circling a world stay with it as you fly and swing clear of it, instead of drifting through it.
- New in Brack: Knapstone, a shielded mining moon. Rocks that hit its shield burst.
- Fix: towns inside a Dyson sphere no longer slide as you fly over them.

**2 · Escort jobs, each people's first jobs, and ports that remember** `0460293`
- Escort missions: once you have a few kills, freighters, convoys and League blockade runners hire you to see them through. The ship flies at your side, jumps and lands with you, and raiders may be waiting for it. Lose it, or leave it behind disabled, and the job's gone.
- Every people has a contact in a bar near where you start, with three jobs in turn. The second pays several times the going rate, and it makes you a light enemy.
- Every offer now shows its stakes: whose standing it changes, and which ports will remember.
- Ports remember you, apart from what their government thinks. Anger one enough and it won't let you land. That fades a little each day.

**3 · Dominate a port** `a22bc0c`
- Target a port and press Y to demand tribute. It refuses, and its defenders lift off after you, wave after wave.
- Beat every wave and demand again: it yields. From then on it pays you every day you're away (up to a month), collected when you land, and it lets you land whatever its government thinks.
- Nineteen ports can be dominated, each with its own defenders and its own words, including five towns inside the Dyson spheres.
- Changed your mind? Give a port its freedom back from its spaceport.

## Build 58 · 3 December 2026: the 0.4.0 demo

- **The star map fills in as you go.** Systems you've been to are named, their neighbours are grey dots, and a click on a system shows its worlds and ports. Its colours warn you where you're wanted, where it's dangerous and where you're not welcome.
- **The Toll War:** the Harbor League and the Meridian Directorate fight it out at Pell, Plumb and Lanthorn, with a new Directorate warship, the Alidade.
- **Tocsin, a flare star.** Its pulse knocks every unhardened ship dark. Only the radio works, and a tender calls in to help, at a price.
- **Three dying stars**, Ebb, Sere and Gutter, too dim to light their own worlds. Only the galaxy's glow falls across their belts.
- **More warships against the raiders**, hunting them across whole systems. Rampart, the League's anchorage, warns strangers off, then fires.
- **The Skerry grows to nine systems**, among them the Pall, a dark nebula round Cinder's nearly black sun, where the Shroud keep their hideout.
- **The Shroud fly ships patched together** from other peoples', and every shipyard sells its own peoples' ships.
- **Captains have faces**, each drawn the way their people look.
- The main menu and Settings link to this Discord server.

## Build 48 · 3 December 2026: the 0.3.0 demo

- **A second-hand start.** Your first ship has a past and shows it. The repair yard restores it, and its old captain hails you with your first job: the tutorial.
- **Saved pilots and a main menu.** A lost ship goes back to your last save.
- **Planned routes:** Shift-click systems on the map, and J flies each jump in turn.
- **Lanthorn, Plumb and Brack**, with ringed worlds, stations built each people's own way, ID codes for closed ports, and a shipyard.
- **Asteroid belts, space junk and a mining rig.**
- **The Aura**, a seventh people, round Candor's blinding star, in ships whose lamps light everything near them.
- **A second galaxy, the Skerry**, through the Needle: a minute's run down the wormhole's bridge, dodging junk and plasma.
- **Wild creatures:** the coilwings, which feed on rocks and gas, and leave you alone unless you attack.
- **Dyson spheres:** Athanor, a star shut in a shell, with Hollow and its three towns inside, and Gloam, an abandoned one. Fly low over the inner face, all the way round.
- **The title music**, and the first sounds.

## Build 22 · 3 December 2026: the 0.2.1 demo

- **A loading screen that shows at once**, even the first time the game starts on a Mac.
- **Settings says what's drawing the game** and how many frames a second it manages.
- A clearer way back to the system in the builder.

## Build 18 · 2 December 2026: the 0.2.0 demo

- **Windows and Linux downloads.**
- **The spaceport:** an outfitter, a spray shop, a mission computer and a bar.
- **Six species to play**, each with its own start and its own ships, 43 hulls in all.
- **The builder (F2):** make and change systems and worlds as you fly, and save them as a plug-in.
- **Landing views** of each world's surface, interface themes, and a wider view with zoom.
- Settings, arrival reports, and naming your captain.
- A faster start: the shaders build while the title card shows.

## Build 13 · 2 December 2026: the first demo, 0.1.0

- **Fly, land, trade and jump**, in a scene lit by each system's star.
- **Worlds with oceans, clouds, ice and city lights**, some stretched, warped or broken, and ports drawn from each world's data.
- **Traffic:** traders, patrols and raiders, with weapons, shields, disabling and boarding.
- **Climbing off the plane** (C), and light, shadows and weather from above.
- **Undertow**, a gravity well, and **Nightglass**, an ultraviolet star.
- The title card with the logo, and a signed Mac download.
