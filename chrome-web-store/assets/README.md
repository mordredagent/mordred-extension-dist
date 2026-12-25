# Store listing assets

Keep only approved, submission-ready Chrome Web Store artwork in this
directory. Source screenshots must depict the actual extension; do not use
generated UI imagery that could misrepresent product behavior.

## Current asset plan

| Dashboard asset | Requirement | Repository path or status |
| --- | --- | --- |
| Store icon | Required, 128×128 | `assets/brand/store-icon-128.png` |
| Screenshots | At least 1; up to 5; 1280×800 or 640×400; JPEG or 24-bit PNG without alpha | 5 files in `assets/screenshots/`, listed below |
| Global promo video | Optional YouTube URL | Omitted |
| Small promo tile | Optional, 440×280; JPEG or 24-bit PNG without alpha | `assets/promo/small-promo-440x280.png` |
| Marquee promo tile | Optional, 1400×560; JPEG or 24-bit PNG without alpha | `assets/promo/marquee-promo-1400x560.png` |

## Brand assets

The Store icon is a byte-for-byte copy of `dist/icons/icon-128.png`, so the
listing and the installed extension match. The promo tiles use the portrait, the
fonts, and the colors of the extension. `assets/brand/mordred-logo.png` and
`mordred-mark.svg` are the older shield brand of the website. They are not Chrome
Web Store uploads.

Sources and production details are recorded in
[`GENERATION.md`](./GENERATION.md).

## Screenshots

In Dashboard order:

1. `01-translate-and-recall-1280x800.png` — the window on a web page, with a
   translation of the selected text and related results
2. `02-search-your-history-1280x800.png` — search results by topic and event
3. `03-chat-with-your-history-1280x800.png` — a chat about past work
4. `04-runs-on-your-computer-1280x800.png` — the first-run screen and the home page
5. `05-approve-wallet-requests-1280x800.png` — a transaction request on a test
   network

Screenshots must show the real extension UI. AI-generated or reconstructed UI
must not be submitted as a product screenshot. Capture the packaged extension
with a dedicated demo profile.

After changing a screenshot, update `listing.json`'s `assets.screenshots` array
in Dashboard order.

## Capture checklist

- [ ] Use the exact version being submitted.
- [ ] Show real, legible product functionality with no misleading mock data.
- [ ] Remove or mask pairing codes, tokens, real wallet addresses, personal names,
      private channels, direct messages, and browser-profile details.
- [ ] Use dedicated demo accounts, channels, and test networks.
- [ ] Export at one of the exact accepted dimensions and verify PNG files have
      no alpha channel.
- [ ] Review spelling, cropping, and consistency at 100% scale.
- [ ] Record the final filenames in `listing.json`.
