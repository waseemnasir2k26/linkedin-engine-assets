# Changelog

All notable changes to this project are documented in this file.

## [2026.11] - 2026-12-01

- November 2026 maintenance release (2026-12-01): documentation only, no code changes. Last code commit: 2026-08-10.
- Security: full-history secret scan (gitleaks) found no live secrets; Dependabot alerts and security-update pull requests are now on.
- Backup: full mirror of the repository verified on 2026-11-30.

## [2026.10] - 2026-10-12

- Public image host for the LinkedIn campaign run from the private `linkedin-engine` repo; scheduling CSVs reference these 28 files by raw URL. Contents: `day01/` (8) and `day06/` (10) carousel slides, `day02/` and `day08/` single cards, `day04/` photo, `week2/` (7 post images).
- October 2026 review: tree and history re-checked; no images added, removed or re-encoded. Last asset commit is still 2026-08-10 (week-2 images).
- README fixed: it contained only a stray local scratchpad file path (a leftover from the previous release run); replaced with a short description of the repo layout and purpose.
- Known gaps: no LICENSE; the repo is public and filenames/photos identify people, places and dates, so it suits only this campaign; asset naming is campaign-day based and does not generalise.

## [2026.09] - 2026-09-16

- Maintenance review of linkedin-engine-assets — the public image host for the LinkedIn campaign run out of the private `linkedin-engine` repo; the scheduling CSVs reference these files by raw URL because GHL needs publicly reachable image links.
- Contents: 28 files only — `day01/` and `day06/` carousel slide PNGs (8 and 10 slides), `day02/` and `day08/` single-image cards, `day04/` photo, and `week2/` with the seven week-2 post images (cafe/work photos, two DJI drone frames, an event portrait).
- Status: pure asset repo — no code, no build, no package manifest, no README. Last change August 2026 (week-2 post images).
- Reviewed September 2026: README added, CHANGELOG started, versioned as v2026.09. No images added, removed or re-encoded.
- Known gaps: no README before this release and no LICENSE; the repo is public and the filenames describe the photos (people, places, dates), so it is not suitable for anything that needs to stay unattributed; asset naming is campaign-day-based, so it does not survive being reused outside that one campaign.
