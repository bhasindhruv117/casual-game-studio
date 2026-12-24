# Art generation

## Contract first
List every file in `docs/ASSETS.md` with its exact name, size, 9-slice borders and pivot. Artist and developer both work from it, and the developer uses generated placeholders until the real files land.

## Choose the source
| Asset | Good source |
|---|---|
| Buttons, panels, pills, badges | Drawn by script (SVG or canvas), 9-sliced |
| Scenes, logo, illustrated icons | An image generator the user has access to, or an illustrator |
| Sound effects, simple loops | Synthesised by script, or a licensed library |

If the generator is a website, use it through the user's browser only when they have offered that. Never spend credits or money without asking.

## Generated images
- Ask for sprites on a flat key colour that the object does not contain: magenta usually, green for red or pink objects. Ask for no shadow on the background.
- For matching scenes, such as day and night, make the second from the first.
- Keep the originals. Cut out, resize and check for colour fringes with a script that can be rerun.
- Record the prompt, tool and licence of each image in `docs/ART.md`.
- Leave watermarks alone and tell the user: a release needs clean versions or other art, and terms that allow commercial use.

## Approve early
Build mock screens from the real sprites and compare them with the reference before production.
