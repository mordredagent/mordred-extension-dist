# Store asset provenance and production

The Store icon, the screenshots, and the promo tiles were replaced on 2026-12-24
for 0.4.2, to match the navy look of the extension.

## Sources

| Element | Source |
| --- | --- |
| Icon | `public/icons/` in the private `mordredagent/mordred-extension` repository, packaged as `dist/icons/` |
| Portraits | `dist/assets/portrait-home.webp`, `dist/assets/portrait-first-run.webp` |
| Fonts | Bodoni Moda and Mona Sans in `dist/assets/`, each with its license file |
| Colors | The extension's `src/sidepanel/styles/variables.css`: `#000091`, `#0000f2`, `#eff0ff`, `#101333`, `#585c75` |

## Files

| Asset | Editable source | Upload file | Properties |
| --- | --- | --- | --- |
| Store icon | `dist/icons/icon-128.png` | `assets/brand/store-icon-128.png` | 128×128 PNG, byte-for-byte copy |
| Small promo tile | `assets/promo/small-promo-440x280.html` | `assets/promo/small-promo-440x280.png` | 440×280 opaque RGB PNG |
| Marquee promo tile | `assets/promo/marquee-promo-1400x560.html` | `assets/promo/marquee-promo-1400x560.png` | 1400×560 opaque RGB PNG |
| Screenshots | See below | `assets/screenshots/*.png` | 1280×800 opaque RGB PNG |
| Website logo | `assets/brand/mordred-logo.svg` | Not uploaded | Older shield brand of `mordred-website` |

To change a promo tile, edit its HTML file, open it in Chromium at exactly the
tile's size, and save a screenshot without an alpha channel. The HTML reads the
fonts and portraits from `dist/assets/`, so check it after a new `dist/`.

Both promo tiles use this copy:

- `Mordred`
- `Search your past work. Translate what you read.`

## How the screenshots were made

- The packaged 0.4.2 `dist/` ran in headless Brave with a new, empty profile. The
  side panel, the window on the page, and the approval window are captures of
  that running extension at 2× scale. No part of its interface was drawn or
  edited.
- No Hermes was connected. A test script answered the extension's requests with
  fictional sample data about a hiking app, "Trail Notes". The conversations,
  search results, answers, translation, and article are invented and hold no
  user data.
- The wallet request uses the Sepolia test network, a `shop.example` site, and
  dummy addresses.
- The headline, the background, the rounded corners, and the shadow were added
  around the captures.
