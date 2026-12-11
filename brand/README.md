# Lembos brand artwork

The pictures Lembos is presented with outside the product: the organisation's and the Craftsman account's GitHub
profiles, and anywhere else the project is introduced. The product's own images are kept with what renders them —
the Portal's in its `wwwroot`, and the site's logo and icons in lembos.dev — because they are build inputs.

| File                                  | Size        | What it is                                                            | Used as                                           |
|---------------------------------------|-------------|-----------------------------------------------------------------------|---------------------------------------------------|
| `lembos-banner.html`                  | 1600 × 500  | The banner's source: the painting, the logo, the name and the tagline | Rendered to `lembos-banner.png`                   |
| `lembos-banner.png`, `.jpg`           | 1600 × 500  | The banner                                                            | `profile/banner.jpg`, and the Craftsman profile's |
| `lembos-craftsmen.png`, `.jpg`        | 1024 × 1024 | Three shipwrights building a wooden ship by lamplight                 | The painting in the banner                        |
| `lembos-craftsmen-avatar.png`, `.jpg` | 1024 × 1024 | A shipwright's hands with a mallet                                    | The `craftsman-lembos` account's avatar           |
| `lembos-shore.png`, `.jpg`            | 1792 × 768  | The harbour at dusk: the boat shed, the quay, a ship under sail       | Kept for pages that introduce the project         |
| `lembos-shore-plain.png`              | 1792 × 768  | The same harbour, plainer                                             | Kept as the shore's alternative                   |

## The logo

The mark is a liburna: the light, fast galley of the ancient Adriatic, the kind of ship Lembos takes its name from. It
began as a sketch of the liburna on Albania's 20 lekë coin. **Igla Keco**, a designer, turned that sketch into the
cleaner, more professional versions the final mark was merged from: the sail over a hull whose oars are also the waves.
The mark itself, as an SVG, is with the site's icons in lembos.dev (`src/frontend/public/logo.svg`).

## Changing the artwork

The PNGs are the originals; the JPEGs are what pages load. To change the banner, edit `lembos-banner.html`, render
it at 1600 × 500, and replace both exports and `profile/banner.jpg`. The banner loads Roboto from Google Fonts
(Apache 2.0); the painting inside it is embedded.
