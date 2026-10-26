# Coffee Pub Cartographer

**Audience:** anyone installing, playing with, or working on Cartographer.

The front door to Cartographer's documentation. What the module does, and where to read more.

Cartographer gives a table two things it cannot get from Foundry alone. The first is a shared
whiteboard: any player can sketch on the canvas while the party is planning, everyone sees it as it
is drawn, and it clears itself away. The second is an old-school party map that fills itself in as
tokens walk -- squares the party has actually seen, drawn in the pen-and-ink style of a dungeon map
someone kept on graph paper, with walls, doors, floor surfaces and hand-placed symbols.

Nothing on either is guessed. The map holds only what a token experienced, so it can show the party
a corridor they walked without showing them the room beyond the door they never opened.

![Cartographer: the party map beside sketches drawn on the canvas](https://raw.githubusercontent.com/Drowbe/coffee-pub-cartographer/main/documentation/assets/cartographer-product.webp)

## Using it

- [Getting started](userguide-getting-started) -- what appears when you enable it, and
  one thing to try with each tool.
- [Sketching on the canvas](userguide-sketching) -- the shapes, the controls, and how
  drawings clear themselves away.
- [Recording a map](userguide-mapping) -- how a map fills itself in, and what the
  modes do.
- [Marking up a map](userguide-marking-up-maps) -- notes, symbols, floor surfaces, and
  correcting a square the map got wrong.
- [Kinds of map](userguide-map-kinds) -- your own, the party's, and official maps.
- [For players](userguide-player) -- what you can do and what you cannot.
- [For GMs](userguide-gm) -- what only you can do.
- [Settings](userguide-settings) -- every setting, and who it affects.
- [Scene motion](userguide-scene-motion) -- scrolling parallax layers, spinning and
  scrolling tiles, and collections that switch a scene's look in one click.
- [Routes](userguide-routes) -- drawing a journey on a map, its length and travel time,
  and following it with the scene-motion odometer.
- [Walls, doors and windows](userguide-walls) -- clicking a painted map's walls, doors
  and windows to put them on the scene.

## Working on it

- [Drawing tool architecture](architecture-drawing) -- how sketches are rendered,
  synchronised across clients, and cleaned up.
- [Scene motion architecture](architecture-scene-motion) -- the shared clock that
  keeps every client in step, where the layers draw, and how the window is built.
- [Walls, doors and windows architecture](architecture-autowall) -- how a click on
  the scene image becomes walls, and how doors and windows are found.
- [Known issues](known-issues) -- defects we have not fixed yet.

## Requirements

Foundry version 13 or 14, and [Coffee Pub Blacksmith](https://github.com/Drowbe/coffee-pub-blacksmith)
14.1.0 or later, which provides the shared canvas layer, the socket transport, the toolbar and the
window shell. The mapping tool needs a square-grid scene; hex and gridless scenes are not supported.

## The Coffee Pub suite

Cartographer is one of a family of Foundry modules built around Blacksmith. Each is installed
separately and each does one job.
