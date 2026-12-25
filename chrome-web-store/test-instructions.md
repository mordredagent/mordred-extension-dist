# Chrome Web Store reviewer test instructions

This file is the repository template for the Dashboard's **Test instructions**
section. Do not commit reviewer credentials, pairing codes, workspace tokens,
private channel names, or other secrets. Put reviewer-only values directly into
the Dashboard immediately before submission.

## Reviewer prerequisites

- Chrome 116 or later (the extension uses the side panel).
- A Mac with Apple silicon where hermes-mordred is installed with
  `Mordred.pkg` (it registers the native host this extension uses), or a
  reachable hermes-mordred gateway whose address the reviewer can type.
- A non-production Web3 test site and test wallet/network only if wallet signing
  must be exercised.

## Draft test flow

1. Install Mordred and click its toolbar icon. The side panel opens.
2. On the Mac with hermes-mordred, confirm that the side panel connects by
   itself and that the Mac shows a Touch ID approval with the same code as the
   side panel. Approve it. (Without the Mac, the side panel shows a download
   button for the installer; choose "Already installed? Connect" to enter a
   gateway address.)
3. Start a new conversation from the header, send a message, and confirm that it
   receives a response.
4. On the home page, type a word from an imported conversation in the search
   field and confirm that the results page opens. Type a sentence in another
   language and confirm that its translation appears above the results.
5. The selection panel is off by default. Turn it on with the switch in the side
   panel's header; a short guide explains it. Then select a few words on any web
   page and confirm that the selection panel opens with related results (or an
   empty result).
6. Open the approved Web3 test page, request a Mordred wallet connection, and
   confirm that Mordred shows an approval prompt before exposing the account.
7. Submit a harmless test-network signing request and confirm that its details
   are shown in the approval window before Hermes signs or rejects it.

## Values to add privately in the Dashboard

- [ ] How the reviewer obtains or reaches the dedicated Hermes gateway.
- [ ] Any reviewer-only installation command or download URL.
- [ ] Approved Web3 test page, test network, and funded test-only wallet steps.
- [ ] Expected results and known limitations for the submitted version.
- [ ] Support contact for review questions.

Never direct reviewers to production credentials, real funds, private customer
workspaces, or irreversible blockchain transactions.
