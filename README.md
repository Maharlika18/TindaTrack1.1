# TindaTrack (Aureon PH)
Profit and inventory tracker for Shopee, Lazada and TikTok Shop sellers. Android tablet and phone.

## Before you build
1. Edit `www/config.js`: put your full name on GCash/BPI, and change `secret` to your own private text.
2. Upload this whole folder to a new GitHub repo (see steps in chat).
3. GitHub > Actions > Build APK > Run workflow. Download `TindaTrack-APK` from the run page.

## Activation codes
Seller sends the Device ID and payment reference. You check the payment, then run:
`node tools/make-code.js DEVICE_ID 30` (30 for monthly, 365 for yearly) and send the code back.

## Run in a browser to preview
`npx serve www`

## Updating an installed app (v1.1.0+)
The APK is now signed with `tools/debug.keystore`, which is kept in the repo, and the version number goes up on every build. Sellers can install a new APK over the old one and keep their data. Do not delete or replace `tools/debug.keystore`.
Sellers who installed a version before 1.1.0 must uninstall once. Before that, they use Settings > Backup > Save backup, then paste it into Settings > Backup > Restore after reinstalling. The plan is not restored: they send you their new Device ID and you issue a new code.

## What changed in 1.1.0
- Phone layout: bottom tabs (Home, Orders, Products, Stock, Reports, More), tables become cards, bigger forms, floating "+ Sale" button.
- Keyboard no longer hides the bottom tabs behind your typing.
- Backup and restore in Settings.
- Tablets look the same as before.
