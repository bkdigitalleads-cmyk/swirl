# Swirl change log

Newest first. One entry per commit: date, version/build, what changed and why.

- 2027-01-01: Website only, no app build (app.json still 1.1.4 build 9; branch claude/site-dashes, pull request, merged on Brian's word the same evening). Every em dash on the site pages is gone (docs/index.html docs/privacy.html): each one became a comma, a colon, a full stop or a pair of brackets, and the page titles use a bar before the app name. No sentence changed its meaning; the privacy page says exactly what it said.
  - Why: the Jan 1 health check found the site text still carried em dashes (the rule for text other people read is none).
  - Noticed, not changed: The front page says "Swirl Pro unlocks"; the newer apps avoid that word.
  - Checked: no em dash or &mdash; left in the changed pages (script count), the page's structured data still parses, tag counts unchanged, npx tsc --noEmit passes. .eas/workflows/deploy.yml does not list these files, so the merge starts no EAS build.
- 2026-12-28: Version 1.1.4 build 9 (from 1.1.3 build 8; branch claude/keyboard-tasting-notes, pull request, NOT merged). The keyboard no longer covers the Tasting notes box.
  - What changed: src/screens/TastingForm.tsx only (the form's ScrollView takes `automaticallyAdjustKeyboardInsets`, the KeyboardAvoidingView is off on iOS so the two do not both move the page, and the Tasting notes box gets `scrollEnabled={false}` so the page scrolls, not the box). app.json: version 1.1.4, ios.buildNumber 9.
  - Why: in the simulator sweep of Dec 27 the page jumped up and the Tasting notes box was hidden while typing. The patch is the one tested there (pictures: swirl-notes-behind-keyboard-before.png, swirl-notes-after-fix.png), applied unchanged.
  - This build is to be made on Brian's Mac, not in Expo's cloud. When the pull request is merged after that, the merge commit message must carry `[eas skip]`, or the EAS workflow builds number 9 a second time and the upload fails. The store listings for 1.1.4 (ten where there were three) are entered in App Store Connect, not here.
  - Noticed, not changed (same sweep): AUDIT.md number 4 is still open and was seen again (the red X on a photo deletes it at once, Cancel does not bring it back); "More PRO" on the photo row does nothing until Save, then the upgrade page appears with the rating question on top of it for a first wine; the PDF has no top margin after page 1 and can cut a wine in half between pages.
  - Checked: npx tsc --noEmit passes with no errors. Nothing that touches Pro status, purchases or the database was changed.
- 2026-11-03: Website only, no app build (app.json still 1.1.3 build 8). Support address on the website changed from the personal Gmail to bkdigitalleads@gmail.com in docs/index.html, docs/privacy.html. App source, app.json and store/ untouched; the in-app support address changes in the next release.
  - Checked: .eas/workflows/deploy.yml only runs on pushes to main that touch app.json, eas.json, package*.json, App.tsx, index.ts, src/ or assets/, so this commit (website files and NOTES.md only) starts no EAS build or submit. git grep shows no brianwkershner left in the changed files.
- 2026-10-15: Added CLAUDE.md, AUDIT.md (read-only bug check from Cowork) and this log. No app code changed. Live version 1.1.3 build 8.
