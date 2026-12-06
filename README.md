# After Hours

**Walk the Met's collection alone, after closing. The lights come on only for you.**

After Hours is a 3D gallery in the browser built on the [Metropolitan Museum of Art's open collection](https://metmuseum.github.io/). Each department is a room with its own wall colour and lighting. You walk along one long wall, and a spotlight warms up on each work as you reach it.

**[Open the gallery →](https://met-after-hours.vercel.app)**

![A painting hangs under a spotlight on a deep red wall, with its title, artist and description printed on the wall beside it](docs/gallery.jpg)

## What it does

- **Six rooms:** European Paintings, Photographs, Drawings and Prints, Asian Art, Islamic Art, and the Robert Lehman Collection. Each room has its own wall colour, frame style and lamp colour.
- **A different wall every visit:** each room hangs eight works, starting with the Met's highlights from that department in a random order.
- **Wall text you can read:** title, artist, date, medium and credit line come from the Met. The paragraph of description comes from Wikipedia, found through the Wikidata link the Met provides, so it describes the right work, not a guess by title.
- **Step closer:** click a work to walk up to it. The full-resolution original loads in while you look.
- **Light that behaves like a gallery's:** spotlights in a pool of shadow, frames that cast shadows, dust in the beams, and a floor that reflects the wall.
- **Works on a phone:** in portrait each work hangs above its text, and the camera frames both together.

## Controls

| | |
|---|---|
| Scroll, drag, or <kbd>←</kbd> <kbd>→</kbd> | Walk along the wall |
| Click, <kbd>Enter</kbd> or <kbd>Space</kbd> | Step closer to a work |
| Click again, or <kbd>Esc</kbd> | Step back |
| **View other departments** | Change rooms |

The wall at the end of each room leads to the next one.

## How it's built

There is no build step and no framework: plain HTML, CSS and JavaScript modules, with [three.js](https://threejs.org/) loaded from a CDN through an import map.

| File | What it does |
|---|---|
| [`gallery/js/main.js`](gallery/js/main.js) | Camera, walking, input, room changes |
| [`gallery/js/gallery.js`](gallery/js/gallery.js) | Builds a room: wall, floor, frames, and where each work and its text hang |
| [`gallery/js/materials.js`](gallery/js/materials.js) | The lighting. Instead of three.js lights, every surface uses one shared spotlight shader, so the art, wall, frames, text, floor and dust all respond to the same lamps |
| [`gallery/js/walltext.js`](gallery/js/walltext.js) | Draws wall text on a canvas and hangs it in the room, so it's lit like real vinyl lettering |
| [`gallery/js/met.js`](gallery/js/met.js) | Talks to the Met API and Wikipedia |
| [`gallery/js/rooms.js`](gallery/js/rooms.js) | The departments and their colours |

### Why the Met requests go through the site itself

WebGL can only draw an image whose response carries a CORS header. The Met sends one, but its CDN often drops it from cached copies, so images would fail at random. The API also refuses a browser after a burst of requests, and those refusals have no CORS header either.

So the page never calls the Met directly. It asks its own site for `/met-image/…` and `/met-api/…`, and those are passed on to the Met:

- **Locally:** [`gallery/server.mjs`](gallery/server.mjs), a small Node server, forwards them, keeps a copy so each item is fetched once, and leaves the Met alone for two minutes if it refuses a request.
- **On Vercel:** rewrites in [`gallery/vercel.json`](gallery/vercel.json) do the same job.

### Care for the reader and the device

- With `prefers-reduced-motion`, the camera sway and transitions are switched off.
- The wall text lives inside the 3D scene, so a hidden live region reads each work's details out to screen readers.
- If frames start running slow, the gallery lowers its resolution on its own.
- Browsers without WebGL get a message and a link to the plain feed.

## Run it locally

You need [Node.js](https://nodejs.org/) 18 or newer. There is nothing to install.

```bash
git clone https://github.com/Medha-Subramaniyan/MET-art-feed.git
cd MET-art-feed/gallery
node server.mjs
```

Then open http://localhost:5173. Set `PORT` to use a different port.

## Deploy

The `gallery/` folder deploys to Vercel as a static site:

```bash
cd gallery
vercel deploy --prod
```

## Where it started

[`project/`](project/) is the first version of this idea: a plain feed where you pick a department and get a page of cards. After Hours grew out of it.

## Credits

- Artwork images and data: [The Metropolitan Museum of Art Collection API](https://metmuseum.github.io/). Only works the Met has released as public domain have images.
- Descriptions: [Wikipedia](https://www.wikipedia.org/), under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each wall label that uses one says so.
- Type: [Anton](https://fonts.google.com/specimen/Anton) and [Newsreader](https://fonts.google.com/specimen/Newsreader), from Google Fonts.

This is an independent project. It is not made by or affiliated with the Metropolitan Museum of Art.
