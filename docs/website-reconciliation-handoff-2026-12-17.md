# CTI Website Reconciliation — Implementation Handoff
Checkpoint: 2026-12-17

## Objective
Reconcile the production website, public databases, original and processed assets, and administrative tools into a consistent maintainable system. Preserve approved content and production functionality. Keep private contact data outside public GitHub.

## Proposed structure (not yet verified as approved/current)
Preserve root index.html; organize site/html/{heritage,biography,resources,rabbi}, site/images, site/css, site/js, assets, content, admin, cloudflare. Confirm the original plan and destination repository before moving anything. A separate synagogue-owned repository was discussed; its current status is unverified.

## Checkpoint
Verified on GitHub: root index.html, archive-presidents.html, content/leaders.json, content/meldados.json, admin/index.html exist. Proposed site/html/heritage/archive-presidents.html was not found. Admin dashboard links to email, mailing list, schedule, events, leadership, archives, timeline, newsletter upload/archive, Meldathos add/view/notifications, Torah studio and site colors. Presence does not establish functional testing.

Reported prior work: leadership database and permanent IDs; 600x800 thumbnails and originals; founders/presidents integration; archive/gallery templates and acknowledgements; Dec 11 audit of archive 042/043 and duplicate entries; private relational contact database development. Joseph Gibely II thumbnail moved from assets/new to assets/biographies/CTI-BIO-026/CTI-BIO-026-THM.jpg and verified 600x800. Recheck live rendering if needed. Meldathos research ongoing; historical Oct 30 baseline reported 285 matching IDs, 34 verified links present, 8 needing investigation; not a current count.

Planning estimates only, not measured: public functionality 85%, database-driven architecture 80%, historical archive 75%, admin 80%, Meldathos 65%, private contacts 55%, asset/dependency reconciliation 50%, restructuring/migration 15%. Replace with measured audit results.

## Implementation sequence
1. Inventory repository paths, sizes, hashes and purposes; confirm branch/head and destination repository.
2. Build bidirectional dependency audit for public databases, HTML, CSS and JS; identify missing references, orphan assets, duplicates, temporary files and original assets.
3. Reconcile verified mismatches; preserve originals, provenance and permanent IDs; quarantine only confirmed obsolete files. Do not delete merely because a file has no direct reference.
4. Complete database-driven templates and eliminate unnecessary hardcoded duplication.
5. Stage structural migration separately, preserving URLs or redirects and all dependencies. Do not switch production until approved.
6. Test public pages and admin workflows, permissions, archive/gallery navigation, images, search and links; document acceptance and rollback.

## Next action
Start with read-only inventory and dependency audit, produce a discrepancy register with evidence and proposed actions. Confirm original reconciliation plan and current migration branch before implementation. No Siddur Intake work belongs in this thread. Do not expose private contact records or credentials.

## Limitations
This is a checkpoint derived from the conversation and limited GitHub inspection, not a full repository audit. Original plan document and migration status have not been independently verified. No production changes were made during the status review.
