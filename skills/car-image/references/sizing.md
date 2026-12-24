# Getting the size right

`get_car_image` and each `create_car_image_urls` entry take the same sizing inputs as the REST endpoints. Each image is stored once, a 1024 px square for older images and a view-shaped canvas of up to 2560 px for new ones; nothing is upscaled.

| Input | Values | Use it when |
| --- | --- | --- |
| `size` | `thumb` 256, `small` 512, `medium` 768, `large` 1024 | A square is fine. |
| `aspect_ratio` | `1:1`, `4:3`, `3:2`, `16:9`, `natural` (the car's own trimmed shape) | You know the shape, not the pixels. With `width` or `height` it completes the other; both together win. Not with `size`. |
| `resolution` | `small` 640, `medium` 1280, `hd` 1920, `2k` 2560 (the longer side, up to the stored image's size) | You want a sharpness, not a layout. `width` or `height` win. Not with `size`. |
| `width`, `height` | up to the stored image's own size (a larger box is scaled down whole) | The layout has a box. One dimension keeps the aspect ratio; both together return exactly `width`×`height` (600×400 is 600×400, no longer a 400×400 square). |
| `fit` | `contain` (default), `cover`, `inside` | Only matters with both dimensions. `contain` keeps the whole car and pads with transparency or the `background`; `cover` fills the box and centre-crops; `inside` keeps the car within the box and may return a smaller image (the old behaviour). |
| `framing` | `consistent` (default), `tight`, `balanced` | A named composition instead of `trim`/`padding` (never with them; same image and count as the spelled-out form). `balanced` (= `trim: true, padding: 6`) for catalog grids and listing heroes; `tight` (= `trim: true, padding: 0`) for small thumbnails; `consistent` for galleries, spinners and several views of one car, which then share one camera scale. Side by side, neither shows two cars at their real relative size. |
| `trim`, `padding` | `true`; 0–50 | The slot is not square. `trim` crops to the car's alpha bounds before sizing so it fills the box instead of floating in its frame; `padding` keeps a margin, as a percentage of the car's longer side, and only applies with `trim`. |
| `shadow` | `true` | The car sits on a page or a card and should look grounded, not pasted: a soft, neutral shadow under the car, drawn from its own cut-out (semi-transparent, or grey on a `background`). Same count; not on make logos. |
| `plate` | `plt_…` | The person wants their own brand on the car: the id of a license plate they saved at carimage.dev/dashboard/plates (or made with `POST /api/v1/plates` from a name and a logo). Front, rear and three-quarter views show it; sides and top cannot. The same vehicle image. |
| `market` | a two-letter country code: `US`, `GB`, `DE`, `AU`, `JP` | The human named a market, or the vehicles are for one: some model years look different in different markets. Today every market gets the default appearance, and the answer's `appearance` (`{ market, scope: "default" }`) says which was served. Same image and same count under any market; omit it otherwise (the account's default market applies, if it set one), and never guess it from where the human is. |
| `background` | `transparent` (default), `white`, `black`, hex as `rrggbb`, `#rrggbb`, `rgb` or `#rgb` | The surface cannot show transparency or wants a flat color. A solid background flattens PNG and WebP too; `jpg` cannot be transparent and defaults to white. |
| `format` | `png` (default), `webp`, `jpg`, `auto` | `auto` negotiates WebP or PNG from each client's `Accept` header (`Vary: Accept`); a signed URL created with `auto` negotiates on every load. |

A 16:9 hero: `width: 1024, height: 576, trim: true, padding: 6`. A thumbnail on a grey card: `size: "thumb", background: "#f4f4f4"`. A brand color the presets do not have: `color: "#1a2b3c"` (responses echo `#1a2b3c`; a hex equal to a preset swatch is that preset). The same vehicle, view and color is one render however it is sized, so different boxes of the same car stay fast.
