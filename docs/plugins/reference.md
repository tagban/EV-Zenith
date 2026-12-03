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
| scenario | `[scenario.<id>]` | [Scenario](#scenario) |
| mission | `[mission.<id>]` | [Mission](#mission) |
| person | `[person.<id>]` | [Person](#person) |
| rumour | `[rumour.<id>]` | [Rumour](#rumour) |
| news | `[news.<id>]` | [News](#news) |
| crowd | `[crowd.<id>]` | [Crowd](#crowd) |
| species | `[species.<id>]` | [Species](#species) |
| theme | `[theme.<id>]` | [Theme](#theme) |
| arrival | `[arrival.<id>]` | [ArrivalEvent](#arrivalevent) |

## Types

### System

A record: `[system.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `map` | [2 numbers] | **required** | Position on the cluster map. |
| `links` | list of text | optional |  |
| `government` | text | optional | The faction that governs it (a faction id). |
| `star` | [Star](#star) | **required** |  |
| `jump_limit` | number | default 1200.0 | How far from the star a hyperspace jump can start. |
| `sky` | [Sky](#sky) | optional |  |
| `traffic` | [Traffic](#traffic) | optional | The ships that come and go here. |
| `above` | [Above](#above) | optional | What hangs above the camera, out of sight, lighting and shading the scene. |
| `no_climb` | text | optional | Set, and nobody can climb off the plane here: a gravity well, or something like it, holds every ship down. It's what the player is told when they try, or when they arrive up high and are pulled down. |
| `well` | [Well](#well) | optional | A gravity well at the system's heart, pulling every ship toward it (see `Well`). |
| `description` | text | optional | What players read about it. |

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

### StarLook

How a star shines.

One of:

- `sun` (the default): An ordinary sun.
- `ultraviolet`: Its light is nearly all ultraviolet, which nobody can see. It lights almost nothing: the disc is a dim violet, worlds stay dark but for their own lights, and only the glints off hulls and water show, violet-white.
- `well`: No star: a collapsed core, black, with a hot disc of matter wound round it that lights the system (its `color` and `light`), bending the starlight that passes close by. It goes with a `[well]`.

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

### BodyKind

One of:

- `planet`
- `moon`
- `gas_giant`
- `station`

### Body

A record: `[body.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `system` | text | **required** | The system it's in (a system id). |
| `name` | text | **required** | The name players see. |
| `kind` | [BodyKind](#bodykind) | **required** |  |
| `orbit` | [Orbit](#orbit) | **required** |  |
| `size` | number | **required** | How big it looks from the flight plane: its radius there, in the plane's units. Every world is built the same way; this sets how deep behind the plane it sits (a small world is a far one), unless `orbit.z` places it by hand. |
| `shape` | [Shape](#shape) | optional |  |
| `surface` | [Surface](#surface) | optional |  |
| `services` | list of [Service](#service) | optional |  |
| `fuel_price` | whole number | optional | Credits per unit of fuel. |
| `tech` | whole number | optional | Tech level. A port sells outfits and ships up to its own tech level. |
| `exchange` | table: name → [Level](#level) | optional | Commodity id → how much of it this body has. |
| `government` | text | optional | The faction that governs it (a faction id). |
| `description` | text | optional | What players read about it. |
| `landing` | [Landing](#landing) | optional | Who may set down here. Absent: anyone, on any world with a surface, port or no port (with no `services` there's only bare ground); a gas giant with no port has no surface and no one living on it, so nobody. Some ports take only their own government's ships. |
| `landscape` | [Landscape](#landscape) | optional | The view from the port, drawn behind the spaceport. Without one, the game draws a view from the surface data. |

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

### Surface

| Field | Type | | What it is |
|---|---|---|---|
| `seed` | whole number | optional |  |
| `palette` | text | default "barren" | temperate, arid, ice, ocean, volcanic, barren, gas |
| `ocean` | number | optional | Fraction of the surface under water, 0 to 1. |
| `clouds` | number | optional |  |
| `cities` | number | optional | How built-up the night side looks, 0 to 1. |
| `ice` | number | optional | Size of the polar caps, 0 to 1. |
| `atmosphere` | [3 numbers] | optional | Atmosphere colour, linear RGB; black for none. |
| `spin` | number | default 0.6 | Degrees a second. |
| `tilt` | number | optional | Axial tilt, degrees. |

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
| `climbs` | true or false | optional | Can climb off the flight plane toward the viewer, out of sight of the ships below, and come back down. |
| `layer` | text | default "ship" | The depth layer it flies in, one of the scenario view's `layers` ("fighter", "ship", "capital" by default). |
| `explosion` | text | optional | How it blows up (an explosion id). Absent: one sized to the hull. |
| `look` | [ShipLook](#shiplook) | **required** |  |
| `model` | text | optional | A model file that replaces the generated look (a plug-in's own art). |
| `description` | text | optional | What players read about it. |

### ShipLook

How the ship generator builds this hull.

| Field | Type | | What it is |
|---|---|---|---|
| `style` | text | **required** | Which people built it, which sets the whole way the generator draws it: "human", "ossuin", "kethra", "vey", "orrun", "aumari". |
| `seed` | whole number | optional |  |
| `length` | number | **required** | Length, nose to tail. |
| `paint` | [3 numbers] | **required** | Main paint, linear RGB. |
| `trim` | [3 numbers] | **required** | Stripe and trim colour. |
| `parts` | list of text | optional | Parts the author wants instead of the generator's picks: "engines:N", "pods:N", "decks:N" (rows of lit windows, for liners), "wings:swept\|delta\|short\|forward\|none", "fin", and the fittings outfits also add (each people draws them its own way): "gun", "beam", "turret", "launcher", "scoop", "armor", "repair", "shield", "cargo", "tank". |

### Commodity

A record: `[commodity.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `base_price` | whole number | **required** |  |
| `description` | text | optional | What players read about it. |

### Faction

A record: `[faction.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `color` | [3 numbers] | **required** | A colour (red, green, blue). |
| `allies` | list of text | optional | Factions whose ships it helps in a fight. |
| `enemies` | list of text | optional | Factions whose ships it attacks on sight. |
| `standing` | number | optional | The player's standing with it at the start, -100 to 100. |
| `description` | text | optional | What players read about it. |

### WeaponKind

One of:

- `bolt`: A glowing projectile that flies to its target.
- `beam`: A pulse of light that hits at once, along a line.
- `missile`: A guided projectile that steers after its target.

### Weapon

A record: `[weapon.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `kind` | [WeaponKind](#weaponkind) | **required** |  |
| `shield_damage` | number | **required** | Damage to shields; once they're down, `hull_damage` goes to the hull. |
| `hull_damage` | number | **required** |  |
| `reload` | number | **required** | Seconds between shots, per weapon fitted. |
| `range` | number | **required** | How far it reaches. |
| `speed` | number | default 900.0 | Bolts and missiles: speed, units a second, on top of the firing ship's own. |
| `energy` | number | optional | Energy each shot draws from the ship. |
| `spread` | number | optional | Random spread, degrees. |
| `turret` | true or false | optional | A turret aims itself at the target, all round; a fixed gun fires where the ship points. |
| `turn` | number | optional | Missiles: how fast they turn toward the target, degrees a second. |
| `ammo` | text | optional | An outfit id: each shot uses one up. Absent: it never runs out. |
| `color` | [3 numbers] | **required** | Colour of the bolt or beam, linear RGB (brighter than 1 glows). |
| `size` | number | default 1.0 | Thickness of the bolt or beam. |
| `explosion` | text | optional | What it looks like where it hits (an explosion id). |
| `description` | text | optional | What players read about it. |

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
| `part` | text | optional | A visible part it adds to the hull, drawn in the style of the ship's people: "gun", "beam", "turret", "launcher", "scoop", "armor", "repair", "shield", "cargo" or "tank". |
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
| `max` | whole number | optional | The most one ship can carry. Absent: as many as fit. |
| `sold_by` | list of text | optional | Sold only at the ports of these governments (faction ids). Empty: at any outfitter with the tech. |
| `min_standing` | number | optional | Sold only to pilots with at least this standing with the port's government. |
| `description` | text | optional | What players read about it. |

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
| `backstory` | text | optional | The captain's story so far, shown as the player names them: who they are and how they came by the ship. Paragraphs are separated by a blank line. `{pilot}` and `{ship}` are filled in with the names the player gives. |

### MissionKind

One of:

- `cargo`: Carry cargo to a port.
- `passengers`: Carry passengers to a port (they need berths).
- `bounty`: Find a ship in a system and destroy it (or disable it, with `target.disable`).

### Offered

One of:

- `board` (the default): Posted on the mission computer.
- `bar`: Offered by someone in a bar (its `giver`).

### Mission

A record: `[mission.<id>]`.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Its title in lists. |
| `kind` | [MissionKind](#missionkind) | **required** |  |
| `offered` | [Offered](#offered) | optional |  |
| `giver` | text | optional | Who offers it in the bar (a person id). |
| `when` | `crate::Cond` | optional | When it may be offered. |
| `chance` | number | default 1.0 | How likely it is to be offered at a port where it may be, each landing. |
| `governments` | list of text | optional | Offered only at the ports of these governments (empty: anywhere). |
| `at` | list of text | optional | Offered only at these bodies (empty: anywhere). |
| `once` | true or false | optional | Never offered again once done. |
| `offer` | text | **required** | The texts. They can use {cargo}, {tons}, {passengers}, {dest}, {dest_system}, {system}, {pay}, {days}, {deadline}, {target}, {here}. |
| `accept` | text | optional |  |
| `done` | text | **required** |  |
| `fail` | text | optional |  |
| `cargo` | list of text | optional | Commodities the cargo may be (empty: any). |
| `cargo_name` | text | optional | A cargo of its own instead of a commodity ("sealed lamp cases"). |
| `tons` | [2 whole numbers] | optional | Tons, at least and at most. |
| `passengers` | [2 whole numbers] | optional |  |
| `to` | list of text | optional | Where it goes: bodies (cargo, passengers) or systems (bounty). Empty: any port, or any system, `jumps` away. |
| `jumps` | [2 whole numbers] | default [1, 2] | How many jumps away the destination is, at least and at most. |
| `deadline` | [Deadline](#deadline) | optional | Days allowed. Absent: no hurry. |
| `pay` | [Pay](#pay) | optional |  |
| `target` | [BountyTarget](#bountytarget) | optional | The ship to hunt (bounty). |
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

### Effects

What happens when a mission is done (or failed).

| Field | Type | | What it is |
|---|---|---|---|
| `standing` | table: name → number | optional | Standing changes, by faction (half as much with its allies). |
| `set` | list of text | optional | Flags to set and to clear. |
| `clear` | list of text | optional |  |
| `news` | text | optional | A line for the holo news. |

### Person

A record: `[person.<id>]`.

Someone who turns up in bars: a mission giver, later crew.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `about` | text | optional | Shown under the name ("Kethra pilot"). |
| `look` | [3 numbers] | default [0.5, 0.6, 0.55] | The portrait's colour, until there are portraits. |
| `at` | list of text | optional | The bars they're found in (body ids; empty: any). |
| `when` | `crate::Cond` | optional |  |
| `chance` | number | default 1.0 |  |
| `line` | text | **required** | What they say when you sit down with them. |

### Rumour

A record: `[rumour.<id>]`.

One line of talk going round the bars.

| Field | Type | | What it is |
|---|---|---|---|
| `text` | text | **required** |  |
| `at` | list of text | optional | The bars it's heard in (body ids; empty: any). |
| `when` | `crate::Cond` | optional |  |

### ArrivalEvent

A record: `[arrival.<id>]`.

Something that happens as the player lands at a port: a parade, a storm, an inspection. It shows in the arrival report, and can keep the player on the ground until they've been to one part of the port.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | Its heading in the arrival report. |
| `text` | text | **required** | What the player reads. Blanks: `{here}` (the port), `{pilot}`, `{ship}`. |
| `at` | list of text | optional | The ports it happens at (body ids); empty: any port. |
| `governments` | list of text | optional | Only at ports these factions govern; empty: any. |
| `when` | `crate::Cond` | optional | Only while this holds (a condition). |
| `chance` | number | default 1.0 | The chance it happens on a landing where it could, 0 to 1. At most one happens a landing. |
| `once` | true or false | optional | It happens once a game at most. |
| `hold` | [Service](#service) | optional | The player can't take off until they've opened this part of the port: "bar", "exchange", "missions", "outfitter" or "spray_shop". Only at ports that have it. |
| `hold_text` | text | optional | Shown by the take-off button while the player is held. |
| `release_text` | text | optional | Said when the hold lifts. |
| `effects` | [Effects](#effects) | optional | What it changes when it happens. |

### News

A record: `[news.<id>]`.

A holo news headline, shown while its condition holds.

| Field | Type | | What it is |
|---|---|---|---|
| `text` | text | **required** |  |
| `when` | `crate::Cond` | optional |  |

### Crowd

A record: `[crowd.<id>]`.

The ordinary people in bars: names and talk to make them up from.

| Field | Type | | What it is |
|---|---|---|---|
| `about` | list of text | **required** | Shown under each one's name ("human dock hand"). |
| `look` | [3 numbers] | default [0.5, 0.6, 0.55] |  |
| `first` | list of text | **required** |  |
| `last` | list of text | optional |  |
| `lines` | list of text | **required** |  |
| `weight` | number | default 1.0 | How often they turn up, against the other crowds. |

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

### Theme

A record: `[theme.<id>]`.

The interface's colours. The built-in look is dark green glass; a theme turns every green in it (the glass, its edges, the highlights, the text's tint) to its own colour, keeping how light or dark each part is. Colours that mean something (hostile red, the hull and energy bars, paints, a people's colours) stay as they are.

| Field | Type | | What it is |
|---|---|---|---|
| `name` | text | **required** | The name players see. |
| `color` | [3 numbers] | **required** | The theme's colour (linear RGB), as bright as the interface's highlights. |
| `order` | whole number | optional | Where it comes in the list the player picks from (lowest first; then by id). |
