# Happy Birthday Malaika 💐

A birthday letter that opens on screen, drawn entirely out of small words, with music.

## [▶ Open the letter](https://kn1ghtfreak.github.io/Happy-Birthday-Malaika/)

[![A pink envelope made of words, titled "A letter for you Malaika"](preview.png)](https://kn1ghtfreak.github.io/Happy-Birthday-Malaika/)

An envelope opens, the letter rises out of it, and the words turn into a flower. It takes about 15 seconds. Then the view moves close to the flower and back, and stays on the last scene.

## Controls

| Action | Phone | Computer |
|---|---|---|
| Open the letter (if it is waiting) | Tap | Click or Space |
| Pause or continue the letter and music | Tap | Click or Space |
| Zoom | Pinch | Mouse wheel, or `+` / `-` |
| Move around while zoomed in | Drag | Drag |
| Jump in / back out | Double-tap | Double-click (`0` also resets) |
| Watch it again | Tap ↻ in the top-right corner at the end | Click ↻ in the top-right corner at the end |

Browsers usually block sound until someone taps. When that happens the closed envelope waits with "tap to open", so the music always starts with the letter.

## Change the words

Everything is in `index.html`. Edit these lines at the top of the script:

| Setting | What it changes |
|---|---|
| `NAME` | The name repeated through the envelope and flower |
| `LETTER` | The message on the letter. It must be exactly 11 words |
| `LINE_1` | The title above the envelope |
| `LINE_2` | The last message. `\n` starts a new line |

The page title and link preview text are in the `<title>` and `<meta>` tags near the top. The link preview picture is `preview.png`.

## Run it on your computer

Download `index.html` and open it in a browser. There is nothing to install or build. The browser needs WebGL 2, which current versions of Chrome, Edge, Firefox and Safari have.

## How it works

- Plain HTML and JavaScript with WebGL 2, and no libraries.
- Each word is a small textured rectangle placed along the envelope, a petal, the stem or a leaf.
- The fonts and the music are embedded in the file.
- Zoom, pause and music are in a separate block at the end of `index.html`.
- The page loads a Cloudflare Web Analytics script.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: code, fonts and music |
| `preview.png` | The picture shown when the link is shared |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Music

Background music: *Dar-e-Nijaat* (instrumental). It belongs to its owners.
