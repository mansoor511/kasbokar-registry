# KasboKar · Activation Registry

This repository stores the issued KasboKar Pro licences and their status
(`registry.json`). The desktop application reads this file to recognise a
computer that was already activated before Windows was reinstalled and to
restore its hardware-bound licence key automatically.

- Licence keys are signed offline with the seller's RSA-2048 private key and
  are bound to one computer's hardware fingerprint. This registry cannot create
  or modify a valid key.
- The application only reads the published `registry.json`. Entries are added
  and updated through the seller's licence generator tool, which holds the
  GitHub token locally in the seller's browser.
- `status` is `active` or `revoked`. A revoked licence is removed from the
  computer on the next successful sync.
- This file is public so that installations can fetch it without credentials.

Do not edit by hand unless recovering a backup.
