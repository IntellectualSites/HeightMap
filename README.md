# HeightMap

Over 100 heightmaps for the terrain brushes in [FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit) (FAWE), and a web page to browse them and build the brush command.

**[Open the heightmap browser](https://intellectualsites.github.io/HeightMap/)** · **[Download all heightmaps (ZIP)](https://github.com/IntellectualSites/HeightMap/releases/latest/download/heightmaps.zip)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/browser-dark.png">
  <img src=".github/images/browser-light.png" alt="The heightmap browser, with a terrain preview and brush settings next to a grid of heightmaps">
</picture>

## Installation

The brushes read images from your server, so install the heightmaps there first.

1. Install FAWE and start the server once.
2. Download [heightmaps.zip](https://github.com/IntellectualSites/HeightMap/releases/latest/download/heightmaps.zip).
3. Extract it into `plugins/FastAsyncWorldEdit/heightmap/`. Create the folder if it is missing.

You can also download single images from the web page and put them in the same folder.

## Usage

1. Open the [heightmap browser](https://intellectualsites.github.io/HeightMap/) and click a heightmap. The command is copied to your clipboard.
2. Adjust the brush settings if you like, then press **Copy** again.
3. Paste the command in game while holding the item you want to use as the brush.

To share a heightmap, press **Copy link**. The link opens the page with that heightmap selected.

The terrain preview follows the brush settings, but it is an approximation: the result in game also depends on the ground you use it on.

| Brush | Command |
| --- | --- |
| Raise or lower terrain | `//brush height <radius> <yscale> <image> [rotation]` |
| Level towards the clicked point | `//brush flatten <radius> <image> [rotation] [yscale]` |

`//brush cliff` takes the same arguments as `flatten` and does the same thing when given a heightmap.

For example: `//brush height 20 1 "file://mountain 1.png"`

Add `-r` for random rotation, `-l` to work on snow layers and `-s` to disable smoothing. A negative `yscale` lowers terrain with the height brush. All of these need the `worldedit.brush.height` permission.

## A browser for your own heightmaps

FAWE can generate the image list for whatever is in your server's `heightmap` folder:

1. Run `//heightmapinterface` (needs `fawe.admin`). It writes `config.js` and `images/` to `plugins/FastAsyncWorldEdit/web/heightmap/`.
2. Copy `index.html`, `index.js` and `style.css` from this repository into that folder. Keep the generated `config.js`.
3. Open `index.html`, or host the folder on any web server.

The terrain preview only works when the page is hosted. Opened straight from disk, it shows the flat heightmap instead.

## Contributing heightmaps

1. Add a square greyscale PNG to `images/`.
2. Run `python3 scripts/build.py` to create its thumbnail and update `config.js`. This needs [Pillow](https://pypi.org/project/pillow/).
3. Commit the image, the thumbnail and `config.js`. `heightmaps.zip` is rebuilt when the change reaches `main`.

Please don't rename existing images, because saved brush commands refer to them by file name.

To preview the site locally, run `python3 -m http.server` and open <http://localhost:8000>.

## License

[GPL-3.0](LICENSE)
