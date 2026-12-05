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
  outfits sold there, a pilot for hire in its bar, and two changes to the base game.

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
  sounds/           its sound files, if it brings any (any folders under the plug-in's own)
    ice_creak.ogg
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
  `commodity`, `faction`, `population`, `fleet`, `creature`, `scenario`, `mission`, `person`,
  `rumour`, `news`, `crowd`, `species`, `theme`, `arrival`, `code`, `music`, `sound`, `names`,
  `hail`, `galaxy`, `wormhole`, `switch`, `resident`. [reference.md](reference.md) has the fields of each.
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

**Numbers.** The number keys pick a system's worlds, 1 to 9. A body's `order` gives its number
(`order = 1` makes it the system's main world); without one, worlds with a port come first, then
stations with a port, then the rest, the inner ones first.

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

Rocks never strike a world: near one they swing round its edge and away. A body with a `shield`
is the exception. It stands in a thin glassy bubble, the rocks of a field round it circle it and
sink slowly until they burst against the bubble, and strays drifting near are drawn in:

```toml
[body.my_rock.shield]
color = [0.5, 1.05, 1.45]   # brighter than 1 glows
reach = 1.55                # how far out, against the body's radius; a stretched one needs more
pull = 3.5                  # how fast its own field's rocks sink toward it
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
peoples who live in its system, a government's warships nowhere, and independent yards' hulls
everywhere. In order, a hull is:

- never sold if it's `unsold`, or `built_for` a government (that government's own warship);
- with `sold_by`, sold only at those governments' yards;
- with `independent = true`, sold at every yard;
- otherwise sold where its people (its `look.style`) live: at any port in the system.

Who lives at a port is its `peoples` list; without one, the people whose government runs it,
else (a station) the people who built it, else humans:

```toml
[ship.longshot]
name = "Longshot"
built_for = "harbor_league"    # the League's own: no yard sells it
# ...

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
  `done.<mission>` (times done), `jobs` (missions under way), `cargo_free`, `berths_free`,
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
```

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

**A light enemy.** A mission's effects can move one port's feeling for the player apart from its
government's: `on_done = { standing = { orrun_holds = -4.0 }, ports = { bellhouse = -6.0 } }`.
The offer shows these stakes, a port forgets a little every day, and at −10 it turns the player
away until it has.

**Paying the player.** Any effects (a mission's, an arrival event's, a hail's, a switch's) can
pay credits or take them: `effects = { credits = 10000 }` (a negative number takes, never below
nothing).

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

The game plays two sounds by their ids: `land`, as the ship comes down to a world, and
`take_off`. Players set music, ambience and effects volumes in Settings.

**What a plug-in can't do yet:** bring its own 3D models or pictures (everything is drawn by the
game from the data), or change how things behave beyond what the fields allow.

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

The far mouth can be in the same galaxy, as a shortcut. Put a world that sells fuel near the
far mouth: players come out with one jump's fuel.

## Sharing a plug-in

Zip the plug-in's folder. Players unzip it into their plug-ins folder. Say in `description`
which version of the game it was made for. Share it, and ask for help making one, on the
[EV: Zenith Discord server](https://discord.gg/2QEsyj9SAu). Use only names, pictures and text you made or have
the right to share, and nothing from other games.

The format may still change before version 1.0. Each release's notes say what changed, and
[reference.md](reference.md) is always made from the current game.
