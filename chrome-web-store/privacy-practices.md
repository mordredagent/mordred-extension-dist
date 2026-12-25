# Privacy practices working record

This is a review checklist for the Chrome Web Store **Privacy** page, not a
final legal declaration. Revalidate it against the exact bundle being submitted
and the Dashboard's current definitions before saving or certifying anything.

## Single purpose draft

Mordred connects the browser to the user's own hermes-mordred agent on their
Mac: chat with it, look up related past conversations and mail it holds and
translate text (including text the user selects on a page), and review and approve Web3
wallet connection and signing requests.

## Permission justification drafts

| Permission or host access | Current purpose |
| --- | --- |
| `nativeMessaging` | Ask the native host `com.mordred.hermes_mordred` (registered by the hermes-mordred installer) for the local Hermes address and for the ticket that lets Hermes raise its Touch ID approval for this extension only. On the user's click, start, restart or stop the local hermes-mordred server, or open its uninstall command in Terminal, where the user confirms it. |
| `sidePanel` | Show Mordred's packaged page in the browser's side panel when the user clicks the toolbar icon. |
| `scripting` | Inject the packaged selection panel into a tab when the user turned it on and selects text there, and after install or update add the packaged selection-panel script to tabs that were already open. |
| `alarms` | Schedule background reconnect and housekeeping work for the Hermes connection. |
| `http://localhost/*`, `http://127.0.0.1/*` | Communicate with the user's local hermes-mordred gateway on the port its installer chose (47711 by default). |
| All HTTP and HTTPS pages (content script) | The selection panel (off by default): after the user turned it on and selects text, send it to the local Hermes and show related results. The same host access lets the side panel read the current tab's address for a chat message when that setting is on (off by default). |
| All HTTPS pages and localhost development pages | Make the Mordred Web3 provider available to dapps and relay user-approved wallet requests. A site is not wallet-connected until the user approves it. |

Persistent local state is stored in extension-scoped IndexedDB. IndexedDB does
not require a `storage` permission in the extension manifest.

## Data-handling inventory to verify

The current features can handle data that may fall under these Dashboard
categories. Confirm the exact definitions shown by Chrome Web Store at
submission time:

- Personal communications: Hermes chat, plus the imported conversations and
  mail that Hermes returns for a search or a selection.
- Personally identifiable information: the email address or phone number typed
  in the side panel for a mail or Telegram import. It is sealed and passed to
  Hermes, not stored by the extension.
- Authentication information: the browser's device key for Hermes, and the
  sign-in details typed in the side panel for an import (Gmail app password, Telegram
  login code and password), and a Venice API key when the user
  runs the chat on a Venice model. These are sealed and passed to
  Hermes, not stored by the extension.
- Financial and payment information: wallet addresses, networks, transaction
  requests, and signature requests handled for Web3 functionality.
- Text the user types in the search field (sent to the local Hermes to search
  or translate).
- Website content: text the user selects on a page (sent to the local Hermes),
  the current tab's address when the user enabled it, and dapp request data.
- User activity: connected-site origins and user-initiated wallet RPC actions,
  if the Dashboard definition includes them.

## Architecture notes

- The packaged host allowlist connects to the local Hermes gateway and to pages
  that receive the selection panel and the Web3 provider. Slack and Discord
  access was removed in 0.3.0.
- Wallet signing stays on the Hermes side; private wallet signing keys are not
  packaged in the extension.
- The native host answers only the extension IDs that the Mac installer
  allowed, and only when the calling process is a signed Brave or Chrome.
- The package is minified but not obfuscated. Minification is not a privacy or
  security control.

## 0.5.0 changes to revalidate (2026-12-25)

Compared with 0.4.1:

- Added the `sidePanel` permission: the toolbar icon opens the side panel
  instead of a popup.
- Removed the `activeTab` permission. The current tab's address, attached to a
  chat message only when the user turned that setting on, is now read through
  the existing HTTP/HTTPS host access.
- `minimum_chrome_version` is 116 (was 111), because of the side panel.
- Host access and content-script matches did not change.
- The selection panel is now off until the user turns it on.
- The native host is now also asked, on the user's click, to start, restart or
  stop the local server, and to open the uninstall command in Terminal.
