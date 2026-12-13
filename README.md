# Fiber Splicing Tracker

Version 0.1 — mobile-friendly web tracker inspired by Port Test (MDF Rack).

## Use
1. Open the Splicing tab and enter Room, Path, OSE Cabinet and Tray.
2. Select Open / add tray. Existing matching trays are opened instead of duplicated.
3. Mark a tray Pending, In progress, Complete or Issue; add notes as needed.
4. Enable the next-tray guide to advance after completion.
5. Use Records to find, reopen, delete or export trays. Settings contains the technician profile and JSON backup/restore.

## Hosting
In this repository, open Settings > Pages, choose Deploy from a branch, select main and / (root), then Save. Once GitHub Pages deploys, open https://inevitableworry.github.io/Fiber-Splicing/ . Alternatively, open index.html locally in a modern browser.

## Storage and scope
All records are stored locally in the browser. No server, account authentication, multi-device synchronization, pairing, or administrator dashboard is included yet. Use JSON backups to move records manually. No fixed tray count or fiber numbering is assumed. Avoid entering confidential data unless authorized. The public repository contains only application code, not saved browser records.
