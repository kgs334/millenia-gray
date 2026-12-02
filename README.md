# Red, Blue, and Millennia Gray (working draft)

An interactive story built on The Pudding's open-source [svelte-starter](https://github.com/the-pudding/svelte-starter), which uses SvelteKit, Svelte 5 and D3. The Pudding's logo, fonts and analytics have been removed because they can't be reused without permission.

## Run it

```bash
npm install
npm run dev      # local preview at http://localhost:5173
npm run build    # static site in /build, ready for GitHub Pages or anywhere else
```

## How the app flows

There is no scrolling story. It's one screen at a time: **map → scenario → why → data → map**. Opening a gray area on the map shows its scenario. After the data screen, the reader goes back to the map, where that area is now colored. Once every area is filled in, the map zooms out to show the full picture.

## The game map

The map plays like a video-game world map:
- The camera stays zoomed in and follows a marker. Readers move it with the arrow keys or W A S D, by clicking or tapping where to go, or with the on-screen pad on touch screens.
- Standing in an open gray area shows an **Open** button. Enter also opens it.
- Locked areas (dark, dashed, with a padlock) block the marker until the areas listed in their `requires` in story.js are done.
- A minimap sits in the corner, and an arrow on the edge of the screen points to the nearest open area.
- After the last area, the camera pulls back to show the whole drawing, including the hidden `reveal` group.

Settings in `src/data/maps.js`:
- `CAMERA_ZOOM`: how much of the drawing shows at once (0.32 = 32% of its width).
- `mapOptions`: the drawing used. It's the TV test pattern placeholder for now (`src/svg/maps/tv.svg`).

The game logic is in `src/components/GameMap.svelte`.

When you draw your own map, leave some space or gaps between areas, so a locked area never walls off the only path to an open one. The list beside the map can also open any unlocked area directly.

## Where things live

| What | File |
| --- | --- |
| **All content**: scenarios, option blurbs, dropdowns/sliders, charts, sources | `src/data/story.js` |
| Chart numbers (currently fake; swap in real data here) | `src/data/chartData.js` |
| Keyword lists for flagging the "Why?" answers | `src/data/lexicon.js` |
| Map drawing (TV test pattern placeholder) | `src/svg/maps/tv.svg`, set in `src/data/maps.js` |
| Scenario illustrations | `static/illustrations/` (then set `illustration` in story.js) |
| Screen order and app state | `src/components/Index.svelte` |
| Each screen | `src/components/screens/` |
| Game map (movement, locks, minimap, zoom-out) | `src/components/GameMap.svelte` |
| Bar and line charts | `src/components/Chart.svelte` |

## Swapping in your map drawing

1. Draw the picture in Illustrator, Figma or Procreate. If you use Procreate, trace it into vectors.
2. Make each area its own closed shape and name its layer `region-1`, `region-2`, and so on. The order matches the order of `scenarios` in story.js.
3. Put everything that should appear only at the end in a group named `reveal`.
4. Export as SVG with the layer names kept as ids. In Illustrator, use Export As SVG with Object IDs set to "Layer Names". In Figma, check "Include id attribute".
5. Save it in `src/svg/maps/` and import it in `src/data/maps.js` in place of `tv.svg`. Delete any `fill` the export put on the region shapes so the page can color them.

During play the `reveal` group is hidden. At the end the camera zooms out to the full drawing and it fades in. You don't need to set any numbers. If you have more or fewer areas, add or remove scenarios to match.

## Colors, answers and eras

- Each scenario's `color` in story.js is the ink its map area fills with.
- A scenario can have 2–4 `options`. On the map, the 1st answer prints solid, the 2nd as dots, the 3rd as diagonal lines and the 4th as crosshatch.
- `era` picks which old-media look the scenario screen uses: `newspaper`, `tvguide`, `forum`, `magazine` or `feed`. `eraLabel` is the small tag shown on it. The styles are in `ScenarioScreen.svelte`.
- `requires` lists the areas (by id) that must be done before an area unlocks.

## Scenario illustrations

Put a file such as `static/illustrations/medicine.png` in place and set `illustration: "illustrations/medicine.png"` on that scenario in story.js. Until you do, the scenario shows a placeholder box.

## Dropdowns and sliders (bias variables)

Each scenario has a `controls` list. Use `{ type: "select", options: [...] }` for a dropdown or `{ type: "range", min, max, step, value }` for a slider. Charts marked `reacts: true` redraw when the controls change. The current numbers are made up. Edit `getChartData()` in `src/data/chartData.js` to look up your real data using the control values.

## Replacing a chart

Once you have a dataset, put the CSV in `src/data/`. The starter can `import data from "$data/file.csv"` directly. Return its rows from `getChartData()`, or swap `Chart.svelte` for your own D3 or LayerCake chart. Both libraries are installed.
