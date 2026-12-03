# Make a Hayley Williams Ticket

Live: https://cartoonsforsquares.github.io/Hayley-Williams-ticket-stub/

No more paper tickets, so make your own stub. The ticket is the final artwork from `Working Files/HW_Ticket Stub.ai`
(concert photo, pink lace trims, "The Hayley Williams Show" lettering). Fans change a few things and save it as a
ticket (4324 × 1488 PNG) or a phone story (1080 × 1920).
Works in your browser, on your phone or computer. Nothing is uploaded; your ticket is remembered on your device.

- **Photo**: put your own picture behind the lace and title; drag it on the ticket to move it, zoom with the slider,
  pinch or scroll; Original brings back the concert photo. A smaller copy is remembered on the device.
- **Stripes**: the colour of the two outer stripes; the lace takes the same colour (labels turn white on black)
- **Seat**: seated (section, row and seat), general admission (floor) or pit
- **Date**: optional; shows beside the city in the location column
- **Location**: the city after "Live in"

Tap the seat column, the location column or the right-hand stripe to jump to that tool.
The story background is tinted from the stripe colour.

## Folder

- `index.html`: the whole tool (styles and script inline, like the poster maker)
- `assets/`: from `../Assets` (see its README): `title.svg`, `photo.jpg` (2400 wide), `lace.png`;
  plus `paper-strip.webp`, `poster-paper.webp` and `star.webp`, shared with the poster maker
- `fonts/`: Geist Medium (seat numbers, Admit one), Ms.Williams Shadow (page heading), Geist Mono (interface)

The artwork's labels use Acumin Variable Concept, an Adobe Fonts typeface that can't be shipped with the site.
The page stands in Archivo Black (from Google Fonts), stretched so the default text matches the artwork's widths.
Photo, lace and title positions are the exact matrices from the .ai, in artboard points (2162.1 × 744.127).

If the .ai changes: re-run `Working Files/extract-ticket-assets.py`, then copy `title.svg`, `lace.png` and
`photo-web.jpg` (as `photo.jpg`) into `assets/`. If anything moved, update the positions at the top of the script.

Run locally from this folder with `python3 -m http.server` (fonts need a server, not file://).

This is an unofficial fan project and is not affiliated with Hayley Williams, her team or her label.

© 2026 cartoonsforsquares
