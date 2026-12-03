# Making plug-ins for Escape Velocity: Zenith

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
- **[The example plug-in](../../examples/plugins/sorrel)**: a small ice moon with a port, an
  outfit sold there, and two changes to the base game.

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

**Order.** The base game loads first, then a total conversion if there is one, then the plug-ins
folder's plug-ins in name order, then any `--plugin` ones in the order given. A later layer
beats an earlier one. If two plug-ins change the same thing, the one that loads later wins. A
plug-in that builds on another names it in `requires`; the game stops with a message if that one
isn't loaded before it (plug-ins in the folder load in name order, so name yours to sort after
the one it needs).

## A plug-in's folder

```text
sorrel/
  mod.toml          what the plug-in is
  data/             its records: any number of .toml files, in any folders, any names
    sorrel.toml
    changes.toml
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
  `commodity`, `faction`, `population`, `fleet`, `scenario`, `mission`, `person`, `rumour`,
  `news`, `crowd`, `species`, `theme`, `arrival`. [reference.md](reference.md) has the fields of
  each.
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

A plug-in with `replaces_base = true` in its `mod.toml` replaces the base game: none of the
base game's records load, and it supplies its own systems, ships, factions and scenario from
scratch. Plug-ins can still sit on top of a total conversion.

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

Press F2 while flying to open the builder:

- Edit the system you're in, or any of its worlds, field by field, and see each change at once.
  Numbers drag, colours pick, fields with a few choices drop down.
- **+ World here** makes a world where your ship is.
- **+ System next door** makes a new system beside this one on the map, with a lane to it, and
  takes you there.
- With the builder open, the map (M) is editable: drag a system to move it, Shift-click one to
  open or close a lane to it from where you are.

**Save as plug-in** writes it all into the `builder` folder in your plug-ins folder: the worlds
and systems you made, whole, and your changes to everything else, as patches. It's an ordinary
plug-in: open its `data/builder.toml` to see what you made, copy it into your own plug-in, or
share the folder as it is.

## Things worth knowing

**Positions and sizes.** Everything in a system sits on a flat plane, in game units; its jump
limit is usually 2,500 to 3,500 out from the star. A world's `orbit` is its distance from the
star and its angle (degrees, clockwise from up). A world's `size` is how big it looks from the
flight plane, so a bigger number reads as a nearer, bigger world. `map` positions are on the
star map, where neighbouring systems are about 150 apart. Data positions with three
numbers are `[x, y, z]`: z is depth, positive behind the flight plane.

**Colours** are three numbers, red, green, blue, in linear light: usually 0 to 1; above 1
glows.

**Ships** are drawn by the game from their `look`: `style` is the people who built them
(`human`, `ossuin`, `kethra`, `vey`, `orrun`, `aumari`), `seed` picks one of that people's
designs, `length` its size, `paint` and `trim` its colours, and `parts` asks for particular
engines, wings or fittings (see `ShipLook` in the reference). Try seeds until one looks right.

**Interface colours** are `[theme.<id>]` records. A hull's `theme` sets the interface while you
fly it (the player can override it); a scenario's sets the default.

**Conditions** decide when a mission is offered, who's in a bar, and which rumours go round:

```toml
when = "standing.harbor_league >= 10 and not flag.lamp_run_done"
```

- Names: `credits`, `day`, `standing.<faction>`, `flag.<name>` (1 if set, else 0),
  `done.<mission>` (times done), `jobs` (missions under way), `cargo_free`, `berths_free`,
  `species.<id>` (1 if the player is one).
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
hold = "bar"                       # or "exchange", "missions", "outfitter", "spray_shop"
hold_text = "The dockmaster is at the parade. Try the bar."
release_text = "Your dockmaster finds you in the bar, in a paper crown."
```

At most one happens a landing. Text can use `{here}`, `{pilot}` and `{ship}`.

**Starts** in a scenario (`starts.<species>`) can offer a captain's name (`pilot`) and tell their
story so far (`backstory`, paragraphs separated by a blank line, with `{pilot}` and `{ship}`),
shown as the player names their captain and ship.

**Mission text** can use blanks the game fills in: `{cargo}`, `{tons}`, `{passengers}`,
`{people}` ("one passenger", "3 passengers"), `{dest}` (the world), `{dest_system}`,
`{system}`, `{pay}`, `{days}`, `{deadline}` (the day it's due), `{target}` (a bounty's ship)
and `{here}` (the port it's offered at).

**What a plug-in can't do yet:** bring its own 3D models, pictures or sounds (everything is
drawn by the game from the data), or change how things behave beyond what the fields allow.

## Sharing a plug-in

Zip the plug-in's folder. Players unzip it into their plug-ins folder. Say in `description`
which version of the game it was made for. Use only names, pictures and text you made or have
the right to share, and nothing from other games.

The format may still change before version 1.0. Each release's notes say what changed, and
[reference.md](reference.md) is always made from the current game.
