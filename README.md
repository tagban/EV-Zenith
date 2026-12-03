# Escape Velocity: Zenith

![Escape Velocity: Zenith](docs/shots/36-title-card.jpg)

A space trading and combat game: fly between star systems, haul cargo, take jobs, fight or run
from raiders, land on worlds lit by their own stars, and buy a better ship when you can. It's
unfinished, and the demos are out so people can play around a little.

## Download

**[Releases](https://github.com/tagban/EV-Zenith/releases)**: the newest is at the top, for:

- **macOS** 11 (Big Sur) or later, on Apple silicon or Intel: a disk image, signed and
  notarised by Apple.
- **Windows** 10 or 11, 64-bit: a zip. Extract it before running it.
- **Linux**, 64-bit x86, X11 or Wayland, with Vulkan drivers: a tarball.

Each release's notes say how to open it, and every download comes with a read-me listing the
keys.

## What's in the demo

- **Six peoples to play**, each with its own home port, ships and friends. Name your captain and
  your ship, and read how they worked their way up to it.
- **The spaceport**: trade, outfit and repaint your ship, take jobs from the mission computer or
  from people in the bar, and hear the news.
- **Landing views** with a real sky, terrain, clouds and water around the pad. Things happen at
  ports: a parade, a dust storm, a dark hour.
- **Flight and combat** on a plane with depth: guns, missiles, shields, disabling and boarding,
  and traders, patrols and raiders going about their business.
- **Climbing**: some hulls can rise above the plane, and guns only fight ships at their own
  level. Raiders lurk up there and drop on you.
- **Undertow**, a gravity well that pulls you in and tears ships apart near its core.
- **Nightglass**, an ultraviolet star: its world is dark but for its lamps, and ships show only
  their glints.

![Naming your captain](docs/shots/60-story-ossuin.jpg)

![Cleave, beside its glowing rift](docs/shots/66-port-cleave.jpg)

![Undertow, a gravity well](docs/shots/30-undertow-well.jpg)

![Raiders drop from above the plane](docs/shots/24-raiders-drop.jpg)

![Wick, under the ultraviolet star Nightglass](docs/shots/33-nightglass-wick.jpg)

## Making plug-ins

Everything in the game is data: systems, worlds, ships, outfits, factions, traffic, missions,
and the scenario that starts it all. Plug-ins are folders of plain text (TOML) that add to the
game, change it, or replace it altogether, and they always beat the built-in content.

- **[The guide](docs/plugins/README.md)**: where plug-ins go, how they're laid out, adding,
  changing and removing records, total conversions, and checking your work.
- **[The reference](docs/plugins/reference.md)**: every kind of record and every field, made
  from the game's own data model.
- **[An example plug-in](examples/plugins/sorrel)**: a small ice moon with a port, an outfit
  sold there, and two changes to the base game.

Press F2 in the game to build systems and worlds and save them as a plug-in. The guide is for
0.2 and later; the 0.1.0 demo reads plug-ins only when started with `--plugin <folder>`, and
knows fewer kinds of record.

## Feedback

Found a bug, something confusing, or something you liked?
[Open an issue](https://github.com/tagban/EV-Zenith/issues), with your computer's model, its
graphics, and its system version (macOS, Windows, or your Linux distribution).

## About this repository

This repository holds the releases, this page and the plug-in documentation. The game's source
code isn't public. Everything in the game is original. All rights reserved.
