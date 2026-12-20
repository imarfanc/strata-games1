# strata-games1

My browser apps and games. Each one lives in its own folder and runs as static files.

| App | Play | Folder | Notes |
|---|---|---|---|
| Strada: Passo Sera | [Play](https://imarfanc.github.io/strata-games1/strada-passo-sera/) | `strada-passo-sera/` | Mountain-road driving game (WebGL 2, Vite build) |
| Meridian Drive | [Play](https://imarfanc.github.io/strata-games1/meridian-drive/) | `meridian-drive/` | Free-roam BMW M8 drive through Kitano (Three.js) |
| EMPTY | [Play](https://imarfanc.github.io/strata-games1/empty/) | `empty/` | First-person walk through a night garden of memories (Three.js) |
| Everything Eater | [Play](https://imarfanc.github.io/strata-games1/everything-eater/) | `everything-eater/` | Eat, grow and evolve from microbe to galaxy (Three.js, single file) |
| Poppy Dash | [Play](https://imarfanc.github.io/strata-games1/poppy-dash/) | `poppy-dash/` | Pixel-art side-scrolling platformer (canvas, single file) |
| Skyline Run | Private only | `skyline-run/` | Night expressway driving in a Ford Mustang GT-R (Three.js). Some car models may not be redistributed, see its `CREDITS.txt` files |

## Run one locally

```
cd strada-passo-sera   # or meridian-drive
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening index.html straight from disk won't work, because the games load their files over HTTP.

## Adding an app

Make a new folder with the app's index.html and files, then add a row to the table above. Once pushed to `main`, it goes live at `https://imarfanc.github.io/strata-games1/<folder>/`.
