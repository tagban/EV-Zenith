# Making plug-ins for EV: Zenith

Everything in the game is data: the systems and their worlds, the ships, outfits and weapons,
the factions and their traffic, the missions, the people in the bars, the six species, the
interface's colours, and the scenario that starts it all. The game's own content is just the
bottom layer of that data, and a plug-in sits on top of it. A plug-in can add anything, change
anything, or take anything away. A total conversion replaces the base game altogether.

Plug-ins are plain text (TOML), so any text editor will do, and the game checks every one when
it starts and tells you what's wrong and where.

This guide is for version 0.2 and later. The 0.1.0 demo is older: it reads plug-ins only when
started with `--plugin <folder>`, has no plug-ins folder and no builder, and knows fewer kinds of
record (no species, missions, bar or interface colours).

- **[reference.md](reference.md)**: every kind of record and every field, made from the game's
  own data model.
- **[schema.json](schema.json)** and **[mod.schema.json](mod.schema.json)**: the same model for
  your text editor, which then checks your files and offers their fields as you type
  ([below](#checked-as-you-type)).
- **[The example plug-in](../../examples/plugins/sorrel)**: a small ice moon with a port,
  painted with maps of its own, outfits sold there, a pilot for hire in its bar, a ship made in
  a 3D program (the Ice Cutter, in its shipyard), and two changes to the base game.
- **[Models from a 3D program](#models-from-a-3d-program)**: making your own ships, stations
  and creatures in Blender or another 3D program.
- **[World maps](#world-maps)**: painting a world's surface yourself.
- **[The example total conversion](../../examples/plugins/orchard)**: The Orchard, a tiny game
  of its own in place of the base game ([below](#total-conversions)).

## Quick start

1. Copy the `examples/plugins/sorrel` folder into your plug-ins folder (below).
2. Start the game. Sorrel is a small moon in Amaranth, the system you start in. Press Tab until
   it's your target, then Shift+L to fly there and land.
3. Open `sorrel/data/sorrel.toml`, change something (the moon's `size`, its `palette`, the
   armour's price), save, and start the game again.

## Where plug-ins go

The game loads every folder in its plug-ins folder that has a `mod.toml`:

| System | Plug-ins folder |
|---|---|
| macOS | `~/Library/Application Support/EV Zenith/plugins` (in Finder: Go → Go to Folder…, and paste it; make the folder if it isn't there) |
| Windows | `plugins`, inside the `EV Zenith` folder beside `EV Zenith.exe` |
| Linux | `plugins`, inside the `ev-zenith` folder beside the `ev-zenith` program |

You can also name plug-ins when starting the game from a terminal, `--plugin <folder>` (as many
times as you like), skip the plug-ins folder with `--no-plugins`, or point the game at another
plug-ins folder with the `EVZ_PLUGINS` environment variable.

**Order.** The base game loads first, then the total conversion being played if there is one,
then the plug-ins folder's plug-ins for that game in name order, then any `--plugin` ones in the
order given. A later layer beats an earlier one. If two plug-ins change the same thing, the one
that loads later wins. A plug-in that builds on another names it in `requires`, and loads after
it; if that one isn't there (or is switched off), it's left out, and Settings → Plug-ins says
why. (In 0.5.4 and earlier, the game stops with a message instead, and loads the folder in name
order only: name yours to sort after the one it needs.)

### Turning plug-ins on and off, and switching games

**Settings → Plug-ins** lists the plug-ins for the game you're playing, each with a switch, its
version, what it does and who made it, and whether it's loaded. Switch one off or on at the main
menu and the change is made as Settings closes; in flight, it waits until you're next at the
main menu (your pilot is saved first). *Open the plug-ins folder* shows the folder, made if it
isn't there yet. The game remembers your switches.

**Each plug-in is for one game.** A total conversion (a whole game of its own, such as
[The Orchard](#total-conversions)) is a game; a plug-in that names a conversion in `requires` is
for that conversion; every other plug-in is for EV: Zenith itself. Only the game being played
loads, with its own plug-ins, so a plug-in made for the base game never gets in a conversion's
way, or the other way round.

**Playing a total conversion:**

1. Put its folder in the plug-ins folder (the folder that holds its `mod.toml`, not a zip of it).
2. Start the game. The main menu lists it under **Games**, beside EV: Zenith: click it. Its own
   logo, name and colours come up, and the game remembers it: it starts in it next time.
3. Its pilots are kept apart from the base game's (in a folder of their own, inside the pilots
   folder, named by the conversion's id), so your own pilots are safe while you play it.

**Going back to the base game:** click EV: Zenith under Games. Your base-game pilots are all
there.

**A plug-in with problems** doesn't stop the game: it starts without the plug-ins folder's
plug-ins, and the main menu and Settings → Plug-ins show the problems, so you can switch that
one off and carry on. A plug-in that needs another that isn't there, or is switched off, is left
out and says so.

**In 0.5.4 and earlier** there's no switch in the game: a plug-in is on while its folder is in
the plug-ins folder, so move a folder out (to a `plugins-off` folder beside it, say) to turn it
off, and start the game again. A total conversion in the plug-ins folder is played instead of
the base game, so keep only one game's plug-ins in at a time.

**From a terminal:** `--no-plugins` leaves the plug-ins folder alone, and `--plugin <folder>`
loads the ones you name whatever the switches say (a conversion named so is the game played), so

```bash
# macOS; on Windows and Linux, run EV Zenith.exe or ev-zenith the same way
"/Applications/EV Zenith.app/Contents/MacOS/EV Zenith" --no-plugins --plugin ~/Downloads/orchard
```

plays The Orchard whatever is in the plug-ins folder, and `--no-plugins` alone plays the base
game with none.

## A plug-in's folder

```text
sorrel/
  mod.toml          what the plug-in is
  data/             its records: any number of .toml files, in any folders, any names
    sorrel.toml
    changes.toml
  sounds/           its sound files, if it brings any (any folders under the plug-in's own)
    ice_creak.ogg
  models/           its 3D models, if it brings any (see Models from a 3D program)
    sorrel/
      cutter.glb
  maps/             its worlds' maps, if it brings any (see World maps)
    sorrel.png
    sorrel-night.png
```

`mod.toml`:

```toml
[mod]
id = "sorrel"                     # required: short, lowercase, unique
name = "Sorrel"                   # required: the name players see
version = "1.0.0"
authors = ["Your name here"]
description = "An ice moon in Amaranth with a repair yard."
requires = []                     # ids of plug-ins that must load before this one
replaces_base = false             # true: a total conversion (see below)
```

A total conversion's `mod.toml` may also give it its own face: `logo`, `wordmark`, `community`
and `bug_reports` (see [Its own logo and community](#its-own-logo-and-community)).

## Records

Each record is a table named `[<kind>.<id>]`:

```toml
[body.sorrel]
system = "amaranth"
name = "Sorrel"
kind = "moon"
orbit = { radius = 3300.0, angle = 140.0 }
size = 60.0
```

- **The kind** is one of: `system`, `body`, `ship`, `outfit`, `weapon`, `explosion`,
  `commodity`, `faction`, `population`, `fleet`, `creature`, `scenario`, `mission`, `person`,
  `rumour`, `news`, `crowd`, `species`, `theme`, `arrival`, `code`, `music`, `sound`, `names`,
  `hail`, `galaxy`, `wormhole`, `switch`, `resident`, `chase`. [reference.md](reference.md) has the fields of each.
- **The id** is how other records refer to this one (`system = "amaranth"` names the system
  `[system.amaranth]`). Use lowercase and underscores. To keep clear of other plug-ins, start
  your ids with your plug-in's id when in doubt (`sorrel_ice_plate`).
- **A record with an id that's already there replaces that record whole**: every field you
  leave out takes its default, not the old value. To change a few fields, patch it instead.
- One plug-in mustn't define the same record twice, in one file or across two.

### Changing a record: `[patch]`

A patch changes only the fields it names. Tables inside it merge into the record's tables;
anything else (a number, a text, a list) is replaced. `append` adds to a list instead of
replacing it.

```toml
[patch.ship.tern]
price = 38000                                  # just the price

[patch.body.sela]
append = { services = ["repair"] }             # one more service, keeping the others

[patch.body.oriel.surface]
ocean = 0.6                                    # one field of a table inside the record
```

A patch can change a record from the base game, from a plug-in loaded earlier, or from the same
plug-in.

### Taking records away: `[remove]`

```toml
[remove]
body = ["hask"]
fleet = ["unlit_pack"]
```

Nothing that's left may still refer to a removed record (a mission sending you there, traffic
flying it); the game says what does.

### Total conversions

A plug-in can change one record, a whole corner of the galaxy, or everything. With
`replaces_base = true` in its `mod.toml` it's a **total conversion**: a game of its own on the
same engine. None of the base game's records load (no systems, ships, factions, missions,
people, themes, music or tips), and it brings its own from scratch. (The builder's starting
looks, `preset` records, are the one exception: they're the builder's, not the game's, so they
stay on its palette under a conversion, beside the conversion's own.) The base game's *files*
are still there underneath, so a conversion's records can name them (its sounds can be the base
game's `sounds/effects/bolt.wav`) until it brings its own.

**[The Orchard](../../examples/plugins/orchard)** is a small, complete one to start from: five
systems of orchard worlds, a government and the raiders it fights, one people with their own
start, seven hulls, weapons, outfits, goods, traffic, a bar, jobs, a tip on the comm, its own
interface colours and its own scenario. One of its systems, Tilth, is a shell with a farm inside,
where you buy a tractor and shake the apples off the trees (`data/farm.toml`, and
[A farm](#a-farm-inside-a-shell) below). To try it:

```bash
# from a terminal (macOS; see "Checking your plug-in" for Windows and Linux)
"/Applications/EV Zenith.app/Contents/MacOS/EV Zenith" --plugin path/to/orchard
```

or copy its folder into your plug-ins folder and start the game (each release has it as a zip,
`The-Orchard-<version>.zip`: unzip it and put the `orchard` folder in). The loading screen and
the title card show its own blossom and **THE ORCHARD** in place of the game's logo; you start
landed on Medlar with a crate of cuttings for Sloe, one jump away. Pick it, or the base game
again, under Games in the main menu (see [Turning plug-ins on and off](#turning-plug-ins-on-and-off-and-switching-games)).

**To start your own,** begin one in the builder (F2, **Start clean…**: see
[the builder](#the-builder-f2)), which makes an empty galaxy with one system and a ship and saves
it as a conversion; or copy the `orchard` folder, give it a new `id` and `name` in `mod.toml`,
and change it a file at a time, running `--check-data` as you go: every reference is checked, so
a ship that names an outfit you've taken out, or a system linked to one that isn't there, is
reported with its file and record.

**What a total conversion must have:**

- A **scenario** (`[scenario.<id>]`) with a `start`: the system, the ship and its name, and the
  credits. The game starts the first scenario by id (or the one named with `--scenario <id>`).
  Without one there's nowhere to start: `--check-data` warns, and the game says so and stops.
- **Everything its records name:** the start's system and ship, the bodies in its systems, the
  outfits and weapons its hulls carry, the factions, commodities, populations and fleets its
  systems name. `--check-data` lists whatever is missing.
- A **galaxy** marked `home = true` (`[galaxy.<id>]`), so the star map has a name and a shape.
  Without one its systems sit in a galaxy with no name.

**What it may leave out, and what happens then:**

| Left out | What the game does |
|---|---|
| `species` | No picker: a new game starts with the scenario's `start`. Faces are drawn human. With species and a `starts` entry for each, a new game asks who the player is. |
| a species' `drawn_as` | Its captains' faces, and the ships and stations it builds, are drawn human. The game can draw seven peoples; `drawn_as` picks which one yours look like (The Orchard's Growers are drawn as the Aumari). |
| `people` on a crowd, a person or a station | They're humans if the conversion has a `human` species, else its first species (by `order`). |
| `theme` | The interface stays the built-in green. A scenario's `theme` sets where it starts. |
| `logo`, `wordmark` (in `mod.toml`) | The game's own logo, with the conversion's name under it. |
| `community` (in `mod.toml`) | The main menu and Settings link to the game's own Discord server. |
| `music.title` | The title card and the main menu are silent. |
| `sound` records | Silence for whatever names no sound. The game plays `land` and `take_off` by those ids. |
| `names.ships` | Needed only if a start's `past` has no `name`, or a hail has no `ship_name` (`--check-data` says). Hired pilots' ships take their hull's name. |
| `crowd`, `person`, `rumour`, `news` | The bars are quiet: nobody in them, nothing overheard. |
| `hail` | Nobody calls, and there are no tips: the base game's tips go with its data, so a conversion writes its own (`advice = true`). |
| `mission` | The mission computer is empty. |
| `population`, `fleet` | Space is empty but for the player. |
| `explosion` | Ships blow up in a blast sized to them; shots land without one. |
| `rules`, `view` | The defaults in [reference.md](reference.md#rules) (the base game's own scenario changes only `ship_price`). |

**Pilots** saved in a total conversion are kept apart from the base game's, in a folder named by
the conversion's `id` inside the pilots folder, since a pilot can only fly in the game it was
made in.

**One at a time.** The game plays one game at a time: the base game or one conversion, picked
under Games in the main menu. Plug-ins can sit on top of a conversion: a plug-in made for one
names it in `requires`, and loads only while that conversion is played (one written for the base
game, which changes its records, `[patch.ship.tern]`, wouldn't find them). The builder's own
`builder` folder is for the base game; under a conversion, the builder saves into the
conversion's own folder.

Some things are still the engine's own: the seven ways of drawing a people, the kinds of star
and landing view, the interface's layout and words, and the keys.

#### Its own logo and community

A total conversion can show its own face in place of the game's. In its `mod.toml`, under
`[mod]` (The Orchard's, as an example):

```toml
logo = "logo/logo.png"            # a PNG in the conversion's folder
wordmark = "logo/wordmark.png"    # its name in letters, a PNG
community = { name = "The Orchard's growers' board", url = "https://example.com/the-orchard" }
bug_reports = true                # false: F1 sends no bug reports
```

- **`logo`**: shown above the wordmark on the loading screen and the title card, and as the
  window's icon (and the Dock's, on a Mac). A PNG, about square (no more than twice as wide as
  it's tall, or as tall as it's wide), 32 to 2048 pixels a side; 512 × 512 is plenty.
  Transparent round the picture: the screen behind it is dark.
- **`wordmark`**: the conversion's name in letters, under the logo and at the top of the main
  menu. A PNG at least as wide as it's tall (up to 16 times), 16 to 4096 pixels a side; about
  1600 × 250 suits. Light letters on a transparent background.
- Give either or both. With either, the game's own logo and wordmark are left out (a conversion
  with only a logo heads the main menu with it). Under them the title card says
  **ON EV: ZENITH**, the engine it runs on; without a wordmark it says the conversion's name
  instead. The window takes the conversion's `name` either way.
- **`community`**: where its players talk (a forum, a Discord invite, a page). `name` is the
  link's words, `url` a web address starting `https://`. It takes the place of the game's own
  Discord link in the main menu's corner and in Settings → Community.
- **`bug_reports`**: F1 sends a bug report, with a picture of the screen, to the game's makers,
  since bugs in the engine are theirs to fix. Each report names the conversion and its
  `version`, so they know where it came from, and with a `community` the report window also
  points players there for problems with the conversion's own worlds, ships or story. Set
  `bug_reports = false` to turn reports off: F1 then only says where the conversion's makers are
  (its `community`, if it has one).

The pictures are checked as the game starts and by `--check-data`: a file that isn't there,
isn't a PNG, or is too big, too small or the wrong shape is reported with its `mod.toml`. Only a
total conversion's are used: a plug-in that isn't one is warned that its are left out.

## Checking your plug-in

The game checks everything when it starts: every field (an unknown field is an error, so a
misspelling never slips by), every reference (a world in a system that doesn't exist, a lane to
nowhere, a mission paying standing with a faction nobody's heard of) and every condition. A
plug-in with a problem stops the game from starting. To see the problems, run the game from a
terminal with `--check-data`:

```bash
# macOS
"/Applications/EV Zenith.app/Contents/MacOS/EV Zenith" --check-data
# Windows (Command Prompt, in the EV Zenith folder)
"EV Zenith.exe" --check-data
# Linux (in the ev-zenith folder)
./ev-zenith --check-data
```

It names each problem's file and record:

```text
The game data has problems:
plugins/sorrel/data/sorrel.toml: body.sorrel: unknown field `sise`, expected one of `system`, `name`, ...
```

With no problems it prints `ok:` and counts what it loaded. It also prints warnings, such as a
lane that only one of its two systems lists.

### Checked as you type

[schema.json](schema.json) describes a data file: every kind of record and every field, made
from the same data model as the game, with what each field does. [mod.schema.json](mod.schema.json)
describes `mod.toml`. An editor that reads JSON Schema for TOML uses them to underline an
unknown field, a wrong type or a missing field as you type, to offer a record's fields with
what they're for, and to show a field's description and default when you point at it. It checks
one file at a time: whether a world's system exists, or a condition names a real faction, only
the game can tell, so run `--check-data` as well.

Put this line at the very top of each data file, with a blank line after it:

```toml
#:schema https://raw.githubusercontent.com/tagban/EV-Zenith/main/docs/plugins/schema.json
```

and this one at the top of `mod.toml`:

```toml
#:schema https://raw.githubusercontent.com/tagban/EV-Zenith/main/docs/plugins/mod.schema.json
```

To the game it's a comment. The example plug-in's files start this way. Editors that read it:

- **Visual Studio Code**: the *Even Better TOML* extension (built on Taplo).
- **Zed, Neovim, Helix, Sublime Text** and others that run the Taplo or Tombi language server
  for TOML.

Working offline, or on a version of the game older than the published schema? Point the line at
a copy of `schema.json` beside your plug-in instead (`#:schema ./schema.json`).

## The base game's data

The best examples are the game's own files. Every download has them, as the bottom layer:

| System | Where the base game's data is |
|---|---|
| macOS | inside the app: right-click **EV Zenith** → Show Package Contents → `Contents/Resources/base/data` |
| Windows | `EV Zenith/base/data` |
| Linux | `ev-zenith/base/data` |

Read them, copy from them, but don't edit them: an update replaces them. Put your changes in a
plug-in.

## The builder (F2)

Press F2 while flying to open the builder. Its panel edits the system you're in, or any of its
worlds, field by field, and each change shows at once: numbers drag, colours pick, fields with a
few choices drop down. Beside the panel, three views:

- **Flying**: the system as you fly through it, with its jump limit drawn as a dashed ring round
  the star. Drag a world to move it round the star (Shift keeps its distance), drag the star to
  move it, worlds and all, and drag the ring in or out to set the jump limit.
- **System layout**: the system from above, under its own sky: the star, every world on its
  orbit, belts, a shell and its gate, the jump limit's ring with a handle, and your ship. Drag a
  world round the star, the square beside the picked world to size it, the star, or the ring;
  pick **+ World** and click to put a new world there; double-click a world to fly to it.
  Inside a Dyson sphere it shows the inner face unrolled instead: drag towns and the gate about
  it, or click to put a new town down.
- **Galaxy layout**: a galaxy's map. **+ New galaxy** makes one of your own, empty and known
  from the start. With **+ System**, click on empty space for a new system there (each one
  linked to the system picked before it, if **Lane from the picked one** is on, so a few clicks
  lay a chain); with **Lane**, drag from one system to another to open a lane, or close the one
  there is; with **Delete**, click a lane to close it or a system the builder made to take it
  away, with everything in it. **Move** drags systems about; double-click one to go there and
  see it from above. Lanes stay inside a galaxy: only a wormhole crosses between galaxies.

In the layouts the wheel (or a pinch) zooms, right-drag pans, **Fit** shows it all, and Delete
takes away what's picked, if the builder made it.

**Starting looks.** The panel offers a palette of looks to start from, each shown as it will
look: stars (yellow, orange, red, white, blue, blinding, ultraviolet, nearly dark, dying), skies
(clear, coloured veils, the galaxy's band across them), worlds (garden, desert, ocean, forest,
ice, volcanic, moon, gas giant, ringed, and six worlds painted with maps of their own), stations,
and Dyson spheres (lit, a garden inside, sealed, abandoned). A new system in the galaxy layout
is made from a whole system's look: its star, its sky and its first worlds. Click one and it's
laid over what you're editing; its place, name and port stay. Change anything afterwards.

**Undo** (↶, ⌘Z or Ctrl+Z) takes back the last change, a whole drag as one step; **redo** (↷,
⇧⌘Z or Ctrl+Shift+Z) does it again.

**Save as plug-in** writes it all into the `builder` folder in your plug-ins folder: the worlds
and systems you made, whole, and your changes to everything else, as patches. It's an ordinary
plug-in: open its `data/builder.toml` to see what you made, copy it into your own plug-in, or
share the folder as it is.

**Start clean, or start from ours.** The top of the panel says what you're working on: *the
game's own data* (everything above: your changes are a plug-in laid over the base game), or a
game of your own. **Start clean…** begins a [total conversion](#total-conversions): give it a
name and pick its first system's look, and the game you're flying is swapped at once for a new
one with an empty galaxy (named after it, marked `home`), that one system to stand in, a plain
hull to fly (the *Pathfinder*) and a scenario that starts there. Nothing of the base game's
records loads under it but its sounds, which it brings along as its own so landing and taking
off are heard; the palette of starting looks is still there (a conversion keeps the starting
looks beneath it, beside its own). Lay out its galaxy, design its systems, and **Save as
plug-in**: it's written into a folder of its own in your plug-ins folder, named after it, with
`replaces_base = true` in its `mod.toml`. While that folder is there, the game starts in your
conversion, and the builder saves into its folder; take the folder out to play the base game
again. **Back to the game's own** returns to the game you were flying before you started clean
(a conversion not yet saved is let go). The builder's own `builder` folder (your changes to the
base game) is left out while a conversion is in the plug-ins folder, since what it changes
isn't there.

**Generate…** makes things from a few inputs, rolled from a seed, in the game's own data or a
game of your own alike. In the **galaxy layout** it generates systems: how many, how far they
spread on the map and in what shape (a cluster, a ring, spiral arms or a chain), how many lanes
beyond the fewest that join them all, the share with a port, how many worlds each has, a colour
their skies lean toward and how far, which star, sky and world looks they're made from (click
swatches to pick some; none picked means any) and who lives at their ports (peoples of the game,
or new peoples drawn as one of the seven, named by the dice and made with the galaxy). The new
systems are scattered round the system picked on the map (or the middle of the galaxy), clear of
the systems and lanes already there, and joined to them by lanes that never cross another. In
the **flying view** or the **system layout** it generates the system you're in: its star, its sky
and its worlds, on orbits clear of the worlds it keeps (the worlds the builder made there go
first; the game's own stay). **Generate** makes it as one step of undo; **Reroll** picks another
seed and generates again, and while the last roll is still the last thing you did, a new roll
replaces it rather than piling up. The same inputs and seed always make the same thing. What it
makes is ordinary records, named and described as a start: rename them, move them, change any
field afterwards, as with anything else.

**Ships and stations** is a fourth view: a hull, or a station, turning beside what it's made
from, with its record in the panel. Pick a hull or a station at the top (or click a station's
chip), or **+ New hull** for one of your own, built the way the people beside it builds. A
hull's **people** sets the whole way it's drawn; its **seed** picks the generator's choices
(**Reroll** for another ship of the same kind); then its **length**, **paint** and **trim**; its
**parts** (how many engines, pods and decks of lit windows, which wings, a fin, and the fittings
outfits add, each drawn its people's way; *as built* leaves one to the generator); **lamps** that
light what's round it in flight (how many, their colour, how bright, how far); and pieces
**patched** on from other peoples' ships. A station's **plan** (a wheel, a spindle or a frame
still being built), **people**, **seed**, **paint**, **trim** and **lights** (or its builders'
own), and how it **spins** and **leans**. Drag the picture to turn it. Every change is an
ordinary change to the record, undone like any other, and ships flying in the game are built
again as you go. Price, speed, guns and every other field are in the panel beside it.

A hull's **Pieces** are [placed by hand](reference.md#piece): **Add** a hull section, a
pod, a block, a wing, a fin, an engine, a turret, a dish, a canopy or a lamp, pick one (it
blinks in the picture), and slide where it is, how big, how it's turned; mirror it to the other
side, finish it, give it sides or a taper, or draw it another people's way; **Copy** it or
**Take away**. They go on top of the hull its people build, or tick **Only the pieces** to build
the ship from them alone (it starts you with a body, a nose, engines and a canopy).

**Outfits** are on the same page: pick one at the top, or **+ New outfit** for one of your own
(sold at once at every outfitter up to its tech). It's shown fitted to a hull you choose. Beside
it: its **name**, **price**, **space**, **mass**, **tech**, how many one ship may carry and its
**description**, as the outfitter shows them; how it's **drawn on the hull** (one of the
fittings each people draws its own way, **its own pieces**, or not at all: with its own, how it
**attaches**, how long it is, and its pieces, added and changed as a hull's are); its **weapon**, and that weapon's
numbers (kind, damage, reload, range, shot speed, energy, spread, a turret or not, the shot's
colour and brightness): **A weapon of its own** copies the one it fits, so changing it changes
no other outfit; **what it adds** (shields, hull, energy, thrust, cargo, fuel, berths, mining
and the rest); and **where it's sold**, with the outfitters that list it now: only at certain
ports, only by certain governments, only to captains with the standing.

At the top of its controls, **Model file** draws the hull or station from a
[model of your own](#models-from-a-3d-program) instead: pick any `.glb` or `.gltf` under a
plug-in's `models` folder (or *its people's builders* to go back), and which way its nose and top
face. **Export as a model file** writes the hull or station as the game builds it into a `.glb`
in the builder's folder (`models/builder/<id>.glb`, never over a file that's there), to start
from in Blender or any 3D program; **Draw the hull from it** then uses that file. While the
builder is open, a model file in use that changes on disk is read again within a second, so
exporting from your 3D program over the file shows the change at once.

**Reload models** (there when a plug-in brings [models](#models-from-a-3d-program) or
[world maps](#world-maps); it says **Reload maps** or **Reload models and maps** as fits) reads
every model and map file again (models in use are read again on their own as they change; maps
want this), so you can export from your 3D program or paint program and see
the change without starting the game again. If the new file has something wrong with it, the
builder says what, and the last good one stays.

A world's **+ surface.maps** gives it [maps](#world-maps), starting with `maps/<its id>.png`; its
maps then show what was read, with buttons for the maps it hasn't got yet. The builder looks for
the files in the plug-ins' folders, its own `builder` folder first.

### Your own starting looks: `[preset]`

A plug-in can add its own looks to the builder's palette (or change the base game's: they're
records like any other, in `base/data/presets/`). A preset names what it is for, and the fields
it sets, laid over the record it's picked for as a `[patch]` is: tables merge, anything else is
replaced, and what it doesn't name stays.

```toml
[preset.teal_star]
name = "Teal star"          # shown under its swatch
kind = "star"               # star, sky, world, shell or system
order = 10                  # its place in the palette
description = "A cool blue-green star."
set = { color = [0.5, 1.0, 0.9], light = 3.0, kind = "A0" }

[preset.teal_world]
name = "Teal sea"
kind = "world"
set = { surface = { palette = "ocean", ocean = 0.9, clouds = 0.3, maps = { color = "maps/teal.jpg" } } }

[preset.teal_system]
name = "Teal star and sea"
kind = "system"
set = { jump_limit = 3000.0, star = { color = [0.5, 1.0, 0.9] }, sky = { nebula = [0.05, 0.2, 0.2] } }
clear = ["sky.band"]        # fields to take away first (a dotted path)
worlds = [
    { preset = "teal_world", orbit = { radius = 1600.0, angle = 30.0 }, size = 110.0 },
]
```

A `star` preset sets fields of the system's `star`, a `sky` preset of its `sky`, a `shell` preset
of a shell's `shell`; a `world` preset and a `system` preset set fields of the record itself. A
`system` preset's `worlds` are made with it when a new system is placed in the galaxy layout,
each from a `world` preset. Pictures a preset names are found as a world's maps are, from the top
layer down, so a plug-in's preset may use the base game's starter maps (`maps/starter/`) or its
own. Each preset is checked as the game loads: laid over a plain record of its kind, it must
still read.

## Things worth knowing

**Positions and sizes.** Everything in a system sits on a flat plane, in game units; its jump
limit is usually 2,500 to 3,500 out from the star. A world's `orbit` is its distance from the
star and its angle (degrees, clockwise from up). A world's `size` is how big it looks from the
flight plane, so a bigger number reads as a nearer, bigger world. `map` positions are on the
star map, where neighbouring systems are about 150 apart. Data positions with three
numbers are `[x, y, z]`: z is depth, positive behind the flight plane.

**Rare goods.** A commodity with `rare = true` is found only where a port's `exchange` lists it:
never in a trader's hold or as a job's cargo. With `steady = true` its price holds still: no
daily drift, and buying or selling doesn't move it.

**Every star pulls a little.** Ships coasting near a star drift in toward it. The pull is
strongest three of the star's radii out and falls with the square of the distance beyond it.
Under power, a ship never feels more than 5% of its thrust. A star's `pull` sets how hard it
pulls at its strongest, as speed gained a second (a Tern's full thrust adds 240). Leave it out
and the star's class (`kind`) decides: from 3.5 for an M star to 9 for an O star. `pull = 0`
turns it off. A system with a `[well]` has only the well's pull.

A disabled ship drifts in slowly. It comes to rest two and a half of the star's radii out,
where the pull lets go. If its shields are down, the star's radiation wears at its hull until
its emergency repairs get it going, with a warning on the screen. Radiation never takes a hull
below 4% of full, so the repairs always win.

**The star map is unlocked as you go.** It names a system, colours it by its government and
draws its lanes once the player has been there, or while a job of theirs ends there. A system one
lane from one they've been to is a grey dot with no name; anything farther off isn't drawn. A
route can only be planned along lanes the map shows. A scenario's start can put systems on the
map from the beginning (`charted = ["pell", "plumb"]`); list them all for a map that's known
from the start. A click on a charted system shows what's in it.

**The map's colours.** Each system's dot says what to expect there, in this order: a grey ring
with a hole in it, not yet visited (or charted by the start); red, its government wants you
(your standing with it is low enough that its ships fire on sight); orange, a hazard or a
secured system; white, no port; blue, a port whose government likes you (standing 10 or more);
otherwise a pale grey-blue.
A system is a hazard if its star is a gravity well or a flare star, or if it names one:

```toml
[system.sorrel_reach]
hazard = "a field of old mines"    # the map marks it orange; its facts say this
```

**Secured systems** are closed to strangers. The government's warships warn off any ship that
hasn't the system's ID code or a job that ends there, give it twelve seconds to turn back, and
then fire:

```toml
[system.sorrel_reach]
secured = { code = "sorrel_pass", warning = "Sorrel Reach is closed. Turn back, or be fired on." }
```

Leave `code` out and only a job lets a ship in. Give the system some of its government's patrols
(`traffic`): they're the ones who do the warning and the shooting.

**Wars.** Two governments where either names the other in its `enemies` are at war: their ships
attack each other on sight, and their warships (`role = "patrol"`) look for each other across a
whole system, so where both sides' fleets come (a system's `traffic.fleets`) they fight.
Knocking out one side's ship pleases the other side. A player who stays out of it is left
alone. Warships hunt pirates (`role = "pirate"`) across a whole system in the same way, so a
system's patrols are what keep its raiders down.

**Colours** are three numbers, red, green, blue, in linear light: usually 0 to 1; above 1
glows.

**Ships** are drawn by the game from their `look`: `style` is the people who built them
(`human`, `ossuin`, `kethra`, `vey`, `orrun`, `aumari`, `aura`), `seed` picks one of that people's
designs, `length` its size, `paint` and `trim` its colours, and `parts` asks for particular
engines, wings or fittings (see `ShipLook` in the reference). Try seeds until one looks right.

**Rings.** Any world can have rings, at any tilt: nearly edge-on they make a band across it
from side to side; turned up they stand across it. Their radii are in the world's radii:

```toml
rings = { inner = 1.3, outer = 2.45, tilt = 13.0, angle = -4.0, color = [0.78, 0.70, 0.58],
          outer_color = [0.55, 0.56, 0.58], opacity = 0.85, bands = 18.0, gaps = [0.58] }
```

`tilt` is how far they open toward you (0: edge-on, 90: face-on), `angle` turns them on the
screen (0: lying across, 90: standing up). The world shades its rings and the rings shade the
world, both from its star.

**Stations** are bodies with `kind = "station"`, built by the game from their `station` look,
the way ships are. You land on one as on a world, and the port works the same; the landing view
is its docking deck.

```toml
[body.lanthorn_quay]
kind = "station"
size = 70.0
station = { style = "ring", people = "human", seed = 4, spin = 4.0, lean = 38.0 }
```

`style` is the plan (`ring`, `spindle`, or `frame`: still being built); `people` is who built
it, and each people builds its own way: human wheels and spindles, Ossuin pearl shells on a glass
keel, Kethra reefs of ribbed rays, Vey urchins of dark needles, Orrun stepped fortresses, Aumari
clusters of seed pods. Leave `people` out and it's the people whose government holds the
station. `paint`, `trim` and `lights` default to its builders' colours.

**Who may land.** A body's `landing` is `anyone`, `government` (only its own government's ships)
or `nobody`. Most stations should be open to anyone, like any port: an ID code is off unless a
body asks for one. A body's `code` names the ID code it asks for: its government's ships and
pilots carrying the code may land, and no one else. In the base game only Keystone asks. `refused` replaces the words a refused pilot
hears ("Its docks are scaffolding, and the work crews wave you off.").

**Water worlds, ports under water, and worlds of fire.** A world with `ocean = 1` in its
`surface` has no land at all. Give it a landscape with `style = "underwater"` and the port is on
the sea floor: landing, the ship dives through the surface (the water closes over the view, the
light goes green, then blue, then dark), and the landing view is the deep, lit by the port's
`lamps`, with the ship on its pad tinted by the water. `depth` (metres, 20 to 2000; 300 if left
out) sets how dark it is down there; `frozen = true` puts a ceiling of ice overhead, cracked
where the light comes through, for a sea under a moon's shell. A world with `palette = "lava"`
is a world of fire: dark crust with lava glowing in its cracks and low ground, brightest on its
night side, so it shows across the system; its landing view (`style = "lava"`, the default for
the palette) is a black plain crossed by rivers of lava under a sky of smoke lit from below.

```toml
[body.sorrel_deep]
system = "sorrel"
name = "Sorrel Deep"
kind = "planet"
orbit = { radius = 1800.0, angle = 140.0 }
size = 90.0
surface = { seed = 4242, palette = "ocean", ocean = 1.0, clouds = 0.5, ice = 0.1, atmosphere = [0.45, 0.62, 0.95] }
services = ["refuel", "bar"]
landscape = { style = "underwater", depth = 180.0, lamps = [0.35, 1.0, 0.85] }
```

**Numbers.** The number keys pick a system's worlds, 1 to 9. A body's `order` gives its number
(`order = 1` makes it the system's main world); without one, worlds with a port come first, then
stations with a port, then the rest, the inner ones first.

**Keys in words.** Players can change every key, and fly with a game controller, so a text that
says "press L" may be wrong for them. Write `{key:<act>}` instead and the game names whatever
they have for it now: `press {key:land}` reads "press L" on the keyboard as it came, "press B" with
an Xbox controller in hand, and `press {key:autoland}` reads "hold B" there (a long press). It
works in a hail's `text`, a mission's `offer`, `accept`, `done` and `fail`, and an outfit's
`description`. The acts:

| Act | On the keyboard as it came |
|---|---|
| `turn_left`, `turn_right`, `thrust`, `reverse` | the arrows (or A, D, W, S) |
| `fire`, `fire_secondary` | Space, F |
| `secondary_next`, `secondary_previous` | Z, Shift+Z |
| `target_next`, `target_previous`, `target_hostile` | T, Shift+`` ` ``, R |
| `target_action`, `target_take` | none: a controller's (fire, or board a disabled ship; take it over) |
| `board`, `capture` | B, Shift+B |
| `world_next`, `world_previous`, `world_1` … `world_9` | Tab, Shift+Tab, 1 … 9 |
| `hail`, `orders`, `climb`, `mine`, `demand` | H, E, C, G, Y |
| `land`, `autoland` | L, Shift+L |
| `map`, `jump`, `autojump`, `follow` | M, J, Shift+J, P |
| `zoom_in`, `zoom_out` | =, - |
| `menu`, `report`, `builder` | Esc, F1, F2 |

**Asteroids and junk.** A system's `fields` fill it with rocks and old satellite parts. A field is
a belt round the star (`radius`, `width`, and a `span` of angles for an arc) or a cloud round one
body (`around`, with `radius` as how far out it reaches). `density` is pieces per 1,000 by 1,000
units, and the screen shows about 800 by 450 at the usual zoom, so about 10 is sparse, 40 thick
and 100 dense (2,000 pieces at most in a system). `junk` is the share that's junk, `sizes` the
rocks' smallest and largest radius, and `ore` the commodity a mining rig cuts from them:

```toml
[[system.my_system.fields]]
name = "The Tumble"
radius = 2600.0        # from the star
width = 600.0
span = [90.0, 270.0]   # only this arc, in map degrees
density = 45.0
junk = 0.1
sizes = [5.0, 22.0]
color = [0.45, 0.4, 0.36]
ore = "ore"
```

Flying into a piece takes a little off the shields (the scenario's `rules.bump`, 8 at most) and
never harms the hull; big rocks split. An outfit with `mining` (tons a second) lets the player
catch a rock with G and mine it into the hold. Players who have visited a system see its fields
on the map.

**Orchards.** A field's pieces can be trees instead (`pieces = "trees"`), and any field can stand
`still` and be laid out in `rows`: a piece every `rows` units along rows that far apart, an
orchard's grid, in place of `density`'s scatter. Still pieces don't drift or turn and are never
broken or knocked aside; a ship that runs into one bounces off. The mining gear works one where
it stands, and leaves it standing, bare, once there's nothing left on it (`ore` is what it gives:
apples, say); it bears again the next time the player comes to the system. `words` gives the
gear the field's own words, so a tree shaker shakes trees rather than cutting rocks: `{what}` is
the name of what the field gives, `{tons}` about how much is on a piece, `{got}` how much went
into the hold, and any left out are the words for rocks:

```toml
[[system.my_farm_inside.fields]]
name = "The old orchard"
around = "my_farm_town"      # round a town, out to `radius`
radius = 500.0
rows = 40.0                  # a tree every 40 units, in rows 40 apart
density = 0.0
sizes = [7.5, 10.0]          # the trees' radius, smallest and biggest
color = [0.10, 0.24, 0.06]   # their leaves
pieces = "trees"
still = true
ore = "apples"
words = { caught = "The shaker grips the trunk: about {tons} t of {what} up there.", done = "You shake the tree bare: {got} t of {what} drop into the hopper.", let_go = "The shaker lets the tree go.", none = "No tree ahead: drive up to one, nose first.", bare = "That one's been picked bare.", full = "The hopper's full: the shaker lets the tree go." }
```

Trees stand on the ground inside a shell (below); anywhere else they float, as rocks do.

Rocks never strike a world: near one they swing round its edge and away. A body with a `shield`
is the exception. It stands in a thin glassy bubble, the rocks of a field round it circle it and
sink slowly until they burst against the bubble, and strays drifting near are drawn in:

```toml
[body.my_rock.shield]
color = [0.5, 1.05, 1.45]   # brighter than 1 glows
reach = 1.55                # how far out, against the body's radius; a stretched one needs more
pull = 3.5                  # how fast its own field's rocks sink toward it
```

A shield can also **keep ships out**. With `refused`, nobody lands through it while it's up, and
the player is told those words; with `when`, it's up only while that holds, so a switch's flag
(see **Switches**) or a mission can bring it down:

```toml
[body.my_rock.shield]
color = [0.85, 0.40, 1.30]
reach = 1.35
pull = 0.0
when = "not flag.my_rock_shield_down"   # up until the flag is set
refused = "My Rock's shield is up: nothing lands through it."
```

**A port the player can dominate** has a `dominion`. With the port targeted, the player demands
tribute (Y); it refuses and its defenders lift off, wave after wave; when every wave is beaten,
the next demand is met and the port pays its `tribute` every day after, collected as the player
lands (up to thirty days' worth). A dominated port always lets the player land, and its port tab
offers to set it free again. Leave `dominion` out and the port can't be made to pay.

A port won't take the player seriously until they've taken out (disabled or destroyed) enough of
its government's own ships: `kills`, or the scenario's `rules.dominate_kills` (10 in the base
game); a port with no government counts anyone's. Until then it says its `scoff` and the player
is told how many more it wants.

Its defenders are the port's own unless you say otherwise: its government's warships, else armed
ships of the people who live there, lightest first. Name `hulls` to choose them (lightest first;
each wave takes `per_wave` of them in turn, later waves starting further down the list), or
`fleets` for one fleet a wave. `per_wave` is the first wave's size (absent: one of each hull
listed, or two of the port's own) and `grow` how many more each wave after it brings, up to 24.
The builder (F2) has all of this under *dominion*, with a preview of every wave.

```toml
[body.my_town.dominion]
hulls = ["bollard", "awl"]  # flying for the port's government; or fleets = [...], one a wave; or neither
waves = 3
per_wave = 2                # the first wave's ships
grow = 1                    # each wave after brings one more: 2, 3, 4
kills = 15                  # of its government's ships, before it fears you
scoff = "The harbourmaster laughs. \"Come back when you've hurt someone.\""
tribute = 700               # credits a day
cost = 6.0                  # standing lost with its government on the demand, and again when it yields
codes = []                  # ID codes it hands over when it yields
refuse = "The town's towers go dark, and two ships rise from the square."
yields = "The mayor yields, in front of everyone. 700 cr a day."
collect = "The town pays {tribute} cr."
```

**A world covered in habitats.** A world with no air can have `habitats`: great spheres of every
size set over its bare ground, joined by walkways in a net, some with a lamp glowing on top, and
where a landing touches down the greatest of them, crowned with a dome. They're drawn with the
world, lit as it is (dim on its night side), and turn with it. Give the world no atmosphere and
no clouds. A port's `port_name` names the port apart from the
world: the player lands at it, and the spaceport shows it with the world's name under it.

```toml
[body.my_rock]
# ...as any world, with atmosphere = [0.0, 0.0, 0.0] and clouds = 0.0 in its `surface`
port_name = "Bubbletown"     # the port's own name (absent: the world's)

[body.my_rock.habitats]
count = 1200                 # how many spheres, 1 to 3000
size = 0.035                 # the biggest one's radius against the world's, 0.005 to 0.1
spread = 180.0               # degrees from where you land: 180 covers the whole world
lamps = 0.3                  # the share with a lamp on top
links = true                 # walkways between them
capitol = true               # the great domed one where you land
```

**Switches.** A `[switch.<id>]` is a plate on a mast standing off a world or station, with a big
lever and its two words lit beside it. The player throws it by nudging it with their ship (the
ship bumps off): it sets its `flag` for good, its `said` line shows, its `hail` is heard, and
its `effects` happen, anything a mission's can do: credits, standing, a port's feeling, flags,
ID codes, the news. It shows thrown from then on. With `when`, it's only there while that holds
(after a mission, say, or until some other flag is set). Like everything near a world, it's
seen where the world is seen, so it shifts a little as the view moves.

```toml
[switch.sorrel_beacon]
body = "sorrel"              # the world or station it stands by
at = 300.0                   # where round it: degrees clockwise from the top
out = 1.8                    # how far out, in the body's radii as it looks (its shield's), 1 to 6
size = 30.0                  # how tall the plate is, 5 to 400
flag = "sorrel_beacon_lit"
off = "DARK"                 # its words, before and after (OFF and ON by default)
on = "LIT"
said = "The cutters' beacon flickers on. Somewhere below, somebody cheers."
effects = { ports = { sorrel = 3.0 }, news = "Sorrel's beacon is lit again: a passing pilot threw the switch." }
when = "done.sorrel_beacon_job"   # optional
```

A switch with `reveals = true` gives the player away as they throw it: a cloak (see **Cloaking
devices**) drops, and the warships of the body's government (else the system's) that are in the
system turn on the player for as long as they're there. In a closed (`secured`) system the
warnings are over, too.

**Megastructures: shells round stars.** A body of `kind = "shell"` is a shell built round its
system's star, a Dyson sphere: so vast it lies behind the plane under the star, its curve filling
much of the view, with the star shut inside. Inside it is another system (its `interior`), which
the player reaches by landing on the shell: the ship dives into its gate and comes out of the gate
inside. The shell's own `orbit` and `size` are its gate's: where on the plane you fly to go in,
and how big the gate looks.

```toml
[body.husk]
system = "my_system"
name = "The Husk"
kind = "shell"
orbit = { radius = 1400.0, angle = 200.0 }   # the gate; no farther out than 0.8 of `radius`
size = 70.0

[body.husk.shell]
interior = "husk_inside"     # the system inside
radius = 4800.0              # how big it is outside
clearance = 560.0            # how far behind the plane its nearest point lies
inner_radius = 9000.0        # inside: the inner face's radius (how far round it goes)
reach = 5200.0               # inside: how far north and south ships may fly (at most 0.8 of inner_radius)
altitude = 360.0             # inside: how far below the ship the face lies, 150 to 3,000
seed = 7                     # picks its pattern of plates, lights and open panels
hull = [0.085, 0.08, 0.078]  # outer plates
heat = [0.95, 0.2, 0.05]     # waste heat glowing from its radiators
lights = [1.0, 0.7, 0.38]    # beacons on its seams and round its gate
leaks = 0.45                 # how much starlight leaks out through open panels, 0 to 1
power = 1.0                  # how much still runs, 0 to 1: lights, and the plates holding air
ruin = 0.0                   # how far it has fallen apart, 0 to 1: plates gone, the inside dead
land = [0.34, 0.28, 0.2]     # inside: bare ground and old plates
growth = [0.11, 0.24, 0.08]  # inside: what grows there
water = [0.03, 0.09, 0.14]   # inside: its seas

[system.husk_inside]
name = "Inside the Husk"
star = { kind = "K2", color = [1.0, 0.8, 0.58], radius = 190.0, light = 3.6, position = [0.0, 0.0, 260.0] }
```

The system inside has no `links` (and no lane may lead to it) and needs no `map`: it shows on the
map where its shell's system is. On its inner face lie exactly one body of `kind = "gate"`, the
way back out (anyone may use it, and it has no port), and up to eight of `kind = "settlement"`,
towns that work like any port (services, exchange, government, landing rules). Inside, ships fly
low over the inner face, all the way round it east and west, and are turned back toward the
poles past `reach`. So the gate and the towns have a `face` instead of an `orbit`: where on the
face they lie, in degrees, and for a town how built up it is (0, a few low roofs, to 1, a city of
towers; 0.4 if left out):

```toml
[body.husk_gate]
system = "husk_inside"
name = "Husk Gate"
kind = "gate"
face = { longitude = 0.0, latitude = 0.0 }
size = 60.0

[body.cinder]
system = "husk_inside"
name = "Cinder"
kind = "settlement"
face = { longitude = 35.0, latitude = -12.0, buildings = 0.7 }   # latitude within reach
size = 55.0
```

A settlement's landing view looks up across the inside at the far side of the shell, with the star
as its sun; give it a `[body.<id>.landscape]` with `style = "shell"` to set the sun's height,
the ground's colour and the port's lamps. Inside there's no jumping: the player sets a course
on the map (the outside system's lanes) and leaves by the gate first; the jump key targets the
gate, and L flies there and out. Traffic inside comes and
goes through the gate. `--check-data` says if any of this is wrong. One shell to a system. The
base game's Athanor and Hollow, in `data/systems/athanor.toml`, are a worked example.

An **abandoned** shell is the same record with its `power` and `ruin` turned down: at
`power = 0.15` and `ruin = 0.8` (the base game's Gloam, in `data/systems/gloam.toml`) most of
its beacons are dark, plates are gone so the star blazes out through the gaps, and inside most
of the face is scorched bare and open to the stars in places, with the towns on the patches
that still hold. Give it a field of junk (`junk = 1.0`) for its plates adrift.

The Builder (F2) makes one in a click: *+ Dyson sphere* builds a shell round the star of the
system you're in, its gate where your ship is, with the system inside, its gate and a town;
inside, *+ Town here* adds another. Save, and they're in your plug-in.

#### A farm inside a shell

A shell's inside can be one great farm instead of the builders' plates: `ground = "farmland"`.
Its face is pasture, ploughed and planted strips, hay and orchards behind hedgerows, with dirt
lanes and ponds, close under the ships, and no cloud; its towns are farms, barns and yards.
Farmland is laid out in the plane's own units, its fields `field_size` across however big the
shell, so give it an enormous `inner_radius` (the face lies flatter) and a tiny `altitude` (the
ships drive over it rather than fly over it): with an `altitude` of 4 or so a ground vehicle's
wheels sit on the grass. The lower the face, the bigger it must be, or its curve rises through
the plane at the edges of the view: `inner_radius` at least 3,125,000 / `altitude`
(`--check-data` says). At that size a degree is thousands of units across, so the towns lie a
small fraction of a degree from the gate:

```toml
[body.my_farm.shell]
interior = "my_farm_inside"
radius = 4200.0
ground = "farmland"
field_size = 280.0           # how wide its fields are
inner_radius = 900000.0      # (a degree is about 15,700 units across)
reach = 2600.0
altitude = 4.4               # about half a tractor's height
land = [0.27, 0.19, 0.11]    # the soil
growth = [0.12, 0.25, 0.065] # the grass
water = [0.04, 0.10, 0.12]   # the ponds

[body.my_farm_town]
system = "my_farm_inside"
name = "Hayloft"
kind = "settlement"
face = { longitude = 0.06, latitude = 0.01, buildings = 0.3 }   # about 900 east of the gate
size = 90.0
```

A field of trees `around` a town (above) stands on the ground in its rows, with mown grass and a
hedge drawn round it as far as it reaches. A tractor is a hull like any other: slow, with no
guns, `look.lean = 0` so it doesn't bank in its turns as a ship does, a `model` of its own (see
[Models from a 3D program](#models-from-a-3d-program)), an outfit with `mining` to shake the
trees, both `sold_at` the farm towns. The Orchard's farm, in its `data/farm.toml`, is a worked
example; its tractor, the Tiller, is `models/orchard/tiller.glb` (open it in Blender to see how
it's put together: `paint` and `trim` materials, and an `engine.exhaust` empty, so its engine
shows at the top of the exhaust pipe).

**ID codes** are `[code.<id>]` records: a government's, sold at its halls (ports with the `hall`
service) to pilots with the standing it asks, issued free at a higher standing, or given by a
mission (`on_done = { codes = ["meridian_id"] }`; `revoke` takes one away):

```toml
[code.meridian_id]
name = "Directorate ID code"
government = "meridian"
price = 12000          # at its halls; 0: never sold
standing = 10.0        # needed to buy it
issued_at = 40.0       # given free on landing at its ports from this standing
```

**Shipyards** sell ships at ports with the `shipyard` service. A yard sells the ships of the
peoples who live in its system, a government's warships only at its own yards, and independent
yards' hulls everywhere, up to the port's `tech`. In order, a hull is:

- never sold if it's `unsold`;
- with `sold_at`, sold only at those ports (body ids), whoever lives there and whatever their
  tech: `sold_at = ["my_farm_town"]` for a farm's tractor;
- never sold if its `tech` is above the port's;
- `built_for` a government (its own warship): sold only at that government's yards, and only
  if it has a `min_standing` or a `min_rank` (without one, never);
- `built_for` a mercenary company (a faction with `company = true`): sold at the yards of the
  governments its `sold_by` names (every yard, without one), again only with a `min_standing`
  or a `min_rank`;
- with `sold_by`, sold only at those governments' yards;
- with `independent = true`, sold at every yard;
- otherwise sold where its people (its `look.style`) live: at any port in the system.

A hull or an outfit with `min_standing` is sold only to captains with that standing, and one
with `min_rank` only to captains who hold that rank (counted from 1, the faction's first rank)
in its career (see *Careers and oaths*). Both are measured with the faction a hull is
`built_for`, else the yard's government (for an outfit, the port's government). The yard and
the outfitter list it all the same, with the standing or rank it wants, so the player can see
what's ahead:

```toml
[ship.longshot]
name = "Longshot"
built_for = "harbor_league"    # the League's own warship...
tech = 3                       # ...at its yards of tech 3 or more...
min_standing = 20.0            # ...to captains with a standing of 20 with it
# ...
```

Who lives at a port is its `peoples` list; without one, the people whose government runs it,
else (a station) the people who built it, else humans:

```toml
[ship.dart]
name = "Dart"
independent = true             # a small fighter from the independent yards: sold anywhere
# ...

[body.marram]
peoples = ["human", "kethra"]  # its yard sells both peoples' ships
```

The player trades their ship in: their cargo, passengers and name come across, the outfits they
added stay with the old ship and the yard buys them. A ship costs its `price`, unless the
scenario's `rules` set a flat `ship_price` (the base game's demo sets 10,000, to try them all).

**Patched ships.** A hull with `look.patchwork` (a list of species ids) is thrown together from
other peoples' ships, as the Shroud's are: the generator bolts a piece of a ship of each people
listed onto it (half a hull on a flank, an engine block, a prow, a wing) and patches the whole
hull in mismatched colours, primer, red oxide, bare metal and other ships' paint:

```toml
[ship.scrapper.look]
style = "kethra"
length = 20.0
paint = [0.30, 0.26, 0.22]
trim = [0.75, 0.52, 0.05]
patchwork = ["human", "vey"]
```

Its captain, when it hails, is any of the peoples its pieces came from.

**Ships designed by hand.** A hull's `look.pieces` are pieces you place yourself, each a
[Piece](reference.md#piece): a hull `section` (narrowing to a point with `taper = 0`, for a
nose), a `pod`, a `block`, a `wing` or a `fin` (its tip shorter by `taper`), an `engine` (its
people's nozzle and flame), a `turret`, a `dish`, a `canopy` and a `lamp`. Each has a place
(`at`: right, up and back), a `size` (across, high and long), a `turn` (degrees about up, across
and along), and may be `mirror`ed on the other side, finished in `paint`, `trim`, `dark`,
`metal`, `glass` or `glow`, given a number of `sides`, and drawn another people's way. Places
and sizes are in hull lengths, so the pieces grow and shrink with `length`. They're drawn on top
of the generator's hull; with `generated = false`, they're all there is: the ship is all your
own, lit, panel-lined and worn like the game's own, and the spray shop repaints its paint and
trim. The builder's **Ships and stations** page places them with sliders, as you watch:

```toml
[ship.kite.look]
style = "human"
length = 26.0
paint = [0.82, 0.82, 0.80]
trim = [0.95, 0.62, 0.18]
generated = false
pieces = [
  { kind = "section", at = [0.0, 0.0, 0.17], size = [0.14, 0.1, 0.66] },
  { kind = "section", at = [0.0, 0.0, -0.33], size = [0.14, 0.1, 0.34], taper = 0.15 },
  { kind = "canopy", at = [0.0, 0.05, -0.22], size = [0.07, 0.05, 0.14] },
  { kind = "engine", at = [0.05, 0.0, 0.44], size = [0.07, 0.07, 0.12], mirror = true },
  { kind = "wing", at = [0.06, -0.01, 0.16], size = [0.36, 0.02, 0.3], taper = 0.35, mirror = true },
  { kind = "fin", at = [0.05, 0.04, 0.38], size = [0.015, 0.15, 0.16], turn = [0.0, 0.0, 22.0], mirror = true },
  { kind = "pod", at = [0.41, -0.01, 0.2], size = [0.035, 0.035, 0.24], mirror = true, finish = "trim" },
]
```

**Hardpoints: where outfits attach.** A hull's `look.hardpoints` say where its outfits go, each
a [Hardpoint](reference.md#hardpoint): what it `takes` (outfits that attach `fixed`, as a
`turret`, on a `pylon` or `flush`), where it is (`at`, in hull lengths, as pieces are), and
whether it's a pair, `mirror`ed on the other side. Outfits fill them in turn, one each: first
those drawn their own way (an outfit's `look`, at the first free hardpoint of the kind it
attaches), then the fittings each people draws: a gun or a beam at a `fixed` one, a turret at a
`turret` one, a launcher at a `pylon` one. On a generated hull, an outfit that finds none is
drawn where its people puts it; on a hull of pieces alone (or a
[model](#models-from-a-3d-program) without hardpoints) it isn't drawn. And the shots start there:
fixed guns fire from the `fixed` and `flush` hardpoints, taking turns, turrets from the `turret`
ones and missiles from the `pylon` ones. The builder's page adds them, moves them with sliders
and draws what each takes, the one you pick blinking.

```toml
[ship.kite.look]
# ...as above, then
hardpoints = [
  { takes = "fixed", at = [0.3, 0.0, 0.12], mirror = true },   # out on the wings
  { takes = "turret", at = [0.0, 0.06, 0.05] },                 # on the back
]
```

**Ship lamps.** A hull can carry lamps that shine in every direction and cast real light: on its
own hull, on ships flying near it, on the dust it passes, and on a world below it (a pool of
light on the ground, and the real thing as it dives in to land). Aura hulls always carry them;
any other hull gets them with `look.lamps`:

```toml
[ship.lamplighter.look]
style = "human"
length = 40.0
paint = [0.6, 0.6, 0.62]
trim = [0.9, 0.7, 0.3]
lamps = { count = 4, color = [1.0, 0.85, 0.6], light = 1.0, reach = 250.0 }
```

All four are optional: `count` (1 to 8; an Aura hull carries more the bigger it is), `color`
(the people's own light), `light` (how bright; 0 puts them out, as for a ship running dark) and
`reach` (how far the light carries, in world units; about four lengths by default). Each ship
and world takes the light of the six lamps nearest it, and up to 63 shine at once, the nearest
to the view first, so a crowd of lamps costs little. They show best where it's dark: under
Nightglass's sun, which nobody can see.

**Jump trails.** A hull or an outfit can have a `jump_trail`: as the ship burns to jump out of a
system it lays a broad ribbon flat behind it, which hangs there a few seconds after it's gone,
fading. An outfit's trail wins over its hull's, so selling one is selling a look. The pattern is
`plain` (a glowing streak), `stripes` (the first colour down the middle, the last at the
edges), in one to three colours, or `rainbow` (red at one edge to violet at the other, with no
colours needed). `burn` makes the ship burn harder as it jumps: at 60, it's out of sight in a
blink.

```toml
[outfit.sorrel_frost_streamer]
# ...as any outfit
jump_trail = { pattern = "stripes", colours = [[0.8, 0.92, 1.0], [0.35, 0.6, 0.95], [0.12, 0.25, 0.6]], width = 0.7, glow = 1.2, linger = 6.0 }
```

`width` (0.2 to 4, against the ship's own width), `glow` (0.1 to 4), `linger` (seconds it hangs
after the ship's gone, 0 to 60; 8 by default) and `burn` (1 to 100; 1 by default) are optional.

**Wakes.** A hull's `wake` is a ribbon it leaves behind it wherever it flies, not just as it
jumps: bright at the ship, fading toward its far end, and following every turn. `length` is in
the ship's own lengths (0.5 to 20; 3 by default); the pattern, colours, `width` and `glow` are a
jump trail's.

```toml
[ship.sorrel_comet]
# ...as any hull
wake = { pattern = "rainbow", width = 0.8, length = 4.0 }
```

**Tunes as a ship arrives.** A hull's `arrival` names a sound to play as one of its ships comes
into the system (out of hyperspace, through a wormhole or a gate; the player's own too). It
plays with the music, at the music's volume: `seconds` of it (absent: all of it), swelling in
over `fade_in` (half a second by default, so it never startles), faded out over the last `fade`
of those (2.5 by default), at `volume` (0 to 1). One tune plays once at a time, however many
ships bring it. Keep tunes quiet: they're heard over the game.

```toml
[sound.sorrel_fanfare]
file = "sounds/fanfare.ogg"

[ship.sorrel_herald]
# ...as any hull
arrival = { sound = "sorrel_fanfare", seconds = 8.0, fade = 2.0, volume = 0.8 }
```

**Ships that only pass through.** A population with `passing = true` sends ships that come in
from hyperspace, cross the system and jump out by the lane most nearly opposite where they came
in, never landing. A hull's `no_answer` is what a captain sees hailing one of its ships when
nobody answers (`no_answer = "Nobody answers. Only static."`).

**Drives.** An outfit with a `drive` lets a jump go where the lanes don't. With `reach`, a course
can be set for any system up to that many lanes away along the lanes on the captain's map, and
one jump goes all the way, past the systems between without stopping in them. With `anywhere`, a
course can be set for any system the captain has been to, lanes or none, in any galaxy they know
(never into a shell). A lane next door is still jumped the usual way; the drive takes over only
where no lane reaches, and the map rings the systems it can reach. Each jump with it burns `fuel`
jumps' worth, however far it goes, lays its own `trail` (as a `jump_trail`, over any other) and
says its `engage` words (blanks: `{drive}`, `{to}`, `{ship}`, `{pilot}`). The base game sells a
Hyperdrive that reaches three lanes for one jump's fuel.

```toml
[outfit.sorrel_long_reach]
name = "Long Reach Drive"
price = 250000
space = 6
tech = 3
max = 1
drive = { reach = 2, fuel = 1.5, engage = "The {drive} spools up: two lanes in one, to {to}." }
```

`reach` (1 to 20; 1 by default), `anywhere` (false by default), `fuel` (0.1 to 10; 1 by default),
`trail` and `engage` are all optional.

**Sold in one place.** An outfit's `sold_at` names the ports that sell it (body ids), whatever their
tech level, and nowhere else sells it: `sold_at = ["sorrel"]`.

**Drawn its own way.** An outfit's `part` is one of ten fittings each people draws its own way.
Its [`look`](reference.md#fittinglook) draws it with pieces of its own instead, the same
[pieces](reference.md#piece) a hull is built from, in lengths of the fitting, its front toward
the ship's nose. `attach` says how it sits, which says where it goes on each hull (at the hull's
first free [hardpoint](reference.md#hardpoint) of that kind, if it has any): `fixed`
(a pair along the sides, where fixed guns go), `turret` (on the hull's back), `pylon` (raised on
a strut, where launchers go), `flush` (set into the sides) or `inside` (not drawn). On the left
side it's mirrored; a second outfit that attaches the same way sits behind the first.

```toml
[outfit.sorrel_ice_plate]
# ...as any outfit
part = "armor"                    # still drawn so, where its look can't go
look = { attach = "flush", length = 6.0, pieces = [
    { kind = "block", at = [0.0, 0.0, 0.0], size = [0.2, 0.3, 0.95], finish = "glass" },
    { kind = "block", at = [0.0, 0.16, 0.0], size = [0.22, 0.05, 1.0], finish = "trim" },
    { kind = "block", at = [0.0, -0.16, 0.0], size = [0.22, 0.05, 1.0], finish = "trim" },
] }
```

**Used up as it's bought: star maps.** An outfit with `on_buy` effects isn't fitted: buying it
does what its effects say, once, and it's gone (it takes no space and can't be sold back). The
base game's Star Map charts every system within three jumps of the port, as if the player had
been told the way:

```toml
[outfit.sorrel_chart]
name = "Sorrel Survey"
price = 1500
sold_at = ["sorrel"]
on_buy = { chart_within = 2 }
description = "The ice skaters' chart of the lanes round Sorrel, two jumps out."
```

Any effects can carry `chart_within = n`: every system within n jumps of where the player is,
along the lanes, goes on their map, named, with its lanes. It never reaches past a wormhole or
into a hidden system. Charted isn't visited: a system's belts and its fuel wait until they've
been. While the map already shows everything an `on_buy` outfit would chart (and it does nothing
else), the outfitter won't sell it.

**Cloaking devices.** An outfit with a `cloak` lets the player fade their ship out of sight with a
key (V by default). Other ships can't see or target it unless they come within `reveal`; a
closed (`secured`) or wary system's warships give no warning and open no fire on what they can't
see, until one of them comes that close. While it's on, the energy drains by `drain` a second and
neither energy nor shields recharge, so a ship's energy over `drain` is how long it can stay
hidden. Firing, being hit or running out of energy drops it, and then it rests for `rest`
seconds. It stays on through a jump, so a ship can arrive already hidden; landing turns it off.

```toml
[outfit.sorrel_mantle]
name = "Sorrel Mantle"
price = 60000
space = 4
max = 1
cloak = { drain = 4.0, reveal = 320.0, fade = 1.2, rest = 6.0 }   # all optional
```

`reveal` goes from 50 to 2000, `fade` (seconds to fade out and back) from 0.2 to 5, `rest` from 0
to 30.

**Ships full of something.** An explosion's `spray` throws out what the hull was full of: drops
flung every way, slowing as they spread, and clouds of fine spray round the blast. The base
game's Hadal ships are full of water, which freezes into glittering ice; the Firn's ships are ice
and shatter. A hull whose explosion sprays vents a little of it when it's knocked out, too.

```toml
[explosion.sorrel_tanker_burst]
size = 60.0
color = [0.9, 1.1, 1.4]
duration = 1.6
sparks = 20
ring = true
debris = 10
# color: the fluid's, as it catches the light; drops: how many (up to 600); speed: how fast,
# in the blast's sizes a second; linger: seconds it lasts; mist: 0 (none) to 1; freezes: turns
# to ice crystals as it spreads.
spray = { color = [0.50, 0.80, 1.0], drops = 300, speed = 2.6, linger = 10.0, mist = 0.8, freezes = true }
```

Give it to a hull with `explosion = "sorrel_tanker_burst"`. Fuel or coolant would want another
colour, and `freezes = false`.

**Guns, turrets and secondary weapons.** Space fires every gun and beam on the ship. A gun fires
straight along the nose, always. A weapon with `turret = true` turns to lead the target, and holds
its fire when nothing's targeted or the target is out of its reach. Missiles and fighter bays are
secondary weapons: F fires the one selected, and Z picks the next (Shift+Z the one before). Any
weapon can be made a secondary, or a missile launcher made a primary, with `secondary`:

```toml
[weapon.sorrel_flare_gun]
# ...as any weapon
secondary = true      # on F, not Space
```

**Rocks, stray fire and aim.** A bolt or beam stops at the first asteroid or piece of junk in its
way (the weapon's `explosion` goes off there), so a belt is cover. A shot hits any ship it meets
but its own side's (friends, allies, and the player's own escorts and fighters), not only the one
it was fired at; a stray hit angers only the ship it hit, and costs no standing. Missiles flying
among rocks lose their lock now and then and fly on wild. An outfit's `jammer` (0 to 1) turns that
share of the homing weapons fired at its ship aside; several add up, to the rules' `jam_most` at
most:

```toml
[outfit.sorrel_chaff_pod]
name = "Chaff Pod"
price = 9000
space = 2
max = 3
jammer = 0.25     # a quarter of missiles lose the ship
```

How easy all this is lives in the scenario's rules, `[scenario.<id>.rules.gunnery]`: how near the
nose the player's fixed guns help onto the target's lead (`assist`, degrees; 0 for none), how much
wider than a ship the player's shots hit (`margin`), how far off other ships aim by role
(`aim_patrol`, `aim_pirate`, `aim_trader`, degrees), the jammers' cap (`jam_most`) and how much
rocks muddle missiles (`muddle`, a chance a second for each piece within `muddle_reach`). A total
conversion can make its fights as hard or as kind as it likes.

**Fighter bays.** A weapon with `kind = "bay"` launches ships instead of shots: each time it fires,
one of the fighters aboard (its `ammo`, an outfit) flies out as a ship of the hull it `launches`.
`holds` is how many fighters each bay takes, and the outfitter sells no more than the bays hold.
The player's fighters fly with them as escorts and follow their orders; another ship's fight its
target, come home when the fight's done or they're badly hurt, and dock: one more fighter in the
bay, mended. A fighter whose carrier is destroyed flies off on its own. Fighters out as the
player lands or jumps come aboard; one left disabled is lost. A bay is built into the hull, so it
takes no gun or turret mount, only space.

```toml
[weapon.sorrel_skiff_bay]
name = "Skiff Bay"
kind = "bay"
launches = "sorrel_skiff"     # a hull
ammo = "sorrel_skiff_craft"   # an outfit: the fighters aboard
holds = 2
reload = 2.0                  # seconds between launches
range = 2400.0                # how far off a carrier starts launching at its target

[outfit.sorrel_skiff_bay]
name = "Skiff Bay"
weapon = "sorrel_skiff_bay"
space = 16
price = 40000

[outfit.sorrel_skiff_craft]
name = "Skiff"
space = 0
price = 8000
```

A hull can carry bays and fighters from the yard like any weapon: `weapons = { sorrel_skiff_bay
= 1 }` and `outfits = { sorrel_skiff_craft = 2 }`. A launched fighter takes its carrier's
government.

**Taking ships.** A disabled ship can be taken by boarding it (Shift+B instead of B): the
player's crew against its crew. A hull's `crew` is how many fight for it (absent: one for every
12 tons of `mass`); a government's warship (`built_for`) fights twice as hard; `no_capture =
true` means it can't be taken at all. A ship taken flies with the player as an escort, crewed by
their own people and paid nothing; the repair yard mends it with the player's ship. Taking a
ship angers its government, and a crew that has fought the player off once won't give up.

**Escorts on jobs of their own.** Each mission computer marks at most one of the jobs it posts as
one an escort of the player's can run for them. Only cargo and passenger runs can be; a mission's
`contract` says whether its jobs may (absent: those posted on the mission computer that aren't
`once`; `contract = false` keeps a mission for the player alone). At a port whose government
thinks well enough of the player, an escort is sent on it: gone a day a jump each way, it falls in
with the player at their next landing after that, bringing their share of the pay. The scenario's
rules set the terms, `[scenario.<id>.rules.contracts]`: `share` (the player's profit, after the
escort's fuel and expenses: 0.15) and `standing` (with the port's government, 20).

Escorts' holds also carry the player's trade goods, bought into the player's own hold first; goods
aboard an escort away on a job can't be sold until it's back.

**A blinding star.** A star with `look = "blaze"` (Candor's) blinds: a white-hot disc, a great
corona with long spikes, glare over the whole view, and worlds and ships lit hard with black
shadows. Give it a high `light` (Candor's is 5); the flight panels darken in its system so they
stay readable.

**A nearly black sun.** A star with `look = "dark"` (Cinder's, a brown dwarf) is a disc nearly as
black as the sky: sooty cloud with dull red embers in the cracks and a thin dark-red rim. Give it
a dull red `color` and a low `light` (Cinder's is 0.45); it shows best against a nebula's glow.

**A dying star.** A star with `look = "dying"` is an ember: a dull red disc with darker plates
across it, too weak to light its own worlds. Give it a low `light` (Ebb's is 0.08) and give the
sky a `band`, the galaxy seen edge-on, with some `light` of its own: then the band is what lights
the system, faintly and coldly from one side, catching the rocks of its belts:

```toml
[system.sorrel_reach]
star = { kind = "cooling ember", color = [0.9, 0.32, 0.16], radius = 80.0, light = 0.08, position = [0.0, 0.0, 240.0], look = "dying" }
sky = { seed = 91217, density = 0.9, band = { color = [0.78, 0.84, 1.0], glow = 0.85, heading = 35.0, light = 0.42 } }
```

`glow` is how bright the band shows in the sky (0 to 1), `heading` which way it runs (degrees on
the map, 0 up the screen), and `light` how much it lights, on the scale of a star's `light`. Any
sky can have a band; without `light` it only shows.

**A flare star.** A system with a `flare` has a star that now and then swells, flickers and
throws out a pulse that sweeps across the system. Every ship it passes goes dark: shields down,
engines dead, computers rebooting. The player's console goes dark too, all but the radio. A ship
on a pad is safe, and so is a hardened one: one with an outfit with `hardened = true`, or from a
population with `hardened = true` (the people who live by such a star):

```toml
[system.sorrel_reach]
flare = { every = 80.0, first = 9.0, warn = 5.0, outage = 30.0, speed = 3000.0, color = [1.0, 0.62, 0.42] }

[outfit.sorrel_shielding]
name = "Sorrel Shielding"
price = 12000
space = 3
max = 1
hardened = true
```

`every` is the seconds between pulses, `first` the seconds from arriving to the first, `warn` the
seconds the star swells first, `outage` how long a ship stays dark, `speed` how fast the pulse
sweeps out (units a second); `alert` changes the warning that flashes up. All are optional. The
map marks a flare star's system as a hazard. A hail with `on = "emp"` (see **Hails**) comes as the
pulse knocks the player out.

**Firestorms.** A system with `storms` has a ring of burning vortices circling its star, each
turning on itself in a cloud of fire as it goes round. Ships drop out of hyperspace in the calm
eye inside the ring, and the jump limit lies beyond it, so the only way out is through: a storm
shoves a ship round with its swirl, turns it, and burns its shields, then its hull, though never
below `floor` of the hull, so it can't disable or destroy anyone. The storms show on the radar,
and gaps open and close between them as they go round at their own paces. Put the jump limit
beyond the ring (`--check-data` warns if it isn't):

```toml
[system.sorrel_reach]
jump_limit = 4500.0

[system.sorrel_reach.storms]
eye = 1400.0              # the calm eye, where ships drop in
ring = [1850.0, 3700.0]   # the storms' centres lie between these distances from the star
count = 30
sizes = [320.0, 700.0]    # the smallest and largest storm's radius
drift = 45.0              # how fast they go round the star
swirl = 150.0             # how hard one shoves at its heart (a Tern's thrust is 240)
spin = 0.65               # how fast they turn, radians a second (negative: the other way)
heat = 28.0               # shield points a second at the heart; half that from the hull after
floor = 0.35              # a storm never takes a hull below this share
colours = [[2.6, 1.6, 0.5], [1.5, 0.4, 0.08], [0.32, 0.07, 0.03]]
arrival = "You drop out of hyperspace into the eye of the storms. The jump limit lies beyond them."
caught = "Caught in a firestorm! Burn hard for clear space."
```

Everything but `ring` has a default. `colours` are the hottest streaks, the body and the smoky
edge (linear RGB, brighter than 1 to glow). A fiery sky (a strong red `nebula`) and orange
weather overhead (`above.weather`) go well with them.

**A mirror off a world.** Any world can have a great mirror hanging past it from the star,
throwing the star's light back onto its night side, as Nacre has (Evenlight). The night side
then glows softly in the mirror's light, brightest in a pool where its beam lands, and the
mirror hangs beside the world, glinting:

```toml
[body.sorrel.mirror]
light = 0.08               # against daylight; 0 puts it out (it still hangs there)
color = [0.82, 0.9, 1.0]   # its coating's tint
pool = 30.0                # degrees from the pool's middle to its edge
distance = 2.5             # how far out, in the world's radii
size = 0.5                 # how big across, in the world's radii
turn = 0.0                 # where round the night side, degrees from straight away from the star
```

All of them are optional. A mirror's light comes from its star, so one under a star nobody can
see (Nightglass's) throws almost none.

**Creatures** live wild in open space: broad, flat swimmers with rippling wing-fins, a long
snake's tail and glowing orbs on their backs. A `[creature.<id>]` record says what one eats
(`food = "rock"`: it grazes asteroids until they crumble; `"gas"`: it skims through a system's
gas), how it takes being attacked (`temper`: it never starts a fight; `attacked = "defend"`
turns on whoever hurt it until it calms down, `"flee"` swims off and fights back only when
cornered), how tough and quick it is, what it fights back with (any weapon), and how it looks
(`look`: size, body and fin shape, skin and markings, how many orbs and their colours, and how
strongly the orbs fluoresce under ultraviolet). Where it lives is up to each system, by chance as
the player arrives; keep it small, since meeting one should be rare:

```toml
[creature.glass_ray]
name = "Glass Ray"
class = "filter feeder"
food = "gas"
temper = { attacked = "flee", calm = 25.0 }
thrust = 90.0
turn = 50.0
max_speed = 170.0
hull = 300.0
weapons = { discharge = 1 }
look = { seed = 2, length = 110.0, body = 0.4, span = 0.9, skin = [0.03, 0.05, 0.06], markings = [0.1, 0.2, 0.22], orbs = 11, orb_color = [0.3, 0.9, 1.2], uv_color = [0.5, 2.4, 2.8] }
sighted = "A glass ray is drifting through the gas here."

[patch.system.amaranth]
append = { creatures = [{ creature = "glass_ray", chance = 0.08, count = [1, 2] }] }
```

They're targeted and shot like ships (the target display calls them wild creatures). Hurt one
down to the scenario's `disable_at` and it's stunned for its `stunned` seconds, then comes round;
there's nothing aboard to board. Under an ultraviolet star (`look = "ultraviolet"`) their bodies
go dark and their orbs blaze in their `uv_color`. A rock-eater grazes the system's asteroid
fields (never junk); where there are none, it brings a few rocks of its own.

**Interface colours** are `[theme.<id>]` records. A hull's `theme` sets the interface while you
fly it (the player can override it); a scenario's sets the default.

**Conditions** decide when a mission is offered, who's in a bar, and which rumours go round:

```toml
when = "standing.harbor_league >= 10 and not flag.lamp_run_done"
```

- Names: `credits`, `day`, `standing.<faction>`, `flag.<name>` (1 if set, else 0),
  `done.<mission>` (times done), `jobs` (missions under way), `cargo_free`, `berths_free`
  (room for a job's cargo and passengers across the player's fleet, escorts included),
  `species.<id>` (1 if the player is one), `code.<id>` (1 if the player carries that ID code),
  `wear` (how worn the player's ship is, 0 to 1), `job.<mission>` (1 if that mission's job is
  under way), `job_here.<mission>` (1 if it's under way and ends in the system the player is in),
  `kills` (ships the player has disabled or destroyed) and `kills.<faction>`, `port.<body>` (how
  one port feels about the player, apart from its government: below 0 it's wary, at −10 it won't
  let them land), `dominated.<body>` (1 if that port pays the player tribute).
- Numbers, comparisons (`<`, `<=`, `>`, `>=`, `==`, `!=`), `and`, `or`, `not`, brackets,
  `true`, `false`. A name on its own is true when it isn't 0.

**Arrival events** (`[arrival.<id>]`) happen as the player lands: a parade, a storm, an
inspection. They show in the arrival report, and one with a `hold` keeps the player on the ground
until they've opened that part of the port:

```toml
[arrival.founders_tide]
name = "Founders' Tide"
at = ["sela"]                      # which ports; leave it out for any
chance = 0.3                       # on a landing where it could happen
once = true
text = "Sela is holding its Founders' Tide parade, and your dockmaster has gone to watch it..."
hold = "bar"                       # or "exchange", "missions", "outfitter", "shipyard", "spray_shop", "repair", "hall"
hold_text = "The dockmaster is at the parade. Try the bar."
release_text = "Your dockmaster finds you in the bar, in a paper crown."
```

At most one happens a landing. Text can use `{here}`, `{pilot}` and `{ship}`.

**Starts** in a scenario (`starts.<species>`) can offer a captain's name (`pilot`) and tell their
story so far (`backstory`, paragraphs separated by a blank line, with `{pilot}` and `{ship}`),
shown as the player names their captain and ship.

A start can also send a mission somewhere of its own (`routes`, a world for each mission id) and
bring its own first missions (`missions`, already under way as the game begins). The base game's
tutorial, the old captain's delivery, goes one jump from each start this way, and a people's own
story can run alongside it without replacing it:

```toml
[scenario.my_story.starts.kethra]
routes = { first_delivery = "wick" }   # the tutorial's delivery, from this start
missions = ["my_first_job"]            # this start's own, under way from day 0
```

Missions meant to come after the tutorial can be offered like any other, with a `when` such as
`"species.kethra and done.first_delivery >= 1"`.

**Second-hand ships.** A start's `wear` (0 to 1) makes its ship worn: scorched, dented, patched
with odd panels and, past two thirds, a running light on the blink. A worn hull holds a little
less (`rules.wear_hull`). A port with the `repair` service has a repair yard, which mends the
hull and restores a worn ship a stage at a time or all at once (prices from `rules.repair` and
`rules.restore`). A start's `past` says where the ship has been; whatever it leaves out is made
up, the same way every time:

```toml
[scenario.my_story.starts.human]
ship = "tern"
wear = 0.8
past = { years = 15 }              # also: name = "Brass Covenant", captain = "Ama Holt"
backstory = "...her first name, the {old_name}, still shows through the paint..."
```

The backstory can then use `{old_name}`, `{years}` and `{old_captain}`. Old names are made up
from a `[names.<id>]` list (`first` and `second` words, and some `whole` names); the base game's
is `names.ships`, and a plug-in can `append` to it.

**Hails** (`[hail.<id>]`) are messages from other ships' captains, shown in flight; their ship
comes alongside and keeps station while they talk. One comes in by itself as the game begins
(`on = "start"`), as the player drops into a system (`on = "arrive"`), takes off
(`on = "takeoff"`) or lands (`on = "land"`), if its `when` holds and its `chance` comes up (if
several come up at once, one of them comes, but a voice on the comm, `alongside = false`, never
keeps a ship from coming over, so one of each can); or a mission's or arrival event's
`effects.hail` sends it:

```toml
[hail.old_captain]
on = "start"
delay = 8                          # seconds after the moment
once = true
past = true                        # only to a second-hand ship; its blanks name the past
captain = "{old_captain}"
text = "Wow, is that the {ship}? That used to be my ship, {years} years ago! I'd named her the {old_name}..."
offer = "first_delivery"           # a job the captain offers
full = "It's {tons} t, and you've only {free} t of hold free. Call me back: the offer stands."
declined = "Fair enough. Fly safe."
```

A hail with `on = "emp"` comes as a flare star's pulse knocks the player's ship out, over the
radio, the one thing still working. Its captain can sell an outfit and fit it there and then
(`sells`, for `sell_price`), or get the dark ship going at once for `mend_price` (offered only
while it's dark): their ship docks, their crew work for a few seconds, and the captain says
`done`. Either or both:

```toml
[hail.sorrel_tender]
on = "emp"
systems = ["sorrel_reach"]
chance = 1.0
delay = 4.0
government = "sorrel_holds"
text = "You're dead in the water, {ship}. I can fit you shielding, or just wake your computers."
sells = "sorrel_shielding"
sell_price = 36000
mend_price = 1800
declined = "Suit yourself. Don't be here when it goes again."
done = "There. Get clear before it goes again."
```

Text can use `{pilot}`, `{ship}`, `{here}`, `{captain}`, `{their_ship}`, and with `past`,
`{old_name}`, `{years}` (in words) and `{old_captain}`. Leave `captain` out for someone from the
bar's crowds, and `ship_name` and `hull` out for a made-up name on one of the system's traders.
A captain is introduced as "Captain" before their name; give a hail a `title` for anything else
(`title = "Ensign"`), or `title = ""` for the name alone.

**Faces.** The hail shows the captain's face, drawn the way their people look, and the same
captain always has the same face. Who they are is the hail's `people` (a species id); without
it, its `crowd`'s people, else the old captain's (for `{old_captain}`), else who they were the
last time they called, else whoever built the hull they fly. A made-up name comes from a crowd
of that people, if there is one. The bar shows faces too: give a `[person.<id>]` or a
`[crowd.<id>]` a `people`, or they're human. A species with no face of its own is drawn human.

A hail with an `offer` asks the player to take on that mission (its `offer` text is the job,
and it needs `offered = "hail"` unless it's offered elsewhere too). If they take it, the
captain's ship docks with theirs and passes the cargo across (on a pad, the crew carry it), and
the job goes on their list like any other; `full` is what the captain says if the hold or berths
are too small, and the offer stands. A hail with `alongside = false` is only a voice on the comm
and can come while the player is landed. A landing hail (`on = "land"`) with `at` is heard only
on landing at those ports (`at = ["my_world"]`). `advice = true` makes it a tip on how to play, which
players can turn off in Settings. `about = "<mission>"` sends it only while that mission's job is
under way, and its text can then use the job's `{dest}`, `{dest_system}`, `{cargo}`, `{tons}`,
`{pay}` and `{deadline}`. A mission's `on_accept` effects happen as it's taken on: the base game's
tutorial sends its first tip that way (`on_accept = { hail = "advice_jump" }`).

**Residents.** A `[resident.<id>]` is one ship that lives in a system: always the same ship,
with its own name and captain, circling one world or station there on a round of its own. It's
there whenever the player comes (while its `when` holds, if it has one); knocked out, it drifts
like any hulk, and it's back on its round the next time. Like everything near a world, its round
is where the world is seen, so it shifts a little as the view moves.

```toml
[resident.sorrel_ferry]
hull = "dray"                 # give a hull of its own `unsold = true`
name = "Patience"
captain = "Ilse Marrow"       # shown when it's targeted and when it hails
faction = "sorrel_holds"      # optional; none without
body = "sorrel"               # the world or station it circles
orbit = 2.5                   # how far out, in the body's radii as it looks (its shield's), 1.2 to 8
period = 90.0                 # seconds once round, 10 or more
reverse = true                # round the other way
at = 40.0                     # where round it starts, degrees clockwise from the top
weave = 0.3                   # how far it weaves in and out, in radii, 0 to 2
when = "done.sorrel_ferry_job"   # optional
says = ["Ferry Patience, on the Sorrel round.", "Cold out today. It's always cold out."]   # optional
everyday = true               # one of the everyday ships (below)
```

Hailed, a resident's captain answers with one of its `says` lines, picked each time (`{system}`
is the system's name); without them, they answer as any captain would. A resident with no guns
picks no fights of its own.

A resident with `everyday = true` is one of the everyday ships rather than one with a part to
play: it's there only while the system has its traffic, and it keeps to its round, fighting only
what fires on it. The base game's named freighters, couriers and pickets are all everyday ships.

A resident can have a **feud** with certain hulls. Now and then (a `chance` each minute the
player is flying in the system) it and the nearest ship of those hulls go at each other: shields
flare and bolts fly, but neither can take the other's hull below `floor`, and after a while one
of the two, either, by chance, breaks off and jumps out by the nearest lane. A resident that
jumps is back next time.

```toml
[resident.sorrel_ferry.feud]
hulls = ["rasp"]
chance = 0.3                  # 0 to 1, each minute
last = [20.0, 50.0]           # seconds a fight lasts, the least and the most
floor = 0.5                   # the share of hull neither goes below, 0.2 to 1
starts = "{us} and {them} are at it again!"
ends = "{gone} has had enough, and jumps out."   # also {left}, the one that stayed
```

A hail can come **from** a resident (`from = "sorrel_ferry"`): it's heard only while that ship
is in the system, and the ship flies over first, then calls once it's alongside, with its own
name and captain (unless the hail gives others), and goes back to its round after.

**Jamming the radar.** Any effects (a hail's, a mission's, a switch's) can jam the player's
radar for a while: snow and noise over it, in any colour. While it's jammed the radar shows
nothing underneath.

```toml
[hail.sorrel_prank]
on = "arrive"
systems = ["sorrel_reach"]
chance = 0.3
from = "sorrel_ferry"
text = "Smile, {ship}! You'll want to give that radar a wipe."
effects = { jam = { secs = 45.0, colour = [0.9, 0.5, 0.05], said = "Orange snow fills your radar!", cleared = "Your radar's clear again." } }
```

All of it is optional: `secs` is how long it lasts (1 to 600; 60 by default), `colour` is
linear RGB from 0 to 1 (grey without it), and `said` and `cleared` are what the player is told
as it's jammed and as it clears.

**Escorts** (`kind = "escort"`) see a ship safely to the mission's port: it keeps station on the
player, jumps and lands with them, and the job fails if it's destroyed or left behind disabled.
Raiders may be waiting for it in a system it comes into (`ambush`):

```toml
[mission.my_escort]
name = "Escort: the {escort} to {dest}"
kind = "escort"
when = "kills >= 3"
escort = { hulls = ["dray"], names = ["Slow Hand"] }   # faction: the offering port's government unless given
jumps = [1, 2]
pay = { base = 5000, per_jump = 4000 }
ambush = { hulls = ["rasp", "rasp"], faction = "unlit", chance = 0.35, most = 1, text = "Raiders drop in after the {escort}!" }
offer = "The {escort} wants an escort to {dest}. {pay} cr."
```

**Guard jobs** (`kind = "guard"`) protect a named ship where it waits, in another system (or this
one). `to` lists systems, as a bounty's does (or leave it out for any within `jumps`). Once the
player is there, the ship waits by the first of `near` in that system (else the system's first
port), holding its ground; raiders come for it in `waves`, the first once the player comes close
(or a while after they arrive), each next one `pause` seconds after the last is beaten, `grow`
more ships each time. Beat the last wave and the job is done and paid on the spot. It fails if the
ship is destroyed, or if the player jumps out or lands once the fighting has started (leaving
before then is fine: it waits). The raiders are `raiders` (hulls) flown for `against` (a faction;
the Unlit if it's left out), or a `fleet`. Blanks: `{ward}` is the ship's name, `{near}` where it
waits, `{system}` its system; in `text`, `{wave}` and `{waves}` too.

```toml
[mission.guard_the_ferry]
name = "Guard the {ward}"
kind = "guard"
when = "kills >= 2"
to = ["sorrel_reach"]
guard = { hulls = ["dray"], names = ["Patience"], near = ["sorrel"], raiders = ["rasp", "rasp"], against = "unlit", waves = 3, grow = 1, pause = 12.0, waiting = "The {ward} is waiting off {near}.", text = "Raiders come for the {ward}! (wave {wave} of {waves})" }
pay = { base = 12000 }
offer = "The {ward} is waiting off {near} in {system}, and raiders are coming. Keep them off it. {pay} cr, paid on the spot."
```

`waves` goes from 1 to 8, `grow` up to 6, `pause` from 4 to 60 seconds; `faction` (the ship's
own) is the offering port's government unless it's given.

**Task jobs** (`kind = "task"`) are done the moment their `goal` (a condition) holds, wherever the
player is: a switch thrown, a flag set, a kill count reached. `to` (a system or a body) is only
where the map points. A task never clears the player into a closed system: they have to get in
some other way.

```toml
[mission.bring_down_the_shield]
name = "Bring down the shield"
kind = "task"
offered = "bar"
giver = "sorrel_wren"
once = true
to = ["sorrel_reach"]
goal = "flag.my_rock_shield_down"
pay = { base = 30000 }
on_accept = { outfits = { sorrel_mantle = 1 } }   # lend the player a cloak for it
offer = "Throw the switch that holds My Rock's shield up. {pay} cr."
```

**Giving outfits.** Any effects can fit outfits to the player's ship, or take them off:
`outfits = { sorrel_mantle = 1 }` gives one, `-1` takes one back. A job whose `on_accept` gives
outfits the ship hasn't the outfit space for can't be taken on.

**Pilots for hire.** A bar's `[person.<id>]` or `[crowd.<id>]` with a `hire` flies their own ship
and will fly it with the player for a fee, then a wage every day. A player with escorts sees them
at the bar, and can let them go there. One who isn't paid leaves. A person isn't in any bar while
they fly with the player.

```toml
[person.sorrel_wren]
name = "Wren Halloway"
about = "pilot for hire"
at = ["sorrel"]
line = "Ice runs, mostly. Nothing ever hits ice runners."
hire = { ship = "awl", ship_name = "Glass Edge", fee = 3000, wage = 150, pitch = "I keep off your stern and out of your way.", joins = "Lifting when you do." }

[crowd.sorrel_skaters]
name = "ice skaters"
# ...as any crowd
hire = { ships = { awl = 2.0, rasp = 1.0 }, chance = 0.5 }   # a crowd's pilot flies one of these
```

`ship` (a person's) or `ships` (a crowd's, by weight) is what they fly; `outfits` changes its
fittings; `ship_name` names it (otherwise a name is made up). Without `fee` and `wage`, they're a
share of the ship's price: the scenario's `rules.hire_fee` (8%) and `rules.hire_wage` (0.4% a
day). `rules.escorts` is how many escorts a player can lead at once (6), hired and taken
together. `chance` (a crowd's) is how often one of them in the bar flies for hire.

A `wing` (hull ids) hires wingmates with them, each in a ship of their own with a captain and a
name made up; the fee and the wage are priced on all of them together and the wage is shared
out, and the whole wing must fit in the player's escort room:

```toml
[person.sorrel_wren.hire]
ship = "awl"
wing = ["dart", "dart"]        # Wren and two Darts, hired together
```

**A crowd of one galaxy.** A crowd's `galaxies` (galaxy ids) keeps its people to the bars of those
galaxies: `galaxies = ["tarn"]` for the base game's Hadal, who drink only in the Tarn. Left out,
they drink anywhere.

**A light enemy.** A mission's effects can move one port's feeling for the player apart from its
government's: `on_done = { standing = { orrun_holds = -4.0 }, ports = { bellhouse = -6.0 } }`.
The offer shows these stakes, a port forgets a little every day, and at −10 it turns the player
away until it has.

**Paying the player.** Any effects (a mission's, an arrival event's, a hail's, a switch's) can
pay credits or take them: `effects = { credits = 10000 }` (a negative number takes, never below
nothing).

**Storylines.** A `[storyline.<id>]` strings missions together in arcs. Each arc lists its
missions in order; a mission in a storyline is offered (wherever its own record says: the board,
someone in a bar, a captain's hail) only once the storyline has begun, only after the missions
before it in its arc are done, and only once the arc before it is done and its `wait` (days)
and `when` allow. A failed step is offered again. An arc's `on_done`, and the storyline's, are
effects. Begin one with `effects = { story = ["<id>"] }`, or give it a `when` and it begins by
itself, or make it `open = true` and its first mission is offered before it begins, and taking
that job begins it. The mission computer lists the player's storylines, the arc each is in and
what comes next. Conditions: `story.<id>` (begun), `arcs.<id>` (arcs done).

```toml
[storyline.lamplighter]
name = "The Lamplighter"

[[storyline.lamplighter.arcs]]
name = "First Lamps"
missions = ["lamp_1", "lamp_2"]

[[storyline.lamplighter.arcs]]
name = "The Dark Station"
wait = 5
missions = ["lamp_3"]
on_done = { credits = 20000 }
```

**A government's service.** The base game gives each government an officer in its bars, with a
storyline whose arcs open as the player's standing with it rises. A person's `governments` puts
them in the bars of those governments' ports; `side_with` in effects raises standing with a
government and lowers it with every government at war with it, by half (the scenario's
`rules.side_share`); and everyday work in no storyline fills the gaps between arcs:

```toml
[person.harbourmaster]
name = "Ada Quill"
about = "Harbourmaster, hiring"
governments = ["harbor_league"]    # in every League port's bar
line = "The League pays for help, Captain. Fairly, mostly."

[storyline.harbour_work]
name = "Harbour Work"
open = true                        # taking the first job begins it

[[storyline.harbour_work.arcs]]
name = "Known"
missions = ["harbour_1", "harbour_2"]

[[storyline.harbour_work.arcs]]
name = "Trusted"
when = "standing.harbor_league >= 15"
missions = ["harbour_3"]

[mission.harbour_1]
# ...
offered = "bar"
giver = "harbourmaster"
on_done = { side_with = { harbor_league = 3.0 } }

[mission.harbour_odd_jobs]          # in no storyline: offered between arcs and after
# ...
offered = "bar"
giver = "harbourmaster"
when = "story.harbour_work"
on_done = { side_with = { harbor_league = 2.0 } }
```

A person offers the first mission they may, in id order, so name the storyline's steps to sort
before the everyday work.

**Careers and oaths.** A faction's `ranks` are a ladder from the bottom: each has a `name`, an
`about` (what it means, shown in the mission computer's Careers list), the `standing` it needs,
an optional `when`, and `effects` that happen the first time it's reached (a bonus, the news).
The player holds a rank while its standing and `when` hold, counted up from the first, so ranks
are lost as standing falls. Promotions come in the arrival report as the player lands. A hull's
or an outfit's `min_rank` wants one.

`effects.join` swears the player to a faction for good: every government or company at war with
it (either names the other in `enemies`) becomes their enemy for good, its standing pulled down
to the scenario's `rules.sworn_enemy` (−30) and held there whatever they do. A job that would
join a side whose enemies the player is sworn to isn't offered, and neither are jobs that side
with a sworn enemy (`side_with`), nor any storyline whose `faction` is one. The offer's stakes
say what an oath closes, first. Conditions: `rank.<faction>` (the rank held, 1 for the first,
0 for none), `joined` (how many sides they're sworn to), `joined.<faction>`.

```toml
[patch.faction.harbor_league]         # a fifth rank on the League's ladder
append = { ranks = [{ name = "Lamp Warden", about = "Keeper of the League's lamps.", standing = 45.0, when = "joined.harbor_league", effects = { credits = 30000 } }] }

[storyline.lamplighter]
name = "The Lamplighter"
faction = "harbor_league"             # closed to the League's sworn enemies

[mission.lamp_oath]
# ...
on_done = { side_with = { harbor_league = 6.0 }, join = "harbor_league" }
```

**Mercenary companies.** A faction with `company = true` is a company: it runs no ports and
hires out to anyone. Give it ranks, `enemies` (its rivals: their wings fight on sight, as
governments at war do), people in other governments' bars to offer its contracts (a storyline
with its `faction`, ending in an oath), a population or fleet with `role = "patrol"` in the
traffic of the systems it works, and hulls `built_for` it, sold at the yards of the governments
its `sold_by` names to captains who hold its ranks. A flight leader with a `hire` and a `wing`,
whose `when` wants the second rank (`rank.<company> >= 2`), lets the player fly with its wings;
a bounty's `target.wing` sends one against them:

```toml
[faction.glasswing]
name = "Glasswing"
color = [0.62, 0.86, 0.94]
company = true
enemies = ["ironwake"]

[[faction.glasswing.ranks]]
name = "Recruit"
standing = 3.0
when = "story.glasswing_work"

[[faction.glasswing.ranks]]
name = "Wing"
standing = 15.0

[ship.glasswing_dart]
name = "Glass Dart"
built_for = "glasswing"
sold_by = ["harbor_league"]    # at League yards...
min_rank = 2                   # ...to Glasswing's Wings
# ...

[mission.glasswing_rival]
kind = "bounty"
target = { hull = "cudgel", faction = "ironwake", wing = ["cudgel"] }   # it brings its wing
# ...
```

The base game's companies are in `base/data/companies/`: the Sable Kestrels, Ironwake Company
and Brood Nine.

**Criminal records.** Every government (a faction that isn't `outlaw` or a `company`) keeps a
record of the player's crimes against its ships, or against ships with no government in its
systems: disabling, destroying and boarding a ship, being arrested, a port shaken down, and
raids by the player's crews. Raiders' ships are fair game. At a record of `rules.law.banned` its
ports turn the player away; at `rules.law.wanted` its warships hunt them across a system and the
map marks its systems wanted; and its yards won't sell them anything `built_for` it. A faction's
own `law` changes that for it: `wanted` and `banned` thresholds, `bans` (a condition that bans
outright), `outlaws` (whether a captain sworn to an outlaw side at war with it is wanted and
banned; yes by default) and `refused` (the words at its ports). A scenario's `rules.law` sets
the thresholds and what each crime is worth (`disable`, `destroy`, `board`, `arrest`). Any
effects can change a record (`record = { harbor_league = -5.0 }`). Conditions: `record` (the
worst), `record.<government>`.

```toml
[patch.faction.harbor_league]
law = { wanted = 6.0, banned = 3.0, refused = "The harbourmaster has your file. Go round." }
```

**Raiders you can join.** A faction with `outlaw = true` is raiders: it keeps no record, its
ships are no crime to down or rob, and a captain sworn to it (`effects.join`) is wanted and
banned by every government at war with it. Raiders leave alone a captain sworn to them or with a
standing of 10 with them: their traffic doesn't attack and their `chase`s don't follow. `deeds`
move a faction's standing by what the player does besides jobs: `downed` (for each ship downed,
by its faction id, else by its role: `patrol`, `trader`, `pirate`; never the faction's own) and
`plunder` (for each ship boarded and plundered). Ships plundered are counted: `plunder`,
`plunder.<faction>`, `plunder.independent`.

A raiding job is a bounty on a ship to rob, not sink: `target = { hull = "dray", role = "trader",
board = true, flee_at = 0.6 }` is done when the player boards it (disable it first). A
`kind = "shakedown"` job names ports with a `dominion` in `to`: the player demands it pay, beats
its first wave of defenders, demands again, and it pays once (no name as a killer needed); the
port's government puts it on the record.

```toml
[faction.cinder_hands]
name = "The Cinder Hands"
color = [0.85, 0.40, 0.18]
outlaw = true
enemies = ["harbor_league"]
standing = -30.0
deeds = { downed = { patrol = 1.0 }, plunder = 2.0 }
```

**Crews raiding in the player's name.** A faction's `crews` let a captain who holds its `rank`
(0: sworn to it) send a ship they took by boarding off to raid, from any port. Each day a crew
raids (`raids`, a chance) a lawful system (`raid_in`, or any in the galaxy of the first
`haven`): it brings in `earn` credits for each point of its ship's might, give or take half;
puts `record` on the player's record with the government raided, costs them `blame` standing
with it and `spread` with every other lawful government; and makes their name
(`notoriety.<faction>`, by `notoriety`). It can be lost (`risk`, less for a stronger ship, three
times in a `secured` system), and one that does well may take a prize and start a crew of its own
(`grows`), up to `most`. The takings are paid as the player lands at a `haven` (or the faction's
own ports), less the faction's `cut`. Conditions: `crews`, `crews.<faction>`, `notoriety`,
`notoriety.<faction>`; effects can add `notoriety = { cinder_hands = 5.0 }`.

```toml
[faction.cinder_hands.crews]
rank = 2
haven = ["cinder_wharf"]
earn = 10.0
cut = 0.25
```

**Raiders of note.** A `[rival.<id>]` is a named captain (`name`, `about`, `people`) with a ship
(`hull`, `ship_name`) and a `wing`, for a `faction`, met now and then (`chance`) as the player
comes into one of the `systems` they work, while `when` holds. They take the player as their
side does, unless `teams_up` holds (they fly with the player, fighting what comes for them,
while both are in the system) or `competes` does (they come after the player whatever their
side thinks). `teams`, `threat` and `greets` are what they say. Downed, they're gone for
`back_in` days (0: for good).

```toml
[rival.ember_quill]
name = "Ember Quill"
about = "The Cinder Hands' oldest captain."
hull = "gaff"
ship_name = "Last Coal"
faction = "cinder_hands"
wing = ["rasp"]
systems = ["sorrel_reach"]
when = "notoriety.cinder_hands >= 5"
teams_up = "rank.cinder_hands >= 2"
teams = "Fly with me a while."
```

**Havens.** A body with `never_refuses = true` takes anyone: no standing, record, port mood or
code turns the player away. Its `welcome` can be hard on them until a faction (its `faction`, or
the port's government) knows them: a `toll` each landing, a `markup` on prices (0 to 3: dearer to
buy, cheaper to sell, fuel and repairs too), and `services` shut below a standing each
(`services = { bar = -20.0, shipyard = 10.0 }`). It all eases away as the standing rises from 0
to `eases_at`; `said` is told as they land (`{toll}`). A body's `expunge` clears the player's
record with any government: `name`, `about`, a `price` for each point and a `base` on top, the
`standing` it wants with its `faction` (or the port's government), a `when`, and `said`
(`{government}`).

```toml
[patch.body.cinder_wharf]
never_refuses = true
welcome = { eases_at = 20.0, toll = 800, markup = 0.4, services = { outfitter = 0.0 } }
expunge = { name = "The Scribe", price = 1000, standing = -10.0 }
```

**People who aren't always in.** A bar person's `chance` is the share of visits they're in, and
`spread` the share of the bars they could be in (`at`, `governments`) that they're ever found in,
the same ones every time. `when = "record.harbor_league == 0"` keeps a government's officer away
from a captain with a record.

**Outsiders not welcome.** A government, a system or a single world or station can be wary of
captains it doesn't know: `[faction.<id>.wary]` holds at every port the government runs and for
its warships in every system it runs, `[system.<id>.wary]` overrides it there, and
`[body.<id>.wary]` overrides both at that port. A stranger is any ship it doesn't recognise, the
player's or not: not of its `peoples` (by default the species of its government and its allies),
not flying for its government, an ally or one of its `governments`, and holding none of its
`codes`. Each degree is a field of its own, so set any mix:

```toml
[faction.my_gov.wary]
label = "Outsiders not welcome"            # the map's facts and the spaceport's header
why = "They have been robbed by strangers before."
refuse = true                              # strangers may not land (`refused`: what the port says)
markup = 1.5                               # fuel, goods, outfits, ships, repairs half as dear again
closed = ["bar", "missions", "shipyard"]   # services kept shut from strangers
attack = "warn"                            # or "on_sight", or "never" (the default)
grace = 20.0                               # seconds a warned stranger has to leave
near = 600.0                               # or fire at once this close to one of their ports
warning = "Leave, stranger."               # what the warships say
gains = 0.5                                # a stranger's standing gains count half
strays = 0.2                               # how much other peoples' traffic still comes

[[faction.my_gov.wary.trust]]              # the road in: stages by standing with the government
at = 10.0
holds_fire = true                          # warned, but never shot
[[faction.my_gov.wary.trust]]
at = 25.0
lands = true
fair = true
opens = ["bar", "missions"]
note = "They let you land now, and keep an eye on you."
[[faction.my_gov.wary.trust]]
at = 50.0
known = true                               # no stranger any more
```

Other peoples' traders mostly keep away, leave when warned, and are fired on if they stay; a
government's warships hunt a stranger across the whole system once they mean to fire. Give
strangers a way in that doesn't need landing: a contact in a nearby port's bar with jobs that
take the government's side (`side_with`).

**Giving a job and a ship.** Any effects can give jobs there and then (`missions = ["<id>"]`,
filled in from where the player is), or a ship in place of the one they fly: `ship = { hull =
"gaff", name = "Long Odds", wear = 0.95, hull_left = 0.6, past = { years = 22 } }` (no `hull`:
the kind their people start in).

**Arrests.** A port asked for tribute before it fears the player (`dominion.kills`) laughs
(`unfeared = "scoff"`, the default) or arrests them (`unfeared = "arrest"`, with `arrest` naming
an `[arrest.<id>]`; a scenario's `rules.unfeared` and `rules.arrest` set it for every port that
doesn't say). Any effects can arrest too (`arrest = "<id>"`). In flight, the port's ships come
out and tow the player in; landed, their ship is impounded there with what's fitted to it (bought
back at that port for `redeem` times what it's worth), the hold is seized (`seize_cargo`), jobs
carrying cargo, passengers or an escort fail, a share of their credits goes (`fine`), and `days`
pass in the cells. Then the first `release` whose `when` holds lets them out, with its words and
effects: a ship given, a storyline begun, a job, a scene. With none, they pay their own way out
in a worn-out ship. `effects.redeem = true` pays off everything in the impound. Conditions:
`arrested`, `arrested.<port>`, `impounded`, `impounded.<port>`.

**Scenes.** A `[scene.<id>]` is a short cutscene, played by any effects (`scene = "<id>"`); the
game waits while it runs, Space or a click moves on a shot and Esc skips it. Each shot shows the
port's landing view (`view = "port"`, `dark` to dim it), a hangar deck (`"hangar"`: the player's
ship on the last pad, the impound's ships in rows; `frame` is `"wide"`, `"walk"` or `"ship"`;
`walkers` people on the deck, the captain first) or black, with a `caption` and a `speaker`
(a bar `person`, or a `name` and `people`) whose face is shown beside their words. A shot is held
long enough to read (`secs` to say). Words can use `{pilot}`, `{ship}`, `{hull}`, `{old_ship}`
(the last one impounded), `{here}`, `{system}` and `{day}`.

**Hidden systems.** A system with `hidden = true` is off every chart: the star map shows neither
it nor its lanes, not even as a grey dot beside a system you know, no course can be set for it and
no job goes there, until the captain has been there or had it charted. List its lanes on its own
side (`links = ["the_system_next_door"]`), so the neighbour's list doesn't give it away. Any
effects can chart systems, hidden or not: `effects = { chart = ["sorrel_hollow"] }` puts them on
the map, named, with their lanes, as if the captain had been told the way.

**Rumours** (`[rumour.<id>]`) are what's overheard in a bar, two at a time, picked by `weight`
(1 each by default; higher comes up more often, 0 never by chance) from those whose `at` and
`when` allow. A rumour's `effects` happen once the player looks in at the bar and hears it, so a
rumour can chart a hidden system or set a flag that a mission waits for:

```toml
[rumour.sorrel_whisper]
text = "there's a lane off Sorrel nobody charts. Ask for it by name."
at = ["sorrel"]
when = "not flag.heard_sorrel_whisper"
weight = 3.0
effects = { chart = ["sorrel_hollow"], set = ["heard_sorrel_whisper"] }
```

**Mission text** can use blanks the game fills in: `{cargo}`, `{tons}`, `{passengers}`,
`{people}` ("one passenger", "3 passengers"), `{dest}` (the world), `{dest_system}`,
`{system}`, `{pay}`, `{days}`, `{deadline}` (the day it's due), `{target}` (a bounty's ship)
`{escort}` (an escort's ship) and `{here}` (the port it's offered at).

**Chases through a jump.** A `[chase.<id>]` sends ships after the player into hyperspace: now
and then, as they jump out of a system, ships follow them in, and the jump becomes a fight among
the streaking stars, a minute or two long. The player slides across the lane and drops forward
and back to keep out of the chasers' sights (they can only fire ahead), and fires back; it ends
at the drop out, or sooner once every chaser is downed (each a kill). Chasers shoot badly, by
the chase's `aim` (0 to 1: the share of shots that go true), so a ship that only dodges can come
through; one knocked out drops out disabled and is robbed (`rob`: a share of each cargo, a share
of the credits). Each jump whose `when` holds rolls its `chance`. Without `hulls`, the chasers
are the pirate ships of the system being left, matched to the player's ship as raiders are
(`matched`, at most `most`; at least the weakest comes); with `hulls` (weights) and a `faction`,
they're yours. `time` is how long the jump lasts, `[least, most]` seconds, the longer the
stronger they are; `said` is the message as they follow; `music` a music record to play. The
base game's is `chase.raiders`: to make it rarer, or turn it off for pilots without a hundred
kills:

```toml
[patch.chase.raiders]
chance = 0.001
when = "kills >= 100"

# The Shroud come after a pilot they hate, wherever they jump from.
[chase.sorrel_grudge]
name = "Shroud"
chance = 0.01
when = "standing.shroud <= -10"
hulls = { magpie = 2.0, jackdaw = 1.0 }
faction = "shroud"
aim = 0.3
time = [50.0, 90.0]
said = "The Shroud have followed you into the jump!"
music = "shanty"
```

Scripts can stage one (`chase <id>` before a jump; `chase auto`, `chase fight` or `chase skip`
inside it).

**Following a ship into its jump.** The other way round: when a ship the player was fighting
jumps out, they have a few seconds to follow it, counted down on screen, and J (with it
targeted) or P follows it into hyperspace, from near where its jump began and past the jump
limit, for a jump's fuel. In the same lane, the player is behind
now: the ship jinks across out of their sights, its escorts may turn and fight, and the player
has until the drop out to disable it (it comes out alongside to be boarded) or destroy it (a
kill); left alone, it drops out ahead and runs on. A `[pursuit.<id>]` says which ships can be
followed and how they fly: the first whose `when`, `roles` and `governments` fit the ship
(`"independent"` for one with no government) decides. `fought` (on by default) means only a
ship the player was fighting; `window` is how many seconds the player has to follow (5);
`reach` how near they must be to where its jump began (1500); `dodge` (0 to
1) how well the quarry slips out of the player's sights; `pack` the chance each of its escorts
turns to fight, at most `most`; `aim` how often their shots go true; `time` how long the jump
lasts, `[least, most]` seconds; `said` the message as the player follows (`{ship}` is its
name); `music`; and `rob`, what the quarry's side takes if the player is knocked out. The base
game's are `pursuit.raiders` (pirates) and `pursuit.ships` (anyone else). A hull with
`no_follow` leaves no trail to follow (its words, or empty for the usual ones):

```toml
# The Shroud are hard to pin down in the lanes, and the Cutter can't be followed at all.
[pursuit.sorrel_shroud]
governments = ["shroud"]
window = 3.0
reach = 1000.0
dodge = 0.85
pack = 0.9
most = 4
time = [40.0, 60.0]
said = "Into the jump after the {ship}: it knows these lanes."
music = "shanty"

[patch.ship.sorrel_cutter]
no_follow = "The Cutter's trail breaks up in the jump: there's nothing to follow."
```

Scripts can stage one (`jumpout [system]` sends the target off, `until departed`, then `key
jump` or `key follow`, and `until downed`).

**Music and sounds.** A `sound` record is a file and how loud it plays; weapons and explosions
name one to be heard (`sound = "bolt"`), and systems, worlds and the weather over a system name
one as their `ambience`, looped while you're there (a world's while you're landed on it, and
fainter as you fly close). Files are WAV, Ogg Vorbis or MP3, by their path from the plug-in's
folder, and a plug-in's file at the same path as the base game's replaces it everywhere: put
your own `sounds/effects/bolt.wav` in your plug-in and every bolt sounds like yours. Ambience
should loop without a seam. The `music` record `title` plays over the start of the game; give
it your own file and its `start`, `end` and fades, in seconds into the file, and a `repeat`
(`[from, to]`) for a part that goes round while the title card and the main menu are up:

```toml
[sound.sorrel_ice]
file = "sounds/ice_creak.ogg"
volume = 0.7

[patch.body.sorrel]
ambience = "sorrel_ice"

[music.title]
file = "sounds/my_theme.ogg"
start = 2.0
fade_out = 3.0
repeat = [6.0, 14.0]
```

A chase's `music` names any other `music` record: it swells in over its `fade_in` as the
chasers follow, goes round its `repeat` for as long as the chase lasts, and fades out over its
`fade_out` as the ship drops out. The base game's is `shanty`.

The game plays two sounds by their ids: `land`, as the ship comes down to a world, and
`take_off`. Players set music, ambience and effects volumes in Settings.

**What a plug-in can't do yet:** change how things behave beyond what the fields allow. (It can
bring its own [3D models](#models-from-a-3d-program) and [world maps](#world-maps).)

## Galaxies and wormholes

The game can hold more than one galaxy. Each galaxy has a star map of its own, and hyperspace
lanes run only between systems in the same galaxy. Wormholes are the only way from one galaxy
to another.

**Galaxies** are `[galaxy.<id>]` records. A system joins one with `galaxy = "<id>"`. A system
that names no galaxy is in the home galaxy, the one marked `home = true` (in the base game,
`vesper`, the Vesper Spiral). The map shows the galaxy the player is in. Its header can switch
to any other galaxy the player knows of: one marked `known = true`, one they have been to, or
one a wormhole they have seen leads to. A galaxy's `shape` (`spiral`, `barred_spiral`,
`elliptical`, `irregular`) and `color` set how the map draws it, faintly, behind its systems.

```toml
[galaxy.wren]
name = "The Wren Cloud"
kind = "irregular dwarf"
shape = "irregular"
color = [0.6, 0.8, 1.0]
description = "A dwarf galaxy, all knots of young blue stars."

[system.wren_one]
name = "Brightwater"
galaxy = "wren"
map = [0.0, 0.0]            # its own map: positions are separate in each galaxy
links = ["wren_two"]      # lanes only to systems in the same galaxy
# ...the rest as for any system
```

A lane to a system in another galaxy is an error, and `--check-data` says so.

**The map of all the galaxies.** Once the player knows of more than one galaxy, the star map's
tabs start with *All galaxies*: every galaxy they know of, each drawn as its `shape`, joined by
the wormholes they've crossed. A galaxy's `place` says where it lies there and how big it's
drawn against the others (from 0.25 to 3); positions are in any units you like, and the map fits
them all in. Without a `place`, galaxies are set round a circle, all one size.

```toml
[galaxy.wren]
# ...
place = { at = [300.0, -150.0], size = 0.7 }
```

**Jobs stay in their galaxy.** A mission's destination is counted in jumps along lanes, so a job
offered in one galaxy always goes somewhere in the same one: nobody is sent through a wormhole
by an everyday job. A story mission that should lead into another galaxy says so with
`crosses_galaxies = true`; then the crossing counts as one jump. A mission offered (`at`) only
in one galaxy whose `to` lies only in another needs it, or it's never offered, and
`--check-data` says so.

```toml
[mission.wren_letter]
name = "A letter for Brightwater"
kind = "cargo"
tons = [1, 1]
at = ["sorrel"]
to = ["brightwater_port"]   # a port in wren_one, in the Wren Cloud
crosses_galaxies = true
# ...offer, done, pay as for any mission
```

**Nebulae.** A galaxy's `nebulae` are clouds round some of its systems, drawn on its map round
them, named above them and in each system's facts. A `dark` one is a cloud of dust, drawn
near-black with a dim rim. `reach` is how far the cloud spreads round each system on the map.
The sky inside each system is still the system's own (`sky`): give them its colours.

```toml
[[galaxy.wren.nebulae]]
name = "The Smoke"
systems = ["wren_one", "wren_two"]
reach = 60.0
color = [0.62, 0.26, 0.40]
dark = true
description = "A dark cloud that hides the stars behind it."
```

**Sectors.** A galaxy's `sectors` are its named regions: a government's heartland, a frontier,
a lawless stretch, an unknown beyond. The star map shades each as a faint territory round its
systems, with a soft line where two sectors meet, and writes its name across it. A system's facts
name its sector, who holds it (`government`) and what `about` says. Each system is in one sector
at most; a system in none keeps its own patch of the map clear. Only systems the map is
showing are shaded, so a sector never gives away a system the player hasn't found.

```toml
[[galaxy.wren.sectors]]
name = "The Ember Reach"
systems = ["wren_one", "wren_two", "wren_three"]
color = [0.95, 0.55, 0.3]
government = "wren_lords"      # a faction id: who holds it
about = "The Ember Lords' home worlds, and their yards."
```

**Wormholes** are `[wormhole.<id>]` records. Each record is one mouth: it sits in a system and
leads `to` another mouth. A two-way wormhole is a pair of records, each leading to the other.

```toml
[wormhole.wren_gate]
name = "The Cinder Gate"
system = "amaranth"
position = [2400.0, -900.0]   # on the flight plane, like a world's place
to = "wren_gate_far"
glow = [0.6, 0.8, 1.0]

[wormhole.wren_gate_far]
name = "The Cinder Gate"
system = "wren_one"
position = [-1500.0, 800.0]
to = "wren_gate"
```

A mouth works like this:

- **It pulls.** Like a gravity well, it pulls ships in. The pull starts at `reach` (its sphere
  of influence) and grows stronger toward the throat. Its spin also drags ships round inside
  the `ergosphere`. A ship under power can always pull away, because `grip` caps the pull at a
  share of the ship's own thrust. A disabled ship falls in.
- **Its throat crosses.** A ship that flies inside the `throat` (its radius, as it looks from
  the plane) crosses the bridge. Ships climbed above the plane pass over it.
- **The crossing is a run.** It takes about a minute: the player steers down a tunnel past
  junk and pockets of plasma. The walls scrape at the hull. Hits cost shields first, then hull,
  and shields recharge as usual. `[wormhole.<id>.transit]` sets the run's `time`, and how much
  `junk`, `plasma`, wall `shear` and `damage` there is. Each of these is 1 as usual and 0 for
  none.
- **It drains the tank.** A ship with more than one jump's fuel is drained to exactly one by the
  far mouth. `low_fuel` says what happens to a ship that went in with less:
  - `empty`, the default: the tank runs dry partway through and the ship comes out empty.
  - `top_up`: the ship comes out with one jump's worth.
  - `keep`: the ship comes out with what it had.
- **The computer warns.** The first time a player jumps into a system with a mouth, the ship's
  computer shows the mouth's `warning`. The default warns that the tank will empty partway
  through. Change it to suit your mouth's rules, or set it to `""` for none.
- **A failed hull has a price.** `collapse` says what happens to a ship whose hull gives way
  during the run:
  - `falls_through`, the default: the ship falls out of the far mouth, disabled.
  - `thrown_back`: the ship is thrown back out of the mouth it went in by, disabled.
  - `destroyed`: the ship is destroyed.
- **It looks like a lens.** The throat is drawn deep behind the plane (`depth`). It bends the
  starlight behind it into rings, and shows the far side's sky through the middle.
- **The star map remembers it.** Once a player has crossed a wormhole, both its mouths' systems
  get a soft swirl of wisps on the star map, which fades in the first time the map shows it.
  `map_glow` sets the wisps' colour (blue if you leave it out). Set `charted = true` to show a
  mouth's wisps from the start, before anyone has crossed it. The wisps show wherever the map
  draws the mouth's system.

```toml
[wormhole.wren_gate]
# ...
map_glow = [0.4, 1.0, 0.7]   # green wisps on the map
charted = true               # on the map from the start
```

The far mouth can be in the same galaxy, as a shortcut. Put a world that sells fuel near the
far mouth: players come out with one jump's fuel.

**Fissures** are cracks in space that no map shows. A player finds one only by flying close to
it, within its `reveal`: then it shows, the ship's computer says what's in its `description`,
and it's remembered from then on (on the radar, and beside its system on the star map). Flying
into it throws the ship out of the fissure it opens onto (`to`), in another system, at once: no
jump, no fuel and no day gone. Once a player has been through, the star map draws a jagged line
between the two systems. A two-way fissure is a pair of records, each opening onto the other.

```toml
[fissure.wren_seam]
name = "The Seam"
system = "amaranth"
position = [2400.0, 1900.0]  # its middle, on the flight plane
angle = 70.0                 # which way it runs: degrees clockwise from the top of the map
length = 320.0               # end to end; the view at its usual zoom is about 850 across
to = "wren_seam_far"
reveal = 500.0               # how near before it shows (0: always); it shimmers a third farther out
color = [0.72, 0.5, 1.0]
description = "A crack in space, with light pouring through it from somewhere else."

[fissure.wren_seam_far]
name = "The Seam"
system = "wren_three"
position = [-2200.0, 1500.0]
to = "wren_seam"
```

- **Where to put one.** Somewhere a curious pilot might wander, but not on the way to anywhere:
  past a belt, off behind a gas giant, out beyond the worlds. Keep it clear of worlds.
- **Where it leads.** Anywhere: a system far off by the lanes, a `hidden` system that no lane
  reaches (going through puts it on the player's map), another galaxy.
- **What it takes.** Only a ship flying level with it: one that has climbed passes over. A
  fighter launched from its carrier can't go through.
- `charted = true` shows it from the start, as if found. `when` keeps it shut until a condition
  holds.
- `on_found` is what finding it does, as a mission's effects: set a flag there, and a job of
  `kind = "task"` whose `goal` is that flag is done when the player finds it. Coming out of a
  fissure finds it too.

**Sealing a fissure.** A fissure with a `kind` ("crimson", say) can be sealed by a beam made
for that kind: a weapon whose `seals` lists it. The player holds the beam on the crack, and a
bar shows how much is sealed. The bar fills in `seal_time` seconds while the beam is on it. Once
the beam has been off it a moment, the seal slips back slowly. Ships in the way block the beam.
When the bar is full, both ends close for good, `sealed` is said and `on_sealed` happens. A beam
made for another kind does nothing to the crack, and the computer says why. Any sealing beam is
also an ordinary beam, so make it a `secondary` and it fights on the secondary trigger.

While it's open, a fissure can `spill` ships: a population's ship or a fleet, out of the crack
every `every` seconds while the player is within about 2,600 of it, never more than `most` of
them at once. Once the player starts sealing it, they come twice as often, and its
`defenders` drop out of hyperspace round the player: a population's ships or fleets, `count` of
them, to fight off what comes through. Make the spill raiders (`role = "pirate"`) or a government
at war with the defenders' government, and the defenders fight them.

```toml
[fissure.wren_rift]
name = "the Red Rift"
system = "wren_one"
position = [-2400.0, 2600.0]
to = "wren_rift_far"
kind = "crimson"
seal_time = 14.0             # seconds with the beam on it
color = [1.0, 0.24, 0.18]
charted = true
spill = { population = "wren_raiders", every = 21.0, most = 5, said = "Raiders come through the rift!" }
defenders = { fleet = "wren_squadron", count = 1, said = "A squadron drops in to cover you." }
sealed = "The rift is sealed!"
on_sealed = { set = ["wren_rift_sealed"] }

[weapon.wren_lance]
name = "Sealing Lance"
kind = "beam"
secondary = true
seals = ["crimson"]
shield_damage = 9.0
hull_damage = 5.0
reload = 0.12
range = 640.0
energy = 1.2
color = [2.4, 0.5, 0.4]

[outfit.wren_lance]
name = "Sealing Lance"
price = 60000
space = 0          # it always fits, so a job can give it
mass = 1.0
tech = 4
weapon = "wren_lance"

[mission.wren_seal]
name = "Seal the Red Rift"
kind = "task"
goal = "flag.wren_rift_sealed"
on_accept = { outfits = { wren_lance = 1 } }   # fitted as the job's taken, and kept
# ...offer, accept, done, pay as for any mission
```

## Models from a 3D program

A ship, a station or a creature can be a model you made yourself, drawn in place of the one the
game would build. The game reads **glTF 2.0** files (`.glb`), the format Blender and most other
3D programs export. It lights and shades a model as it does its own ships: by the system's star
and the lamps of ships near it, in the spray shop's colours, worn on a second-hand hull, with
flames out of its engines. The target panel shows it shaded and as a wireframe.

The example plug-in has one: the Ice Cutter, sold in Sorrel's shipyard. Its file is
`models/sorrel/cutter.glb`; open it in Blender (File → Import → glTF 2.0) to see how it's put
together.

Worlds aren't models. The game builds every world from its numbers: its `surface` (palette,
oceans, clouds, cities, ice caps, air), its `shape`, `rings`, `habitats` and the `landscape` of
its landing view. Use the [builder (F2)](#the-builder-f2) to make one and see each change as you
make it, or paint its surface yourself: see [World maps](#world-maps).

### Which program

Any program that exports glTF 2.0 will do:

| Program | Cost | How it exports |
|---|---|---|
| [Blender](https://www.blender.org) | Free, for macOS, Windows and Linux | File → Export → glTF 2.0, built in. The steps are [below](#in-blender-step-by-step). |
| [Blockbench](https://www.blockbench.net) | Free | File → Export → Export glTF Model. Low-poly and blocky; an easy first ship. |
| 3ds Max, Maya, Cinema 4D, Modo, Houdini | Paid | glTF export built in or as a plug-in, depending on the version. |

If yours exports only FBX or OBJ, import that into Blender and export glTF from there.

### The rules a model follows

**Which way it faces.** Point the nose along glTF's front, +Z, with its top up, +Y. In Blender
that means the nose points at -Y, toward you in the Front view (numpad 1), with the top up
(+Z): the exporter's **+Y Up** setting turns it the rest of the way. A model that faces another
way needs no turning: say which way its nose and its top point in the file with `nose` and `up`
(below).

**Size.** Any units. The game scales a ship or a creature so it's the hull's `length` long,
nose to tail, and a station so it fills the station's `size`. Its middle is the middle of the box
round it, wherever its origin is. Model it at about its real size anyway (a 20-metre skiff, 20
Blender units long), so the engines' sizes read sensibly.

**What players see.** The camera looks down on the flight plane, so a ship's top is what players
see most. Put the detail there. The rest shows as it turns in the main menu.

**Triangles.** Under 15,000 is kind to slower machines; above that the game warns you. The most
it takes is 40,000 for a ship or a creature and 120,000 for a station. Quads and larger faces are
fine; the export turns them into triangles.

**Materials are known by their names** (any case, and anything may follow: `paint`,
`Paint.hull`, `trim_stripes`):

| Material name starts with | Drawn |
|---|---|
| `paint` | In the hull's `paint` colour, and the spray shop's. The material's own colour is ignored; its image, if it has one, is multiplied in, so a grey image of panels or decals takes the paint. The game's panel lines go over it (see `panels`). |
| `trim` | The same, in the hull's `trim` colour. |
| `engine` | The insides of the nozzles: they glow in the material's emission colour (or its base colour) and brighten with thrust. |
| anything else | As it is: its base colour, metallic, roughness and emission (with its strength), times its base colour image and its emission image. Glass, bare metal, hazard stripes, running lights. |

In Blender these are the Principled BSDF's Base Color, Metallic, Roughness, and Emission Color
and Strength.

**Images.** PNG or JPEG, at most four to a model, each at most 2048 pixels on a side; the game
keeps them at 1024 at most. Only base colour and emission images are used: normal, roughness,
metallic and occlusion maps are left out. Only the first UV map is read. Nothing is see-through:
glass is drawn solid, so make it dark and glossy.

**Smooth or flat.** The model's own normals are used, so Shade Smooth, Shade Auto Smooth and Shade
Flat look as they do in Blender. A file with no normals is drawn flat.

**Engines.** An empty named `engine…` (`engine`, `Engine.L`, `engine_main`) is where a flame
comes out. Put it at the mouth of the nozzle; the flame always points straight back. Its
**scale** is the flame's radius, in the model's own units: a nozzle 1.1 units across wants an
empty scaled 0.55. (In Blender scale the empty itself, with S; its Display Size isn't exported.)
Up to 16 engines burn. A ship with none flies with no flames.

**Lamps.** An empty named `lamp…` is a lamp that lights what's round the ship: its own hull,
ships near it, a world it flies over. Lamps shine only on a hull whose look has `lamps`, which
says how many of them shine (up to 8), their colour and their reach (see
[Lamps](reference.md#lamps)). Lit windows and running lights are materials with emission, not
lamps.

**Hardpoints.** Empties named `fixed…`, `turret…`, `pylon…` or `flush…` (`fixed.L`,
`turret.1`) are the ship's [hardpoints](reference.md#hardpoint): where its outfits are drawn and
its guns fire from. Two of a kind mirrored across the middle (`fixed.L` and `fixed.R`) are a
pair, taking one outfit between them. A hull's `look.hardpoints`, if it lists any, are used
instead. Without either, a model draws none of its outfits.

**Shadows.** A model's parts don't cast shadows on each other (nor do the game's own ships'). A
little ambient occlusion baked into its colour image (in Blender, with Cycles as the render
engine: Render Properties → Bake → Ambient Occlusion) gives it depth.

**Not read.** Animations and rigs (the model is drawn as it stands in the file: the game moves
its ships itself), cameras, the file's lights (use lamp empties), compressed meshes (Draco,
meshopt) and images other than PNG and JPEG (KTX2, WebP).

### Using it

A hull takes its model in its `look`:

```toml
[ship.ice_cutter]
name = "Ice Cutter"
# ...as any hull
look = { style = "human", length = 20.0, paint = [0.62, 0.70, 0.78], trim = [0.90, 0.42, 0.08], lamps = { count = 1, color = [1.0, 0.9, 0.7] }, model = { file = "models/sorrel/cutter.glb" } }
```

- `file`: from the plug-in's own folder. A `.glb` holds everything; a `.gltf` brings its `.bin`
  and images, which must sit in the same folder or below it.
- `nose` and `up`: which way its nose and its top point in the file (`+x`, `-x`, `+y`, `-y`,
  `+z`, `-z`). The defaults, `+z` and `+y`, are glTF's own. Flies backwards? `nose = "-z"`. On
  its side? Set `up`.
- `panels`: the game's panel lines and patchy tint on the paint and trim. On unless
  `panels = false`, for a model whose images have their own.
- The look's `length` sets its size, `paint` and `trim` its colours, `style` the colour of its
  flames and lamps (each people's own). `seed`, `parts` and `patchwork` are for the game's own
  ships: a model ignores them, and outfits add nothing to it.
- Shots leave a model as they leave the game's own ships: there's nothing to place for guns.

A station takes one in its `station`; it turns about its `up`, with the station's `spin` and
`lean`:

```toml
[body.wayhouse]
kind = "station"
# ...as any station
station = { model = { file = "models/myplugin/wayhouse.glb" }, spin = 2.0, lean = 30.0 }
```

A creature takes one in its `look`. It still swims as the game's creatures do: whatever reaches
out to its sides ripples up and down like fins, and whatever lies behind its `body` swings like a
tail. Make it flat and broad, with a tail.

Keep your models under `models/<your plug-in's id>/`. Files are looked for from the top layer
down, so another plug-in's `models/sorrel/cutter.glb` replaces Sorrel's: that's how to give a
ship a new model on purpose, and why a folder of your own keeps it from happening by accident.

### Starting from a ship the game builds

You don't have to start from nothing. In the builder (F2), **Ships and stations**, pick a hull
(roll one, give it parts, paint it) and press **Export as a model file**: the game writes it as
it's built into `models/builder/<id>.glb` in the builder's folder (a total conversion begun in
the builder writes into its own folder, under its own id). It's already set up the way this
page asks: its nose along +Z and its top +Y, about its real size; faces that take the hull's
paint in materials named `paint`, the trim's `trim` (each face's shade in its vertex colour), the
nozzles `engine`, everything else in its own colours (`finish.N`, and `light.N` for what
glows); an empty `engine.N` at each flame, scaled to its radius, and `lamp.N` at each lamp.
Open it in Blender (File → Import → glTF 2.0), change it as you like, and export it back over
itself with the settings in step 8 below. **Draw the hull from it** on the same page, and from
then on every export shows in the game within a second.

### In Blender, step by step

These are Blender 4's names; Blender 3 has the same settings in much the same places.

1. **Start.** File → New → General, and delete the cube. Press numpad 1 for the Front view.
2. **Model** the ship with its nose toward you (-Y) and its top up (+Z), about its real size.
   Mirror modifiers, arrays and bevels are fine: the export applies them.
3. **Name the materials**: `paint` for the hull's main colour, `trim` for its second, `engine`
   for the glowing insides of the nozzles, and anything else for parts in their own colours
   (`glass`, `metal`, `light.port`). In the Material tab, set each one's Base Color, Metallic,
   Roughness, and Emission for parts that glow.
4. **Engines.** Shift+A → Empty → Sphere. Name it `engine.1`, move it to the mouth of a nozzle,
   and scale it (S) to the nozzle's radius. One for each nozzle.
5. **Lamps and hardpoints** (if it carries any): Shift+A → Empty → Plain Axes, named `lamp.1`,
   where the light comes from; and `fixed.L` and `fixed.R`, `turret.1` or `pylon.1` where its
   guns, turrets and launchers attach.
6. **Images** (if any): unwrap it (UV Editing), and plug an Image Texture into Base Color. Save
   the images as PNG or JPEG.
7. **Check** the Face Orientation overlay (Viewport Overlays): every face you can see should be
   blue. Red faces are inside out: select them, Mesh → Normals → Recalculate Outside (Shift+N).
8. **Export**: select the model and its empties, then File → Export → glTF 2.0 (.glb/.gltf):
   - **Format**: glTF Binary (.glb).
   - **Include**: Limit to Selected Objects (else everything in the scene comes too). Leave
     Cameras and Punctual Lights off.
   - **Transform**: +Y Up, on.
   - **Data → Mesh**: Apply Modifiers, UVs and Normals, on.
   - **Data → Material**: Materials Export; Images Automatic (PNG or JPEG).
   - **Data → Compression**: off.
   - **Animation**: off.

   Save it in your plug-in as `models/<your plug-in's id>/<name>.glb`.
9. **Use it**: add `model = { file = "models/<id>/<name>.glb" }` to the hull's `look`.
10. **Try it**: check it (below), then play. With the builder (F2) open, a model file in use is
    read again as soon as you export over it (or pick it on the **Ships and stations** page).

### Checking a model

`--check-data` ([above](#checking-your-plug-in)) reads every model and says what's wrong:

| It says | What to do |
|---|---|
| there's no `models/…` | The path is from the plug-in's own folder, and its case matters on Linux. |
| should be a path from the plug-in's own folder | No `..`, no `C:\…` or `/Users/…`. |
| isn't a glTF file | Export glTF 2.0 (.glb), not FBX, OBJ or a .blend. |
| needs the glTF extension `KHR_draco_mesh_compression` | Turn Compression off in the export. |
| has no triangles | Nothing was exported: select the model, or untick Limit to Selected Objects. |
| has … triangles; the most for one is … | Cut it down: a Decimate modifier does it in Blender. |
| … isn't a PNG or a JPEG, or is … pixels on a side | Save the images as PNG or JPEG, 2048 pixels on a side at most. |
| uses more than 4 images | Put the textures together in fewer images (an atlas). |
| nose … and up … lie along the same line | `up` must be square to `nose`. |

And warns when something looks off: a model much wider than it is long (it flies sideways: set
`nose`), a ship with no `engine…` empties, lamp empties on a hull with no `lamps` (or the other
way round), see-through materials, maps that aren't used, animations.

In the game:

- **It flies backwards or sideways**: set `nose`. **It's on its side or upside down**: set `up`.
- **Black patches, or you can see into it**: faces inside out (step 7).
- **The spray shop doesn't change it**: name the materials `paint…` and `trim…`.
- **No flames, or in the wrong place**: export the empties too (select them), name them
  `engine…`, and scale the empty itself, not its Display Size.
- **It looks faceted**: Shade Smooth or Shade Auto Smooth before exporting.
- **The wrong size**: change the hull's `length`, not the model.

## World maps

A planet, a moon or a gas giant can wear pictures you made: its colours, its lights by night,
its heights, its water and its clouds, painted or generated outside the game and wrapped round
it. The game still lights it as it does its own worlds: by the system's star, with a soft
terminator, the atmosphere's glowing rim, the shadows of its rings, a mirror's light and ships'
lamps; clouds drift and shade the ground below them, water glints, and the landing dive goes
into it as into any world.

The example plug-in's moon, Sorrel, is painted this way: open its `maps` folder to see its five
maps (made by a script, but any paint program would do).

### Which program

Anything that saves PNG or JPEG:

| Program | Cost | Good for |
|---|---|---|
| [GIMP](https://www.gimp.org) or [Krita](https://krita.org) | Free, for macOS, Windows and Linux | Painting a map flat. GIMP's Layer → Transform → Offset (by half the width, wrap around) brings the seam to the middle to paint across it. |
| [Blender](https://www.blender.org) | Free | Painting on the globe itself (Texture Paint on a UV sphere), and baking heights. The steps are [below](#in-blender-painting-on-the-globe). |
| Photoshop, Affinity Photo | Paid | Painting a map flat, as GIMP. |

Use only pictures you made or have the right to share: a plug-in carries its maps to everyone
who installs it.

### The rules a map follows

**Its shape.** Every map is *equirectangular*, the usual way to flatten a globe: twice as wide as
it is tall (2048 × 1024, say). Left to right is once round the world, west to east; the left and
right edges meet behind it, at longitude 180, and the map's middle is longitude 0. Top to bottom
is from the north pole to the south: the top row is all one point, the pole, and so is the
bottom row.

- **Make the edges meet.** Whatever runs off the right edge comes back on the left, or a line
  shows down the world.
- **Keep the poles plain.** The rows near the top and bottom are squeezed into a small cap, so
  detail painted there pinches into a swirl. Plain ice, sea or cloud is safest.

**Its size.** At most 8192 × 4096. The game keeps the colour map at most 4096 wide and the others
at most 2048, so bigger only costs loading time. 2048 × 1024 is plenty for a world; a small moon
looks fine at 1024 × 512. The other maps may be smaller than the colour map (Sorrel's are half
its size), but should be the same shape.

**PNG or JPEG**, 8 or 16 bits. Paint colours as they should look by full daylight, with no
shading, shadows or highlights painted in: the game lights the world itself, from wherever its
star is. Leave the atmosphere's haze out too (the world's `atmosphere` adds it), and clouds if you
give a clouds map.

| Map | What it is |
|---|---|
| `color` | The world's colours. **The only one needed.** With `over`, transparent where the game's own surface should show. |
| `night` | Lights on the night side (cities, camps, lava), in their colours, on black. They show where the star doesn't reach, dimmed under clouds. |
| `height` | Heights in grey: white the highest ground, black the lowest. The game shades the slopes as the light crosses them. A 16-bit PNG gives smoother slopes than 8 bits. |
| `normal` | The slopes as a normal map instead (tangent space, OpenGL's way, green toward the north pole, as Blender bakes them; a DirectX normal map needs its green flipped). Give `height` or `normal`, not both. |
| `water` | Where there's water, in grey: white water, black land. Water glints in the star's light, and the game's own city lights keep off it. |
| `clouds` | Cloud cover: white where it's cloudy, black where it's clear (or a PNG that's transparent where it's clear). They drift slowly round the world and shade the ground. |

### Using it

A world takes its maps in its `surface`:

```toml
[body.sorrel]
system = "amaranth"
name = "Sorrel"
kind = "moon"
# ...as any world

[body.sorrel.surface]
seed = 526
palette = "ice"
atmosphere = [0.5, 0.7, 1.0]
spin = 0.3
tilt = 12.0
maps = { color = "maps/sorrel.png", night = "maps/sorrel-night.png", height = "maps/sorrel-height.png", water = "maps/sorrel-water.png", clouds = "maps/sorrel-clouds.png", port = [14.0, 24.0] }
```

- Each map's path is from the plug-in's own folder. Files are looked for from the top plug-in
  down, so keep your maps under a name of your own (`maps/sorrel.png`, or
  `maps/<your plug-in's id>/…`).
- `port = [latitude, longitude]`, in degrees, north and east positive: where on the map the port
  stands. The landing view's ground takes the map's colour round it. The default, `[0.0, 0.0]`,
  is the map's middle.
- `relief`: how strongly `height` or `normal` shades the slopes. 1 as made, 0 flat, up to 4.
- `over = true` lays the colour map over the game's own surface, which shows wherever the map is
  transparent, with its own oceans, clouds and cities there. Paint just a great crater, a scar
  or a single continent onto a world the game makes:

```toml
[patch.body.sela.surface]
maps = { color = "maps/myplugin/crater.png", over = true }
```

The rest of `surface` still counts:

- `atmosphere`, `spin` and `tilt` as for any world. `seed` also sets which way the world faces at
  first.
- `ice` draws the game's polar caps over the map: leave it out (0) unless you want them.
- `clouds` and `cities` add the game's own clouds and city lights, unless the maps bring clouds
  or night lights. Leave them out for a world whose maps say it all.
- `palette` (with `ocean` and `cities`) still picks the landing view's style (coast, desert, ice,
  city, lava or bare rock); a world's [`landscape`](reference.md#landscape) sets it outright, and its
  `ground` and `rock` colours win over the map's.
- `ocean` makes no water on a map: the `water` map does.

### In Blender: painting on the globe

Blender's UV sphere is already unwrapped the equirectangular way, so you can paint straight onto
a globe and save the picture as a map.

1. **Start.** File → New → General, delete the cube, and Shift+A → Mesh → UV Sphere. Right-click
   → Shade Smooth.
2. **An image.** Go to the Texture Paint workspace. In the tool settings, Texture Slots → + →
   Base Color, 2048 × 1024 (untick Alpha unless you're painting a map to lay `over`).
3. **Paint** on the sphere in the viewport, and on the flat image on the left. The image's top is
   the sphere's top (+Z, the north pole).
4. **Save**: Image → Save As, PNG, into your plug-in's `maps` folder.
5. **Heights, night lights, water, clouds**: add another image for each (Texture Slots → +), paint
   it the same way in grey (or in colours, for night lights), and save it.
6. **Use it**: add `maps = { color = "maps/<name>.png" }` to the world's `surface`.
7. **Try it**: check it (below), then fly there. With the builder (F2) open, **Reload maps** after
   each save shows the change at once.

### Checking maps

`--check-data` ([above](#checking-your-plug-in)) reads every world's maps and says what's wrong:

| It says | What to do |
|---|---|
| maps.color: there's no `maps/…` | The path is from the plug-in's own folder, and its case matters on Linux. |
| should be a path from the plug-in's own folder | No `..`, no `C:\…` or `/Users/…`. |
| isn't a PNG or a JPEG | Save or export it as one: not WebP, TIFF, EXR or a paint program's own format. |
| is … ; the most is 8192x4096 | Scale it down: the game keeps at most 4096 pixels across. |
| give `height` or `normal`, not both | Keep one. |
| maps.relief is … / maps.port is … | `relief` goes from 0 to 4; `port` is a latitude from -90 to 90 and a longitude from -180 to 180. |

And warns when something looks off: a map that isn't twice as wide as it's tall (it's stretched
round the world), maps of different shapes, `relief` with nothing to shade, and maps on a body
that isn't a world (a station draws its own).

In the game:

- **A line down the world**: the map's left and right edges don't match.
- **A swirl or pinch at the top or bottom**: detail near the poles; paint them plainer.
- **It looks flat**: give it a `height` map, or raise `relief`. **Too craggy**: lower `relief`.
- **White caps over the map**: the world's `ice`; leave it out.
- **Lights on the day side, or none at night**: night lights show only where the star doesn't
  reach; under an ultraviolet star, everywhere.
- **The landing view's ground is the wrong colour**: set `port` to where the port stands on the
  map, or the world's `landscape.ground`.

## Pictures in the sky and behind the map

A system's sky can hang a picture far behind everything: a nebula, a galaxy, a field of stars.
It stays put as you fly, as the stars do, and fades out toward its edges into the game's own
sky. A galaxy's map can show a picture behind its systems in place of its drawn shape.

```toml
[system.cinderwell]
# ...
sky = { seed = 4410, density = 0.4, picture = { file = "pictures/veil.jpg", size = 80.0, at = [10.0, 5.0], glow = 0.35 } }

[galaxy.reach]
# ...
picture = { file = "pictures/reach.jpg", glow = 0.45 }
```

- **`sky.picture`**: `file` (a PNG or a JPEG from your plug-in's folder), `size` (degrees across
  the sky; the view as you fly is about 42 degrees tall and 75 wide), `at` (degrees right and up
  from the middle of the view), `turn` (degrees clockwise), `glow` (how bright: 0.2 to 0.5 keeps
  ships easy to see against it), `fade` (how much of each edge fades out) and `cover` (how much
  it hides the game's own stars behind it). Every field is in the [reference](reference.md#skypicture).
- **A galaxy's `picture`**: `file`, `glow` (0 to 1), `zoom` (1 just covers the map) and `at` (the
  point of the picture at the map's middle, from 0 to 1 across and down). See the
  [reference](reference.md#mappicture). The faint stars sprinkled on the map take their colours
  from it, as do the galaxy's stars on the map of all the galaxies.
- **`soft`**, on either, smooths the picture's own detail away, from 0 (as it is) to 1 (only its
  colours and glow, its bright clouds and dark lanes). A photograph full of sharp stars can be
  busy behind ships or a map's systems: the base game's maps are fully soft and its skies 0.7.

Crop away any black edges first (a telescope's mosaics have ragged ones): the fade softens a
picture's edges, not black notches in it. About 2,000 pixels across is plenty; the game keeps at
most 4,096. The base game hangs pictures from NASA's Roman Space Telescope in a few of its skies
and behind each galaxy's map; NASA's pictures can generally be used with a credit (each picture's
page gives its line), but never NASA's logo, and nothing may suggest NASA endorses your plug-in.
As with maps, use only pictures you have the right to share.

`--check-data` says when a picture can't be found or read, is bigger than 8192 pixels on a side,
or is placed or softened out of range.

## Sharing a plug-in

Zip the plug-in's folder. Players unzip it into their plug-ins folder. Say in `description`
which version of the game it was made for. Share it, and ask for help making one, on the
[EV: Zenith Discord server](https://discord.gg/2QEsyj9SAu). Use only names, pictures and text you made or have
the right to share, and nothing from other games.

The format may still change before version 1.0. Each release's notes say what changed, and
[reference.md](reference.md) is always made from the current game.
