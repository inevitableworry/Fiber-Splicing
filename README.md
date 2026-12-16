# Fiber Splicing Tracker · v0.2

[Open Fiber-Splicing on GitHub Pages](https://inevitableworry.github.io/Fiber-Splicing/)

## Fiber map
- Choose any of the 112 supplied RPL2.GSMDF1/2.01/02.01–28 standing-rack labels and U1–U52.
- Each U contains four cassettes A–D, with 24 local fibers each. The unit-wide numbers are 1–96. Twelve duplex LC positions are displayed per cassette: odd RX above even TX.
- Choose a girth line and explicitly assign each of its two physical U positions to half 1 or half 2. No physical assignment is inferred. Sixteen groups of twelve give 192 lines; four additional lines are available but not assigned to a group. Line assignments are device-local and saved splice events include the assigned line and half.
- Select a fiber and save its splice status, actual splicer name, room, path, OSE cabinet, tray/splice ID and note.
- Failure review shows the exact matched fiber and its latest splice record, or clearly identifies an unlinked failure. Review conflicts separately. Splicing and test results remain independent.
- Technician review counts current completed splices and their matched pass/fail/conflict/untested results. This is a diagnostic review aid, not evidence of fault. Test snapshots do not establish the actual time of each test relative to a repair.

## Test integration
Port-Test's existing interface and snapshot format are unchanged. The standing rack's **title** in Port-Test must exactly match the selected RPL2.GSMDF label (case-insensitive); verify the physical rack, U and polarity first. Matching uses the existing array index (U−1) × 96 + unit fiber −1. No results are attributed based on partial names, tray guesses, or unmatched records. If multiple saved testing devices report both pass and fail for a fiber, the view marks a conflict rather than guessing which is correct.

### GitHub Pages / local mode
Both Pages apps share the same origin (inevitableworry.github.io). Fiber map reads the existing Port-Test local saved rack collection on that origin, including changes from another tab. This is the same browser/profile only. The original tray tracker remains local. Fiber map records and girth assignments are also local; original tray backup does not include fiber records. Do not clear browser storage until records are independently preserved. The public repositories contain application code, never team records.

### Private central mode (multi-device)
Use only an employer-authorized internal deployment, not the open internet. The existing Port-Test Flask service stores test snapshots in SQLite and now also stores append-only individual splice events. The new routes are /api/splicing/location, /api/splicing/event and /api/splicing/training. On the authorized server, check out both repos and set FIBER_SPLICING_HTML to the absolute path to Fiber-Splicing/index.html, along with the existing PORT_TEST_ORIGIN, PORT_TEST_ADMIN_PASSWORD and PORT_TEST_DB settings described in Port-Test's README. Restart the Flask/Waitress service and visit the same internal origin at /splicing/. Testers must use the existing Port-Test app on that same private origin. Local GitHub Pages data is not automatically transferred to a different origin. Pending private-mode splice writes queue locally and retry while the Fiber map is open.

The internal private network is the worker access boundary. Other splicers' names and team training totals require the existing Port-Test Admin authorization (unlock Admin on the internal Port-Test page, then refresh the splicing review). Names are self-reported, not verified identities. Use employer-approved data handling, database backups, retention and access controls; never commit the database or credentials.

## Original tray tracker
Open Splicing, enter Room / Path / OSE Cabinet / Tray, and mark progress or add notes. Records and Settings retain the original tray search, CSV export, profile and backup/restore functionality.

## Verification
JavaScript syntax has been checked. Port-Test backend regression tests are in test_server.py; run python -m unittest test_server in the Port-Test checkout. Live deployment and field mapping require site verification.
