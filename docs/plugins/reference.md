# Plug-in data reference

Every kind of record a plug-in can hold, and every field of each, made from the game's own
data model. How plug-ins work (folders, `mod.toml`, replacing, patching, removing) is in
[the guide](README.md).

Numbers are written plainly (`3`, `0.5`). Colours are three numbers, red, green and blue, in
linear light, usually 0 to 1 (brighter than 1 glows). Positions are `[x, y, z]`: x to the
right, y down the map, z depth (positive is behind the flight plane, negative in front).
Angles are degrees. A field marked **required** must be there; the others can be left out.
Unknown fields are errors, so a misspelt field never goes unnoticed.

## Kinds of record

| Kind | Written as | Read as |
|---|---|---|
| system | `[system.<id>]` | [System](#system) |
| body | `[body.<id>]` | [Body](#body) |
| ship | `[ship.<id>]` | [Ship](#ship) |
| outfit | `[outfit.<id>]` | [Outfit](#outfit) |
| weapon | `[weapon.<id>]` | [Weapon](#weapon) |
| explosion | `[explosion.<id>]` | [Explosion](#explosion) |
| commodity | `[commodity.<id>]` | [Commodity](#commodity) |
| faction | `[faction.<id>]` | [Faction](#faction) |
| population | `[population.<id>]` | [Population](#population) |
| fleet | `[fleet.<id>]` | [Fleet](#fleet) |
| creature | `[creature.<id>]` | [Creature](#creature) |
| scenario | `[scenario.<id>]` | [Scenario](#scenario) |
| mission | `[mission.<id>]` | [Mission](#mission) |
| person | `[person.<id>]` | [Person](#person) |
| rumour | `[rumour.<id>]` | [Rumour](#rumour) |
| news | `[news.<id>]` | [News](#news) |
| crowd | `[crowd.<id>]` | [Crowd](#crowd) |
| species | `[species.<id>]` | [Species](#species) |
| theme | `[theme.<id>]` | [Theme](#theme) |
| arrival | `[arrival.<id>]` | [ArrivalEvent](#arrivalevent) |
| code | `[code.<id>]` | [Code](#code) |
| music | `[music.<id>]` | [Music](#music) |
| sound | `[sound.<id>]` | [Sound](#sound) |
| names | `[names.<id>]` | [Names](#names) |
| hail | `[hail.<id>]` | [Hail](#hail) |
| galaxy | `[galaxy.<id>]` | [Galaxy](#galaxy) |
| wormhole | `[wormhole.<id>]` | [Wormhole](#wormhole) |
| fissure | `[fissure.<id>]` | [Fissure](#fissure) |
| switch | `[switch.<id>]` | [Switch](#switch) |
| resident | `[resident.<id>]` | [Resident](#resident) |
| arrest | `[arrest.<id>]` | [Arrest](#arrest) |
| storyline | `[storyline.<id>]` | [Storyline](#storyline) |
| scene | `[scene.<id>]` | [Scene](#scene) |
| preset | `[preset.<id>]` | [Preset](#preset) |
| chase | `[chase.<id>]` | [Chase](#chase) |
| pursuit | `[pursuit.<id>]` | [Pursuit](#pursuit) |
| rival | `[rival.<id>]` | [Rival](#rival) |

## Types

### System

A record: `[system.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `map` | [2 numbers] | optional | Position on the cluster map. Inside a shell (a system some shell's `interior` names), leave it out: the inside sits where its shell's system does. |
| `links` | list of text | optional |  |
| `galaxy` | text | optional | The galaxy it's in (a galaxy id). Absent: the home galaxy (the one marked `home`). Lanes stay inside a galaxy; only wormholes cross between them. |
| `government` | text | optional | The faction that governs it (a faction id). |
| `star` | [Star](#star) | **required** |  |
| `jump_limit` | number | default 1200.0 | How far from the star a hyperspace jump can start. |
| `sky` | [Sky](#sky) | optional |  |
| `traffic` | [Traffic](#traffic) | optional | The ships that come and go here. |
| `creatures` | list of [Sighting](#sighting) | optional | Wild creatures that may be here, each by its own chance as you arrive. They're rare, and go where their food is: rock-eaters where there are asteroids, gas-eaters where the sky has gas. |
| `above` | [Above](#above) | optional | What hangs above the camera, out of sight, lighting and shading the scene. |
| `no_climb` | text | optional | Set, and nobody can climb off the plane here: a gravity well, or something like it, holds every ship down. It's what the player is told when they try, or when they arrive up high and are pulled down. |
| `well` | [Well](#well) | optional | A gravity well at the system's heart, pulling every ship toward it (see `Well`). |
| `storms` | [Storms](#storms) | optional | Firestorms circling the star in a ring, with a calm eye inside it where ships drop out of hyperspace (see `Storms`). Set the jump limit beyond the ring: to jump out, a ship has to cross the storms. |
| `ambience` | text | optional | The system's own sound, looped while you're in it (a sound id): what its conditions sound like, such as a well's groan or a star's crackle. Quieter while you're landed. |
| `fields` | list of [Field](#field) | optional | Asteroids and space junk adrift here: belts round the star, or clouds round a world or station (see `Field`). None: open space. |
| `hazard` | text | optional | A danger worth warning captains of, in a few words ("Shroud raiders"; "a field of mines"): the star map marks the system orange and its facts say this. A gravity well or a flare star counts as a hazard without it. |
| `secured` | [Secured](#secured) | optional | A secured system: its government's warships fire on any ship here that hasn't its ID code or a job that ends here (see `Secured`). The star map marks it orange. |
| `wary` | [Wary](#wary) | optional | Wary of strangers here (see `Wary`): overrides its government's. |
| `hidden` | true or false | optional | Off every chart: the star map shows neither it nor its lanes (not even as a grey dot), no course can be set for it and no job goes there, until the captain has been there or had it charted (`effects.chart`: a rumour, a hail, a mission, a switch). |
| `flare` | [Flare](#flare) | optional | A flare star: now and then it throws out a pulse that knocks out every ship in the system that isn't hardened against it (see `Flare`). |
| `description` | text | optional | What players read about it. |

### Secured

A system closed to strangers. Its government's warships fire on any ship here that hasn't its ID code (`code`) or a job that ends here.

| Field | Type | | What it is |
|---|---|---|---|
| `code` | text | optional | The ID code that lets a ship in (a `code` id). Absent: only a job that ends here does. |
| `warning` | text | default "This is a secured system. You have no business here: leave, or be fired on." | What the warships say as an outsider arrives. |

### Wary

Wary of outsiders: a government, a system or a single port that distrusts captains it doesn't know. On a government (`[faction.<id>.wary]`) it holds at every port the government runs and for its warships in every system it runs; a system's (`[system.<id>.wary]`) overrides it there, and a port's (`[body.<id>.wary]`) overrides both at that port. Each degree is a field of its own, so any mix can be set: a port that only charges strangers more, one that shuts its bar and yard to them, one that won't let them land at all, warships that warn them off or fire on sight. `trust` is the road in: stages, by standing with the government, that ease it. A stranger is anyone it doesn't know: not of its `peoples`, not flying for its government, an ally or one of its `governments`, holding none of its `codes`, and not yet through a `trust` stage that's `known`. That goes for every ship, not only the player's: other peoples' traders mostly keep away (`strays`), and its warships see off the ones that come.

| Field | Type | | What it is |
|---|---|---|---|
| `peoples` | list of text | optional | The peoples it knows (species ids): their captains are no strangers. Absent: the species whose `government` is this one or an ally of it. |
| `governments` | list of text | optional | Governments whose ships and captains it knows, beside its own and its allies (either naming the other). |
| `codes` | list of text | optional | ID codes (`code` ids) that make a ship known. |
| `refuse` | true or false | optional | Strangers may not land at its ports. |
| `markup` | number | default 1.0 | What strangers pay: fuel, goods, outfits and repairs cost this many times as much, and what they sell fetches this much less. 1, the default: fair prices. |
| `closed` | list of [Service](#service) | optional | Services its ports keep shut from strangers ("bar", "missions", "outfitter", "shipyard", "spray_shop", "repair", "hall", "refuel", "exchange"). |
| `attack` | [WaryAttack](#waryattack) | optional | What its warships do about a stranger in a system it runs: "never" (the default), "warn" (warn it off, then fire once it has stayed `grace` seconds, or come within `near` of one of its ports) or "on_sight" (fire at once, no warning). |
| `grace` | number | default 20.0 | Seconds a warned stranger has to leave before its warships open fire. |
| `near` | number | optional | How close to one of its ports a stranger not let land may come before its warships open fire, warned or not. 0, the default: no limit. |
| `gains` | number | default 1.0 | On a government's only: the share of the standing a stranger earns with it that counts (0 to 1), so trust comes slowly. Losses count in full. 1, the default: all of it. |
| `strays` | number | default 1.0 | How much of the traffic of governments and peoples it doesn't know still comes to the systems it runs (0 to 1). 1, the default: as much as anywhere. |
| `label` | text | default "Outsiders not welcome" | A few words for the star map and the spaceport. |
| `why` | text | optional | Why, in a sentence: shown with the label, and given when a stranger is turned away. |
| `warning` | text | optional | What its warships say to a stranger as it arrives. |
| `refused` | text | optional | What a port says turning a stranger away. Absent: the port names `why`. |
| `trust` | list of [TrustStage](#truststage) | optional | The road to trust: stages reached by standing with the government, each easing what it names. Every stage at or below the player's standing holds at once. |

### TrustStage

One stage on the road to a wary government's trust (`Wary.trust`).

| Field | Type | | What it is |
|---|---|---|---|
| `at` | number | **required** | The standing with the government that reaches it. |
| `holds_fire` | true or false | optional | Its warships hold their fire: they still warn the stranger off. |
| `lands` | true or false | optional | The stranger may land, and its warships no longer warn them off. |
| `fair` | true or false | optional | Fair prices: no `markup`. |
| `opens` | list of [Service](#service) | optional | Services opened to the stranger, out of `closed`. |
| `known` | true or false | optional | Known: no stranger any more, and nothing of the rest holds. |
| `note` | text | optional | A line for the spaceport, at this stage ("They let you land, and watch you do it"). |

### WaryAttack

What a wary government's warships do about strangers (`Wary.attack`).

One of:

- `never` (the default): Nothing.
- `warn`: Warn them off, and fire once they've stayed too long or come too close.
- `on_sight`: Fire at once.

### Flare

A flare star. Now and then the star swells and throws out a pulse, a wave of light that sweeps out across the system. Every ship it passes goes dark, unless it's hardened (an outfit with `hardened`): shields down, engines dead, its computers rebooting. A ship on a pad, or in hyperspace, is safe.

| Field | Type | | What it is |
|---|---|---|---|
| `every` | number | default 90.0 | Seconds between pulses. |
| `first` | number | default 3.0 | Seconds after a ship arrives until the first pulse it meets. |
| `warn` | number | default 5.0 | Seconds of warning: the star swells and flickers before it lets go. |
| `outage` | number | default 35.0 | Seconds a ship it knocks out stays dark while its computers reboot. |
| `speed` | number | default 3200.0 | How fast the pulse sweeps out from the star, units a second. |
| `color` | [3 numbers] | default [0.7, 0.85, 1.0] | Its colour, linear RGB. |
| `alert` | text | default "<<< EMP FLARE >>>" | What flashes up as the star swells. |

### Field

Asteroids and space junk adrift in a system. Flying through them does only a little harm, to shields alone: a rock that strikes your shields breaks into pieces that fly off, and junk is knocked aside. A ship with mining gear can catch a rock, mine it and zap what's left (see `Outfit::mining`). Or trees standing in an orchard's rows (`pieces`, `rows`, `still`), whose fruit the same gear shakes down (`words`).

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | optional | What the star map calls it ("the Brack belt"); absent: "an asteroid belt" or "junk". |
| `around` | text | optional | A cloud round this body (a body id in the same system), out to `radius` from it. Absent: a belt round the star, `radius` out. |
| `radius` | number | **required** | A belt: its distance from the star. A cloud: how far it reaches from its body. |
| `width` | number | default 700.0 | A belt: how wide it is. |
| `span` | [2 numbers] | optional | A belt: the part of the circle it fills, from and to, in degrees round the star (0 is up on the map, clockwise). Absent: all the way round. |
| `density` | number | **required** | How thick it is: pieces in each 1,000 by 1,000 square of it (the screen shows about 800 by 450 at the usual zoom). About 10 is sparse, 40 thick, 100 dense; 0 empty. |
| `junk` | number | optional | How much of it is junk, old satellite parts and the like, 0 (all rock) to 1 (all junk). |
| `sizes` | [2 numbers] | default [5.0, 24.0] | The smallest and biggest pieces: their radius. |
| `color` | [3 numbers] | default [0.42, 0.39, 0.36] | The rocks' colour (linear RGB): grey stone, rusty iron, white ice. |
| `ore` | text | default "ore" | What mining a piece here gives (a commodity id): ore from rocks, fruit from trees. |
| `drift` | number | default 5.0 | How fast the pieces drift, units a second. |
| `pieces` | [FieldPieces](#fieldpieces) | optional | What its pieces are: `rocks` (the default; `junk` says how many are junk instead) or `trees`, standing upright, their leaves in the field's `color`, with fruit in their crowns while there's any left on them. On a shell's inner face trees stand on the ground; anywhere else they float, as rocks do. Most fields of trees want `still` and `rows` too. |
| `rows` | number | optional | Lays the pieces out in rows this far apart, a piece every `rows` along each, an orchard's grid (each a little off true), in place of `density`'s scatter. |
| `still` | true or false | optional | The pieces stay where they are: they don't drift or turn, and are never broken or knocked aside; a ship that runs into one bounces off. The mining gear works a piece where it stands and leaves it standing, bare, once there's nothing left on it; it bears again the next time the player comes to the system. |
| `words` | [FieldWords](#fieldwords) | optional | What the mining gear says working this field's pieces (the words for rocks if absent). |

### FieldPieces

What a field's pieces are (`Field.pieces`).

One of:

- `rocks` (the default): Rocks (and junk, as much as `junk` says).
- `trees`: Trees, upright, with fruit while there's any on them.

### FieldWords

What the mining gear says working a field's pieces (`Field.words`): a farm's tree shaker shaking trees, say, rather than a mining rig cutting rocks. In them `{what}` is the name of what the field gives (its `ore`), `{tons}` about how much there is on a piece, and `{got}` how much went into the hold from it. Any left out are the words for rocks.

| Field | Type | | What it is |
|---|---|---|---|
| `caught` | text | optional | Caught one (G): "Caught a rock: about {tons} t of {what} in it." |
| `done` | text | optional | Nothing left on it: "Zapped the rock: {got} t of {what} in the hold." |
| `let_go` | text | optional | Let go of (G again): "The mining gear lets the rock go." |
| `none` | text | optional | Nothing ahead to catch: "No rock ahead to catch: close in on one, nose first." |
| `bare` | text | optional | A `still` piece with nothing left on it: "Nothing left in that one." |
| `full` | text | optional | The hold filled while working one: "The hold is full: the mining gear lets the rock go ({got} t of {what} aboard from it)." |

### Well

A gravity well at a system's heart. It keeps pulling every ship toward the centre: coast, and you fall in; to get out to the jump limit you burn flat out. Its pull never quite matches a ship's own full thrust, so a ship under power can always climb out, however slowly. At the centre, the tides tear hulls apart. It holds heavy ships to the plane; small, light ones can still climb.

| Field | Type | | What it is |
|---|---|---|---|
| `pull` | number | **required** | How hard it pulls at the jump limit, as speed gained a second (a Tern's full thrust adds 240). |
| `max_pull` | number | **required** | It pulls harder farther in, up to this. |
| `grip` | number | default 0.75 | But never more than this share of a ship's own full thrust (a ship without power falls). |
| `reach` | number | default 1.6 | How far past the jump limit the pull reaches, as a multiple of it; it fades out on the way. |
| `drop_in` | number | default 0.7 | Where ships drop out of hyperspace, as a share of the jump limit: the well drags them in. |
| `core` | number | **required** | The core: inside this distance of the centre the tides tear at a hull (shields don't help). |
| `shear` | number | **required** | The share of its hull a ship loses a second at the very centre (none at the core's edge). |
| `light` | number | optional | Ships this heavy or lighter can still climb off the plane; heavier ones are held to it. |
| `hold` | text | default "The well's pull holds this ship to the plane." | What a heavier ship's pilot is told when they try to climb. |
| `alert` | text | default "<<< GRAVITY WELL DETECTED >>>" | The alert shown on the screen while in the well. |

### Storms

Storms of burning gas circling a system's star in a ring, each a vortex turning on itself as it goes round. Ships drop out of hyperspace in the calm eye inside the ring; to jump out they must cross it, past the jump limit beyond. A storm shoves a ship round with its swirl, turns it, and scorches its shields, then its hull, but never below `floor` of the hull: it can't disable or destroy a ship. The storms are drawn on the flight plane and on the radar.

| Field | Type | | What it is |
|---|---|---|---|
| `eye` | number | default 900.0 | The calm eye round the star, world units: ships drop out of hyperspace inside it. |
| `ring` | [2 numbers] | **required** | The ring the storms circle in: their centres lie between these distances from the star. |
| `count` | whole number | default 24 | How many storms there are. |
| `sizes` | [2 numbers] | default [300.0, 650.0] | The smallest and largest storm's radius, world units. |
| `drift` | number | default 40.0 | How fast the storms go round the star, world units a second (each a little differently, so gaps open and close). |
| `swirl` | number | default 150.0 | How hard a storm shoves a ship round at its heart, as speed gained a second (a Tern's full thrust adds 240): less than a ship's thrust, or it couldn't fly out. |
| `spin` | number | default 0.6 | How fast the storms turn on themselves, radians a second (negative: the other way). |
| `heat` | number | default 30.0 | Shield points a second a storm burns off at its heart; once the shields are gone, half that from the hull. |
| `floor` | number | default 0.35 | The share of its hull a storm never takes a ship below. |
| `colours` | `[[f32; 3]; 3]` | default [[2.4, 1.5, 0.5], [1.4, 0.38, 0.08], [0.3, 0.06, 0.03]] | Their colours (linear RGB, brighter than 1 to glow): the hottest streaks, the body, and the smoky edge. |
| `arrival` | text | optional | What the pilot is told dropping out of hyperspace into the eye. |
| `caught` | text | optional | What the pilot is told the first time their ship is caught in one, each visit. |

### Galaxy

A record: `[galaxy.<id>]`.

A galaxy: a star map of its own. Every system is in one (its `galaxy`, or the home galaxy); hyperspace lanes run only between systems of the same galaxy, and wormholes link galaxies. The map shows the galaxy you're in, and the others you know of.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `kind` | text | optional | What kind of galaxy it is, in words, for the map: "barred spiral", "irregular dwarf". |
| `home` | true or false | optional | The home galaxy: where every system that names no galaxy belongs. One galaxy at most. |
| `known` | true or false | optional | Known from the start, so the map offers it before anyone has been there or seen a wormhole that leads to it. |
| `shape` | [GalaxyShape](#galaxyshape) | optional | How the map draws it, faintly, behind its systems. |
| `color` | [3 numbers] | default [0.55, 0.62, 0.85] | Its colour on the map, linear RGB. |
| `description` | text | optional | What players read about it. |
| `sectors` | list of [Sector](#sector) | optional | Its named regions (`[[galaxy.<id>.sectors]]`): the map shades each round its systems and names it, and a system's facts say which it's in. |
| `nebulae` | list of [Nebula](#nebula) | optional | Clouds of gas or dust the map draws round some of its systems (`[[galaxy.<id>.nebulae]]`). |
| `picture` | [MapPicture](#mappicture) | optional | A picture the map shows behind its systems, faintly, in place of its `shape` (see `MapPicture`). |
| `place` | [GalaxyPlace](#galaxyplace) | optional | Where it lies on the map of all the galaxies you know, and how big it's drawn there (see `GalaxyPlace`). Absent: set round a circle with the others, all the same size. |

### GalaxyPlace

Where a galaxy lies on the map of all the galaxies you know, where each is drawn as its `shape` and the wormholes you know of join them.

| Field | Type | | What it is |
|---|---|---|---|
| `at` | [2 numbers] | **required** | Where, `[across, down]`, in any units you like: the map fits them all in. |
| `size` | number | default 1.0 | How big it's drawn against the others, from 0.25 to 3: 1 is the usual size. |

### MapPicture

A picture behind a galaxy's map: a photograph of a galaxy or a nebula, say. It fills the map, fading out at its edges, under the systems and lanes.

| Field | Type | | What it is |
|---|---|---|---|
| `file` | text | **required** | The picture, a PNG or a JPEG from the plug-in's own folder: `pictures/reach.jpg`. Files are looked for from the top plug-in down. At most 8192 pixels on a side. |
| `glow` | number | default 0.5 | How strongly it shows, 0 to 1. |
| `zoom` | number | default 1.0 | How far it's enlarged: 1 just covers the map; 2 shows half of it across. |
| `at` | [2 numbers] | default [0.5, 0.5] | Which point of the picture sits at the map's middle, `[across, down]` from 0 to 1: `[0.5, 0.5]` its own middle. |
| `soft` | number | optional | How much of the picture's own detail is smoothed away, 0 to 1: 0 shows it as it is; 1 keeps only its colours and glow, its bright clouds and dark lanes, blurred to about a sixtieth of its width. The map's faint stars take their colours from it. |

### Nebula

A nebula on a galaxy's map: a cloud round some of its systems, drawn whether or not they're charted (it's seen from afar), with its name. A system's facts say it lies in it.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `systems` | list of text | **required** | The systems inside it (system ids, in this galaxy). The cloud is drawn round each, and between those that lie near each other. |
| `reach` | number | default 60.0 | How far it reaches round each system, in the map's units. |
| `color` | [3 numbers] | default [0.55, 0.62, 0.85] | Its colour on the map, linear RGB. |
| `dark` | true or false | optional | A dark nebula, of dust that hides the stars behind it: drawn as a shadow with a faint edge of its colour, where a bright one glows. |
| `description` | text | optional | What players read about it. |

### Sector

A named region of a galaxy: a government's heartland, a frontier, a stretch of lawless space. The map shades it faintly round its systems and writes its name across them, once any of them is on the map; a system's facts say which sector it's in and who holds it.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `systems` | list of text | **required** | The systems in it (system ids, in this galaxy). A system is in one sector at most. |
| `color` | [3 numbers] | default [0.55, 0.62, 0.85] | Its colour on the map, linear RGB: its holder's colour, say. |
| `government` | text | optional | Who holds it, if anyone does (a faction id), for the map's facts. |
| `about` | text | optional | A line about it, for the map's facts. |

### GalaxyShape

The shapes the map can draw a galaxy in.

One of:

- `spiral` (the default): Arms wound out from a bright core.
- `barred_spiral`: Arms wound from the ends of a bar of stars across the core.
- `elliptical`: A smooth, featureless oval of old stars.
- `irregular`: No shape to speak of: knots of young stars and gas, scattered.

### Wormhole

A record: `[wormhole.<id>]`.

One mouth of a wormhole: an Einstein-Rosen bridge to another place, most often in another galaxy. It pulls ships in as a gravity well does, and its spin drags them round it. Fly into the throat and you cross the bridge to the mouth it leads to: about a minute's run down the tunnel, dodging junk and pockets of hot plasma. The bridge drains the tank as you go: with more than one jump's fuel you come out with one; with less, the tank runs dry partway through (see `low_fuel`).

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `system` | text | **required** | The system it's in (a system id). |
| `position` | [2 numbers] | **required** | Its place on the flight plane, [x, y] (y down the map). |
| `to` | text | **required** | The mouth it opens into (a wormhole id). The way back is that mouth's own `to`. |
| `throat` | number | default 140.0 | The throat's radius as it looks from the flight plane: fly inside it to cross. |
| `depth` | number | default 4200.0 | How far behind the plane the throat lies (data depth). It's drawn there, bending the light of the stars behind it; the rules stay on the plane. Keep it deeper than the worlds that share the view with it. |
| `ergosphere` | number | default 560.0 | Inside this distance of its centre the throat's spin drags every ship round with it (frame dragging): nothing can hold still here. |
| `reach` | number | default 2400.0 | How far its pull reaches (its sphere of influence). The pull fades out toward this edge. |
| `pull` | number | default 110.0 | How hard it pulls at the ergosphere's edge, as speed gained a second (a Tern's full thrust adds 240). It pulls harder farther in, up to `max_pull`. |
| `max_pull` | number | default 190.0 |  |
| `grip` | number | default 0.75 | But never more than this share of a ship's own full thrust (a ship without power falls). |
| `drag` | number | default 70.0 | How hard the spin drags ships round at the throat, as speed gained a second, fading to nothing at the ergosphere's edge. Positive turns them clockwise on the map, negative the other way. |
| `glow` | [3 numbers] | default [0.45, 0.72, 1.0] | The colour of its light: the glow round the throat and down the bridge, linear RGB. |
| `transit` | [Crossing](#crossing) | optional | The run through the bridge. |
| `low_fuel` | [LowFuel](#lowfuel) | optional | What becomes of a ship that goes in with less than one jump's fuel. |
| `collapse` | [Collapse](#collapse) | optional | What happens to a ship whose hull gives way in the bridge. |
| `alert` | text | default "<<< WORMHOLE: EINSTEIN-ROSEN BRIDGE >>>" | The alert shown on the screen inside its pull. |
| `warning` | text | default "Warning: make sure the ship has more than 1 jump's worth of fuel, or the wormhole will empty the tank partway through." | What the ship's computer warns the first time the player jumps into its system. Empty: no warning. |
| `charted` | true or false | optional | On the star map from the start: wisps round its system, as though the player had crossed it already. Absent or false: both its mouths go on the map, fading in, once the player has crossed it. The wisps show wherever the map draws its system. |
| `map_glow` | [3 numbers] | optional | The colour of the wisps round its system on the star map, linear RGB. Absent: a soft blue. |
| `description` | text | optional | What players read about it. |

### Crossing

The run through a wormhole's bridge: down a tunnel of light, with space junk and pockets of ionised plasma coming at you, and the throat's walls, where tidal shear scrapes at the hull. Hits cost shields first, then hull. Shields recharge as usual, so a ship whose shields hold comes out fine.

| Field | Type | | What it is |
|---|---|---|---|
| `time` | number | default 60.0 | Seconds the run takes. |
| `junk` | number | default 1.0 | How much junk drifts in the bridge: 1 as usual, 0 none, 2 twice as much. |
| `plasma` | number | default 1.0 | How many pockets of plasma: 1 as usual, 0 none. |
| `shear` | number | default 1.0 | How hard the walls' tidal shear bites: 1 as usual, 0 harmless. |
| `damage` | number | default 1.0 | How hard junk and plasma hit: 1 as usual. |

### LowFuel

What a wormhole does with a ship that goes in with less than one jump's fuel in the tank.

One of:

- `empty` (the default): The bridge drains it as it drains every ship, and its tank runs dry partway through: it comes out empty.
- `top_up`: Tops it up to one jump's worth, as it brings every other ship down to one.
- `keep`: It keeps what it had: less than one jump.

### Collapse

What happens when a ship's hull gives way in the bridge (falls to the point where it would be disabled).

One of:

- `falls_through` (the default): It falls on through and out of the far mouth, disabled.
- `thrown_back`: The bridge throws it back out of the mouth it went in by, disabled.
- `destroyed`: It's torn apart.

### Above

What hangs above the camera: between the flight plane and the viewer, and past the camera, so it's never seen. It lights the scene and casts shadows down on it. In the files this is the side of negative depth, beyond the foreground.

| Field | Type | | What it is |
|---|---|---|---|
| `lights` | list of [OverheadLight](#overheadlight) | optional | Lights overhead: a second sun, a flare star, a bright giant. Two at most are used. |
| `shades` | list of [Shade](#shade) | optional | Things overhead that cast shadows. Four at most are used; ships climbed out of sight take the rest. |
| `weather` | [Weather](#weather) | optional | Weather overhead: it dims and tints the light, drifts cloud shadows across, and flashes. |

### OverheadLight

A light above the camera. You never see it, but it lights what faces you.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | optional | The name players see. |
| `heading` | number | optional | Which way it leans from straight overhead, degrees on the map (0 up, clockwise). |
| `elevation` | number | default 65.0 | How high it stands over the plane, degrees: 90 is straight overhead. |
| `color` | [3 numbers] | **required** | Colour of its light, linear RGB. |
| `light` | number | **required** | Brightness, on the same scale as a star's `light`. |

### ShadeKind

The outline a thing overhead casts.

One of:

- `disc`: A moon or a round hull: `size` is its diameter.
- `ring`: A ring station with spokes and a hub: `size` is its diameter and the ring's width.
- `hull`: A great ship: `size` is its length and its body's width; swept wings come with it.
- `frame`: A station still being built, all beams and braces: `size` is its length and width.

### Shade

Something above the camera that casts a shadow down on the scene, from every light it stands in front of: the star (as it lights ships, from above the plane) and the overhead lights.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | optional | The name players see. |
| `kind` | [ShadeKind](#shadekind) | **required** |  |
| `position` | [2 numbers] | **required** | The point on the plane it hangs over, [x, y]. Its shadow falls away from each light: from the star's (which comes in low) by about twice its height. |
| `height` | number | default 1200.0 | How high over the plane it hangs. The camera rides about 365 up, so keep it well above. |
| `size` | [2 numbers] | **required** | Length and width (see `ShadeKind`). |
| `angle` | number | optional | Which way its length points, degrees on the map. |
| `spin` | number | optional | Turning, degrees a second. |
| `drift` | [2 numbers] | optional | Moving across, [x, y] units a second. A moving shade starts at its position and loops across `span`, centred there. |
| `span` | number | default 14000.0 |  |

### Weather

Weather overhead: a storm, a nebula's edge. Nothing is drawn; the light changes under it.

| Field | Type | | What it is |
|---|---|---|---|
| `position` | [2 numbers] | optional | The point on the plane it's centred over, and how far it reaches. With no position it covers the whole system. |
| `radius` | number | default 5000.0 |  |
| `tint` | [3 numbers] | default [1.0, 1.0, 1.0] | The colour the light takes on under it, and how much darker it gets (0 to 1). |
| `dim` | number | optional |  |
| `clouds` | number | optional | How much of the light cloud shadows block (0 to 1), how big they are, and the wind that carries them, [x, y] units a second. |
| `cloud_size` | number | default 700.0 |  |
| `wind` | [2 numbers] | default [40.0, 15.0] |  |
| `lightning` | number | optional | Lightning: flashes a minute, and their colour. |
| `lightning_color` | [3 numbers] | default [0.75, 0.85, 1.0] |  |
| `sound` | text | optional | What it sounds like under it (a sound id, looped), as loud as the ship is far in. |

### Traffic

A system's traffic: how busy it is, and the populations and fleets it draws ships from.

| Field | Type | | What it is |
|---|---|---|---|
| `average` | number | optional | About how many ships to keep in the system at once. |
| `populations` | table: name → number | optional | Population id → how often it's picked, against the other entries. |
| `fleets` | table: name → number | optional | Fleet id → how often it's picked. |

### Star

| Field | Type | | What it is |
|---|---|---|---|
| `kind` | text | **required** | Spectral class, for show (e.g. "K2"). |
| `color` | [3 numbers] | **required** | Colour of its light, linear RGB. |
| `radius` | number | **required** |  |
| `light` | number | **required** | Brightness of its light on everything in the system. |
| `position` | [3 numbers] | optional | Where the star sits: x and y on the flight plane (y runs down the screen), and z its depth (positive is behind the plane, negative in front of it). |
| `shape` | [Shape](#shape) | optional | Stretched or lumpy (see `Shape`; `broken` doesn't apply to stars). |
| `look` | [StarLook](#starlook) | optional | What kind of light it gives, and how it looks (see `StarLook`). |
| `behind_viewer` | true or false | optional | The star hangs behind the viewer, off the screen: it's never seen, and its light falls on everything from the viewer's side. Its `position` still marks the system's centre for jumps, orbits and the radar. |
| `pull` | number | optional | How hard the star pulls ships toward it at its strongest, as speed gained a second (a Tern's full thrust adds 240). The pull is strongest three of the star's radii out on the plane, falls with the square of the distance beyond, lets go inside two and a half radii (a drifting hulk comes to rest there, where the star's radiation wears at it if its shields are down, though never past what its repairs can mend), and fades out past the jump limit. Under power, a ship never feels more than 5% of its own thrust. Absent: from the star's class (`kind`), from 3.5 for a red dwarf (M) to 9 for a hot blue O star. 0: no pull. A system with a `[well]` has only the well's pull. |

### StarLook

How a star shines.

One of:

- `sun` (the default): An ordinary sun.
- `ultraviolet`: Its light is nearly all ultraviolet, which nobody can see. It lights almost nothing: the disc is a dim violet, worlds stay dark but for their own lights, and only the glints off hulls and water show, violet-white.
- `well`: No star: a collapsed core, black, with a hot disc of matter wound round it that lights the system (its `color` and `light`), bending the starlight that passes close by. It goes with a `[well]`.
- `blaze`: A star so bright it blinds: a white-hot disc in a great corona with long spikes, its glare washing over the whole view, brightest toward it. Worlds and ships are lit hard, with deep, black shadows. Give it a high `light`.
- `dark`: A sun that has nearly gone out: a cold dwarf glowing only with the last of its heat. Its disc is nearly black, banded with dull red, under a thin red rim; it hardly glows round its edge. Its light is weak and deep red: give it a low `light` and a deep red `color`, and set it against a brighter sky so its disc shows black.
- `dying`: A dying star: a white dwarf cooled nearly to nothing, a small, dull, mottled disc with hardly any glow round it. Its light barely reaches its own worlds: give it a `light` of a tenth or less, and the sky a `band` with `light`, the galaxy's own glow.

### Shape

A world or star that isn't a plain ball: stretched (pulled toward something, or squashed), warped (lumpy), or broken (a piece torn out, its hot insides showing). A shaped world doesn't turn, so what was done to it stays toward you.

| Field | Type | | What it is |
|---|---|---|---|
| `stretch` | number | default 1.0 | How long it is along its long axis against its waist: 1.6 pulls it into an egg, 0.8 squashes it. Its volume stays the same. |
| `toward` | number | optional | Which way the long axis points, degrees on the map (0 up, clockwise). Absent: toward the star for a world, up for a star. |
| `warp` | number | optional | 0 round, 1 badly misshapen. |
| `broken` | number | optional | How much has been torn away, 0 to 1. |
| `wound` | number | default 200.0 | Which way the wound faces, degrees on the map; it always leans toward the viewer. |
| `core` | [3 numbers] | default [4.0, 1.1, 0.25] | The glow of the exposed insides, linear RGB (above 1 glows). |

### Sky

| Field | Type | | What it is |
|---|---|---|---|
| `seed` | whole number | optional |  |
| `nebula` | [3 numbers] | default [0.20, 0.10, 0.35] | The two nebula colours, linear RGB. |
| `nebula2` | [3 numbers] | default [0.05, 0.15, 0.30] |  |
| `density` | number | default 0.5 | 0 = clear sky, 1 = thick nebula. |
| `dust` | number | default 0.3 | The foreground layer (negative z, between the ships and the viewer): how much dust and nebula gas drifts past in front of the ships, 0 to 1. |
| `gas` | number | default 0.3 |  |
| `band` | [Band](#band) | optional | The galaxy's own bright band across the sky (see `Band`). Absent: none drawn. |
| `picture` | [SkyPicture](#skypicture) | optional | A picture hung far off in the sky, behind everything (see `SkyPicture`). Absent: none. |

### SkyPicture

A picture hung in a system's sky: a nebula, a galaxy or a field of stars, far behind everything, so it stays put as you fly, like the stars. It fades out toward its edges into the game's own sky. A photograph's own stars take the place of the game's where it shows (`cover`).

| Field | Type | | What it is |
|---|---|---|---|
| `file` | text | **required** | The picture, a PNG or a JPEG from the plug-in's own folder: `pictures/veil.jpg`. Files are looked for from the top plug-in down. At most 8192 pixels on a side; the game keeps it at most 4096 wide. |
| `at` | [2 numbers] | optional | Where its middle hangs: degrees right and up from the middle of the view as you fly. `[0, 0]` is straight behind your ship. |
| `size` | number | default 70.0 | How wide it is across the sky, in degrees (its height follows from the picture's shape). The view as you fly is about 42 degrees tall and 75 wide, more zoomed out. |
| `turn` | number | optional | Turned this many degrees clockwise. |
| `glow` | number | default 0.35 | How bright it shows: 1 as the picture is. |
| `fade` | number | default 0.3 | How much of each edge fades into the sky, as a share of its half-width: 0 a hard edge, 1 fading from the middle. |
| `cover` | number | default 1.0 | How much it hides the game's own stars and nebula behind it, 0 to 1: 1 the picture alone, 0 laid over them. |
| `soft` | number | optional | How much of the picture's own detail is smoothed away, 0 to 1: 0 shows it as it is; 1 keeps only its colours and glow, its bright clouds and dark lanes, blurred to about a sixtieth of its width. |

### Band

The galaxy seen edge-on from inside it: a band of light across the sky, thick with stars and cut by dark lanes of dust. With `light`, it lights the system too, faintly and coldly, from the side where it's brightest: where the star is dying, it's all there is to see by.

| Field | Type | | What it is |
|---|---|---|---|
| `color` | [3 numbers] | default [0.75, 0.82, 1.0] | Its colour, linear RGB. |
| `glow` | number | default 0.6 | How bright the band shows in the sky, 0 to 1. |
| `heading` | number | optional | Which way it runs across the sky, degrees on the map (0 up the screen, clockwise). |
| `light` | number | optional | How much it lights the system, on the scale of a star's `light`. 0: none. |

### BodyKind

One of:

- `planet`
- `moon`
- `gas_giant`
- `station`
- `shell`: A shell built round the system's star, enclosing it (a Dyson sphere): vast, dark, and hollow, with a world inside it. Its `shell` record sets it out. Its `orbit` and `size` are its gate's: where the gate lies under the plane and how big it looks; landing on it goes through the gate and inside.
- `settlement`: A place on a shell's inner face: a town with a port, in the system inside the shell. Its `orbit` puts it under the plane and its `size` is how big it looks from there.
- `gate`: The way in and out of a shell, on its inner face: you come out of it on entering, and landing on it takes you back outside. One in each system inside a shell.

### Welcome

How hard a port makes life for a captain its faction doesn't know (`body.welcome`). At a standing of 0 or less every hardship is whole; it eases in step as standing rises, and is gone at `eases_at`.

| Field | Type | | What it is |
|---|---|---|---|
| `faction` | text | optional | Whose standing eases it. Absent: the port's government. |
| `eases_at` | number | default 30.0 | The standing at which nothing is hard any more. |
| `toll` | whole number | optional | Credits asked at landing (paid as far as the player can). |
| `markup` | number | optional | Prices against the player, as a share: 0.3 makes what they buy cost 30% more and what they sell fetch 30% less (the exchange, outfits, ships). |
| `services` | `BTreeMap<Service, f32>` | optional | Services shut to the player until a standing (service → the standing it opens at). |
| `said` | text | optional | What's said at landing while anything is still hard ({toll}: what was taken). |

### Expunge

Someone at a port who clears criminal records (`body.expunge`): any government's, for a price.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Who does it, and a line about them. |
| `about` | text | optional |  |
| `price` | whole number | default 1500 | Credits for each point of record cleared, and on top of that. |
| `base` | whole number | optional |  |
| `faction` | text | optional | Whose standing it wants, and how much. Absent: the port's government, at 0. |
| `standing` | number | optional |  |
| `when` | condition | optional | And this, too. |
| `said` | text | optional | What they say as it's done ({government}). |

### Body

A record: `[body.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `system` | text | **required** | The system it's in (a system id). |
| `name` | text | **required** | The name players see. |
| `kind` | [BodyKind](#bodykind) | **required** |  |
| `orbit` | [Orbit](#orbit) | optional | Where it lies on the flight plane, round the star. Every body needs one, except a place on a shell's inner face, which gives its `face` instead. |
| `face` | [Face](#face) | optional | Where a settlement or a gate lies on its shell's inner face, and how it's built up (see `Face`). Inside a shell the plane is wrapped onto the inner face: east and west go right round it and back, north and south as far as the shell's `reach`. |
| `size` | number | **required** | How big it looks from the flight plane: its radius there, in the plane's units. Every world is built the same way; this sets how deep behind the plane it sits (a small world is a far one), unless `orbit.z` places it by hand. |
| `order` | whole number | optional | Its number in the system, for the number keys (1 to 9; 1 is the system's main world). Bodies that give one come first, lowest first. The rest follow: worlds with a port, then stations with a port, then the others, the inner ones first in each. |
| `shape` | [Shape](#shape) | optional |  |
| `surface` | [Surface](#surface) | optional |  |
| `services` | list of [Service](#service) | optional |  |
| `fuel_price` | whole number | optional | Credits per unit of fuel. |
| `tech` | whole number | optional | Tech level. A port sells outfits and ships up to its own tech level. |
| `exchange` | table: name → [Level](#level) | optional | Commodity id → how much of it this body has. |
| `government` | text | optional | The faction that governs it (a faction id). |
| `peoples` | list of text | optional | The peoples who live at this port (species ids). A shipyard sells the ships of every people living at a port in its system. Absent: the people whose government runs it, else the people who built the station, else humans (in a total conversion with no humans, its first species). |
| `description` | text | optional | What players read about it. |
| `port_name` | text | optional | The port's own name, where it isn't the world's: you land at it, and the spaceport shows it, with the world's name under it (absent: the world's name). |
| `landing` | [Landing](#landing) | optional | Who may set down here. Absent: anyone, on any world with a surface, port or no port (with no `services` there's only bare ground); a gas giant with no port has no surface and no one living on it, so nobody. Some ports take only their own government's ships. |
| `ambience` | text | optional | The world's own sound, looped while you're landed here and, fainter, as you fly close (a sound id): birds on a green world, wind on a desert one, a station's machinery. |
| `landscape` | [Landscape](#landscape) | optional | The view from the port, drawn behind the spaceport. Without one, the game draws a view from the surface data. |
| `rings` | [Rings](#rings) | optional | Rings round the world: a flat band of ice and rock about its equator, at any tilt. |
| `shell` | [Shell](#shell) | optional | How a shell is built and what's inside it (a body of kind `shell`). |
| `station` | [StationLook](#stationlook) | optional | How a station is built (a body of kind `station`). Absent on a station: a ring station, from its surface's seed. |
| `code` | text | optional | Only ships carrying this ID code (a code id) may land here, besides the ships of the code's own government. Absent, the default: no code is asked, and the port takes anyone its `landing` allows. Most stations should leave it out. |
| `refused` | text | optional | What the player is told when they may not land here, in place of the usual words: a station still being built, a quarantine. |
| `never_refuses` | true or false | optional | It never turns the player away: no ban, code, grudge or `landing` rule stops them, only having nowhere to set down. What it's like once you're down is its `welcome`. |
| `welcome` | [Welcome](#welcome) | optional | How hard the port makes life for a captain until a faction knows them: a toll at landing, worse prices, services shut. Every hardship eases as standing rises, and is gone at `eases_at`. |
| `expunge` | [Expunge](#expunge) | optional | Someone here clears criminal records, for a price, with any government. |
| `wary` | [Wary](#wary) | optional | Wary of strangers at this port (see `Wary`): overrides its system's and its government's. |
| `mirror` | [Mirror](#mirror) | optional | A great mirror held off the world's night side, throwing its star's light back onto the dark face (`[body.<id>.mirror]`). |
| `shield` | [BodyShield](#bodyshield) | optional | A shield over the world or station (`[body.<id>.shield]`). Rocks near any other world swing round it and never strike it; a shielded one draws them in, and they burst against its shield. |
| `dominion` | [Dominion](#dominion) | optional | Whether the port can be dominated, and how (`[body.<id>.dominion]`): absent, it can't. |
| `habitats` | [Habitats](#habitats) | optional | Great white spheres set over the world's bare ground, where its people live and keep their air (`[body.<id>.habitats]`): for a world with no air of its own. |

### Habitats

Habitats over a world. Spheres of every size sit on the bare ground, joined by walkways in a net, some with a lamp glowing on top; where a landing touches down (the daylit face turned to the viewer) stands the greatest of them, crowned with a dome. They're drawn with the world, lit as it is, and turn with it. Give the world no atmosphere and no clouds.

| Field | Type | | What it is |
|---|---|---|---|
| `count` | whole number | default 1200 | How many spheres, 1 to 3000. |
| `size` | number | default 0.035 | The biggest one's radius, against the world's, 0.005 to 0.1 (shrunk if that many won't fit). |
| `spread` | number | default 180.0 | How far they spread, in degrees, from where a landing touches down, 5 to 180: 180 covers the whole world. |
| `lamps` | number | default 0.3 | The share of them with a lamp glowing on top, 0 to 1. |
| `links` | true or false | default true | Whether walkways join them. |
| `capitol` | true or false | default true | Whether the greatest, crowned with a dome, stands where a landing touches down. |
| `seed` | whole number | optional | Where they stand (absent: the world's own seed). |

### JumpTrail

The trail a ship leaves as it jumps out of a system: a broad ribbon flat on the plane, from where its jump burn begins to where it vanishes, hanging there a while after.

| Field | Type | | What it is |
|---|---|---|---|
| `pattern` | [TrailPattern](#trailpattern) | optional | Its pattern: "plain" (a smooth streak in its first colour, fading to the last), "stripes" (bands of its colours along it) or "rainbow" (the rainbow across it). |
| `colours` | list of [3 numbers] | optional | One to three colours, linear RGB, 0 to 1 (a rainbow needs none). |
| `width` | number | default 1.0 | How wide it is, in the ship's own widths (0.2 to 4). |
| `glow` | number | default 1.0 | How brightly it glows (0.1 to 4). |
| `linger` | number | default 8.0 | Seconds it hangs there after the ship is gone (0 to 60). |
| `burn` | number | default 1.0 | How hard the ship burns as it jumps, against the usual (1 to 100): far above 1, it's gone in a blink, at a speed past belief. |

### Wake

A ribbon a ship leaves behind it wherever it flies (`wake` on a hull): bright at the ship, fading toward its far end.

| Field | Type | | What it is |
|---|---|---|---|
| `pattern` | [TrailPattern](#trailpattern) | optional | Its pattern, as a jump trail's: "plain", "stripes" or "rainbow". |
| `colours` | list of [3 numbers] | optional | One to three colours, linear RGB, 0 to 1 (a rainbow needs none: it has its own). |
| `width` | number | default 1.0 | How wide it is, in the ship's own widths (0.2 to 4). |
| `glow` | number | default 1.0 | How brightly it glows (0.1 to 4). |
| `length` | number | default 3.0 | How long it is, in the ship's own lengths (0.5 to 20). |

### ArrivalSound

A sound heard as a ship comes into the system (`arrival` on a hull): from its start, swelling in over `fade_in`, for `seconds`, fading out over the last `fade` of them. It plays with the music, at its volume.

| Field | Type | | What it is |
|---|---|---|---|
| `sound` | text | **required** | A sound id. |
| `seconds` | number | optional | How long it plays (absent: to its end). |
| `fade` | number | default 2.5 | Seconds it fades out over, at the end. |
| `fade_in` | number | default 0.5 | Seconds it swells in over, at the start, so it never startles. |
| `volume` | number | default 1.0 | How loud, 0 to 1, before the music's volume. |

### TrailPattern

A jump trail's pattern.

One of:

- `plain` (the default)
- `stripes`
- `rainbow`: The colours of the rainbow across its width, red at one edge to violet at the other (its own colours aren't used).

### Fissure

A record: `[fissure.<id>]`.

A fissure: a crack in space, on no map, that a pilot finds only by flying close (`reveal`). Fly into it and it throws the ship out of the fissure it opens onto (`to`), in another system, at once: no jump, no fuel, no day gone. Found once, it's remembered; crossed once, the star map draws the crack between the two systems. A pair names each other in `to`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `system` | text | **required** | The system it's in. |
| `position` | [2 numbers] | **required** | Its middle, on the flight plane, [x, y] (y down the map). |
| `angle` | number | optional | Which way it runs: degrees clockwise from the top of the map. |
| `length` | number | default 320.0 | Its length end to end, world units (60 to 3,000; the view at its usual zoom is about 850 across). |
| `to` | text | **required** | The fissure it opens onto (a fissure id, in another system): where the ship comes out. |
| `reveal` | number | default 500.0 | How near a ship must come before it shows (and is found), world units; 0: it always shows. It shimmers faintly from a third farther out. |
| `color` | [3 numbers] | default [0.75, 0.55, 1.0] | The colour of the light through the crack, linear RGB. |
| `charted` | true or false | optional | Known from the start: on the map and in sight, as if found. |
| `when` | condition | optional | It's only there while this holds (a condition). |
| `description` | text | optional | What the ship's computer says when it's found, and the map's words for it. |
| `kind` | text | optional | What kind of fissure it is ("crimson", say): a beam whose weapon `seals` this kind can close it. Absent: nothing seals it. |
| `seal_time` | number | default 8.0 | Seconds a sealing beam must be held on it to close it. |
| `on_found` | [Effects](#effects) | optional | What finding it does (as a mission's effects; set a flag here for a task's `goal`). Found by coming near, or by coming out of it. |
| `on_sealed` | [Effects](#effects) | optional | What sealing it does (as a mission's effects; set a flag here for a task's `goal`), and what's said. Both ends close. |
| `sealed` | text | optional |  |
| `spill` | [Spill](#spill) | optional | Ships that come through it while it's open and the player is in its system: an enemy pouring out of somewhere else. |
| `defenders` | [Defenders](#defenders) | optional | Warships that come to fight off what comes through, once the player starts sealing it. |

### Spill

What comes through a fissure (`fissure.spill`): a population's ship, or a fleet, every so often, faster while it's being sealed.

| Field | Type | | What it is |
|---|---|---|---|
| `population` | text | optional |  |
| `fleet` | text | optional |  |
| `every` | number | default 40.0 | Seconds between them; while it is being sealed, half that. |
| `most` | whole number | default 4 | At most this many of its ships in the system at once. |
| `said` | text | optional | Said as the first come through. |

### Defenders

Who comes to fight what comes through a fissure (`fissure.defenders`), once the player starts sealing it: a population's ships, or fleets, in from hyperspace.

| Field | Type | | What it is |
|---|---|---|---|
| `population` | text | optional |  |
| `fleet` | text | optional |  |
| `count` | whole number | default 3 | How many ships of the population (or fleets) come. |
| `said` | text | optional | Said as they come. |

### Switch

A record: `[switch.<id>]`.

A switch out in space that a pilot throws by nudging it with their ship: a plate with a lever, standing off a world's or station's edge, its two words lit beside it. A nudge throws the lever, sets `flag` and does what `effects` say; it stays thrown while the flag is set.

| Field | Type | | What it is |
|---|---|---|---|
| `body` | text | **required** | The world or station it stands by (a body id). |
| `at` | number | optional | Where round it: degrees clockwise from the top of the map. |
| `out` | number | default 1.25 | How far out from the body's centre, in its radii as it looks (its shield's, if it has one), 1 to 6. |
| `size` | number | default 40.0 | How tall the plate stands, world units (5 to 400). |
| `flag` | text | **required** | The story flag it sets when thrown (`flag.<id>`); while it's set, the switch shows thrown. |
| `off` | text | default "OFF" | Its words, lit beside it: before it's thrown, and after. |
| `on` | text | default "ON" |  |
| `said` | text | optional | What's said as it's thrown. |
| `hail` | text | optional | A hail heard as it's thrown (a hail id). |
| `effects` | [Effects](#effects) | optional | What throwing it changes, as well as setting `flag` (as a mission's effects). |
| `when` | condition | optional | It's only there while this holds (a condition). |
| `reveals` | true or false | optional | Throwing it gives the thrower away: a cloak drops, and the warships of the body's government in the system come for them. |

### Resident

A record: `[resident.<id>]`.

A ship that lives in one system: always the same ship, with its own name and captain, keeping near one world or station there, circling it. Knocked out, it drifts like any hulk; gone, it's back on its round the next time the player comes. With a `feud`, it now and then picks a fight with certain other ships there, until one of them, either, jumps away.

| Field | Type | | What it is |
|---|---|---|---|
| `hull` | text | **required** | Its hull (a ship id; give it `unsold = true` so no yard sells it). |
| `name` | text | **required** | The ship's own name. |
| `captain` | text | optional | Its captain's name, shown when it's targeted and when they hail. |
| `faction` | text | optional | The faction it flies for (absent: none). |
| `body` | text | **required** | The world or station it keeps near (a body id). |
| `orbit` | number | default 2.0 | How far out it circles, in the body's radii as it looks (its shield's, if it has one), 1.2 to 8. |
| `period` | number | default 150.0 | Seconds to go once round (10 or more). |
| `reverse` | true or false | optional | Goes round the other way. |
| `at` | number | optional | Where round it starts: degrees clockwise from the top of the map. |
| `weave` | number | optional | How far it weaves in and out as it goes, in the body's radii (0 to 2): 0 keeps a perfect circle. |
| `when` | condition | optional | It's only there while this holds (a condition). |
| `feud` | [Feud](#feud) | optional | Fights it picks now and then. |
| `says` | list of text | optional | What its captain says when the player hails it: one line, picked each time. Absent: what any captain says. |
| `everyday` | true or false | optional | One of the everyday ships, not a ship with a part to play: it's there only while the system has its traffic, and it keeps to its round, fighting only what fires on it (one without fights of its own, a patrol of the governments', hunts raiders). |

### Feud

A resident's feud (`feud`): now and then it fights another ship here, a ship of one of `hulls`, the pair of them going at each other, until one of the two (either, by chance) breaks off and jumps out of the system. Neither can knock the other out: their hits stop at `floor`.

| Field | Type | | What it is |
|---|---|---|---|
| `hulls` | list of text | **required** | The hulls (ship ids) it has it in for. |
| `chance` | number | default 0.3 | The chance, each minute both are here and the player is flying in the system, that a fight starts (0 to 1). |
| `last` | [2 numbers] | default [20.0, 50.0] | How long a fight lasts before one of them jumps: the least and the most, in seconds. |
| `floor` | number | default 0.5 | The share of its hull neither can take the other below (0.2 to 1). |
| `starts` | text | optional | What the player is told as a fight starts. Blanks: `{us}` (the resident's ship), `{them}`. |
| `ends` | text | optional | What the player is told as one jumps away. Blanks: `{gone}` (the one that went), `{left}`. |

### BodyShield

A shield over a world or station, seen as a faint bubble that flares where rocks strike it.

| Field | Type | | What it is |
|---|---|---|---|
| `color` | [3 numbers] | default [0.45, 0.85, 1.6] | Its colour, linear RGB (above 1 glows). |
| `reach` | number | default 1.3 | How far out it stands, against the body's own radius (a stretched world needs more than its stretch). |
| `pull` | number | default 3.0 | How fast the rocks of a field round it sink toward it as they circle it (they circle six times as fast); it draws in strays that drift near, harder the closer they come. |
| `when` | condition | optional | It's up only while this holds (a condition; a switch's flag can bring it down). Absent: always. |
| `refused` | text | optional | While it's up, nobody lands, and the player is told this. Absent: it doesn't keep ships out. |

### Dominion

A port the player can dominate: demand tribute (Y, with it targeted), beat off the defenders it launches, demand again, and it pays you every day, collected when you land.

| Field | Type | | What it is |
|---|---|---|---|
| `fleets` | list of text | optional | Its defenders, one wave after another: each a fleet (`fleet` id), the fleets in turn (the last again if there are more waves than fleets). |
| `hulls` | list of text | optional | Or the hulls its defenders fly (ship ids), lightest first, flying for the port's government: each wave takes `per_wave` of them in turn, later waves starting further down the list. With neither `fleets` nor `hulls`: the port's own government's warships, else armed ships of the people who live there, lightest first. |
| `waves` | whole number | default 1 | How many waves. |
| `per_wave` | whole number | optional | Ships in the first wave (with hulls; fleets bring their own). Absent: one of each hull listed, or two of the port's own. |
| `grow` | whole number | optional | How many more ships each wave after the first brings. |
| `tribute` | whole number | **required** | Credits a day, collected when you land. |
| `cost` | number | default 6.0 | Standing lost with its government when you first demand, and again when it yields. |
| `refuse` | text | optional | What it says when you demand tribute and it refuses (absent: words of the game's own). |
| `yields` | text | optional | What it says when it yields. |
| `collect` | text | optional | What's said when you land to collect ({tribute}: how much). |
| `codes` | list of text | optional | ID codes it gives you once it's yours. |
| `kills` | whole number | optional | How many of its government's ships you must have taken out (disabled or destroyed) before it takes a demand seriously; a port with no government counts anyone's. Absent: the scenario's `rules.dominate_kills`. |
| `scoff` | text | optional | What it says when you demand tribute without the kills to back it up (absent: the game's own words). |
| `unfeared` | [Unfeared](#unfeared) | optional | What it does to a captain who demands tribute before it fears them (fewer kills than `kills`): "scoff" laughs them off, in `scoff`'s words; "arrest" arrests them and impounds their ship (an `arrest` record says how: `arrest`). Absent: the scenario's `rules.unfeared`. |
| `arrest` | text | optional | The arrest it makes then (an `arrest` id). Absent: the scenario's `rules.arrest`. |
| `arrested` | text | optional | What it says as it arrests them (absent: the arrest's own `said`). Blanks: `{here}` (the port), `{pilot}`, `{ship}`, `{hull}`. |

### Unfeared

What a port does with a captain who demands tribute before it fears them.

One of:

- `scoff` (the default): Laughs them off, and that's all.
- `arrest`: Arrests them and impounds their ship.

### Rings

Rings round a world. They lie in its equator, so its spin follows them; the world's star lights them as it lights the world, and the world's shadow falls across them.

| Field | Type | | What it is |
|---|---|---|---|
| `inner` | number | default 1.35 | Where the rings begin and end, in the world's radii (1 is its surface). |
| `outer` | number | default 2.3 |  |
| `tilt` | number | default 14.0 | How far the rings are opened toward you, degrees: 0 is edge-on (a thin line), 90 face-on (a full circle round the world). |
| `angle` | number | optional | Which way they run across the view, degrees: 0 from left to right ("horizontal"), 90 from top to bottom ("vertical"); anything between leans them. |
| `color` | [3 numbers] | default [0.62, 0.55, 0.46] | Their colour, linear RGB: of the inner bands, and of the outer ones (absent: the same). |
| `outer_color` | [3 numbers] | optional |  |
| `opacity` | number | default 0.8 | How solid the densest bands are, 0 (not there) to 1 (nothing shows through). |
| `bands` | number | default 14.0 | How finely they're banded: about how many bands across (2 to 40). |
| `gaps` | list of number | optional | Clear gaps, each where it lies from the inner edge (0) to the outer (1). Two at most. |

### Shell

A shell built round a star, enclosing it: a Dyson sphere. Outside, it lies behind the plane under the system's centre, so vast its curve fills much of the view: dark plates, seams and lattice, lights along the seams, waste heat glowing from its radiators, and here and there the star's light leaking out through open ports. Its gate is on the face turned toward you (the body's `orbit` and `size`). Inside is a system of its own (`interior`): you fly over the inner face, `altitude` above it, with the star straight overhead; east and west go right round the face, north and south as far as `reach`. On it lie its towns (bodies of kind `settlement`) and the gate back out (a body of kind `gate`), each placed by its `face`. There's no jumping inside: leave by the gate first. Colours are linear RGB.

| Field | Type | | What it is |
|---|---|---|---|
| `interior` | text | **required** | The system inside the shell (a system id). It has no lanes of its own, and no `map`. |
| `radius` | number | default 4800.0 | How big the shell is outside: its radius, in the plane's units. |
| `clearance` | number | default 560.0 | How far behind the plane its nearest face lies. |
| `inner_radius` | number | default 9000.0 | Inside: the inner face's radius, in the inside's own units: how far it is right round (2π times this) and how far a degree of `Face` latitude or longitude is. |
| `reach` | number | default 5200.0 | Inside: how far north or south of the middle of the face ships may fly; past it they're turned back. East and west there's no edge: the face goes right round. |
| `altitude` | number | default 360.0 | Inside: how high over the inner face ships fly. The face lies this far below the plane, curving up gently all round. |
| `seed` | whole number | optional | Picks its pattern of plates, lights and open ports. |
| `hull` | [3 numbers] | default [0.10, 0.095, 0.09] | The colour of its outer plates. |
| `heat` | [3 numbers] | default [0.9, 0.18, 0.05] | The glow of its waste heat, from the radiators between the plates: the star's light, trapped and given off again as infrared, shown red (above 1 glows brightly). |
| `lights` | [3 numbers] | default [1.0, 0.72, 0.4] | The colour of the beacons along its seams and round its gate. |
| `leaks` | number | default 0.4 | How much of the star's light leaks out through open ports and gaps, 0 (sealed) to 1. |
| `land` | [3 numbers] | default [0.34, 0.29, 0.22] | Inside: the colour of bare ground and old plates. |
| `growth` | [3 numbers] | default [0.12, 0.26, 0.09] | Inside: the colour of what grows there. |
| `water` | [3 numbers] | default [0.03, 0.10, 0.15] | Inside: the colour of the seas held in their basins. |
| `power` | number | default 1.0 | How much still runs, 0 (dead) to 1: the beacons along the seams and round the gate, the towns' lights, and the gravity plates that hold air, soil and seas to the inner face. Low, the lights gutter and most of the inside goes bare. |
| `ruin` | number | optional | How far it has fallen apart, 0 (whole) to 1: plates gone, so the star blazes out through the holes; the lattice broken; inside, most of the face scorched bare where the air went, the seas boiled off, dust for cloud, and holes open to the stars. Give an abandoned shell a field of junk too: its plates adrift. |
| `ground` | [ShellGround](#shellground) | optional | Inside: how the inner face is laid out. `plates` (the default): the builders' plates seen from high over them, with land, seas, fields and cloud on the ones that still work. `farmland`: one great farm close under the ships, pasture, ploughed and planted strips, hay and orchards behind hedgerows, with lanes and ponds, and no cloud. Farmland is laid out in the plane's own units (its fields are `field_size` across, however big the shell), so give it a big `inner_radius` (the face lies flatter) and a low `altitude` (the ships drive over it rather than fly): a tractor's wheels on the ground want about half its height. A low `altitude` keeps the towns' buildings low too. |
| `field_size` | number | default 260.0 | Farmland: how wide its fields are, in the plane's units (the screen shows about 800 by 450 at the usual zoom). |

### ShellGround

How a shell's inner face is laid out (`Shell.ground`).

One of:

- `plates` (the default): The builders' plates, seen from high over them.
- `farmland`: One great farm, close under the ships.

### StationStyle

The ways a station can be built.

One of:

- `ring` (the default): A wheel on spokes round a hub, turning, with docking arms at the hub.
- `spindle`: A long core with modules, radiators and solar wings along it.
- `frame`: Still being built: girders, half a ring, scaffolds, work lights and cranes.

### StationLook

How a station looks: built by the game from parts, like a ship.

| Field | Type | | What it is |
|---|---|---|---|
| `style` | [StationStyle](#stationstyle) | optional |  |
| `people` | text | optional | Who built it: a people (a species id: `human`, `ossuin`, `kethra`, `vey`, `orrun`, `aumari`), each building stations in its own way, as it builds its ships: a human wheel, an Ossuin shell, a Kethra reef, a Vey urchin of needles, an Orrun stepped fortress, an Aumari cluster of seed pods. The `style` sets the plan (round a wheel, along a spindle, or half built); the people, the shapes and finishes. A total conversion's own people build as its species' `drawn_as` says. Absent: the people whose `government` holds the station, else humans (in a total conversion with no humans, its first species). The landing view on its deck is the same for all, in its builders' colours. |
| `seed` | whole number | optional | Picks the generator's choices (how many spokes, modules, arms). Absent: the surface's. |
| `paint` | [3 numbers] | optional | Main paint and trim, linear RGB. Absent: its builders' own colours. |
| `trim` | [3 numbers] | optional |  |
| `lights` | [3 numbers] | optional | The colour of its windows and running lights. Absent: its builders' own. |
| `spin` | number | default 3.0 | Turning about its axis, degrees a second. |
| `lean` | number | default 35.0 | How far its axis leans from pointing straight at you, degrees, and which way (degrees on the screen, 0 up). |
| `lean_toward` | number | optional |  |
| `model` | [ModelFile](#modelfile) | optional | A model made in a 3D program, drawn instead of the people's station: see [ModelFile](#modelfile). It's scaled to the station's size and turns about its `up` (`spin`, `lean` and `lean_toward` still apply); `paint` and `trim` colour the materials named for them (absent: its builders' colours). |

### Mirror

A mirror in space beside a world, past it from the star, that catches the star's light and throws it back onto the night side: a soft, cool light there, brightest in a pool where its beam lands, with the mirror hanging beside the world, glinting. Nacre's is a statite: a sail-thin reflector of many petals held where it hangs by the push of the light it catches, not in orbit.

| Field | Type | | What it is |
|---|---|---|---|
| `light` | number | default 0.08 | How bright its light is against full daylight, 0 to 2: 0.08 is a bright night; 0 puts it out. |
| `color` | [3 numbers] | default [0.82, 0.9, 1.0] | The tint its coating gives the light, linear RGB. |
| `pool` | number | default 30.0 | How big the pool of light on the ground is: degrees from its middle to its edge, 5 to 90. |
| `distance` | number | default 2.5 | How far out it hangs, in the world's radii from its centre, 1.2 to 6. |
| `size` | number | default 0.5 | How big it is across, in the world's radii, 0.05 to 3. |
| `turn` | number | optional | Where round the night side it hangs: degrees from straight away from the star, clockwise on the map. |

### Code

A record: `[code.<id>]`.

An ID code a government issues. Some of its stations let in only ships that carry one (a body's `code`). A pilot gets one by buying it at the hall of one of the government's ports (with the standing it asks), by being issued it free once their standing is high enough, or from a mission (`codes` in its effects).

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `government` | text | **required** | Whose code it is (a faction id). Its own ships land without one. |
| `price` | whole number | optional | What it costs at the government's halls (ports with the `hall` service). 0: not sold. |
| `standing` | number | optional | The standing with the government a pilot needs to buy it. |
| `issued_at` | number | optional | At this standing the government issues it free, the next time the pilot lands at one of its ports. Absent: never. |
| `description` | text | optional | What players read about it. |

### Landing

Who may land on a body.

One of:

- `anyone` (the default)
- `government`: Only ships flying for the body's government.
- `nobody`

### Landscape

The view from a body's port, or from bare ground where there's no port: shown while landed, behind the spaceport panel. Colours are linear RGB. Anything left out comes from the style and the body's `surface` (its air, clouds, cities, ice and seas); a body with no landscape gets one picked from its surface.

| Field | Type | | What it is |
|---|---|---|---|
| `style` | [LandscapeStyle](#landscapestyle) | **required** | The kind of place: coast, desert, ice, city or rock. |
| `sun` | number | optional | How high the star stands (sine of its elevation, -1..1). Absent: from where the port is. |
| `sun_bearing` | number | optional | Where the star stands, degrees left (negative) or right of straight ahead. Absent: a little left, over the parked ship. |
| `air` | number | optional | How thick the air is: 1 is a living world's, 0.3 thin, 0 none. Absent: 1 if the surface has an atmosphere, else 0. |
| `dust` | number | optional | Dust or haze in the air, 0 (clear) to 1 (thick). |
| `clouds` | [CloudKind](#cloudkind) | optional | The kind of cloud; how much of it comes from the surface's `clouds`. |
| `mountains` | number | optional | How high the hills and mountains on the skyline stand, 0 (flat) to 1 (high). |
| `water` | number | optional | How much of the low ground lies under water, 0 to 1. Absent: open sea on a coast, a harbour for a city on a world with seas, none otherwise. |
| `ground` | [3 numbers] | optional | The ground round the port. |
| `rock` | [3 numbers] | optional | Cliffs, crags and mountainsides. |
| `sea` | [3 numbers] | default [0.01, 0.09, 0.14] |  |
| `shallows` | [3 numbers] | default [0.04, 0.32, 0.32] | Water over sand, near the shore. |
| `waves` | number | default 0.4 | 0 = glassy, 1 = rough. |
| `sand` | [3 numbers] | default [0.55, 0.45, 0.32] | A coast's beach. |
| `trees` | [Trees](#trees) | optional |  |
| `islands` | whole number | optional | Islands on the horizon. |
| `pad` | [PadKind](#padkind) | optional | The landing pad. Absent: concrete at a port, none on bare ground. |
| `port` | number | optional | How built up the port round the pad is, 0 (nothing) to 1 (a city). Absent: from the surface's `cities`, and nothing on a world with no port. |
| `lamps` | [3 numbers] | optional | The colour of the port's lamps. |
| `rift` | [Rift](#rift) | optional | A glowing rift across the view: molten rock down in a chasm, its far wall lit from below. |
| `depth` | number | optional | Under water: how deep the port lies, metres (20 to 2000). Deeper is darker, and the light from above fainter and bluer. Absent: 300. |
| `frozen` | true or false | optional | Under water: a ceiling of ice over the sea, lit from above, in place of the open surface: a moon's sea under its shell. |

### Rift

A chasm across a landing view with molten rock at the bottom: it lights its walls from below and the fumes over it glow.

| Field | Type | | What it is |
|---|---|---|---|
| `glow` | number | default 1.0 | How hot it glows, 0 (cold) to 1 (molten). |
| `color` | [3 numbers] | default [1.0, 0.36, 0.08] | The colour of its light, linear RGB. |
| `distance` | number | default 950.0 | How far ahead of the pad it runs, metres (400 to 5000). |
| `width` | number | default 120.0 | How wide it is, metres (20 to 400). |

### LandscapeStyle

The kinds of landing view.

One of:

- `coast`: A beach and the open sea, islands on the horizon, a quay with the port on it.
- `desert`: Dust, dunes and mesas, a mining port.
- `ice`: Snowfields, blue ice and jagged peaks.
- `city`: A harbour city: towers, glasshouses and lamps.
- `rock`: Airless rock: craters, regolith, a black sky.
- `station`: A docking deck on a station's hull, open to space: the stars all round, the world it orbits hanging in the sky. Stations get it unless their landscape says otherwise.
- `shell`: A town on a shell's inner face: the land running out flat round the port, then rising in every direction into the sky, so that the far side of the shell hangs overhead as a lit landscape, and the star burns among it. Settlements get it unless their landscape says otherwise.
- `underwater`: Under the sea: the port lies on the sea floor, or under an ice moon's shell (`frozen`), and ships come down through the water to dock, the light going green, then blue, then dark, until the port's lamps show below. The view is the sea floor round the pad, lamps and shafts of light, drifting motes and bubbles, the surface shining far above.
- `lava`: A world of fire: black crust cracked over glowing rock, rivers and lakes of lava, the sky low with smoke lit orange from below.

### CloudKind

One of:

- `cumulus`: Heaped fair-weather clouds.
- `cirrus`: High, thin streaks.
- `overcast`: A low grey deck.
- `none`

### PadKind

One of:

- `concrete`
- `metal`: Steel deck plates.
- `none`: Bare ground.

### Trees

| Field | Type | | What it is |
|---|---|---|---|
| `kind` | [TreeKind](#treekind) | **required** |  |
| `color` | [3 numbers] | **required** | A colour (red, green, blue). |
| `count` | whole number | **required** |  |

### TreeKind

One of:

- `palm`

### Orbit

| Field | Type | | What it is |
|---|---|---|---|
| `radius` | number | **required** | Distance from the star on the flight plane. |
| `angle` | number | **required** | Degrees around the star, 0 = "up" on the map, clockwise. |
| `z` | number | optional | Depth of the body's centre, by hand: positive is behind the flight plane. Absent: worked out from the body's `size` (see `View::world_radius`). Either way the body looks `size`. |

### Face

Where a place lies on a shell's inner face. Inside, the flight plane is wrapped onto the face: flying east or west goes right round it and back to where you started; north and south go only as far as the shell's `reach`.

| Field | Type | | What it is |
|---|---|---|---|
| `longitude` | number | optional | Degrees east round the face (any value: 360 is right round). 0 is due "up" from the star on the plane, where the inside's map would put it. |
| `latitude` | number | optional | Degrees north (positive, up the screen) or south of the middle of the face. No farther than the shell's `reach` allows. |
| `buildings` | number | default 0.4 | How built up a settlement is, 0 (low roofs) to 1 (towers, and great buildings over them all). The gate ignores it. |

### Surface

| Field | Type | | What it is |
|---|---|---|---|
| `seed` | whole number | optional |  |
| `palette` | text | default "barren" | temperate, arid, ice, ocean, volcanic, barren, gas, forest, or lava (a world of fire: dark crust with lava glowing in its cracks and low ground, brightest on the night side) |
| `ocean` | number | optional | Fraction of the surface under water, 0 to 1; 1 is a world of ocean with no land at all. |
| `clouds` | number | optional |  |
| `cities` | number | optional | How built-up the night side looks, 0 to 1. |
| `ice` | number | optional | Size of the polar caps, 0 to 1. |
| `atmosphere` | [3 numbers] | optional | Atmosphere colour, linear RGB; black for none. |
| `spin` | number | default 0.6 | Degrees a second. |
| `tilt` | number | optional | Axial tilt, degrees. |
| `maps` | [WorldMaps](#worldmaps) | optional | Pictures wrapped round the world in place of the ground the game makes from the numbers above, or laid over it: see [WorldMaps](#worldmaps) and the plug-in guide's part on world maps. Drawn on a planet, a moon or a gas giant. |

### WorldMaps

A world's maps: pictures painted or made outside the game and wrapped round a world. Each is equirectangular, the usual way to flatten a globe: twice as wide as it is tall, the left and right edges meeting behind the world, the top row its north pole and the bottom row its south. PNG or JPEG, at most 8192 pixels wide (the colour map is kept at most 4096 wide, the rest at most 2048). Only `color` is needed. The atmosphere, the star's light, the terminator, rings' shadows, mirrors and ships' lamps light it as they do the game's own worlds; `ice`, `spin` and `tilt` still apply, and so do `clouds` and `cities` unless a map of clouds or lights is given. The landing view still comes from the numbers (or the world's `landscape`), its ground coloured like the map round the `port`.

| Field | Type | | What it is |
|---|---|---|---|
| `color` | text | **required** | The world's colours, as seen by day: `maps/sorrel.png`, from the plug-in's own folder. Files are looked for from the top plug-in down, so a plug-in's file of the same name replaces another's. With `over`, its transparent parts let the game's own ground show. |
| `night` | text | optional | Lights on the night side, by colour: black where there are none. They show where the star doesn't reach, dimmed under clouds. |
| `height` | text | optional | Heights, as grey: white the highest ground, black the lowest. The game shades its slopes as the light crosses them (16-bit greys are read as such and give smoother slopes). Give this or `normal`, not both. |
| `normal` | text | optional | The slopes as a normal map (tangent space, OpenGL's way: green up, toward the north pole, as Blender bakes them; flip a DirectX map's green first). Give this or `height`. |
| `water` | text | optional | Where there's water, as grey: white water, black land. Water shines where the star's light glints off it, and the game's own city lights (`cities`) keep to the land. |
| `clouds` | text | optional | Cloud cover, white where it's cloudy (or a PNG, transparent where it's clear). Drawn drifting slowly round the world, casting shadows on the ground, in place of the game's own `clouds`. |
| `over` | true or false | optional | Lay the colour map over the game's own ground, which shows where the map is transparent (with its own water, relief and city lights there), instead of in place of it. |
| `relief` | number | default 1.0 | How strongly `height` or `normal` shades the slopes: 1 as made, 0 flat, 2 twice as steep. |
| `port` | [2 numbers] | optional | Where on the map the port stands, `[latitude, longitude]` in degrees (north and east positive; the map's middle is `[0, 0]`, its left edge longitude -180): the landing view's ground takes the map's colour round it (unless the world's `landscape` gives its `ground`). |

### Service

One of:

- `refuel`
- `exchange`
- `missions`
- `bar`
- `shipyard`
- `outfitter`
- `spray_shop`
- `repair`
- `hall`: The government's office: its ID codes, for pilots in good standing.

### Level

One of:

- `scarce`
- `low`
- `normal`
- `plenty`
- `glut`

### Ship

A record: `[ship.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `class` | text | optional |  |
| `theme` | text | optional | The interface colours flying this hull brings (a theme id), unless the player picked their own: a people's ships can bring their own look to the controls. |
| `price` | whole number | **required** | Credits. |
| `mass` | number | **required** |  |
| `thrust` | number | **required** | Acceleration, units per second per second. |
| `turn` | number | **required** | Degrees a second. |
| `max_speed` | number | **required** |  |
| `shields` | number | **required** |  |
| `hull` | number | **required** |  |
| `energy` | number | optional |  |
| `cargo` | whole number | **required** | Tons. |
| `fuel` | whole number | **required** | Units; a standard jump costs 100. |
| `outfit_space` | whole number | optional |  |
| `berths` | whole number | optional | Passenger berths. |
| `gun_mounts` | whole number | default 2 | How many fixed guns and launchers it can carry (outfits; built-in weapons don't count). |
| `turret_mounts` | whole number | optional | How many turrets it can carry. |
| `shield_regen` | number | optional | Shield points recovered a second. Absent: a twenty-fifth of the shields. |
| `energy_regen` | number | optional | Energy recovered a second. Absent: a tenth of the energy. |
| `weapons` | table: name → whole number | optional | Weapons built into the hull (weapon id → how many), which can't be sold. |
| `outfits` | table: name → whole number | optional | Outfits it comes with (outfit id → how many). |
| `jump_trail` | [JumpTrail](#jumptrail) | optional | The trail it leaves as it jumps out, and how hard it burns (absent: none, the usual burn). An outfit with one wins over the hull's. |
| `wake` | [Wake](#wake) | optional | A ribbon it leaves behind it wherever it flies, so many ship lengths long. |
| `arrival` | [ArrivalSound](#arrivalsound) | optional | A sound heard as it comes into the system, from hyperspace, a wormhole or a gate, played for so long and then faded out. |
| `no_answer` | text | optional | Hailed, nobody answers: the words shown instead, whole ("Nobody answers. Only static."; absent: its captain answers). |
| `no_follow` | text | optional | Its jump can't be followed (see `pursuit`): the words the ship's computer says when the player tries, whole ("Its trail scatters into nothing."; empty: "Its trail can't be followed."). Absent: it can be, where a pursuit allows. |
| `climbs` | true or false | optional | Can climb off the flight plane toward the viewer, out of sight of the ships below, and come back down. |
| `crew` | whole number | optional | How many crew it carries. A captain who boards it to take it over has to beat them, with their own ship's crew. Absent: one for each 12 of its mass, at least one. |
| `no_capture` | true or false | optional | Can't be taken over by boarding (a flagship, a ship the story needs). |
| `layer` | text | default "ship" | The depth layer it flies in, one of the scenario view's `layers` ("fighter", "ship", "capital" by default). |
| `explosion` | text | optional | How it blows up (an explosion id). Absent: one sized to the hull. |
| `look` | [ShipLook](#shiplook) | **required** |  |
| `model` | text | optional | A model file that replaces the generated look (a plug-in's own art). |
| `sold_by` | list of text | optional | Sold only at the shipyards of these governments (faction ids), whoever lives there. Empty: the usual rule (see `independent`). |
| `unsold` | true or false | optional | Never sold at a shipyard (a hull only the game's own ships fly). |
| `sold_at` | list of text | optional | Sold only at these ports (body ids, each with a shipyard), whoever lives there and whatever their tech: a farm's tractor at the farm towns. Empty: the usual rule. Never sold all the same if it's `unsold`. |
| `built_for` | text | optional | A government's own warship (a faction id): its patrols and fleets fly it, and no shipyard sells it. Give it to every fighter, frigate and cruiser a government builds for itself. A mercenary company's hull (`faction.company`) is the same, but a company has no yards: its hulls are sold at the yards of the governments its `sold_by` names (every yard, without), to captains of the company's standing and rank. |
| `independent` | true or false | optional | Built by independent yards and sold at every shipyard, whoever lives there: a small, quick fighter, a cheap hauler. Without it (and without `sold_by`), a hull is sold only in systems where its people (its `look.style`) live, as the `peoples` of the ports in the shipyard's system say. |
| `tech` | whole number | optional | Sold only at shipyards whose port has at least this tech (a body's `tech`): better ships need better yards. |
| `min_standing` | number | optional | Sold only to captains with at least this standing with the yard's government (or with the faction it's `built_for`). The yard lists it all the same, with the standing it wants, so a captain can see what's ahead. A government's own warship (`built_for`) with this is sold at that government's own yards (and nowhere else) to captains it trusts that far; without it, a warship is never sold. |
| `min_rank` | whole number | optional | Sold only to captains who hold at least this many of the yard's government's ranks (or of the ranks of the faction it's `built_for`; `faction.ranks`, 1 is the first). Listed all the same, with the rank it wants. A government's warship with this and no `min_standing` is sold too. |
| `description` | text | optional | What players read about it. |

### ShipLook

How the ship generator builds this hull.

| Field | Type | | What it is |
|---|---|---|---|
| `style` | text | **required** | Which people built it (a species id), which sets the whole way the generator draws it: "human", "ossuin", "kethra", "vey", "orrun", "aumari", "aura", or a total conversion's own people, drawn as its species' `drawn_as` says. |
| `seed` | whole number | optional |  |
| `length` | number | **required** | Length, nose to tail. |
| `paint` | [3 numbers] | **required** | Main paint, linear RGB. |
| `trim` | [3 numbers] | **required** | Stripe and trim colour. |
| `parts` | list of text | optional | Parts the author wants instead of the generator's picks: "engines:N", "pods:N", "decks:N" (rows of lit windows, for liners), "wings:swept\|delta\|short\|forward\|none", "fin", and the fittings outfits also add (each people draws them its own way): "gun", "beam", "turret", "launcher", "scoop", "armor", "repair", "shield", "cargo", "tank". |
| `lamps` | [Lamps](#lamps) | optional | Lamps that shine in every direction and light what's round the ship: its own hull, other ships near it, the dust it passes, and a world it flies over or dives into. Aura hulls carry them whether this is given or not; any other hull carries them only if it is. |
| `patchwork` | list of text | optional | Pieces cut from other peoples' ships (species ids) and bolted on: a pirate's hull, thrown together from the ships it took. Each brings a piece of its builders' work (half a hull on a flank, an engine block, a prow), and the whole ship is patched in mismatched colours: primer, red oxide, bare metal and other ships' paint. |
| `model` | [ModelFile](#modelfile) | optional | A model made in a 3D program, drawn instead of the generator's ship: see [ModelFile](#modelfile) and the plug-in guide's part on models. `length` still sets its size, `paint` and `trim` colour the materials named for them (and the spray shop repaints them), and `style` its engines' flames and its lamps' colour; `seed`, `parts` and `patchwork` are the generator's, so they do nothing here (an outfit adds no parts to it either). |
| `lean` | number | default 1.0 | How far it leans into its turns: 1 (the default) banks as a ship does, 0 not at all (a ground vehicle, a tractor), up to 2. |
| `pieces` | list of [Piece](#piece) | optional | Pieces placed by hand, each a [Piece](#piece): hull sections, pods, wings, fins, engines, turrets, dishes, canopies, lamps and blocks, moved, sized, turned, mirrored and painted one by one (the builder's *Ships and stations* page places them). Drawn on top of what the generator builds, or alone with `generated = false`. |
| `generated` | true or false | default true | Whether the generator builds the hull under its `pieces` (true, the default). False: only its pieces are drawn, so the ship is all your own; `seed`, `parts` and `patchwork` do nothing then, and outfits are drawn only at its `hardpoints`. |
| `hardpoints` | list of [Hardpoint](#hardpoint) | optional | Where outfits attach, placed by hand, each taking one outfit (a mirrored pair, one between them), in turn: first outfits with a `look` of their own, each at the first free one of the kind it attaches; then what the hull's people draws: a gun or a beam at a `fixed` one, a turret at a `turret` one, a launcher at a `pylon` one. An outfit that finds none is drawn where the hull's people puts it, or, on a hull of `pieces` alone, not at all. Fixed guns fire from the `fixed` and `flush` ones in turn, turrets from the `turret` ones, missiles from the `pylon` ones. A hull drawn from a model file takes its empties named `fixed.…`, `turret.…`, `pylon.…` or `flush.…` as its hardpoints (two of a kind mirrored across its middle make a pair) unless it lists some here. |

### Piece

A piece of a hull placed by hand (`look.pieces`). Places and sizes are in hull lengths, so a piece grows and shrinks with the hull's `length`: `at = [0.0, 0.0, -0.4]` is on the centre line, four tenths of the hull's length ahead of its middle (its nose is about −0.5). The hull's axes: x to the right, y up, z toward the tail.

| Field | Type | | What it is |
|---|---|---|---|
| `kind` | [PieceKind](#piecekind) | **required** | What it is. |
| `at` | [3 numbers] | optional | Where its middle is: right, up and back, in hull lengths. A wing's or fin's root is here, and it reaches out to the right (a wing) or up (a fin). |
| `size` | [3 numbers] | optional | How big it is: across, high and long, in hull lengths (a wing's span, thickness and the length of its root; a fin's thickness, height and root). |
| `turn` | [3 numbers] | optional | How it's turned, in degrees: about the up axis (positive turns its front to the right), across (positive raises its front) and along (positive rolls it to the right). An engine always points back, its flame behind it: only its place counts. |
| `mirror` | true or false | optional | A second one mirrored on the other side of the centre line. |
| `finish` | [Finish](#finish) | optional | What it's finished in; absent: the kind's own (paint for most, glass for a canopy, metal for a dish, a glow for a lamp). |
| `sides` | whole number | optional | How many sides its cross-section has (3 to 24; a section, a pod, a turret and a canopy); 0, the default: its people's way (a chamfered box for humans, round for the Ossuin…). |
| `taper` | number | default 1.0 | How its front end compares with its back: 1 (the default) as wide, 0 to a point. For a wing or a fin, the tip's length against the root's. |
| `people` | text | optional | Whose way it's drawn: an engine's nozzle and flame, a turret's guns, the colours of a glow, the finish of its paint (a species id). Absent: the hull's own people. |

### Hardpoint

A place on a hull where an outfit attaches (`look.hardpoints`), placed by hand.

| Field | Type | | What it is |
|---|---|---|---|
| `takes` | [Attach](#attach) | optional | What attaches here: `fixed` (the default), `turret`, `pylon` or `flush`. |
| `at` | [3 numbers] | optional | Where, in hull lengths from the hull's middle: right, up, back (`[0.1, 0.0, -0.3]` is a tenth of its length right of the middle line and three tenths forward). |
| `mirror` | true or false | optional | A pair: another just like it on the other side, mirrored (true); the two take one outfit, drawn at both, and its shots alternate between them. |

### FittingLook

How an outfit is drawn on a ship, its own way (`Outfit.look`): pieces of its own, placed wherever its kind of fitting goes on the hull it's fitted to.

| Field | Type | | What it is |
|---|---|---|---|
| `attach` | [Attach](#attach) | optional | How it attaches, which says where it goes: `fixed` (facing forward, a pair along the hull's sides, where fixed guns go), `turret` (on the hull's back, where turrets go), `pylon` (raised on a strut, where launchers go), `flush` (set into the hull's sides, only its face showing) or `inside` (not drawn at all). Each people's hulls put these places their own way; a hull's `hardpoints` put them where you say. |
| `length` | number | optional | How long it is, in metres: its pieces' places and sizes are in lengths of it. 3 if not given. |
| `pieces` | list of [Piece](#piece) | optional | What it's made of: pieces as a hull's own (`look.pieces`), in lengths of the fitting, its front toward the ship's nose (−z), placed from the point where it attaches. Fitted on the ship's left side, it's mirrored. Painted in the ship's paint and trim. |

### Attach

How an outfit attaches to a hull (`FittingLook.attach`), and what a hardpoint takes.

One of:

- `fixed` (the default): Facing forward, a pair along the hull's sides.
- `turret`: On the hull's back.
- `pylon`: Raised on a strut, where launchers go.
- `flush`: Set into the hull's sides.
- `inside`: Not drawn.

### PieceKind

What a hand-placed piece is (`Piece.kind`).

One of:

- `section`: A length of hull: its cross-section along it, narrowing to the front by `taper` (0 makes a nose cone).
- `pod`: A rounded pod, closed at both ends.
- `block`: A box.
- `wing`: A wing reaching out to the right from its root (`mirror` for a pair), swept back so its trailing edge runs straight.
- `fin`: A fin standing up from its root.
- `engine`: An engine in its people's way, its nozzle at the back, with its flame.
- `turret`: A gun turret on a round base, its barrels forward.
- `dish`: A dish on a stalk, facing forward.
- `canopy`: A canopy or a blister: an egg, glass unless finished otherwise. Set it into the hull so only its top shows.
- `lamp`: A lamp: a glowing globe. With the hull's `lamps`, it lights what's round it.

### Finish

What a hand-placed piece is finished in (`Piece.finish`).

One of:

- `paint`: The hull's paint (the spray shop repaints it).
- `trim`: The hull's trim.
- `dark`: Its people's dark metal.
- `metal`: Bright bare metal.
- `glass`: Its people's glass.
- `glow`: A glow in its people's colour.

### ModelFile

A model made in a 3D program: a glTF 2.0 file, one `.glb` (or a `.gltf` with its `.bin` and images in the same folder), as Blender and most 3D programs export. It's drawn instead of what the game would build, lit and shaded as the game's own ships are. The plug-in guide's part on models gives the rules a model follows and how to make one in Blender. A ship's or a creature's model is scaled so it's `length` long, nose to tail; a station's so it fills the station's size. Its middle is the middle of the box round it (where its origin is doesn't matter). Materials named `paint…` and `trim…` (any case) take the hull's paint and trim, and the spray shop's; `engine…` glows and brightens with thrust; any other material is drawn in its own colour, metal, roughness and emission, times its image if it has one. Empties named `engine…` place the engines' flames (their scale is the flame's radius); `lamp…`, the lamps that light what's round the ship (with `look.lamps`).

| Field | Type | | What it is |
|---|---|---|---|
| `file` | text | **required** | The file, from the plug-in's own folder: `models/skiff.glb`. Files are looked for from the top plug-in down, so a plug-in's file of the same name replaces another's. |
| `nose` | text | default "+z" | Which way its nose points, in the file's own axes: `+z` (glTF's forward, which is what Blender's export makes of a model whose nose points along Blender's -Y, toward you in the front view), `-z`, `+x`, `-x`, `+y` or `-y`. A station's doesn't matter: it turns about its `up`. |
| `up` | text | default "+y" | Which way is up in the file: `+y`, glTF's up (Blender's +Z), unless it was made otherwise. A station turns about it. |
| `panels` | true or false | default true | The game's panel lines and patchy tint on the faces painted with the hull's paint and trim, as on its own ships (wear shows on them too). Turn them off for a model whose images carry their own panels. |

### Lamps

A hull's lamps (`look.lamps`): lights that cast real light on what's round them.

| Field | Type | | What it is |
|---|---|---|---|
| `count` | whole number | optional | How many cast light, 1 to 8. Absent: the generator's choice (an Aura hull carries more the bigger it is: two on a fighter, eight on a flagship; another people's hull, two). |
| `color` | [3 numbers] | optional | Their colour, linear RGB. Absent: the colour of the people's own lights. |
| `light` | number | default 1.0 | How bright they burn: 1 as built, 0 dark. |
| `reach` | number | optional | How far their light carries, in world units. Absent: by the hull's size (about four lengths, at least 70 and at most 600). |

### Commodity

A record: `[commodity.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `base_price` | whole number | **required** |  |
| `description` | text | optional | What players read about it. |
| `rare` | true or false | optional | Found only where a port's exchange lists it: never in a trader's hold or a job's cargo. |
| `steady` | true or false | optional | Its price holds still: no daily drift, and trading doesn't move it. |

### Faction

A record: `[faction.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `color` | [3 numbers] | **required** | A colour (red, green, blue). |
| `allies` | list of text | optional | Factions whose ships it helps in a fight. |
| `enemies` | list of text | optional | Factions whose ships it attacks on sight. Two governments where either names the other are at war: their warships (`patrol` ships) seek each other out across a whole system, and knocking out one side's ship pleases the other. |
| `standing` | number | optional | The player's standing with it at the start, -100 to 100. |
| `company` | true or false | optional | A mercenary company: fighter crews tied to no government, who hire out to anyone and keep rivalries of their own (its `enemies`). It runs no ports; its people sit in other governments' bars, and its wings fly the lanes as traffic. Shown with the companies in the player's list. |
| `ranks` | list of [Rank](#rank) | optional | Its ranks, lowest first: a career with it. The player holds a rank while its `standing` and `when` hold, and every rank below it; reaching one for the first time does its `effects`. Conditions read the ranks held as `rank.<faction>`; a hull or an outfit can want one (`min_rank`). |
| `outlaw` | true or false | optional | Raiders, living outside the law. An outlaw faction keeps no criminal record, and downing or robbing its ships is no crime. A pilot sworn to one (`join`) is an outlaw (the condition `outlaw`), wanted and turned away by the governments at war with it (see `law`). |
| `law` | [Law](#law) | optional | When this government turns on the player for their criminal record (`record.<faction>`): its warships hunting them, its ports turning them away. Absent, or for what it leaves out: the scenario's `rules.law`. Outlaw factions and companies keep no record. |
| `deeds` | [Deeds](#deeds) | optional | What raises (or lowers) the player's standing with it besides jobs: the ships they down and the ships they plunder. |
| `crews` | [Crews](#crews) | optional | Ships the player has taken by boarding can be sent off as crews of their own, raiding in the player's name for this faction, and paying them a cut. |
| `wary` | [Wary](#wary) | optional | Wary of strangers (see `Wary`): at every port it runs, and for its warships in every system it runs. |
| `description` | text | optional | What players read about it. |

### Law

When a government turns on the player for their criminal record (`faction.law`, or the scenario's `rules.law` for what it leaves out). A record is points, one government's: what the player has done against its ships and in its systems (`rules.law`'s weights) and what their crews have raided in their name. It never fades by itself: it's cleared at a port that `expunge`s records, or by a job's `effects.record`.

| Field | Type | | What it is |
|---|---|---|---|
| `wanted` | number | optional | The record at which its warships hunt the player across a system, and the map marks its systems wanted. |
| `banned` | number | optional | The record at which its ports turn the player away. |
| `outlaws` | true or false | optional | Whether it wants and turns away a pilot sworn to an outlaw faction it's at war with. |
| `bans` | condition | optional | Its ports also turn the player away while this holds. |
| `refused` | text | optional | What its ports say as they turn the player away ({port}: the port's name). Absent: plain words. |

### LawRules

The scenario's law, for every government that doesn't give its own (`rules.law`): when its warships and ports turn on the player, and what each crime puts on the player's record.

| Field | Type | | What it is |
|---|---|---|---|
| `wanted` | number | default 10.0 | The record at which a government's warships hunt the player. |
| `banned` | number | default 6.0 | The record at which a government's ports turn the player away. |
| `outlaws` | true or false | optional | Governments want and turn away pilots sworn to outlaw factions they're at war with. |
| `disable` | number | default 1.0 | What goes on the record with a ship's government (an independent's: the system's) when the player disables it, destroys it or boards it; and with a port's when it arrests them. |
| `destroy` | number | default 2.0 |  |
| `board` | number | default 1.5 |  |
| `arrest` | number | default 2.0 |  |

### Deeds

Deeds that move the player's standing with a faction besides jobs (`faction.deeds`).

| Field | Type | | What it is |
|---|---|---|---|
| `downed` | table: name → number | optional | For each ship the player disables or destroys (once a ship), the standing it's worth: by the ship's faction id, else by its role (`patrol`, `trader`, `pirate`). The faction's own ships never count. |
| `plunder` | number | optional | For each ship the player boards and plunders (not the faction's own). |

### Crews

Crews sent off raiding in the player's name (`faction.crews`). A ship the player took by boarding, flying with them as an escort, can be sent off at any port; each day a crew may raid a lawful system, bringing in credits by its might (toughness × damage), putting the raid on the player's record there and costing them standing with every lawful government, and making their name among the faction. A raid can go wrong and lose the crew, and one that goes well may take a prize and start a crew of its own under it. The takings are paid at a haven, less the faction's cut.

| Field | Type | | What it is |
|---|---|---|---|
| `rank` | whole number | optional | The rank with the faction it takes to send crews off (0: sworn to it, `joined`). |
| `haven` | list of text | optional | Where crews report and the takings are paid (body ids). Empty: the faction's own ports. |
| `raid_in` | list of text | optional | Where crews raid (system ids). Empty: any system with a lawful government in the galaxy of the first haven. |
| `raids` | number | default 0.6 | The chance each day that a crew raids. |
| `earn` | number | default 9.0 | Credits a raid brings in for each point of the ship's might (a starting ship's is about 100), give or take half. |
| `cut` | number | default 0.25 | The faction's cut of the takings, 0 to 1. |
| `risk` | number | default 0.04 | The chance a raid goes wrong and the crew is lost, for a ship of might 100 (a stronger ship runs less risk; three times as much in a `secured` system). |
| `grows` | number | default 0.05 | The chance a raid that goes well takes a prize, and starts a crew of its own under the one that took it. |
| `most` | whole number | default 12 | The most crews a captain can have raiding for this faction. |
| `record` | number | default 1.0 | What each raid puts on the player's record with the government raided... |
| `blame` | number | default 1.5 | ...the standing it costs them with it... |
| `spread` | number | default 0.3 | ...and with every other lawful government, as word spreads... |
| `notoriety` | number | default 1.0 | ...and the notoriety it makes them with this faction (`notoriety.<faction>`). |

### Rival

A record: `[rival.<id>]`.

A raider of note (`[rival.<id>]`): a named captain with their own ship, met now and then in the systems they work. How they take the player is their faction's, unless `teams_up` or `competes` says otherwise.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The captain's name. |
| `about` | text | optional | A line about them (in the news, and as their ship is met). |
| `people` | text | optional | Who they are (a species id), for their face. |
| `hull` | text | **required** | Their ship: its hull and name, and the side it flies for. |
| `ship_name` | text | **required** |  |
| `faction` | text | optional | The faction it belongs to (a faction id). |
| `wing` | list of text | optional | Ships flying with them (hull ids). |
| `systems` | list of text | optional | The systems they work. Empty: anywhere. |
| `chance` | number | default 0.3 | The chance they're about as the player arrives in one of those systems. |
| `when` | condition | optional | They're about at all only while this holds. |
| `teams_up` | condition | optional | They fly with the player, fighting what the player fights, while both are in the system. |
| `competes` | condition | optional | They come after the player as competition, whatever the player's standing with their side. |
| `teams` | text | optional | What they say: teaming up, coming after the player, and otherwise, passing by. |
| `threat` | text | optional |  |
| `greets` | text | optional |  |
| `back_in` | whole number | default 20 | Days they're gone once the player has downed their ship (0: for good). |

### Rank

One rank in a faction's ladder (`faction.ranks`).

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `about` | text | optional | What it means, for the player's list. |
| `standing` | number | optional | The standing with the faction it wants. |
| `when` | condition | optional | And this, too: often `joined.<faction>` (sworn to it for good), or a storyline begun. |
| `effects` | [Effects](#effects) | optional | What reaching it the first time does (pay, an ID code, the news). |

### WeaponKind

One of:

- `bolt`: A glowing projectile that flies to its target.
- `beam`: A pulse of light that hits at once, along a line.
- `missile`: A guided projectile that steers after its target.
- `bay`: A fighter bay: each shot launches a ship (`launches`), one of the fighters aboard (its `ammo`). The fighter flies as an escort of the ship it came from, takes its orders, and docks again when it's called back, back in the bay as a round.

### Weapon

A record: `[weapon.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `kind` | [WeaponKind](#weaponkind) | **required** |  |
| `shield_damage` | number | optional | Damage to shields; once they're down, `hull_damage` goes to the hull. (A bay does none itself: its fighters do.) |
| `hull_damage` | number | optional |  |
| `reload` | number | **required** | Seconds between shots, per weapon fitted. |
| `range` | number | **required** | How far it reaches. |
| `speed` | number | default 900.0 | Bolts and missiles: speed, units a second, on top of the firing ship's own. |
| `energy` | number | optional | Energy each shot draws from the ship. |
| `spread` | number | optional | Random spread, degrees. |
| `turret` | true or false | optional | A turret aims itself at the target, all round, and fires only when there's a target in its reach; a fixed gun always fires where the ship points. |
| `secondary` | true or false | optional | Fires on the secondary trigger (F), one secondary weapon at a time (Z picks which). Absent: missiles and bays are secondary, bolts and beams primary (Space). |
| `seals` | list of text | optional | A beam that seals fissures of these kinds (a fissure's `kind`): held on the crack for its `seal_time`, it closes it. On a fissure of any other kind it does nothing. |
| `launches` | text | optional | A bay's fighter: the hull it launches (a ship id). |
| `holds` | whole number | optional | How many rounds of its `ammo` each one fitted holds: a bay's fighters, a rack's missiles. Absent: as many as the ammunition's own `max` allows. |
| `turn` | number | optional | Missiles: how fast they turn toward the target, degrees a second. |
| `ammo` | text | optional | An outfit id: each shot uses one up. Absent: it never runs out. |
| `color` | [3 numbers] | default [1.0, 1.0, 1.0] | Colour of the bolt or beam, linear RGB (brighter than 1 glows). |
| `size` | number | default 1.0 | Thickness of the bolt or beam. |
| `explosion` | text | optional | What it looks like where it hits (an explosion id). |
| `sound` | text | optional | What it sounds like when it fires (a sound id). |
| `description` | text | optional | What players read about it. |

### Cloak

A cloaking device (an outfit's `cloak`): while it's on, other ships can't see the ship unless they come within `reveal` of it. It drains energy, the shields don't recharge, and firing, being hit or running out of energy drops it.

| Field | Type | | What it is |
|---|---|---|---|
| `drain` | number | default 3.0 | Energy it uses a second while it's on. While it's on, neither the energy nor the shields recharge, so a ship's energy over this is how long it can stay hidden. |
| `reveal` | number | default 300.0 | How close another ship must come to see the ship anyway, in world units (50 to 2000). |
| `fade` | number | default 1.2 | Seconds the ship takes to fade out of sight, and back (0.2 to 5). |
| `rest` | number | default 4.0 | Seconds after it drops before it can be switched on again (0 to 30). |

### Outfit

A record: `[outfit.<id>]`.

Equipment for a ship. Numbers add to the hull's for each one fitted.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `price` | whole number | **required** | Credits. |
| `space` | whole number | optional | Outfit space it takes. |
| `mass` | number | optional |  |
| `tech` | whole number | optional | Tech level. A port sells outfits and ships up to its own tech level. |
| `weapon` | text | optional | The weapon it fits (a weapon id). |
| `part` | text | optional | A visible part it adds to the hull, drawn in the style of the ship's people: "gun", "beam", "turret", "launcher", "scoop", "armor", "repair", "shield", "cargo" or "tank". A `look` of its own is drawn instead. |
| `look` | [FittingLook](#fittinglook) | optional | How it's drawn on a ship, its own way: pieces of its own, and how it attaches (which says where it goes on each hull). Without one (or with no pieces), `part` draws it. |
| `shields` | number | optional |  |
| `hull` | number | optional |  |
| `energy` | number | optional |  |
| `shield_regen` | number | optional |  |
| `energy_regen` | number | optional |  |
| `thrust` | number | optional |  |
| `turn` | number | optional |  |
| `max_speed` | number | optional |  |
| `cargo` | whole number | optional |  |
| `fuel` | whole number | optional |  |
| `berths` | whole number | optional | Passenger berths it adds. |
| `hull_regen` | number | optional | Hull mended a second (repair drones). It works while the ship is disabled too, and gets it going again sooner. |
| `fuel_regen` | number | optional | Fuel gathered a second in flight (a fuel scoop). |
| `mining` | number | optional | Mining gear: tons of ore a second it cuts from a rock. A ship with any can catch a rock just ahead of its nose (G), hold it there while it's mined, and zap what's left. The ore goes in the hold. |
| `hardened` | true or false | optional | Hardens the ship's computers against a flare star's pulse (see `Flare`): a ship with it flies on while everything round it goes dark. |
| `jammer` | number | optional | A homing jammer: the share of the homing weapons (missiles and torpedoes) fired at the ship that it turns aside, each rolled once as it's fired; a jammed one loses its target a moment later and flies on wild. Several jammers add up (each turning aside a share of what the others let by), to at most `rules.gunnery.jam_most`. |
| `jump_trail` | [JumpTrail](#jumptrail) | optional | Gives the ship a trail as it jumps out (and its burn), over the hull's own. |
| `max` | whole number | optional | The most one ship can carry. Absent: as many as fit. |
| `sold_by` | list of text | optional | Sold only at the ports of these governments (faction ids). Empty: at any outfitter with the tech. |
| `sold_at` | list of text | optional | Sold only at these ports (body ids), whatever their tech. Empty: wherever else it's sold. |
| `min_standing` | number | optional | Sold only to pilots with at least this standing with the port's government. |
| `min_rank` | whole number | optional | Sold only to pilots who hold at least this many of the port's government's ranks (`faction.ranks`; 1 is its first rank). |
| `drive` | [Drive](#drive) | optional | A jump drive: jumps past the next system, or anywhere the captain has been (see `Drive`). |
| `cloak` | [Cloak](#cloak) | optional | A cloaking device, switched on and off with its key (see `Cloak`). |
| `on_buy` | [Effects](#effects) | optional | Used up as it's bought, never fitted or carried: buying one makes these effects happen there and then (see `Effects`), one at a time. A star map is one, `on_buy = { chart_within = 3 }`: it charts the systems round the port it's bought at. It takes no outfit space and can't be sold back; while it would change nothing (every system it charts is on the map already) the outfitter won't sell it. |
| `description` | text | optional | What the outfitter says of it. `{key:<act>}` names the key or button the player has for an act (`press {key:mine}` reads "press G"). |

### Drive

A jump drive (`outfit.drive`): with it fitted, a course can be set farther than the next system, and one jump goes all the way, past the systems between without stopping in them. A course along a single lane is jumped as ever.

| Field | Type | | What it is |
|---|---|---|---|
| `reach` | whole number | default 1 | How many lanes one jump can cover, along lanes on the captain's map (1 to 20). |
| `anywhere` | true or false | optional | Any system the captain has been to, lanes or none, in any galaxy they know. |
| `fuel` | number | default 1.0 | Jumps' worth of fuel a jump with it burns, however far it goes (0.1 to 10). |
| `trail` | [JumpTrail](#jumptrail) | optional | The trail its jumps leave, over any other (see `JumpTrail`). |
| `engage` | text | optional | What's said as it engages. Blank: "{drive} engaged: jumping to {to}." |

### Explosion

A record: `[explosion.<id>]`.

How a blast looks: a ship blowing up, or a bolt striking.

| Field | Type | | What it is |
|---|---|---|---|
| `size` | number | **required** | Radius of the fireball. |
| `color` | [3 numbers] | default [1.0, 0.55, 0.2] | Its hottest colour, linear RGB. |
| `duration` | number | default 1.2 | Seconds it lasts. |
| `sparks` | whole number | optional | Sparks thrown out. |
| `ring` | true or false | optional | A ring of light running out across the flight plane. |
| `debris` | whole number | optional | Glowing fragments of hull flung clear. |
| `sound` | text | optional | What it sounds like (a sound id). |
| `spray` | [Spray](#spray) | optional | What the hull was full of, sprayed out every way as it bursts: droplets flung far and wide, and clouds of fine spray round the blast, slowly spreading. A hull that names this explosion vents it when it's knocked out, too. |

### Spray

A fluid sprayed out of a blast (`explosion.spray`): water from a flooded hull, fuel, coolant, whatever a plug-in's ships carry.

| Field | Type | | What it is |
|---|---|---|---|
| `color` | [3 numbers] | default [0.55, 0.80, 1.0] | Its colour, linear RGB: water is a pale blue, as it catches the light. |
| `drops` | whole number | default 120 | How many drops are flung out (0 to 600). |
| `speed` | number | default 3.0 | How fast they're flung out, in the blast's sizes a second (0.2 to 20); they slow as they spread, each going about this far all told. |
| `linger` | number | default 6.0 | Seconds it lasts as it spreads out (0.5 to 30). |
| `mist` | number | default 0.6 | How thick the clouds of fine spray round the blast are, 0 (none) to 1. |
| `freezes` | true or false | optional | It freezes as it spreads into the vacuum: the drops turn to ice crystals, glittering in the starlight, as water does in space. |

### Role

What a ship's pilot is out here to do.

One of:

- `trader`: Flies between ports and hyperspace; runs from trouble, shoots back if it has to.
- `patrol`: Keeps the peace: hunts its faction's enemies and anyone who attacks its friends.
- `pirate`: Preys on traders (and on you), disables them and loots them.

### Population

A record: `[population.<id>]`.

A mix of hulls flown by one faction in one role: each ship drawn from it is one of the hulls, picked by weight.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `faction` | text | optional | Absent: independent. |
| `role` | [Role](#role) | **required** |  |
| `ships` | table: name → number | **required** | Hull id → weight. |
| `hardened` | true or false | optional | Its ships are hardened against a flare star's pulse: the people who live by one know it. |
| `passing` | true or false | optional | Its ships only pass through: they come in from hyperspace, cross the system and jump out on the far side, never landing. |

### Fleet

A record: `[fleet.<id>]`.

A lead ship and its escorts, arriving and leaving together.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `faction` | text | optional | The faction it belongs to (a faction id). |
| `role` | [Role](#role) | **required** |  |
| `lead` | text | **required** | The lead ship's hull. |
| `escorts` | table: name → [2 whole numbers] | optional | Hull id → [fewest, most] escorts of that hull. |

### Creature

A record: `[creature.<id>]`.

A kind of creature that lives wild in open space: a broad, flat body with wing-fins that ripple as it swims, a long tail that wiggles like a snake's, and glowing orbs along its back. It feeds on rock or gas and leaves ships alone unless one attacks it. Where it's met, and how rarely, is up to each system's `creatures`. It's targeted, shot and hurt like a ship.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `class` | text | optional | What it is, in a word or two, for the target display ("lithophage", "filter feeder"). |
| `food` | [Food](#food) | **required** | What it eats. |
| `appetite` | number | default 1.5 | How fast it eats: rock: how much of a rock's radius it rasps away a second; gas: nothing to use up, so it only sets how hard the gas streams in. |
| `temper` | [Temper](#temper) | optional | How it takes being attacked. |
| `thrust` | number | **required** | Acceleration, units per second per second. |
| `turn` | number | **required** | Degrees a second. |
| `max_speed` | number | **required** | Its top speed, when it has to (fleeing, fighting). |
| `cruise` | number | default 45.0 | How fast it swims while it feeds and roams. |
| `hull` | number | **required** | How much hurt it takes before it's stunned (at the scenario's `disable_at`) and killed. |
| `shields` | number | optional | A skin of charge that takes hits first, like a ship's shields. Most have none. |
| `weapons` | table: name → whole number | optional | What it fights back with (weapon id → how many), such as an electric organ's discharge. |
| `layer` | text | default "ship" | The depth layer it swims in, one of the scenario view's `layers`. |
| `explosion` | text | optional | How it dies (an explosion id). Absent: a soft burst of its own light. |
| `stunned` | number | default 14.0 | Seconds it lies stunned once its hull is down to the scenario's `disable_at`, before it comes round and swims off. |
| `look` | [CreatureLook](#creaturelook) | **required** | How it looks and swims. |
| `sighted` | text | optional | What the log says when one is about as you arrive in the system (none: nothing). |
| `description` | text | optional | What players read about it. |

### Food

What a creature eats.

One of:

- `rock`: Asteroids: it settles over a drifting rock and rasps it away until it crumbles.
- `gas`: Nebula gas: it skims through the system's gas, drawing it in as it swims.

### Temper

How a creature takes being attacked. It never starts a fight.

| Field | Type | | What it is |
|---|---|---|---|
| `attacked` | [Reaction](#reaction) | optional | What it does about whoever hurt it. |
| `calm` | number | default 20.0 | Seconds after the last hit before it calms down, forgets, and goes back to feeding. |
| `flee_at` | number | default 0.3 | One that defends itself gives up and flees once its hull is down to this share. |
| `cornered` | number | default 320.0 | One that flees turns and fights back once its attacker is this close: cornered. |

### Reaction

What a creature does about an attacker.

One of:

- `defend` (the default): Turns on whoever hurt it and fights until it calms down (or until it's badly hurt, when it flees).
- `flee`: Swims away, and fights back only when cornered.

### CreatureLook

How a creature is drawn: built by code from these, then made to swim in the shader.

| Field | Type | | What it is |
|---|---|---|---|
| `seed` | whole number | optional | Varies its markings: two of a kind with different seeds are mottled differently. |
| `length` | number | **required** | Nose to tail tip. |
| `body` | number | default 0.45 | How much of the length is the body (the flat disc with its fins); the rest is tail. |
| `span` | number | default 0.7 | Fin tip to fin tip, as a share of the length. |
| `skin` | [3 numbers] | **required** | The colour of its back, linear RGB. |
| `markings` | [3 numbers] | **required** | The colour of its markings (spots, the fins' edges, the tail's bands). |
| `orbs` | whole number | default 9 | How many glowing orbs run along its back and tail. |
| `orb_color` | [3 numbers] | **required** | The orbs' own soft glow (bioluminescence), linear RGB. |
| `glow` | number | default 0.6 | How strongly the orbs glow of themselves, in any light. |
| `uv_color` | [3 numbers] | **required** | The colour the orbs blaze under ultraviolet light (fluorescence), linear RGB; above 1 is fine, for a blaze. |
| `uv` | number | default 1.0 | How strongly the orbs fluoresce, 0 (not at all) to 1. Under an ordinary star a little; under an ultraviolet one they blaze while the body stays dark. |
| `swim` | number | default 1.0 | How hard its fins beat and its tail swings: 1 as usual. |
| `model` | [ModelFile](#modelfile) | optional | A model made in a 3D program, drawn instead of the game's creature: see [ModelFile](#modelfile). It's scaled to `length` and still swims as the game's own do: whatever reaches out to its sides ripples up and down like fins, most at the tips, and whatever lies behind its `body` swings from side to side like a tail. So build it flat and broad with a tail, nose forward, for that to look right. `skin` and `markings` colour the materials named `paint…` and `trim…`; its orbs aren't drawn. |

### Sighting

A creature that may be met in a system: a chance each time you arrive (or take off).

| Field | Type | | What it is |
|---|---|---|---|
| `creature` | text | **required** | The creature (a creature id). |
| `chance` | number | **required** | The chance, 0 to 1, that some are here as you arrive. Keep it small: they're rare. |
| `count` | [2 whole numbers] | default [1, 1] | How many, fewest and most, when they are. |

### Scenario

A record: `[scenario.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `description` | text | optional | What players read about it. |
| `start` | [Start](#start) | **required** | The start for a captain who hasn't picked a species (and for scripted runs). |
| `starts` | table: name → [Start](#start) | optional | Each species' own start, by species id: its home, its ship, its money, its opening. With any here, a new game asks the player who they are. |
| `view` | [View](#view) | optional | How this scenario frames space (camera and depth layers). |
| `rules` | [Rules](#rules) | optional | Numbers that set how the game plays. |
| `theme` | text | optional | The interface colours to start with (a theme id); "green" if absent. |

### Rules

The scenario's own rules of play, so a total conversion can change them.

| Field | Type | | What it is |
|---|---|---|---|
| `disable_at` | number | default 0.25 | A ship is disabled (drifting, helpless, ready to board) when its hull falls to this fraction of full. |
| `hostile_below` | number | default -20.0 | A faction's ships attack you on sight when your standing with it falls below this. |
| `emergency_repair` | number | default 25.0 | Seconds a disabled player waits before emergency repairs get the ship moving again. |
| `ship_price` | whole number | optional | What every ship costs at a shipyard, whatever its own `price`: a flat price for trying ships out. Absent: each hull's own price. |
| `bump` | number | default 8.0 | The most a rock or a piece of junk takes off your shields when you fly into it (shield points; it never touches the hull). Bigger, faster blows take more, up to this. |
| `repair` | number | default 0.06 | At a repair yard, mending a hull from nothing to full costs this share of the hull's price. |
| `restore` | number | default 0.25 | At a repair yard, restoring a ship worn right out (`wear` 1) to as good as new costs this share of the hull's price; less worn, less. |
| `wear_hull` | number | default 0.15 | A worn ship's hull holds this share less than a sound one's, at `wear` 1 (old plating, patched holes); less worn, less. |
| `dominate_kills` | whole number | default 10 | Ships of a port's government you must have taken out before it takes a demand for tribute seriously (a port with no government: anyone's). A port's own `dominion.kills` wins. |
| `unfeared` | [Unfeared](#unfeared) | optional | What a port does with a captain who demands tribute before it fears them, unless its own `dominion.unfeared` says: "scoff" (the default) or "arrest". |
| `arrest` | text | optional | The arrest a port makes then (an `arrest` id), unless its `dominion.arrest` names one. |
| `side_share` | number | default 0.5 | How much an effect's `side_with` moves standing with the government's enemies, the other way: a share of what it moves with the government itself. |
| `sworn_enemy` | number | default -30.0 | The most standing a captain can have with a faction at war with one they've joined for good (`effects.join`): below `hostile_below`, so its ships attack on sight. |
| `law` | [LawRules](#lawrules) | optional | The law, for every government that doesn't give its own (`faction.law`): when warships hunt and ports turn away a pilot with a criminal record, and what each crime puts on it. |
| `escorts` | whole number | default 6 | The most escorts a captain may have flying with them, hired or taken (fighters from their bays don't count). |
| `hire_fee` | number | default 0.08 | A hired pilot's fee, up front, as a share of their hull's price (unless their `hire` names one). |
| `hire_wage` | number | default 0.004 | A hired pilot's wage, a day, as a share of their hull's price (unless their `hire` names one). |
| `raiders` | [Raiders](#raiders) | optional | How raiders measure up against the pilot: fewer and weaker for a pilot still learning, more and stronger as they make a name for themselves. |
| `gunnery` | [Gunnery](#gunnery) | optional | How well ships shoot, and what turns shots and homing weapons aside. |
| `contracts` | [Contracts](#contracts) | optional | Escorts sent off on a job of their own, bringing the captain a share. |

### Contracts

Escorts sent off on a job of their own: each mission computer marks at most one of its jobs as one an escort can run (a mission's `contract`). At a port whose government thinks well enough of the captain, an escort is sent on it: gone for the days out and back (a day a jump each way), it falls in with the captain again at their next landing after that, bringing their share of the job's pay.

| Field | Type | | What it is |
|---|---|---|---|
| `share` | number | optional | The captain's share of what the job pays: their profit, after the escort's fuel and expenses (a hired pilot draws no wage while away). |
| `standing` | number | optional | The standing with the port's government an escort needs to be sent on its job. |

### Gunnery

How well ships shoot, and what turns shots and homing weapons aside. Bolts and beams stop at the first ship or rock they meet, whoever's it is, except their own side's.

| Field | Type | | What it is |
|---|---|---|---|
| `assist` | number | optional | The player's fixed guns fire at a ship's lead (where it will be when the shot gets there) whenever the ship or its lead is within this many degrees of the nose: their target, else the ship fighting them nearest the nose. The guns swivel at most twice this off the nose. 0: always straight ahead. |
| `margin` | number | optional | The player's bolts and beams hit a ship they pass this share of its size further out than its hull reaches (0.3: within 1.3 times its size). |
| `reach` | number | optional | However small a ship is, the player's bolts and beams hit it within this many units of its centre, targeted or not (20: as easy to hit as a hull 35 long, about 40 pixels across at the widest view on a 1080p screen). 0: only `margin`. |
| `aim_patrol` | number | optional | How far off the other ships aim, in degrees, by role: patrols and warships, raiders, and traders (about two shots in three land within this of where they meant). The error wanders as they fly, so misses come in runs. The player's turrets aim true. |
| `aim_pirate` | number | optional |  |
| `aim_trader` | number | optional |  |
| `jam_most` | number | optional | The most of the homing weapons fired at one ship its jammers can turn aside, all together (an outfit's `jammer`). |
| `muddle` | number | optional | A homing weapon flying among rocks or junk loses its target now and then: this likely, each second, for each piece within `muddle_reach` of it. Then it flies on wild, often into a rock. |
| `muddle_reach` | number | optional |  |

### Raiders

How raiders (`role = "pirate"` traffic) measure up against the pilot. A pilot's experience is their kills, from none to `seasoned`; `share` and `matched` each run from their first number, for a pilot with no kills, to their second, for a seasoned one. A system's own weights still say where raiders come: a system that names none never has any.

| Field | Type | | What it is |
|---|---|---|---|
| `seasoned` | whole number | optional | Kills that make a pilot seasoned: from then on raiders come as often, and as strong, as they ever will. |
| `share` | [2 numbers] | optional | How often raiders come, as a share of the weight a system's traffic gives them. |
| `matched` | [2 numbers] | optional | How strong the raiders in a system may be, all together, against the pilot's own side (their ship, escorts and fighters), where 1 is an even fight. Strength is what a ship can take (shields and hull) times what its weapons deal a second. A raider that would tip the raiders here past this doesn't come; a pack comes with fewer escorts, or not at all. Flying a bigger ship brings bigger raiders. |
| `grace` | number | optional | Seconds raiders leave a pilot alone after the pilot's ship gets going again from being disabled, unless the pilot fires on one of them first. |

### Chase

A record: `[chase.<id>]`.

A chase through hyperspace: now and then, as the player jumps, ships out to get them follow the ship into the jump. The jump becomes a fight among the streaking stars, seen from behind the ship: the player slides side to side and drops forward and back to keep out of the chasers' line of fire (they can only shoot ahead), and fires back. It's meant to be won: the chasers shoot badly (`aim`), and a ship that only dodges comes through. It ends with the drop out of hyperspace at the jump's end, after `time`, or sooner if every chaser is downed (each counts as a kill). A ship knocked out in the jump drops out disabled, and the chasers rob it (`rob`) and leave it be. Each jump that a chase's `when` allows, it happens by `chance` (the first, in id order, whose chance comes up). Only plain jumps along a lane are chased: a drive's isn't. Scripted runs never roll for one.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Who's chasing, as the player is told ("Raiders"). |
| `chance` | number | **required** | The chance, each jump, that it happens, 0 to 1: 0.002 is about one jump in five hundred. |
| `when` | condition | optional | It happens only while this holds (a condition): a name to be chased for, say `kills >= 10`. Absent: any pilot, even a new one. |
| `hulls` | table: name → number | optional | The hulls that chase (ship ids, with weights), flying for `faction`. Absent: the raiders of the system being left, from its traffic (its pirate populations and fleets, by their weights); a system with none sends nobody. |
| `faction` | text | optional | The faction `hulls` fly for (absent: none). Downing one counts against it. |
| `matched` | number | optional | How strong the chasers are, all together, against the player's ship (not their escorts, who don't fly the jump with them), where 1 is an even fight; strength is as raiders are matched (`rules.raiders`). Ships are added while they fit; if none does, the weakest one comes alone. Absent: as raiders come to this pilot (`rules.raiders.matched`, by their kills). |
| `most` | whole number | default 4 | The most ships that chase. |
| `aim` | number | default 0.2 | How well the chasers shoot, 0 to 1. At 1 every shot is aimed true and led on a ship that's moving; lower, more go wide, and moving ships are led less. At the default 0.2 most shots miss, and a ship that keeps moving is hardly touched. |
| `time` | [2 numbers] | default [60.0, 120.0] | How long the jump lasts, in seconds, `[weakest, strongest]`: where it falls between is the chasers' strength against the player's ship (an even fight or more is the longest). |
| `music` | text | optional | Music for the chase (a music id): it starts as they follow the ship in, goes round its `repeat` for as long as the chase lasts, and fades out as the ship drops out. |
| `said` | text | optional | What the ship's computer says as they follow the ship into the jump. Absent: "<name> have followed you into the jump!" |
| `rob` | [2 numbers] | default [0.5, 0.1] | What chasers take from a ship they knock out: shares of its cargo and its credits. |

### Pursuit

A record: `[pursuit.<id>]`.

Following a ship into its jump. The chase the other way round: a ship the player was fighting jumps out, and while its trail is fresh (`window`) the player can follow it, with J while it's still targeted or with P for the freshest trail, for a jump's fuel. In the lane the quarry tries to slip out of the player's sights, dodging across, ahead and back (`dodge`), and some of its escorts or pack turn and fight (`pack`), as chasers do. The player has until the quarry drops out (`time`) to get it in their guns. Disabled, it drops out with the player in the system it was bound for, to be boarded or taken; destroyed, the kill counts; got away, the player drops out behind it there, and it runs on. The first pursuit, in id order, whose `when`, `roles` and `governments` allow the ship is the one used; with none, its trail can't be followed. A hull's `no_follow` refuses every pursuit, and so do residents (they know their lanes too well).

| Field | Type | | What it is |
|---|---|---|---|
| `when` | condition | optional | It applies only while this holds (a condition on the pilot). Absent: always. |
| `roles` | list of [Role](#role) | optional | The roles a ship may have to be followed (`trader`, `patrol`, `pirate`). Absent: any. |
| `governments` | list of text | optional | The governments a ship may fly for to be followed (faction ids; `independent` for a ship with none). Absent: any. |
| `fought` | true or false | default true | Only a ship the player (or their escorts) has been fighting: one with a grudge against the player. Off: any ship that jumps out. |
| `window` | number | default 5.0 | Seconds the player has to follow a ship once it's gone: a countdown on screen with the key. |
| `reach` | number | default 1500.0 | How near the player must be to where the ship began its jump to follow it (and they must be past the system's jump limit, with a jump's fuel). |
| `dodge` | number | default 0.5 | How well the quarry slips the player's sights, 0 to 1: how quickly it sees a gun lined up on it and jinks away, and how far. |
| `pack` | number | default 0.6 | The share of its escorts and pack (ships following the same leader that jumped out with it, or were escorting it) that follow it into the jump and turn to fight, 0 to 1. |
| `most` | whole number | default 3 | The most of them that do. |
| `aim` | number | default 0.2 | How well the quarry's turrets and its pack shoot, 0 to 1 (as a chase's `aim`). |
| `time` | [2 numbers] | default [35.0, 70.0] | Seconds until the quarry drops out, `[weakest, strongest]`: where it falls between is the quarry's strength against the player's ship (an even fight or more is the longest). |
| `music` | text | optional | Music for the pursuit (a music id), as a chase's. |
| `said` | text | optional | What the ship's computer says as the player follows it in. `{ship}` is the quarry's name. Absent: "Following the {ship} into the jump!" |
| `rob` | [2 numbers] | optional | What its pack takes if they knock the player's ship out: shares of its cargo and credits (as a chase's `rob`). Absent: nothing; they leave it drifting. |

### View

The camera and the depth layers. Depths follow the data convention: negative is toward the viewer (the foreground), positive is behind the flight plane. A scenario sets the sense of scale here: a near camera makes ships big and space small, a far one the reverse.

| Field | Type | | What it is |
|---|---|---|---|
| `camera_distance` | number | optional | Distance from the camera to the flight plane. |
| `camera_tilt` | number | default 24.0 | Degrees the camera leans back from looking straight down on the plane. |
| `fov` | number | default 42.0 | Vertical field of view, degrees. |
| `foreground` | [2 numbers] | default [-210.0, -25.0] | The foreground layer, where dust and gas drift past in front of the ships: [near, far]. |
| `background` | [2 numbers] | default [40.0, 1900.0] | The deep-dust layer behind the plane: [near, far]. |
| `layers` | table: name → number | default [("fighter".to_string(), 16.0), ("ship".to_string(), 0.0), ("capital".to_string(), -34.0)].into_iter().collect() | The ship layers: name → depth. Each hull flies in one (its `layer`); capital ships ride nearer the viewer than freighters, fighters a little farther off. |
| `approach_fill` | number | default 0.62 | Coming in to land, the view closes in on the world until it fills this much of the screen's height (its diameter), so small worlds grow and giant ones draw back. 0: off. |
| `world_radius` | number | default 400.0 | The true radius every world shares. A world that should look smaller than this sits farther back, so it drifts by more slowly as you fly (parallax) and its landing dive is longer. Worlds that look very big are made bigger instead, to stay behind the plane. |
| `station_radius` | number | default 120.0 | The true radius every station shares, as `world_radius` is for worlds: smaller, so a station sits nearer the plane than a world that looks as big, and drifts by faster. |
| `light_lean` | number | default 0.15 | Light falls on each world from its star's side, leaning this much toward the viewer (0: lit from the side, half dark; 1: mostly full; negative: crescents). |

### Start

| Field | Type | | What it is |
|---|---|---|---|
| `system` | text | **required** | The system it's in (a system id). |
| `position` | [2 numbers] | optional | Start in flight at this position on the plane (if not landed). |
| `landed_at` | text | optional | Start landed here instead. |
| `ship` | text | **required** |  |
| `ship_name` | text | **required** |  |
| `credits` | whole number | **required** |  |
| `fuel` | whole number | optional | Fuel at the start; full if absent. |
| `cargo` | table: name → whole number | optional |  |
| `outfits` | table: name → whole number | optional | Outfits fitted at the start (outfit id → how many). Absent: the hull's own. |
| `day` | whole number | optional |  |
| `flags` | list of text | optional | Story flags set at the start. |
| `opening` | text | optional | What the captain is told as the game begins: the first line of their story. |
| `pilot` | text | optional | A name for the captain, offered when the player starts (they can change it). |
| `backstory` | text | optional | The captain's story so far, shown as the player names them: who they are and how they came by the ship. Paragraphs are separated by a blank line. `{pilot}` and `{ship}` are filled in with the names the player gives; for a ship with a `past`, `{old_name}`, `{years}` and `{old_captain}` with its past. |
| `wear` | number | optional | How worn the ship is, from 0 (as good as new) to 1 (worn right out): scorch marks, dents, mismatched panels and, past two thirds, a running light on the blink. A worn hull holds a little less (the scenario's `rules.wear_hull`). A repair yard restores it, for a price. |
| `past` | [ShipPast](#shippast) | optional | The ship is second-hand, and this is where it has been. An old captain may hail it. |
| `routes` | table: name → text | optional | Where missions go from this start, by mission id: a world for each (`{ first_delivery = "oriel" }`). A mission named here goes there instead of where its own `to` and `jumps` would send it. The tutorial's delivery uses this, so each start's first jump is its own. |
| `missions` | list of text | optional | This start's own first missions, already under way as the game begins: a people's own story, running alongside the tutorial. (Missions that should come after it can be offered as any other, with a `when` such as `"species.kethra and done.first_delivery >= 1"`.) |
| `charted` | list of text | optional | Systems already on the captain's star map at the start, as if they'd been there, besides the one they start in. The map names a system and shows its lanes once the captain has been there or has it listed here (or while a job of theirs ends there); a system one lane from one of those is a grey dot, and anything farther off isn't on the map. A route can only be planned along lanes the map shows. Leave it empty to make the player find their way; list every system for a map that's all known from the start. |

### ShipPast

Where a second-hand ship has been: what its first owner called it, how long ago they gave it up, and who they were. Whatever is left out is made up, the same way every time for the same start.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | optional | The name its first owner gave it. Absent: made up from `names`. |
| `names` | text | optional | Which list of ship names to make the old name up from (a `names` id); "ships" if absent. |
| `years` | whole number | optional | How many years ago the first owner had it (15 if absent). |
| `captain` | text | optional | The first owner's name. Absent: made up from the bar's crowds (a crowd of `people`, if there is one). |
| `people` | text | optional | Who the first owner was (a species id), for their face when they hail. Absent: the people of the crowd their made-up name came from, or for a name given here, the ship's builders. |

### MissionKind

One of:

- `cargo`: Carry cargo to a port.
- `passengers`: Carry passengers to a port (they need berths).
- `bounty`: Find a ship in a system and destroy it (or disable it, with `target.disable`).
- `escort`: See a ship (`escort`) safely to a port: it follows the player, jumps and lands with them, and the job fails if it's destroyed or left behind. Raiders may lie in wait (`ambush`).
- `shakedown`: Shake a port down (`to`, a port with a `dominion`): demand tribute there (Y) and it sends up one wave of its defenders; beat them, demand again, and it pays (`pay`) and the job's done. The port isn't taken, and it doesn't have to fear the player first.
- `guard`: Guard a ship (`guard`) where it waits in another system (`to`, systems, or `jumps` away): raiders come for it in waves once the player is there. Done, and paid on the spot, when the last wave is beaten; failed if it's destroyed, or if the player leaves it once the fighting has started.
- `task`: Done the moment its `goal` holds (a condition: a flag a switch sets, kills, anything), and paid on the spot. Its `to` (bodies or systems) is only where the map points.

### Offered

One of:

- `board` (the default): Posted on the mission computer.
- `bar`: Offered by someone in a bar (its `giver`).
- `hail`: Offered only by a captain who hails the player (a hail's `offer`).

### Mission

A record: `[mission.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Its title in lists. |
| `kind` | [MissionKind](#missionkind) | **required** |  |
| `offered` | [Offered](#offered) | optional |  |
| `giver` | text | optional | Who offers it in the bar (a person id). |
| `when` | condition | optional | When it may be offered. |
| `chance` | number | default 1.0 | How likely it is to be offered at a port where it may be, each landing. |
| `governments` | list of text | optional | Offered only at the ports of these governments (empty: anywhere). |
| `at` | list of text | optional | Offered only at these bodies (empty: anywhere). |
| `once` | true or false | optional | Never offered again once done. |
| `contract` | true or false | optional | Whether one of the player's escorts may be sent to run it for them, for a share of its pay (`rules.contracts`; a mission computer marks at most one job on its board so). Only cargo and passenger runs can be. Absent: those posted on the mission computer that aren't `once`. |
| `offer` | text | **required** | The texts. They can use {cargo}, {tons}, {passengers}, {dest}, {dest_system}, {system}, {pay}, {days}, {deadline}, {target}, {escort}, {here}, and `{key:<act>}`: the key or controller button the player has for an act, as they have it set (`press {key:land}` reads "press L"; the acts are listed under *Keys in words* in the guide). |
| `accept` | text | optional |  |
| `done` | text | **required** |  |
| `fail` | text | optional |  |
| `cargo` | list of text | optional | Commodities the cargo may be (empty: any). |
| `cargo_name` | text | optional | A cargo of its own instead of a commodity ("sealed lamp cases"). |
| `tons` | [2 whole numbers] | optional | Tons, at least and at most. |
| `passengers` | [2 whole numbers] | optional |  |
| `to` | list of text | optional | Where it goes: bodies (cargo, passengers) or systems (bounty). Empty: any port, or any system, `jumps` away. |
| `jumps` | [2 whole numbers] | default [1, 2] | How many jumps away the destination is, at least and at most. |
| `crosses_galaxies` | true or false | optional | It may lead into another galaxy, through a wormhole (the crossing counts as one jump). Off, a job stays in the galaxy it's offered in, wherever `to` or `jumps` would send it: nobody is sent through a wormhole by an everyday job. For story missions. |
| `deadline` | [Deadline](#deadline) | optional | Days allowed. Absent: no hurry. |
| `pay` | [Pay](#pay) | optional |  |
| `target` | [BountyTarget](#bountytarget) | optional | The ship to hunt (bounty). |
| `escort` | [EscortShip](#escortship) | optional | The ship to see safely there (escort). |
| `ambush` | [Ambush](#ambush) | optional | Raiders who come for the ship you're escorting, on the way. |
| `guard` | [GuardShip](#guardship) | optional | The ship to guard, and who comes for it (guard). |
| `goal` | condition | optional | What has to hold for the job to be done (task): a condition, checked as the game goes. |
| `on_accept` | [Effects](#effects) | optional | What happens when the player takes it on (a hail of advice, a flag). |
| `on_done` | [Effects](#effects) | optional |  |
| `on_fail` | [Effects](#effects) | optional | Also what happens when the player gives it up. |

### Deadline

| Field | Type | | What it is |
|---|---|---|---|
| `per_jump` | whole number | default 2 | Days for each jump to the destination... |
| `extra` | whole number | default 1 | ...and this many over. |

### Pay

What a mission pays: all of these added up, rounded to 50.

| Field | Type | | What it is |
|---|---|---|---|
| `base` | whole number | optional |  |
| `per_jump` | whole number | optional |  |
| `per_ton` | whole number | optional |  |
| `per_passenger` | whole number | optional |  |

### BountyTarget

| Field | Type | | What it is |
|---|---|---|---|
| `hull` | text | **required** |  |
| `faction` | text | optional | The faction it belongs to (a faction id). |
| `names` | list of text | optional | One is picked as the ship's name. |
| `disable` | true or false | optional | Done when it's disabled, not destroyed. |
| `flee_at` | number | optional | It runs for it once its hull is down to this share (0 to 1). 0, the default: it waits for you and fights it out, never running (raiders in the traffic run at 0.45, and fly faster than most starting ships). |
| `wing` | list of text | optional | Its wing: ships that fly escort with it (hull ids), for the same faction. The job is done once the quarry itself is down; the wing fights on. |
| `role` | [Role](#role) | optional | What it's out here doing (absent: raiding, `pirate`). A `trader` to plunder goes about its business and runs from a fight. |
| `board` | true or false | optional | Done when the player boards it and plunders its hold (disable it first), not when it's downed: a raider's job. |

### EscortShip

The ship an escort mission sees safely to its port.

| Field | Type | | What it is |
|---|---|---|---|
| `hulls` | list of text | **required** | Its hull: one of these, picked when the job is offered. |
| `faction` | text | optional | Who it flies for (a faction). Absent: the government of the port that offers the job. |
| `names` | list of text | optional | One is picked as the ship's name. Absent: the ship names the game gives. |

### GuardShip

The ship a guard mission protects, where it waits, and the raiders who come for it in waves.

| Field | Type | | What it is |
|---|---|---|---|
| `hulls` | list of text | **required** | Its hull: one of these, picked when the job is offered. |
| `faction` | text | optional | Who it flies for (a faction). Absent: the government of the port that offers the job. |
| `names` | list of text | optional | One is picked as the ship's name. Absent: the ship names the game gives. |
| `near` | list of text | optional | The world or station it waits by, in the job's system (a body id): one of these, the first that's in the system. Absent: the system's first port, else its centre. |
| `fleet` | text | optional | The raiders of each wave: a fleet (`fleet` id), or these hulls. |
| `raiders` | list of text | optional |  |
| `against` | text | optional | Who the raiders fly for, with `raiders` (a fleet has its own). Absent: `unlit`, if there's such a faction. |
| `waves` | whole number | default 3 | How many waves (1 to 8). |
| `grow` | whole number | optional | Each wave after the first brings this many more of `raiders` (taken round the list). |
| `pause` | number | default 12.0 | Seconds from the player's coming into the system to the first wave, and between a wave beaten and the next (4 to 60). |
| `waiting` | text | optional | What the player is told as they come into the system (`{ward}`: the ship's name; `{near}`: where it waits). |
| `text` | text | optional | What the player is told as each wave comes (`{ward}`, `{wave}`, `{waves}`). |

### Ambush

Raiders who come for an escorted ship.

| Field | Type | | What it is |
|---|---|---|---|
| `fleet` | text | optional | A fleet (`fleet` id), or these hulls. |
| `hulls` | list of text | optional |  |
| `faction` | text | optional | Who they fly for, with `hulls` (a fleet has its own). |
| `chance` | number | default 0.4 | The chance they're waiting in each system you bring the ship into, the last included. |
| `most` | whole number | default 1 | At most this many ambushes on one job. |
| `text` | text | optional | What the player is told as they come. |

### Effects

What happens when a mission is done (or failed).

| Field | Type | | What it is |
|---|---|---|---|
| `standing` | table: name → number | optional | Standing changes, by faction (half as much with its allies). |
| `join` | text | optional | Joins a faction for good (a faction id): a government or a company the player swears to. Every faction at war with it becomes the player's enemy for good: their standing with each falls to the scenario's `rules.sworn_enemy` and can never rise above it, and nobody offers the player work that takes those factions' side (`side_with`), nor their storylines (a storyline's `faction`). A faction at war with one they've joined already can't be joined. |
| `record` | table: name → number | optional | Changes to the player's criminal record, by government: added (a crime pinned on them) or taken off (negative: a record cleared; it never goes below nothing). |
| `notoriety` | table: name → number | optional | Changes to the player's notoriety with factions (`notoriety.<faction>`): how well known a raider they are among them. |
| `side_with` | table: name → number | optional | Taking a government's side, by faction: standing with it changes by so much (its allies by half, as `standing`), and with each faction at war with it (where either names the other in `enemies`) the other way, by the scenario's `rules.side_share` of it. Work for the League and the Directorate likes you less. |
| `ports` | table: name → number | optional | How single ports feel about the player, by body: a port remembers what you did to it or for it, apart from its government. At -10 or below it won't let you land. It fades a quarter of a point a day. |
| `set` | list of text | optional | Flags to set and to clear. |
| `clear` | list of text | optional |  |
| `news` | text | optional | A line for the holo news. |
| `codes` | list of text | optional | ID codes the player is given, and ones taken back (code ids). |
| `revoke` | list of text | optional |  |
| `hail` | text | optional | A hail to send the player (a `hail` id): it comes in once they're next flying. |
| `credits` | whole number | optional | Credits paid to the player, on top of any pay (negative: taken from them, never past what they have). |
| `jam` | [Jam](#jam) | optional | Jams the player's radar for a while: it's covered over, and shows nothing until it clears. |
| `chart` | list of text | optional | Systems put on the player's star map, named, with their lanes, as if they'd been told the way (system ids). A `hidden` system shows only once it's charted. |
| `chart_within` | whole number | optional | Charts every system within this many jumps of the one the player is in (1 to 20), as `chart` does: counted along lanes, as jobs count them, so never through a wormhole into another galaxy, and never to (or through) a `hidden` system nobody has charted. A star map bought at a port is this (`outfit.on_buy`). |
| `story` | list of text | optional | Storylines that begin (`storyline` ids): their first arc's missions may be offered. |
| `missions` | list of text | optional | Missions taken on there and then, as if offered and accepted (mission ids): filled in from where the player is. |
| `ship` | [GivenShip](#givenship) | optional | A ship given to the player: they fly it from now on, and the one they flew is left behind (after an arrest, it's in the impound). |
| `redeem` | true or false | optional | Pays off the impound on every ship of the player's held at a port: they can fly it out again for nothing. |
| `arrest` | text | optional | Arrests the player (an `arrest` id): at the port they're landed at, or, in flight, towed in to the nearest port in the system that has one. |
| `scene` | text | optional | A cutscene played over what's on the screen (a `scene` id). |
| `outfits` | table: name → whole number | optional | Outfits given to the player (outfit ids → how many; negative: taken away), fitted to the ship they fly. A job whose `on_accept` gives outfits the ship hasn't the room for can't be taken on until it has. |

### GivenShip

A ship given to the player (`effects.ship`), second-hand as often as not.

| Field | Type | | What it is |
|---|---|---|---|
| `hull` | text | optional | The hull (a ship id). Absent: the one the player's people start in. |
| `name` | text | optional | Its name. Absent: made up from `names`. |
| `names` | text | optional | Which list of ship names to make its name up from (a `names` id); "ships" if absent. |
| `wear` | number | optional | How worn it is, from 0 (as good as new) to 1 (worn right out). |
| `hull_left` | number | optional | What's left of its hull, as a share of full (absent: whole). |
| `past` | [ShipPast](#shippast) | optional | Where it has been, if it's second-hand: whatever's left out is made up. |
| `outfits` | table: name → whole number | optional | Outfits fitted (outfit id → how many). Absent: the hull's own. |
| `fuel` | whole number | optional | Fuel in the tank. Absent: full. |

### Jam

A jammed radar (`effects.jam`).

| Field | Type | | What it is |
|---|---|---|---|
| `secs` | number | default 60.0 | Seconds until it clears (1 to 600). |
| `look` | [JamLook](#jamlook) | optional | What covers it: "static", snow and noise (the default). |
| `colour` | [3 numbers] | optional | Its colour, linear RGB, 0 to 1 (absent: grey). |
| `said` | text | optional | What the player is told as it's jammed (absent: "Your radar is jammed!"). |
| `cleared` | text | optional | What the player is told as it clears (absent: "Your radar is clear again."). |

### JamLook

What covers a jammed radar.

One of:

- `static` (the default): Snow and noise.

### Person

A record: `[person.<id>]`.

Someone who turns up in bars: a mission giver, later crew.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `about` | text | optional | Shown under the name ("Kethra pilot"). |
| `look` | [3 numbers] | default [0.5, 0.6, 0.55] | The colour of the comm screen behind their face. |
| `people` | text | optional | Who they are (a species id), for the face drawn beside them. Absent: human (in a total conversion with no humans, its first species). |
| `at` | list of text | optional | The bars they're found in (body ids; empty: any). |
| `governments` | list of text | optional | Found only in the bars of these governments' ports (faction ids; empty: anywhere `at` allows): a government's officer, found wherever it runs the port. |
| `when` | condition | optional | They're about only while this holds. |
| `chance` | number | default 1.0 | The chance they're in on a given visit, 0 to 1. |
| `spread` | number | default 1.0 | The share of the bars `at` and `governments` allow that they're ever found in, 0 to 1 (which ones is decided by their id and the port's, so it's always the same ones): an officer found in some of a government's bars, not all. |
| `line` | text | **required** | What they say when you sit down with them. |
| `hire` | [Hire](#hire) | optional | They fly for hire, with their own ship: hired, they fly with you as your escort. |

### Hire

A pilot who flies for hire with their own ship (a bar person's `hire`, or a crowd's, for anonymous pilots). Hired, they fly with the captain as an escort: they keep station, fight for them and go where they go, for a fee up front and a wage each day; a pilot who isn't paid leaves.

| Field | Type | | What it is |
|---|---|---|---|
| `ship` | text | optional | The hull they fly (a ship id). A crowd's pilots can fly any of `ships` instead. |
| `ships` | table: name → number | optional | Hulls a crowd's pilot flies, by weight (one is picked for each). |
| `ship_name` | text | optional | Their ship's name. Absent: one made up from the `ships` names list. |
| `outfits` | table: name → whole number | optional | The outfits on it (outfit id → how many). Absent: the hull's own. |
| `fee` | whole number | optional | Credits paid as they're hired. Absent: the scenario's `rules.hire_fee` share of the hull's price. |
| `wage` | whole number | optional | Credits a day. Absent: the scenario's `rules.hire_wage` share of the hull's price. |
| `chance` | number | default 0.3 | For a crowd: the chance that one of them in the bar flies for hire, 0 to 1. |
| `pitch` | text | optional | What they say about flying for you, shown beside the offer. |
| `joins` | text | optional | What they say as they join. |
| `wing` | list of text | optional | Their wing: more ships that come with them (hull ids, one ship each), each an escort of the player's, flown by their own crew. The `fee` and `wage` are for the whole wing, and the wing must fit in the escorts the captain may lead (`rules.escorts`). A mercenary company hires out this way. |

### Rumour

A record: `[rumour.<id>]`.

One line of talk going round the bars.

| Field | Type | | What it is |
|---|---|---|---|
| `text` | text | **required** |  |
| `at` | list of text | optional | The bars it's heard in (body ids; empty: any). |
| `when` | condition | optional |  |
| `weight` | number | default 1.0 | How likely it is to be one of the two heard, against the others (1 each by default). |
| `effects` | [Effects](#effects) | optional | What hearing it does (anything a mission's effects can): chart a system, set a flag. |

### ArrivalEvent

A record: `[arrival.<id>]`.

Something that happens as the player lands at a port: a parade, a storm, an inspection. It shows in the arrival report, and can keep the player on the ground until they've been to one part of the port.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Its heading in the arrival report. |
| `text` | text | **required** | What the player reads. Blanks: `{here}` (the port), `{pilot}`, `{ship}`. |
| `at` | list of text | optional | The ports it happens at (body ids); empty: any port. |
| `governments` | list of text | optional | Only at ports these factions govern; empty: any. |
| `when` | condition | optional | Only while this holds (a condition). |
| `chance` | number | default 1.0 | The chance it happens on a landing where it could, 0 to 1. At most one happens a landing. |
| `once` | true or false | optional | It happens once a game at most. |
| `hold` | [Service](#service) | optional | The player can't take off until they've opened this part of the port: "bar", "exchange", "missions", "outfitter", "spray_shop" or "repair". Only at ports that have it. |
| `hold_text` | text | optional | Shown by the take-off button while the player is held. |
| `release_text` | text | optional | Said when the hold lifts. |
| `effects` | [Effects](#effects) | optional | What it changes when it happens. |

### News

A record: `[news.<id>]`.

A holo news headline, shown while its condition holds.

| Field | Type | | What it is |
|---|---|---|---|
| `text` | text | **required** |  |
| `when` | condition | optional |  |

### Crowd

A record: `[crowd.<id>]`.

The ordinary people in bars: names and talk to make them up from.

| Field | Type | | What it is |
|---|---|---|---|
| `about` | list of text | **required** | Shown under each one's name ("human dock hand"). |
| `look` | [3 numbers] | default [0.5, 0.6, 0.55] |  |
| `people` | text | optional | Who they are (a species id), for their faces. Absent: human (in a total conversion with no humans, its first species). |
| `first` | list of text | **required** |  |
| `last` | list of text | optional |  |
| `lines` | list of text | **required** |  |
| `weight` | number | default 1.0 | How often they turn up, against the other crowds. |
| `hire` | [Hire](#hire) | optional | Some of them fly for hire (its `chance` says how many), with ships drawn from its `ships`. |
| `galaxies` | list of text | optional | The galaxies whose bars they drink in (galaxy ids). Empty: every galaxy's. A people far from home stays where it lives. |

### Species

A record: `[species.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | One of them ("Human", "Ossuin"). |
| `plural` | text | **required** | Several of them ("Humans", "the Ossuin"). |
| `about` | text | optional | A few lines about them, shown when the player picks. |
| `knack` | text | optional | What a captain of this people is good at, in a few words ("trade and repair"). |
| `look` | [3 numbers] | default [0.5, 0.6, 0.55] | The colour of their portrait discs and their card when the player picks. |
| `government` | text | optional | Their own government, if they have one (a faction id). |
| `standing` | table: name → number | optional | How a captain of this people starts with each government: added to the faction's own starting standing. |
| `order` | whole number | optional | Where they come in the list when the player picks (lowest first; then by id). |
| `drawn_as` | text | optional | Which of the game's own ways of drawing a people this one is drawn in: its captains' faces, and the ships and stations it builds (a hull whose `look.style` names this species, a station it built). One of "human", "ossuin", "kethra", "vey", "orrun", "aumari", "aura". Absent: the species' own id, if it's one of those; else human. For a total conversion's own peoples, which the game has never seen. |

### Theme

A record: `[theme.<id>]`.

The interface's colours. The built-in look is dark green glass; a theme turns every green in it (the glass, its edges, the highlights, the text's tint) to its own colour, keeping how light or dark each part is. Colours that mean something (hostile red, the hull and energy bars, paints, a people's colours) stay as they are.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `color` | [3 numbers] | **required** | The theme's colour (linear RGB), as bright as the interface's highlights. |
| `order` | whole number | optional | Where it comes in the list the player picks from (lowest first; then by id). |

### Music

A record: `[music.<id>]`.

A piece of music: a sound file and the part of it to play. The record `title` plays over the loading screen and the title card, once. A plug-in can change the record (another file, other times) or put its own file at the same path, which beats the built-in one.

| Field | Type | | What it is |
|---|---|---|---|
| `file` | text | **required** | The sound file, by its path from a data set's root (`sounds/music/covert.mp3`): MP3, Ogg Vorbis or WAV. |
| `start` | number | optional | Where to start, in seconds into the file. |
| `end` | number | optional | Where to stop, in seconds into the file (none: the file's end). |
| `fade_in` | number | optional | Seconds to rise from silence at the start (0: straight in, which suits a cut on a beat). |
| `fade_out` | number | optional | Seconds to fade to silence before the end. |
| `volume` | number | default 1.0 | How loud, as a fraction of the file's own level, to even out pieces from different sources. |
| `repeat` | [2 numbers] | optional | A part to go round, `[from, to]` in seconds into the file: the music comes in at `start`, plays to `to`, goes back to `from`, and round again. The title music goes round while the title card and the main menu are up, and plays on to its `end` once the player starts flying; a chase's goes round until the chase is over, and fades out. Leave it out to play once. To hide the jump, make the part a whole number of bars and put both ends just before a beat, where the sound is alike. |

### Sound

A record: `[sound.<id>]`.

A sound: an effect played once (a weapon firing, an explosion) or an ambience looped (a system's, a world's, a storm's), whichever names it. Heard from where it happens: fainter and to one side when it's off to one side. The game plays two by their ids: `land`, as the ship comes down to a world, and `take_off`, as it leaves.

| Field | Type | | What it is |
|---|---|---|---|
| `file` | text | **required** | The sound file, by its path from a data set's root (`sounds/effects/bolt.wav`): WAV, Ogg Vorbis or MP3. An ambience should loop without a seam: its end runs into its start. |
| `volume` | number | default 1.0 | How loud, as a fraction of the file's own level. |
| `vary` | number | optional | How much an effect's pitch varies from one play to the next (0.05: up to 5% higher or lower), so a gun firing over and over doesn't sound like a recording. |

### Names

A record: `[names.<id>]`.

Words to make up ship names from: one from `first` and one from `second` ("Brass" and "Covenant"), or now and then one of `whole` as it stands.

| Field | Type | | What it is |
|---|---|---|---|
| `first` | list of text | optional | First words: "Brass", "Quiet", "Lantern". |
| `second` | list of text | optional | Second words: "Covenant", "Ledger", "Psalm". |
| `whole` | list of text | optional | Names that stand alone, used now and then instead of a pair: "Second Thoughts". |

### HailOn

When a hail comes in by itself.

One of:

- `sent` (the default): Only when something sends it: a mission's or an arrival event's `effects.hail`.
- `arrive`: As the player drops into a system from hyperspace.
- `takeoff`: As the player takes off from a port.
- `start`: As the game begins (a ship's hail waits until the player is flying).
- `land`: As the player lands at a port. Only for hails without a ship (`alongside = false`), which show over the port.
- `emp`: As a flare star's pulse knocks the player's ship out: rescuers coming to help, or to sell. It comes while the ship is dark, when only the radio works.

### Hail

A record: `[hail.<id>]`.

A message from another ship's captain, shown in flight with who sent it and from what ship. The ship comes alongside as it hails and keeps station while the captain talks, then goes on its way. A hail comes in by itself at its moment (`on`), when its conditions hold and its chance comes up, a few seconds later (`delay`); or when a mission or an arrival event sends it (`effects.hail`).

| Field | Type | | What it is |
|---|---|---|---|
| `text` | text | **required** | What the captain says. Blanks: `{pilot}`, `{ship}` (the player's ship), `{here}` (the system), `{captain}` and `{their_ship}` (who hails, and their ship's name); for a hail with `past`, `{old_name}`, `{years}` (in words) and `{old_captain}`. `{key:<act>}` names the key or button the player has for an act (`press {key:map}` reads "press M"). |
| `on` | [HailOn](#hailon) | optional | When it comes in by itself: "arrive", "takeoff", or (the default) "sent", only when something sends it. |
| `systems` | list of text | optional | Only in these systems; empty: anywhere. |
| `at` | list of text | optional | Only while the player is landed at one of these ports (body ids), as for `on = "land"`; empty: anywhere. |
| `from` | text | optional | A resident's own ship makes this hail (a resident id): it comes only while that ship is here, flies over to the player and calls once it's alongside, its name and captain the resident's unless the hail gives others. Afterwards it goes back to its round. |
| `when` | condition | optional | Only while this holds (a condition). |
| `chance` | number | default 1.0 | The chance it comes at a moment where it could, 0 to 1. At most one comes a moment. |
| `once` | true or false | optional | It comes once a game at most. |
| `past` | true or false | optional | Only to a ship that is second-hand (has a `past`); its blanks can then name that past. |
| `delay` | number | default 6.0 | Seconds after its moment before it comes in. |
| `captain` | text | optional | Who hails (blanks allowed: `"{old_captain}"`). Absent: someone made up from `crowd`. |
| `crowd` | text | optional | The bar crowd a made-up captain is one of (a `crowd` id); absent: a crowd of `people`, else of whoever built the hull they fly, else any. |
| `people` | text | optional | Who the captain is (a species id), for their face on the comm. Absent: the people of their `crowd`; for `{old_captain}`, the ship's first owner; for someone who has hailed before, who they were then; else whoever built the hull they fly (any of the peoples a patched hull was pieced from). |
| `title` | text | optional | How they're named before their name on the comm (a rank, a title). Absent: "Captain"; empty: just their name. |
| `ship_name` | text | optional | Their ship's name. Absent: made up from `names`. |
| `names` | text | optional | Which list of ship names to make theirs up from (a `names` id); "ships" if absent. |
| `hull` | text | optional | The hull they fly (a ship id). Absent: one of the system's traders. |
| `government` | text | optional | The faction they fly for. Absent: the trader's, or none. |
| `effects` | [Effects](#effects) | optional | What hearing it changes. |
| `alongside` | true or false | default true | Whether their ship comes alongside. `false`: only their voice, on the comm, which can come while the player is landed too (and then shows over the port). |
| `advice` | true or false | optional | A tip on how to play. Players can turn tips off in Settings; then it never comes. |
| `about` | text | optional | A mission (an id) whose job must be under way for this to come. Its text can then use the job's blanks: `{dest}`, `{dest_system}`, `{cargo}`, `{tons}`, `{pay}`, `{deadline}`. |
| `offer` | text | optional | A job the captain offers (a mission id), shown under what they say with a way to take it or turn it down. It stands until the player answers. Cargo or passengers come across as their ship docks with the player's (in flight), or by hand on the pad (in port). The mission's own `offer` text is the offer; it needs `offered = "hail"` unless it's offered elsewhere too. |
| `full` | text | optional | What the captain says when the player's hold or berths are too full to take the offer: `{tons}` (what it needs), `{free}` (what's free). The offer still stands. |
| `declined` | text | optional | What the captain says when the player turns the offer down. |
| `sells` | text | optional | An outfit the captain will fit there and then (an outfit id), for `sell_price`: their ship docks, their crew fit it, and it's the player's. |
| `sell_price` | whole number | optional | What they ask for `sells`, fitted, in credits. |
| `mend_price` | whole number | optional | What the captain asks to get a ship a flare's pulse has knocked out going again now, instead of waiting for its own computers to reboot. Absent: they don't offer. |
| `done` | text | optional | What the captain says once the work is done. |

### Preset

A record: `[preset.<id>]`.

A starting look the builder (F2) offers on its palette: a star, a sky, a world, a Dyson sphere's shell or a whole new system, picked with a click and then changed as you like. The base game brings a few; a plug-in's presets are offered beside them, and one with the same id replaces the built-in one. Picking one changes the record as a `[patch]` would: `clear` takes fields away first, then `set` is laid over what's left.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `kind` | [PresetKind](#presetkind) | **required** | What it's a look for (see `PresetKind`). |
| `set` | table | optional | The fields it gives, laid over what it's picked for as a patch is (tables merge, anything else is replaced): for a `star`, the system's `star`; a `sky`, the system's `sky`; a `world`, the body itself; a `shell`, the body's `shell`; a `system`, the system itself. |
| `clear` | list of text | optional | Fields it takes away before `set` is laid on, by their paths in the same place (`rings`, `surface.maps`), so nothing of the last look lingers: a world that was ringed loses its rings. |
| `worlds` | list of [PresetWorld](#presetworld) | optional | For a `system`: the worlds made with it, each from a world preset. |
| `order` | whole number | optional | Its place on the palette: lowest first, then by name. |
| `description` | text | optional | A few words about it, shown when the pointer rests on its swatch. |

### PresetKind

What a preset is a look for.

One of:

- `star`: A system's star: its class, colour, size, light and `look`.
- `sky`: A system's sky: its nebula colours, how thick it is, the dust and gas in front of the ships, and the galaxy's band.
- `world`: A planet, moon, gas giant or station: its `kind`, `surface` (with maps, if it brings pictures), rings and the rest of its look. Never its place, name, port or government.
- `shell`: A Dyson sphere's shell (a body of kind `shell`): its colours, lights, power and ruin.
- `system`: A new system whole: its star, sky and jump limit, and the worlds it starts with (`worlds`). The builder's galaxy layout makes new systems from one.

### PresetWorld

A world a `system` preset starts with.

| Field | Type | | What it is |
|---|---|---|---|
| `preset` | text | **required** | The world preset it's made from (a preset id, of kind `world`). |
| `name` | text | optional | Its name. Absent: the system's name and a number (`Corvel II`). |
| `orbit` | [Orbit](#orbit) | **required** |  |
| `size` | number | default 90.0 | How big it looks from the flight plane (see the body's `size`). |

### Arrest

A record: `[arrest.<id>]`.

An arrest: the player is taken into custody at a port and their ship impounded. A port makes one of a captain who demands tribute before it fears them (`dominion.unfeared = "arrest"`), and anything with effects can make one (`effects.arrest`). In flight, the port's patrol comes out and the ship is towed in to land, the captain's hands off the controls; landed, the cell door shuts at once. Then the ship is impounded at that port, with its fittings, where it can be bought back; the hold is seized; jobs carrying cargo, passengers or a ship to escort fail; the captain's escorts leave them; a fine is taken; days go by in the cells. Then the first `release` whose `when` holds lets them out, in another ship.

| Field | Type | | What it is |
|---|---|---|---|
| `said` | text | optional | What the port says as it arrests the captain (a port's own `dominion.arrested` wins). Blanks: `{here}` (the port), `{pilot}`, `{ship}`, `{hull}`. |
| `tow` | list of text | optional | The ships that come out to tow the captain in (ship ids, flying for the port's government). Absent: two of the port's own warships, the lightest it has. |
| `fine` | number | default 0.1 | The share of the captain's credits taken as a fine, 0 to 1. |
| `seize_cargo` | true or false | default true | The hold's trade goods are seized with the ship. `false`: they're unloaded and kept for the captain, as far as the ship they leave in can carry them. |
| `days` | whole number | default 3 | Days in the cells before the captain is let go. |
| `redeem` | number | default 0.5 | What buying the ship back out of the impound costs, as a share of what it's worth (its hull's price and its fittings'). 0: it's never given back. |
| `effects` | [Effects](#effects) | optional | What the arrest changes, as the captain is taken in (standing, flags, the news). |
| `release` | list of [Release](#release) | optional | The ways out, the first whose `when` holds. With none that holds, the captain pays their own way out, in a worn-out ship of the kind their people start in. |

### Release

One way out of the cells after an arrest.

| Field | Type | | What it is |
|---|---|---|---|
| `when` | condition | optional | Only while this holds (a condition). |
| `said` | text | optional | What the captain is told as they're let go. Blanks: `{here}`, `{pilot}`, `{ship}` (the ship they leave in), `{hull}`, `{old_ship}` (the one impounded). |
| `effects` | [Effects](#effects) | optional | What letting them go does: the ship they leave in (`ship`; absent, a worn-out ship of the kind their people start in), a scene, a storyline begun, a job given. |

### Storyline

A record: `[storyline.<id>]`.

A storyline: missions in arcs. Each arc's missions are offered one after another, and each arc opens once the one before it is done. The missions are offered as their own records say (the mission computer, someone in a bar, a captain's hail), but only in their turn: none before the storyline begins, each only once the ones before it in its arc are done, and none again once done. A mission belongs to one storyline at most.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `about` | text | optional | What it's about, for the player's list of storylines. |
| `when` | condition | optional | It begins by itself as soon as this holds. Absent: only when something begins it (`effects.story`), or, if it's `open`, its first job. |
| `open` | true or false | optional | Its first mission is offered before it has begun (where and when that mission's own record says, and while the first arc's `when` holds), and taking that job begins it: a government's service, say, that a captain joins by taking its first job. |
| `faction` | text | optional | The side it serves (a faction id): it closes, offering nothing more, once the player has joined a faction at war with it for good (`effects.join`). |
| `arcs` | list of [StoryArc](#storyarc) | **required** | Its arcs, in order. |
| `on_done` | [Effects](#effects) | optional | What finishing it does. |

### StoryArc

One arc of a storyline: a run of missions, one after another.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `about` | text | optional | What it's about. |
| `missions` | list of text | **required** | Its missions in order (mission ids): each is offered only once those before it are done. |
| `when` | condition | optional | It opens only once this holds too, as well as the arc before it being done. |
| `wait` | whole number | optional | Days after the arc before it is done before this one opens. |
| `on_done` | [Effects](#effects) | optional | What finishing it does. |

### Scene

A record: `[scene.<id>]`.

A short cutscene: shots one after another, each held a few seconds, with words across the bottom and someone's face as they speak. Something's effects play it (`effects.scene`); the game waits while it runs, a key or a click moves it on a shot, and Esc skips the rest.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | optional | Its title, for the builder and the logs. |
| `shots` | list of [Shot](#shot) | **required** |  |

### Shot

One shot of a scene. Its words can use blanks: `{pilot}`, `{ship}` and `{hull}` (the ship the player has now), `{old_ship}` (the last one impounded), `{here}` (the port), `{system}`, `{day}`.

| Field | Type | | What it is |
|---|---|---|---|
| `view` | [ShotView](#shotview) | optional | What's seen: "port" (the port's landing view, as the player sees it landed; in flight, the view as it is), "hangar" (a hangar deck inside the port: the player's ship parked under its lamps, with impounded ships in rows), or "black" (nothing: the words alone). |
| `frame` | [ShotFrame](#shotframe) | optional | Where the camera stands in a hangar: "wide" (from the bay doors, down the whole deck), "walk" (low across the deck, where people walk), or "ship" (close, turning slowly round the player's ship). |
| `secs` | number | optional | Seconds it's held. Absent: long enough to read its words. |
| `caption` | text | optional | Words across the bottom, as a narrator's. |
| `speaker` | [Speaker](#speaker) | optional | Someone speaking, their face on a comm screen beside their words. |
| `dark` | number | optional | How much darker than its own light the view is, 0 to 1. |
| `walkers` | whole number | optional | People on a hangar's deck (at most 6; 0, nobody): the captain, then whoever speaks (if they're a person, in their own colour), then guards. In a "walk" shot they walk the deck toward the ship; otherwise they stand before its nose. |

### ShotView

One of:

- `port` (the default)
- `hangar`
- `black`

### ShotFrame

One of:

- `wide` (the default)
- `walk`
- `ship`

### Speaker

Someone speaking in a scene: a person from the bars, or anyone named here.

| Field | Type | | What it is |
|---|---|---|---|
| `person` | text | optional | A person (a `person` id): their name, people and colour, unless given here. |
| `name` | text | optional | Their name (blanks allowed). |
| `people` | text | optional | Who they are (a species id), for their face. Absent: the person's, else the people who run the port. |
| `look` | [3 numbers] | optional | The colour of the comm screen behind their face. |
| `says` | text | **required** | What they say. |