- The Google sign-in for the Gmail import was removed. The import uses only a
  Gmail app password.
- `PRIVACY.md` now names the typed search text and the optional Venice API key.
- The data categories now include "Personally identifiable information", for
  the email address and phone number typed for an import. The 0.4.1 answers did
  not include it. `PRIVACY.md` now names both.

Before submitting 0.5.0, the product owner must confirm the data categories and
certifications again. In the Dashboard, delete the `activeTab` justification
and enter the `sidePanel`, `nativeMessaging`, `scripting`, host access, and
single purpose texts from
`listing.json`.

## 0.3.0 changes to revalidate (2026-11-25)

The answers below were finalized for 0.2.3–0.2.7. 0.3.0 changes the inputs:

- Added the `nativeMessaging` and `scripting` permissions.
- Host access is now `http://localhost/*` and `http://127.0.0.1/*` (any port)
  plus all HTTP/HTTPS pages for the selection panel. Slack, Discord and
  their media hosts were removed.
- New data flows: selected page text goes to the local Hermes; import sign-in
  details are passed to the local Hermes.
- Removed: Slack/Discord message encryption and channel keys.

Before submitting 0.3.0, the product owner must confirm the data categories and
certifications again and update the Dashboard's permission justifications from
`listing.json`.

## Finalized Dashboard answers — Privacy page (v0.2.3, 2026-08-27)

Re-validated unchanged for v0.2.7 (2026-08-31): the manifest gained only the
`key` field (pins the published extension ID); permissions, host access, and
content-script matches are identical to v0.2.3.

Paste-ready values for the Chrome Web Store **Privacy** page.

### Remote code

**No, I am not using remote code.**

Evidence (checked against the submitted `dist/` bundle): all executable
JavaScript is packaged in the extension, with no `eval`, `new Function`,
`importScripts`, or remotely hosted script reference. WebSocket traffic goes
only to the local Hermes gateway (`localhost:7788` / `127.0.0.1:7788`). The
background worker can also fetch encrypted attachment bytes from the
manifest-allowlisted Slack and Discord file hosts. Those responses are handled
strictly as data and are never executed as code.

### Data usage — categories to check

- [x] Financial and payment information — wallet addresses, networks,
      transaction requests, signature requests.
- [x] Authentication information — pairing codes and WebAuthn/passkey material.
- [x] Personal communications — agent chat and registered Slack/Discord messages
      and attachments.
- [x] Website content — Slack/Discord content and connecting-site Web3 request
      data.

Leave **unchecked** (extension does not collect these): Personally identifiable
information, Health information, Location, Web history, User activity. (User
activity is a judgment call — Mordred responds to user-initiated wallet/RPC
actions but does not monitor clicks, keystrokes, scroll, or the network; leave
unchecked unless the product owner decides otherwise.)

### Certifications — check all three (all true)

- [x] Do not sell or transfer user data to third parties outside approved use
      cases.
- [x] Do not use or transfer user data for purposes unrelated to the single
      purpose.
- [x] Do not use or transfer user data to determine creditworthiness or for
      lending.

### Privacy policy URL

Publish `PRIVACY.md` (repo root) and enter its public URL, e.g.
`https://github.com/mordredagent/mordred-extension-dist/blob/main/PRIVACY.md`
(confirm the repo is public and the file is pushed before submitting).

## Submission TODOs

- [ ] Recheck the exact submitted manifest and bundled network endpoints.
- [ ] Confirm every applicable Dashboard data category with the product owner.
- [ ] Confirm whether any analytics, diagnostics, or server-side retention has
      been added outside this distribution repository.
- [ ] Confirm the Dashboard declarations for sale, transfer, advertising,
      creditworthiness, and purposes unrelated to the extension's single
      purpose.
- [ ] Publish and enter an approved privacy-policy URL if the Dashboard requires
      one.
- [ ] Verify that no remotely hosted executable code is used.
- [ ] Have the final declarations reviewed by the person responsible for the
      product's privacy and legal commitments.
