# Family Photo Archive — Project Plan

Owner: George Clay. PM: Claude (this Cowork chat). Coding: Claude Code on the Windows laptop and on the Mac mini.
Spec: `photo-archive-build-prompts.md` (the 12 build prompts). This file records what changed after looking at the real data, the decisions made, and the phase plan. Phase prompts are written one at a time from this file when each phase starts.

Last updated: 2026-11-05

---

## 1. What the data actually looks like

Surveyed 2026-09-01. The spec assumed ~5,000 images with ~3,000 scans. Reality:

| Source | Files | Notes |
|---|---|---|
| `D:\Photos` | 11,589 JPG | Export from a photo app. Folders `_YYYY-MM` (2004-01 → 2024-11) plus one `Scanned` folder (19 files). All filenames are `f<number>.jpg`. No videos, no RAW. 2005–2010 hold ~10,800 of them. |
| `D:\Scanned Photos` | 5,279 (5,112 JPG + 167 TIFF) | `Batch 00001`…`Batch 00045` plus named folders (`Chuck and Lola Wedding`, `Shannon and George Wedding`, `Carol and John Wedding`, `George Clay - Navy`, a `High Quality` subfolder). Three filename styles (`2025-10-29-07-11-0001.jpg`, `IMG004.JPG`, `IMG_20251111_0002.tif`). Scan resolution varies. Scanning continues. |

Total ≈ 16,900 files, roughly 3× the spec's estimate.

**Progress (2026-09-07):** Ingest complete — 1,944 files in `D:\Photos` were byte-identical to scans and recorded once under the scan's provenance. Triage complete — **12,821 keep, 1,016 junk, 0 private**. Back pairing review complete (826 accepted, 570 rejected). Phase 4 dedupe built and running against the keep set with back-shaped photos excluded: **129 pending groups** over 12,232 eligible photos (119 pairs, 6 triples, 2 quads, 2 fives; min-distance histogram peaks at 0/6/8). Elapsed ~4 min. George's 30-group review pending.

**Progress (2026-09-07):** Dedupe complete (129 groups resolved). Back pairing complete — **826 backs**. Phase 5 inference service live on the M4 (`Georges-Mac-mini.local:8500`, LaunchAgent, Qwen3-VL-8B-4bit + InsightFace buffalo_l). Measured throughput on the M4 after per-endpoint image sizing (1024 px for classify/describe/date, 1536 for backs/faces): classify 8.5 s (~30 h), describe 9.1 s (~32 h), estimate-date 11.9 s (~42 h), transcribe-back 18.7 s (~4 h over 826 backs), detect-faces 0.19 s (~40 min). Batches run unattended on the mini (upload → inbox → queue survives restarts → results collected by the laptop when it is on). Blackout `Tue/Fri 04:30–07:30` set provisionally — no scheduled job was found on the mini; George to confirm with `sudo crontab -l`. Memory guard pauses batches if Ollama or anything else takes the RAM.

**Progress (2026-09-14):** Phase 9 landed on `main` in eight code commits (visibility → read APIs → write APIs → groups → sync → contributions → desktop → verification). Web tests 61/61 green, desktop pytest 188/188 (1 skipped), shared migrations smoke 3/3. New migrations `phase-9-groups` (`groups`, `group_members`, `photo_groups` with soft-delete + `updated_at` triggers for LWW sync) and `phase-9-contributions` (`contributions`, `contribution_files` with dedupe fields, `approved_group_ids` per file, `is_video` flag). The `photo-back-orphan` migration's `down` now aborts with a clear message when orphan backs exist so they can never be silently deleted. Verification setup: `D:\Contributed\` with icacls-deny on the root only so `_incoming/` stays writable for the append-only pull; web `PHOTO_DIR=C:\Photos-web-local\`; shared service token recorded in `GC.md`; `Clay Family` group created with George as moderator and a test-contributor member; port 8090 open on the Private firewall profile. Full push in flight against the shared local Postgres (`photoorg`) — 13 257 non-private/non-junk photos scheduled to sync.

**Progress (2026-09-15):** Phase 9 closed. The phone-on-LAN upload test could not connect and was **deferred to the live domain** — it is now verification step 2/4 of Phase 14. **Phase order changed: 14 (deploy) runs next, before 10 (pages)**, so every remaining phase is tested on a phone against `https://cyberdinosaurs.com`. Prompt: `prompts/phase-14-deploy.md`. **Phase 14 deploys the site with metadata + one test group's files only.** The full 28 GB file push is deferred until the mini's classify/describe/date jobs finish and Phase 7 (cleanup) has replaced the working copies it will replace — otherwise most files would be pushed twice. VM disk (30 GB, 19 free) is enough for the test set; grow to 80 GB before the full push.

**Progress (2026-09-27):** **Phase 7 (scan cleanup) built and green — not yet run on real scans.** Desktop pytest 291/291 (+1 skipped), web 151/151, one new migration `phase-7-cleanup` (up and down both exercised). New `desktop/src/photoarchive/modes/cleanup/` (analyse / geometry / ops / render / repo / accept / split / job / report / remote / ui), two CLI entry points (`run_cleanup`, `cleanup_report`), and 6 new test files (geometry, analyse, accept, split, report, ui, remote) plus tombstone tests on both sides. Scope measured against the live DB: **4 095** scans in scope (3 947 JPEG / 148 TIFF, up to 93.7 MP), 3 666 with faces, 4 187 labelled faces on scans, 54 batches, 639 back-shaped scans excluded, `orientation` NULL on every in-scope scan (so display frame == raw frame). **Verification steps 2–4 are blocked on the `D:` drive being attached** — masters, `WORKING_DIR` and `CLEANUP_DIR` all live there and only `C:` is mounted; batches 00001–00005 (~380 photos, not the ~250 the prompt guessed) are the first run once it is back. Three real bugs found by the tests on the way: a black scanner bed masking in as one whole-scan print (HSV saturation on near-black noise), a live `QThread` dropped when a preview render was replaced, and a preview landing wiping the last decision off the status bar.

**Progress (2026-11-10):** **Phase 13 fix-ups 2 and 3 closed — the description loop works on the live site.** George pushed on 9 Nov from the Sync tab (143 grouped files, 283 MB, 753 s), so every photo's description is on the site. **Admin edit:** George changed #4085's description on the site (`photo.description.edit`, 'Patty Taylor at the Seattle Air and Space Museum.'); push (pulled first, 9 facts) → writer 5 due, 5 written → push (5 files) — Explorer shows it as Subject. **Member suggestion:** as the test contributor (`georgefclay+phase14@gmail.com`) George suggested 'Douglas on the porch with Turk.' for #14470 (his first attempt was never submitted: opening another panel drops unsent text), accepted it from the queue; Pull confirmed values (8 facts) → writer 4 due, 4 written → push (4 files). `job_runs` 48 and 52 marked `failed` with notes, like 42. Still open (§5 item 23c): the web-born test album 'Testing 2' is live and now titles #14470 in Explorer.

**Progress (2026-11-16):** **Development moved to the desktop** (`prompts/ops-move-to-desktop.md`, Phase A on the laptop 2026-11-15, Phase B here). The laptop's databases are renamed `photoorg_retired_20261115` / `photoorg_web_retired_20261115` (cold backup, nothing there can push); the dump `D:\PhotoArchive\migration\photoorg-final-2026-11-15.dump` stays on D:. The desktop runs **Postgres 18.3** (the laptop was 16.11): `photoorg` restored from the dump — every count identical to the laptop's at dump time (photos 14,470, live keep/private 12,690, faces 23,464, suggestions 34,901, audit_log 129,078, …), migration head `phase-12-download-export`, `migrate:up` a no-op, new `system_identifier` 7618623477443291636. `photoorg_web` rebuilt by the documented procedure (35 migrations with `PHOTOORG_DB_ROLE=web`, 2,827 nicknames, id-floor OK); `photoorg_test` via `test:setup`. Python 3.12.10 and exiftool 13.59 installed with winget (the desktop had neither). **The icacls denies on D: named the laptop's account SID and bound no one here — `D:\Photos` and `D:\Scanned Photos` were writable** until the documented denies were re-applied for this machine's `George` (masters, contrib root, uploader folder, batch `1`); the guard probe now reads all three roots read-only and `_incoming/` stays writable. `check_working_files --dry-run`: 12,690 + 850 OK, every post-condition 0. Desktop pytest 784 passed / 1 skipped (after capping Pillow — §5 item 27), web 256/256. Mini `/health` ok from here. Sync from the desktop: pull (0 contributions) → push, 0 failed stages, 13,294 photos, **0 files**, 222 s, per-table counts identical to the laptop's last push; `/sync/status` unchanged (photos 13,310, faces 23,464, photo_groups 143). Metadata writer: 4 due, all grouped — the "Testing 2" photos (§5 item 23c), still to write + push.

**Progress (2026-11-06):** **Phase 13 fix-up 3 (Windows fields, sentence-first caption) built, tested and written into every file.** Explorer's Title / Subject / Comments read the `IFD0:XP*` fields first, and that was checked through the Windows shell itself on a scratch copy before any code changed: Title = albums (a scan's locator, else nothing), Subject = the AI sentence, Comments = back of print + date note, with `ImageDescription` keeping the full caption for other tools. The caption now reads `… (AI-generated)`, back, date note, People, Albums; albums are keywords too. `PAYLOAD_VERSION` 2 and a new `XMP-photoarchive:PayloadVersion` let the census list someone else's value in a field the archive took over later. The writer now takes several multi-line values per file. One real bug was caught on the way: the audit summary's `people` would have listed albums. pytest 784 passed / 1 skipped. **Dry-run census** (`job_runs` 51, 639 s): 12,690 due, 0 skipped, 0 failed. **6 files carry hand-typed titles that the write will replace in the working copies** (the masters keep them): #675 and #3745 'Lola Brown Clay' (– 'Winter 1949'), #3788 'Michael and Mark Morgan' / 'Ages 3 and 1', #3789 'Susan Boots Wedding' / 'Susan Boots first Wedding', #3790 'Cummins Family 1962' / 'Kaye, Freda, Alfred, Reuben, Mary', #6249 dc:title 'x-default'. Worth carrying into albums, descriptions or names by hand. The first full write (`job_runs` 52) was killed for low system memory before any file was written. The re-run with everything else closed **wrote all 12,690 in 2,515 s, 0 skipped, 0 failed**; the second run found 0 due and `check_working_files --dry-run` was clean. Read through the Windows shell: #3919 (TIFF scan, back + album) Title 'George Clay - Navy', Subject the sentence, Tags the album, Comments the back; #1 (scan, neither) Title 'Batch 00001 #001'. **One thing the spec could not have:** when `XPTitle` is absent, Explorer fills Title from the caption (any of the three caption fields; a blank `XPTitle` counts as absent; tested on scratch copies), so the 8,575 album-less digital photos show the AI sentence in Title as well as Subject. **George's call (2026-11-06): leave it** — the sentence now leads the caption, so it reads cleanly. No push, no VM deploy (desktop only); the next push re-sends the 143 grouped files.

**Progress (2026-11-05, evening):** **Phase 13 fix-up 2 (bulk-accept AI descriptions) built, applied, deployed and written into every file.** `3e253e2`. Desktop: `python -m photoarchive.tools.accept_descriptions --report | --apply` and the pull of `photo.description.edit`. Web: **Edit description** for admins on the photo page (`PATCH /api/admin/photos/:id/description`, audit `photo.description.edit`) and **Suggest a description** for members. Most of the loop already existed: `description` was already an accepted kind on `POST /api/photos/:id/suggestions`, the admin accept already wrote `description_ai` with a 409 + Replace, and `pull_confirmed` already applied `photo.description.set`. Tests: desktop 775 passed / 1 skipped (+7, including an end-to-end loop through the real server: member suggests → admin forces → push pulls → writer-due → file re-written → pushed back; then an admin direct edit), web 256 passed (+4). **Applied on `photoorg`** (batch `824209870881485ea413ec636982ef8a`): **12,637 accepted, 256 import rejected** in 78 s. The second run found 0 due. 40 AI rows on junk/deleted photos stay pending. No photo had two AI rows. Search checked: photo #1's words moved to weight A. Writer: 12,641 due (12,637 + 4 never-written contributed photos #14468–14471). The first full write was killed for low system memory after 2,234 files (0 failed; `job_runs` 48 left `running`). The resume (`job_runs` 49, browser closed) **wrote the other 10,407 in 2,191 s, 0 skipped, 0 failed**; afterwards 0 due, and `check_working_files --dry-run` post-conditions are all 0. Read back: scan #1 and digital #4096 both carry their `AI-generated description:` line. **VM deployed** (`c3a1f75` → `3e253e2`, dump `photoorg-2026-11-05.dump.gz`, no migration, `/healthz` ok). **Not pushed** (George: no push to production yet). **Open for George:** the push (143 grouped files re-send), verifications 3 (Windows Properties) and 4 (the live loop). Details in §5 item 19.

**Progress (2026-11-05):** **Phase 12 closed.** Verifications 2 (Album 6 zip on the phone, 139 files in 65 s), 3 ("Everything I can see": 139 files + 12,547 in `MISSING.txt`, ready email, and the 72-h expiry done for real by the cron sweep) and 5 (web album created, re-ordered, renamed, a photo removed — each pulled down; Album 6 renamed on the desktop and pushed) all passed; 4 (export + restore) passed 2026-10-30. The first real phone upload went end to end and found four Phase 9 faults in the contribution path, all fixed: the contrib root's deny refused new uploader folders, the commit lock (briefly) locked George out of the folder, Triage hid freshly ingested photos, and ingest dropped the approved groups. The four uploads are live in Clay Family. Deferred: page latency during a long zip job (needs the full file push). Desktop 769 passed / 1 skipped. **PM review (2026-11-05): accepted** — the report and the repo match the prompt's acceptance items (incl. the Answers' additions: `bytes_estimate` counts only files on the server, web-born suggestions in `db/web/`, export survives an unreachable server); the latency deferral and the test leftovers are §5 item 23.

**Progress (2026-10-30, later):** **Phase 12 in Claude Code with GO.** Code's questions answered in the prompt: Q0 disk deferred (guard stays on; `bytes_estimate` counts only files on the VM); Q1 web-born albums read-only on the desktop, verification 5's desktop rename moved to Album 6; Q2 new service-token `GET /sync/export/web_only` feeds `db/web/*.csv` (comments, likes, groups, members, users sans secrets, contributions; web-born suggestions if they truly never pull down; VM unreachable = note, not failure); Q3 export holds top-level `Private/`, junk in dump only, 850 backs under `backs/`; Q4 no download cap (audit + monthly report). Six smaller decisions approved as written (hourly sweeper + startup sweep, `return_to` on `magic_links`, `album_photos` edit-stamp pair for web membership/order edits, People-tree naming, single-photo path, unlimited immediate streams).

**Progress (2026-10-30):** **Phase 13 fix-up 1 (date hygiene) built, applied and verified.** `date_hygiene --report`: 9,646 ingest-sourced confirmed dates, 24 flagged — rule a (scan) 21, b (unset camera clock) 3, c and d 0. Applied a+b through the audited `dates.repo.unconfirm` (the value goes, not just the flag; old value kept as a pending `date` suggestion; one `photo.capture_date.unconfirm` row each): 24 cleared, 3 folder-month suggestions added. Writer re-run: exactly the 3 digital photos due (#4096–4098), 0 scans due, 0 scans carry a date; second run 0 due. **Clear confirmed date** now exists on the desktop (Faces preview → Suggestions) and the web admin photo page (`POST /api/admin/photos/:id/capture_date/clear`), and a web clear comes down through `pull_confirmed`. Ingest no longer confirms a scan's EXIF date, an unset camera clock or an implausible date (after the file's mtime + 1 day, or before 1826) — each arrives as a suggestion. **The GUI push that vanished is explained**: the Sync tab's `finished` handler was a lambda, which PySide6 runs on the worker thread, so it touched widgets off the GUI thread and the process died with no traceback as the push finished. Fixed with `@Slot` methods, one job slot, close-confirm + join, stage/memory logging, excepthook, a Qt message handler and `faulthandler` → `crash.log`. VM: 139/139 grouped photos at `synced_file_version = file_version` — Phase 13's closing number. Desktop 727 + 2 passed / 1 skipped, web 211 passed. **Deployed the same day** (fresh dump, `f348921` → `04a4b33`, no migration, restart, `/healthz` ok, `id_floor.ok`); the 24 un-confirms reach the VM on the next push. Next: Phase 12.

**Progress (2026-10-29, later):** **Phase 13 built, written and deployed in one day.** Metadata writer (exiftool, named-face regions in the stored-pixel frame, owned tags replaced wholesale) verified on Batch 00033, then the **full write of all 12,686 photos** (one low-memory kill resumed cleanly; six files with faulty XMP written past with `exiftool -m` and noted in the audit); `phase-13-metadata-writer` migration deployed to the VM (`32ff5c2` → `f348921`, fresh dump first). Phase 13 closes on George's next push, which re-sends the 139 grouped photos' files with their embedded metadata. **Fix-up 1 (date hygiene)** is queued: ingest had confirmed EXIF dates on 21 scans (scanner clocks) and digital photos with unset camera clocks — an audited un-confirm tool, a Clear-confirmed-date edit path, and an ingest guard. **Phase 12 prompt written** (see its section). Order now: fix-up 1 → Phase 12 → George's group bulk-assignment.

**Progress (2026-10-29):** **Phase 15 deployed and closed — the VM is current for the first time since Sep 17.** The three-week block was a false premise: §5 item 17 recorded that Code could not write to the VM, so the deploy waited for George, and when he said *"I'm not going to do the deploy, you are"* the attempt went through with no refusal at all. Runbook as written — fresh `ops/pg_dump_photoorg.sh` (06:50 UTC), `git pull --ff-only` `a2732c7` → `ca0dcf0` (21 commits), `shared` `npm ci` + `migrate:up` (**`phase-7-cleanup`, `phase-15-corrections`, `phase-15-fixup-1` in 0.7 s**), `web` `npm ci --omit=dev`, `systemctl restart`. Verified: `photo_masters_path_region_unique` and `photo_masters_sha_region_unique` replaced the global `master_path` unique that had been answering 500 since Sep 17; `/sync/status` → `id_floor.ok`; public `/healthz` 200. **Then the first clean push in 25 days: 13,290 photos, 13,533 masters (49 of them split children — Phase 7's splits reached the site at last), 23,464 faces, 34,822 suggestions, 845 backs, 253 album_photos, 0 failed stages, 255.9 s, 0 files (metadata-only by `files_only_for_grouped`).** Live photo counts match the laptop exactly (12,686 = 12,686) and the app log since the restart is one line: "listening". Pre-flight `check_working_files --dry-run` was clean with every post-condition 0. **Verification 3 done on the live site** through the shipped `corrections.repo` path, not a harness: album #6 → `Summer 1992 (SYNCTEST) - Canada`, push, **read back off `cyberdinosaurs.com/albums` in Chrome**, `undo_batch`, push, read back reverted — four audit rows (78016 `correction.replace`, 78017 `correction.batch`, 78021 `correction.undo`, 78022 `correction.undo.batch`) and `edited_on_desktop_at` carried to the VM with `edited_on_web_at` still null. One real bug found in the prod log on the way and fixed: `views/layout.ejs` reads `user` unguarded, and `express.urlencoded` is registered **above** the session, so an aborted or oversized body reached the error handler with no user local and **the 500 page itself threw** `ReferenceError: user is not defined`. `middleware/layout.js` now defaults `res.locals.user = null`; the regression test trips the real parser with a 40 kB body and was confirmed to fail without the fix. Web 208 passed, desktop 646 passed / 1 skipped. Also corrected: `CLAUDE.md` and `run_push.py`'s own docstring both documented `python -m photoarchive.tools.run_push`, which does not exist — the script lives at `desktop/tools/run_push.py` and that invocation dies with "No module named". **Next: Phase 13** (`prompts/phase-13-metadata-writer.md`), then Phase 12, then the group bulk-assignment.

**Progress (2026-10-08, late):** **Phase 15 built, tested, committed and pushed (2b59e6d).** Desktop 632 passed / 1 skipped, web 197 passed. Verification 2's desktop half is clean on real data — album 6 renamed with a `(TEST)` marker and undone through the real Corrections tab (audit #78009 `correction.replace`, #78010 `correction.batch`, #78011 `correction.undo`, #78012 `correction.undo.batch`; the 139 pending suggestions untouched by choice). The push half and verification 3 wait on the VM deploy, which the auto-mode permission classifier refuses before George ever sees a prompt — **George runs the one-liner Code prepares**. PM review of the diff: the LWW guard is right (`edited_on_web_at` is never in a push's insert list, so the web's stamp cannot regress; the `albums` upsert is still floor-guarded) and the migration is additive and safe for the VM. Three things sent back as **fix-up 1** before the phase closes: `person_name_variants` and `place_aliases` still use real deletes (a removed nickname never leaves the site; `/sync/place_aliases` deletes rows on the web) — both get the soft-delete shape; Phase 15's migration `down` deletes soft-deleted join rows where the `photo-back-orphan` precedent says abort; and two checks (re-add after removal flips the flag; the laptop's search refresh fires on the soft-delete UPDATE). The deploy happens **once, after fix-up 1**, taking `phase-7-cleanup`, `phase-15-corrections` and `phase-15-fixup-1` together; then the first push past `photo_masters` since Sep 17, then the on-site round trips. New §5 item 18: `sync_state.json` pull cursors are not keyed by target web identity.

**Progress (2026-10-08):** **Phase 15 (corrections) in Claude Code with GO.** The last commit on `main` is the 2026-10-04 groundwork (prompt, findings A–C, the corrected diagnosis of the `photo_masters` 500 — no Corrections code yet). Answers 1–7 were given 2026-10-04; Code's later questions 8 (comments have no edit path) and 9 (find & replace scope) were answered 2026-10-08 in `prompts/phase-15-corrections.md` — author/admin comment edit with an "(edited)" marker, web-only; each tier's find & replace stays on the text it owns. The VM deploy (Phase 7 + Phase 15 migrations, current web code) is still step 1 of the phase and has not happened. After Phase 15: **Phase 13** (prompt written) → **Phase 12** (prompt not yet written) → George's group bulk-assignment (item 6), which performs the full file push implicitly.

**Progress (2026-10-03):** Phase 9 fix-up 2 landed (1bdc016): the Canaca correction had been run against `photoorg_web`, not `photoorg`; while verifying, Code found and fixed three real sync faults (a never-updated `person_id` column, one failed stage aborting all later stages, a broken `run_push` entry point). The VM is a migration behind (`phase-7-cleanup`) and its journal has been silent since Sep 17 — both to be fixed in the deploy step of Phase 15. **George's ruling: a typo must never again need SQL to fix. Full stop until it's fixed.** New **Phase 15 — Corrections** (`prompts/phase-15-corrections.md`): find & replace with preview/undo on the desktop, albums editor, inline suggestion editing on the web with LWW both ways, people name edits both ways, and the VM deploy. Phase 15 now precedes Phase 13.

**Progress (2026-10-02, evening):** Phase 7 fix-up 7 pushed and verified on the site (orientation root cause fixed; see §5 item 13). Bulk accept done: 991 accepted, 2,391 clean, 62 pending (61 needs-manual, 1 split). **Phase 9 fix-up 2 done** — the `Canaca` → `Canada` correction is live on the VM (0 rows left, album 6 renamed, search matches 140 photos). Diagnosis: the original `update` had been run against **`photoorg_web`**, the laptop's web DB, not `photoorg`, so push (which only ever reads `photoorg`) had nothing to carry. Both triggers and selectors were already correct — the metadata push is a full re-send every run. Three real faults found and fixed on the way: `/sync/person_name_variants` never updated `person_id`, so a desktop person merge left the web attributing the nickname to the soft-deleted loser; one refused stage aborted every stage after it, so a 500 on `photo_masters` silently stopped `albums`/`suggestions` from ever re-syncing; and `tools/run_push.py` had been broken since fix-up 1 added `state_dir`. **The VM is a migration behind** — see §5 item 17. Next: **Phase 13** (`prompts/phase-13-metadata-writer.md`), then Phase 12, then George's group bulk-assignment.

**Progress (2026-10-02):** Phase 7 closed (see its section). **Order change:** Phase 13 (metadata writer) comes before Phase 12 (download) and before the big group assignment — the writer bumps `file_version` on nearly every photo, so doing it first avoids re-pushing the archive. There is no separate "full push" step any more: `files_only_for_grouped` means files flow to the VM as George assigns groups; the one-time full push happens implicitly when the last group is assigned. Prompt: `prompts/phase-13-metadata-writer.md`.

**Progress (2026-09-30):** Phase 7 built (62282d8), fix-ups 1–3 (colour cast → highlight agreement → tonal ops opt-in; deskew from print edges not the enclosing box; crop content guard + calm mask) and a low-memory loader (505cf3d). Full scope analysed: 3,456 scans → 2,392 clean, 1,064 pending (981 geometric-only bulk-acceptable, 17 splits, 68 needs_manual). Mini VLM jobs all complete and collected. M6 arrived; service move pending. Next: George's Cleanup review, then the one-time full file push, then Phase 12.

**Progress (2026-09-17):** Phase 9 fix-up 1 (web-origin ids) live on the VM: `WEB_ID_FLOOR` = 10¹², all seven tables bigint, sequences moved only under `PHOTOORG_DB_ROLE=web`; push pulls first; web never re-opens accepted suggestions. Found on the way: back images and face crops had never been pushed (0 on the VM) — push now sends backs, web cuts face crops on demand; `/media/display` serves ≤1600 px for phones; two slow queries fixed. Phase 10 foundation committed locally (shared query layer, group switcher, layout, Browse + attention strip); page work in progress.

**Progress (2026-09-16, later):** Phase 6 fix-up 11 landed. Root cause of the `classify` hand-over crash: the Phase 9 local verification push ran the laptop web server against the desktop's own `photoorg` DB, and the sync upsert rewrote every `working_path` (12,677 photos + 826 backs) as a bare basename. Fixed with one working-file resolver, skip-not-abort hand-overs, `check_working_files` repair (now covers backs, post-condition "still bare = 0"), a shared-DB guard in `push()` (`/sync/status` identity check), and a separate `photoorg_web` DB on the laptop. **`classify`, `describe`, `estimate_date` handed over and running on the mini** (~104 h on the M4; M6 swap on 9/22 resumes the queue). Next: Phase 10.

**Progress (2026-09-16):** **Phase 14 done — `https://cyberdinosaurs.com` is live.** Root grown to 80 GB (66 free). 28 migrations on the VM; metadata for 13,257 photos, 23,461 faces, 5,433 suggestions synced; files for one test group (139 photos, Clay Family / Album 6). Postmark round-trip verified (request → approve → magic link) from a phone. Nightly `pg_dump`, logrotate, fail2ban whitelist, Caddy + systemd in place; templates under `ops/vm/`. Open: UptimeRobot monitor, off-site backup, the full 28 GB file push (after Phase 7 + mini jobs). Next: **Phase 10 (pages)**, prompt `prompts/phase-10-web-pages.md`.

**Progress (2026-09-16):** Phase 14 landed. `https://cyberdinosaurs.com` live over TLS, admin bootstrapped, deploy key on GitHub, Caddy site + systemd unit + sudoers + logrotate installed, root FS grown 30 → 80 GB (66 GB free), nightly `pg_dump` cron with 14-day retention, fail2ban whitelist updated. Postmark end-to-end (request-access → approve → magic-link → sign-in) confirmed with `georgefclay+phase14@gmail.com`. Desktop pointed at prod; new `files_only_for_grouped` push flag (default on) sends full metadata but files only for photos in a live `photo_groups` row — 13 257 metadata rows + 139 Clay Family files (Album 6: Summer 1992 — Canada) uploaded in 11 min 43 s (260.5 MB), second push 0 files in 135 s. `/sync/status` counts on prod match the laptop exactly. Off-site backup + UptimeRobot monitor + full-file push queued as TODOs in `GC.md`. Ops templates committed under `ops/vm/`.

Consequences of the survey:

- **Junk is common in `D:\Photos`** (sample: a phone photo of a Windows product-key sticker). A cull pass is required before anything expensive runs.
- **Sensitive images exist** (keys, documents, IDs). They must never reach the web server.
- **Front/back pairing is sporadic.** Backs were scanned only when there was writing, immediately after the front. Most batches are fronts only. Odd/even pairing is wrong; pairing must be detected and reviewed.
- **Folder names carry information.** `_YYYY-MM` is a weak date hint for digital files. Named scan folders describe the event. Both are stored, neither is trusted as fact.
- **TIFF vs JPG duplicates are likely** in the named folders and Batches 32/33/45. Dedupe must match across formats and prefer the TIFF.
- **Both source roots are the masters.** Read-only, never written. The working set is derived from both.

## 2. Decisions

| Topic | Decision |
|---|---|
| Repo | One monorepo at `C:\Programming\Photos`: `desktop/` (Python + PySide6), `inference/` (Python + FastAPI, runs on the Mac), `web/` (Node + Express + EJS), `shared/` (schema, migrations, API contract, nickname seed). George creates the GitHub repo. |
| Database | Local Postgres on the laptop owns everything the desktop app does. The VM has its own Postgres, populated only by the manual Sync button. Same migrations on both. |
| Web frontend | **Express + EJS + vanilla JS**, not React. Matches every other site George runs; no build step. |
| Hosting | Existing AWS VM (Ubuntu, Caddy, systemd, Postgres, Node 24), same deploy pattern as CraftTags: `git pull` + `systemctl restart`. Main disk enlarged for the working set. |
| Domain and email | **cyberdinosaurs.com** (George owns it). `BASE_URL=https://cyberdinosaurs.com` on the VM; Postmark sender signature + SPF/DKIM for the domain at Phase 14; from address `archive@cyberdinosaurs.com`. Site name in the UI: "Cyber Dinosaurs". |
| Inference hardware | Develop on the M4 Mac mini (16 GB) now; move to the M6 (32 GB) on 2026-09-22. Model, host, and quantization are config, not code. |
| Face embeddings | InsightFace (ArcFace) via ONNX. VLM is never used for identity. |
| Privacy | `is_private` flag on photos. Sync skips private rows and files; the API refuses to serve them even if present. |
| Triage | New desktop mode: keep / junk / private, keyboard-driven, with AI pre-sort once inference exists. Runs before dedupe. |
| Folder hints | Ingest stores `source_root`, `source_folder`, `source_filename`, `scan_batch`. Named folders create a virtual album of the same name and a low-confidence event/date suggestion. `_YYYY-MM` becomes a capture-date suggestion with precision `month`, source `import`. Folder name is also written to the working copy's XMP by the metadata writer (Phase 13). |
| Physical location | Every scan keeps a **physical reference**: `scan_batch` (the source folder name, e.g. `Batch 00012` or `Chuck and Lola Wedding`) plus `scan_sequence` (its order within that folder by filename) and `source_filename`. This is how George finds the physical print. It is immutable, shown on the photo detail page and in every desktop review view, searchable, written to the working copy's XMP, and included in the download zip's metadata. When dedupe keeps a phone original over a scan, the scan's physical reference is copied onto the keeper (`physical_ref_note`) so the print can still be found. Backs inherit the front's reference. |
| Rescans | Prints live in envelopes of ~50 per batch in roughly scan order, so batch + approximate sequence is enough to find one. George will rescan important prints at 600/1200 DPI to TIFF later. A rescan is **not a new photo**: ingest matches it by pHash to the existing scan (or George picks the original in the pairing grid), the new file becomes the preferred master for that photo row, the old file is kept as a prior version, and every tag, date, face, comment, and like stays attached. A `rescan_wanted` flag on photos, settable from the desktop and the web (admin), feeds a **Rescan list** report grouped by batch envelope so George can pull them in one pass. |
| Growing archive | The archive is never "done". Master roots are a configurable list (`label=path[:kind]`), so a new drive, a new scan folder, or a phone export can be added in Settings. Ingest, triage, AI jobs, cleanup, sync, metadata writing, and downloads are all incremental per photo; re-running any of them touches only what is new or changed. New material is added by dropping it into a master root (or adding a root) and pressing Ingest. |
| Contributor uploads | Any signed-in user can upload — one photo from a phone camera or hundreds from a desktop folder. Uploads land in a holding area on the VM (`uploads/`, originals never modified; they are masters) with `contributions` / `contribution_files` rows, status pending, visible only to admin and the uploader. Resumable: server skips sha256s it already holds. Admin approval page (mobile-friendly) shows thumbnails, uploader, note, EXIF date, and duplicate warnings (sha256 / pHash vs existing photos); approve or reject per file or batch; rejected files are flagged, never deleted. Approved files are **pulled by desktop Sync** into an append-only master root `D:\Contributed\<uploader>\<contribution id>\` (the pull may create files, never modify or remove; guard + manifest enforce), then go through the normal pipeline: ingest (provenance = uploader) → triage (pre-set keep) → dedupe → AI jobs → sync push. Nothing an uploader sends is public until George approves it and the pipeline pushes it. |
| Groups (access model) | **Groups** are the unit of visibility. Admins create groups (`Clay Family`, `Boots Family`, `<Church>`). Users belong to one or more groups (`group_members`, role `member` or `moderator`); photos belong to one or more groups (`photo_groups`). A user sees a photo if they share at least one group with it; admins see everything. **Unfiled photos (no group) are admin-only** — the 12,800 existing photos start unfiled and George assigns groups in bulk from the desktop (by album, batch, person, year, folder) and from an admin "unfiled" queue on the web. People, places, albums, comments, and likes are global: a person page or search shows only the photos the viewer can see, but comments on a visible photo are shown to everyone who can see it, whichever group the commenter is in. **Moderators** (per group) can hide comments and **remove a photo from their group** (it stays in other groups; if it was only in theirs it becomes unfiled) and can approve uploads targeted at their group; they never affect other groups. **Admins** have total control. Uploaders choose one or more of their own groups for each contribution. New users are approved by an admin, who assigns their initial groups at approval time; a group moderator can later add members to their group. `is_private` remains separate and stronger: a private photo is in no group and never leaves the laptop. Groups, memberships, and photo-group assignments sync both ways (desktop bulk tools ↔ web admin/moderator edits) through the existing pull/push. |
| Mobile-first web | Every page is designed for a phone first (thumb-reachable actions, large tap targets, one column), then widens for desktop. Upload, tagging, dating, and liking must be comfortable one-handed. |
| Backs | Ingest runs a "looks like a back" heuristic (mostly blank, handwriting-like ink, low colour) and proposes pairing with the previous file in scan order. Every proposed pair is reviewed before commit. |
| Ops notes | `GC.md` in the repo root, gitignored, same convention as every other site. Own DB role, own secrets. Nothing copied from CraftTags. |
| Deletes | Never. Quarantine + soft-delete flag everywhere. Phase 15 extended this to the join tables and fix-up 1 to the two text-keyed ones: removing a photo from an album or a place, a nickname from a person, or an alias from a place is a soft-delete — both so it is restorable and because the push only upserts, so a hard-deleted row just stops being sent and the web keeps it forever. `place_aliases` keys on its own text and is not an exception. The rule binds a migration's `down` too: when soft-deleted rows exist it aborts with the counts and a remedy, never deletes them. |
| Corrections | **Every human-visible text is editable in the UI that owns it** (Phase 15, after a folder typo cost an evening of hand SQL). Each edit writes an audit row with previous and new values and reaches every copy through the normal sync with no further step. A field with no edit path is a bug. Each tier corrects only the text it owns: the desktop sweeps albums, pending suggestions, people and variants, places and aliases, back transcriptions and `physical_ref_note`; the web's admin tool covers pending suggestions, and comments and group text are edited one at a time. Master-derived columns (`source_folder`, `scan_batch`, `master_path`) are shown with their count and no edit path — they mirror a read-only disk on purpose. Cross-tier conflicts are settled by `edited_on_desktop_at` vs `edited_on_web_at` (human edits only, never `updated_at`, which every push bumps), ties to the web. |

Carried over from CraftTags lessons (go into every web prompt): compute expiries in SQL with `NOW() + INTERVAL`; token links land on a POST-confirm page, never act on GET; `app.set('trust proxy', 1)`; register specific routes before wildcards; watch fail2ban when smoke-testing.

## 3. Who does what

| Work | Tool | Why |
|---|---|---|
| Desktop app, web app, schema | Claude Code on the Windows laptop | Needs the GUI, local Postgres, and the D: drive. |
| Inference service | Claude Code on the Mac mini | Needs Apple Silicon + MLX. |
| Phase prompts, code review, unit-test runs, spec upkeep | This chat (Cowork) | Repo is mounted here; non-GUI Python and Node tests run in the sandbox. |
| Repo creation, VM ops (disk, Caddy, DB role, .env), Postmark, domain | George | Credentials and infrastructure. |

Hand-off loop per phase: I write the prompt → George runs it in Claude Code → George reports back (or I read the diff) → I review against the acceptance checks → fix-up prompt if needed → phase closed.

## 4. Phases

Order as planned: **0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14**. Phases 5 (Mac) can run in parallel with 2–4 (Windows).

**Actual order** (from the progress log): 0 → 1 → 2 → 3 → 4 → 5 → 6 → 8 → 9 → **14 → 10 → 11** (deploy pulled forward so every page was tested on a phone against the live site) → **7** → 9 fix-up 2 → **15 → 13 → 12** → group bulk-assignment (§5 item 6; the full file push happens implicitly as the last group is assigned).

### Phase 0 — Setup (George + Claude Code, Windows)
- Create GitHub repo; monorepo skeleton; `.gitignore` covering `.env`, `GC.md`, working directories.
- `GC.md` from a template: paths, DB role, service URLs, deploy steps.
- Local Postgres database `photos` and role. `.env.example` for each tier.
- Directory layout on the laptop: `working/`, `quarantine/`, `manual-fix/`, `thumbs/`. Masters stay on D:.
- **Backup check:** confirm both D: roots have a second copy somewhere before ingest starts. If not, that is the first task.
- Accept when: `git status` clean, both `.env.example`s present, `psql photos` connects, backup confirmed.

### Phase 1 — Schema and migrations (Claude Code, Windows) — spec §1
- node-pg-migrate in `shared/`. Applied to local and VM databases identically.
- Spec tables plus: `photos.source_root`, `source_folder`, `source_filename`, `scan_batch`, `scan_sequence`, `physical_ref_note`, `is_private`, `triage_status` (untriaged/keep/junk/private), `is_deleted`, `file_version`, `rescan_wanted`; `mime` covers TIFF; `suggestions.source` gains `import`. Index on `(scan_batch, scan_sequence)`.
- New table `photo_masters` — id, photo_id FK, master_path, sha256, width, height, dpi, mime, is_preferred, ingested_at. One photo, many master files (original 300 DPI JPG, later 1200 DPI TIFF). `photos.master_path` becomes a convenience pointer to the preferred row.
- Nickname seed script. Completeness function. Indexes per spec.
- Accept when: migrate up/down clean on an empty DB; seed loads; a smoke script inserts one photo, one person, one face, one suggestion, one audit row.

### Phase 2 — Desktop shell + Ingest (Claude Code, Windows) — spec §3
- PySide6 shell with sidebar: Ingest, Triage, Dedupe, Cleanup, Faces, Sync. Settings screen.
- Ingest walks **both** roots. sha256, copy to `working/` under a stable name, EXIF, pHash/dHash, thumbnails. Folder hints stored as described in §2.
- Back detection + pairing review grid. Pairs commit only after review.
- Resumable by sha256. Progress, counts, log pane. Masters opened read-only; refuses to run if it can write to them.
- Every scan gets `scan_batch` + `scan_sequence` at ingest; the pairing grid and every later review view show "Batch 00012 #017" next to the thumbnail.
- Rescan detection: a new file whose pHash is within threshold of an existing scan is proposed as a rescan of it in the review grid (accept → new `photo_masters` row, preferred; reject → new photo). Nothing auto-commits.
- Rescan list: report/screen listing `rescan_wanted` photos grouped by batch, ordered by sequence, with thumbnails. Printable.
- Accept when: full run over both roots completes; re-run ingests 0 new files; row count = file count − committed backs; no file under D: changed (verified by a before/after hash manifest); a random scan's batch/sequence in the DB matches its folder and filename position.

### Phase 3 — Triage (Claude Code, Windows) — new
- Grid + single-view, keyboard: K keep, J junk, P private, arrows, undo. Filters: untriaged, by source folder, by year.
- Heuristic pre-sort without AI: screenshots (dimensions/EXIF software), near-blank frames, documents (high edge density, low colour). Later phases add VLM classification.
- Junk → quarantine + soft delete. Private → flag only, stays in working set, excluded from sync.
- Accept when: George triages 500 photos in one sitting without touching the mouse; counts in the DB match; quarantine browser restores one.

### Phase 4 — Dedupe (Claude Code, Windows) — spec §4 — **DONE 2026-09-07**
- pHash/dHash candidate groups, configurable threshold. Cross-format matching (TIFF vs JPG, phone vs scan).
- Keeper pre-selection: EXIF original > TIFF > higher resolution > larger file. Groups of 3+.
- When the discarded copy is a scan, its batch/sequence is copied onto the keeper's `physical_ref_note` before quarantine. The physical reference is never lost.
- Side-by-side synced zoom, keyboard flow, "not duplicates" memory, resumable progress.
- Accept when: seeded test set of known pairs (including one TIFF/JPG pair) is all found; a false pair marked "not duplicates" never reappears.
- **Delivered:** multi-index Hamming search (16 bands × 16 bits, exhaustive to D=15) with a brute-force fallback; 7 rotation/mirror variants hashed from the thumbnail; union-find grouping; keeper reason chain shown in the UI. Resolve reuses `triage.apply_decision`; carries `physical_ref_note`, `photo_backs`, non-preferred `photo_masters`, albums, and suggestions to the keeper; promotes `is_private`. Session undo reverses everything from the `dedupe.resolve` audit payload. Back-shaped photos (`possible_back` hint or any `ingest_pairings.back_photo_id`) are excluded from scan. New tables `dedupe_groups`, `dedupe_members`, `dedupe_exclusions`. First live run: **129 pending groups over 12,232 eligible photos in ~4 min**. Commit `6ac1769`.

### Phase 5 — Inference service (Claude Code, Mac) — spec §2
- FastAPI, MLX, Qwen3-VL 8B (4-bit on the M4, larger on the M6), InsightFace for faces.
- Endpoints: transcribe-back, describe, estimate-date, detect-faces, match-faces, plus `classify` (photo / document / screenshot / receipt / blank) for Triage.
- Batch endpoints stream results; `/health`; JSON logs with timing; interruptible and resumable.
- Accept when: each endpoint returns valid JSON on 5 sample images from each root; 100-image batch survives a kill and resume; `/health` reports model + free memory.

### Phase 6 — Inference client, batch runner, Faces mode (Claude Code, Windows) — spec §6
- Client interface with LAN implementation; retries, timeouts, offline handling.
- Jobs: classify, transcribe-backs, describe, estimate-date, detect-faces. Per-photo status, each re-runnable alone.
- Faces UI: cluster, bulk label, exclude disputed from references, human confirm.
- All AI output lands in `suggestions` with `source='ai'`. Back transcriptions flagged high confidence.
- **Transcribe-back orientation retry** (deferred from Phase 2 fix-up 5): when the first pass returns low confidence, retry with the horizontally flipped and 180°-rotated variants of the image, keep the best, and record `details.orientation ∈ {"upright","mirrored","rot180","rot180+mirrored"}` on the suggestion so the reviewer can tell the scanner had it wrong.
- Accept when: overnight run over the keep set completes; killing at N resumes at N; a disputed tag is provably absent from the reference set.
- **Fix-up 11 (2026-09-16)** — classify hand-over died on a bare `working_path`. Cause: the Phase 9 local verification push ran the laptop web against the desktop's `photoorg` DB and the sync routes wrote basenames over every `photos`/`photo_backs.working_path`. Fixed: one resolver (`resolve_working_path`) used by every uploader and reader; hand-over skips missing/undecodable files (`job_items` failed rows, "N uploaded, M skipped" + Skipped files… button); `check_working_files` repairs backs too and reports a "still bare" post-condition (now 0/0); push pre-flight refuses a web that reports our own DB identity; laptop web moves to `photoorg_web`.

### Phase 7 — Scan cleanup (Claude Code, Windows) — spec §5
- Deskew, crop, multi-print split, colour-cast and fade correction. Always a new derived file; `file_version` bumps so sync re-pushes.
- Review queue: accept / reject-to-manual-fix / remote enhance. Provider interface; Claid + null implementations; cost counter.
- Accept when: 50 scans processed and reviewed; rejected ones sit in `manual-fix/`; master hashes unchanged.
- **Closed 2026-10-02 (George's call: diminishing returns).** Shipped: analyser + review mode, fix-ups 1–6 (colour cast gated three ways then switched off by default; deskew from print edges; crop content guard + calm mask; canvas never grows; queue filters, go-to, hand-split; gutter cut, relative gate, document veto; region editor with grid frame + nudges). All 3,456 scans analysed: 2,392 clean, ~1,000 minor crop proposals **left pending by choice** (visible bed slivers judged not worth 1,000 keypresses), 26+ accepted, splits accepted where the detector was right. Remaining hand-splits (#2651, #2716–2718, #3817) are optional and findable via Go to #. Code works; archive value was smaller than the spec assumed because the scans were already well made.
- **Decisions taken in the prompt's Answers (2026-09-27), all recorded in CLAUDE.md § Cleanup:**
  - **Split children need an identity, not a file hash.** `photos.sha256` is
    `sha256(master_sha256 + ':' + region_key)`; `photo_masters` grows `region` +
    `region_key` and its global uniques on `master_path` / `sha256` become
    per-region — three unique constraints made the spec as written unstorable.
    The parent keeps the real filename (children get `#pN`) so re-ingest is a no-op.
  - **Analysis stores a plan, not 8–10 GB of derivatives.** A ~2000 px preview per
    proposal; the full-resolution render is cut on demand at 1:1 zoom and at Accept
    with exactly the ticked ops.
  - **Tombstones.** Push now sends a photo the web already holds but that has since
    been junked / made private / soft-deleted once more with `is_deleted = true`
    (`photos.tombstoned_at` is the marker). This fixes a standing gap for every
    dedupe loser and triage-to-junk since Phase 14, not just split parents.
  - Scope is `is_scan` (so the 19 scans under the digital root are included) minus
    back-shaped photos; `needs_manual` proposals stay in the queue with the
    geometric ops disabled; splits are never bulk-accepted; undo is session-scoped
    (cross-restart recipe in `GC.md`); `detect_faces` is marked done on split
    children that inherited faces; pHash/dHash are recomputed at Accept rather than
    flagged stale; every threshold lives in `desktop/.env`.
  - **Face boxes keep their width and height**, with the centre mapped exactly
    through the affine — exactly invertible, and truer than growing the box to the
    rotated corners' bounds, since the face rotates with the image. Only honest for
    small angles, hence `CLEANUP_MAX_DESKEW_DEG` → `needs_manual`.
  - **File moves sit inside the accept transaction**, unlike Triage's after-commit
    rule: a committed `file_version` bump with no bytes is unrecoverable, while a
    failed triage move is not.
- Found while building: a **black scanner bed masked in as one print covering the
  whole scan**, because HSV saturation is `(max-min)/max` and a near-black pixel
  with scanner noise reads as highly saturated. The colour-is-print clause now has
  a brightness floor.
- Two more found by the GUI tests: replacing a running `BackgroundJob` reference
  let Qt destroy a live thread (now parked until `finished` fires, and joined on
  close), and a preview render landing wiped the last decision off the status bar
  (now two halves, the decision persisting — the Phase 3 no-flash-messages lesson).
- Also hardened on the way through: `check_working_files` now restores a missing
  working file from `WORKING_DIR/_versions/` before falling back to the master,
  and a cleaned photo rebuilt from the master is reported as
  `cleanup_version_lost` rather than silently reverted.
- Found by the first real run on batches 1–5: every multi-print scan was also
  flagged `needs_manual: print_too_small`, because the whole-scan size gate was
  judging the largest single print. The split gates now run first and exempt it.
- Also corrected: invariant 3's "a 16-bit TIFF stays 16-bit" holds for
  *greyscale* only — Pillow has no 16-bit RGB mode at all, so colour is reduced
  to 8 bits once on load instead of raising at save time.
- **Memory was the fifth bug, and the worst.** A preview render loaded the full
  image and put it through float32 copies — 1.1 GB for one copy of the 93.7 MP
  scan — and the first report run was killed for low memory. Both tonal ops now
  compose into one LUT per channel (mapped in place when the array is a warp
  result nobody else holds), and previews reduce the source *before* the warp
  via `Transform.scaled_by`. Measured on that 93.7 MP scan: preview **7 MB**
  peak (was ~1.5 GB), accept-time full render 188 MB, analysis 75 MB. The LUT is
  within one level of the direct arithmetic and rounds once instead of twice.
- Sixth: re-analysing a `clean` photo added a second `clean` row instead of
  superseding the first, double-counting it in the report. `supersede_pending`
  now covers `clean` too; decisions are still never superseded.
- **Invariant 2 verified on real data.** Photos 169 (4 labelled faces) and 120
  (2) accepted with deskew+crop, then every moved box's crop compared against
  the same face cut from the kept `_versions/` copy with its old box: mean
  difference **2.7–4.3 / 255**, i.e. JPEG noise. `diagnose_face_box` on both
  reports "DB dims agree with file display dims". Pairs written to
  `CLEANUP_DIR/_report/face-check/`.
  (A first pass at that check compared `previous_value.working_path` against
  `new_value.working_path` — the *same* path, since the working name never
  changes across an accept — and appeared to show the boxes slipping. The kept
  `_versions/` file is the only handle on the old pixels.)
- **Colour estimator changed after the batch 1–5 review (PM, 2026-09-27).** The
  answer-13 estimator (grey-world over every mid-tone) over-corrected: it fired
  on 270 of 444 scans, median shift 23 levels, with the worst cases pinned at
  both gain clamps — and photo #27 showed it turning winter grass cyan. Against
  an estimator restricted to the least-colourful 40 % of mid-tones, 152 of the
  270 were overstated more than twofold and 113 would lose the colour op
  entirely. Now `CLEANUP_CAST_NEUTRAL_PCT=40` (100 restores grey-world);
  `cast_gains` shares the selection; `grey_world_magnitude` is recorded on every
  proposal for comparison. "Answer 13 described a measurement, not a mandate —
  over-correction is exactly what the review was for."
- **Fix-up 1 (2026-09-27)** — George's verdict on the re-analysed sheet: #27
  better, #166 much better, **#8 worse**, **#19 a white shirt turned blue**. The
  neutral-mid-tone estimator was still fooled by prints whose *subject* is one
  colour. A cast now has to show on the **paper** as well: the highlights (top
  3 % of luminance, blown pixels excluded) must point the same way as the
  mid-tones and be at least half their magnitude, the correction uses the
  smaller of the two readings, gains are blended toward 1.0 by
  `CLEANUP_CAST_STRENGTH=0.7`, and a white-point guard scales anything back
  that would push the paper further from neutral. Colour proposals on batches
  1-5: 270 -> 168 -> **50** (49 rejected as "highlights cast the other way",
  25 as "paper white is clean").
  Diagnosis that drove it - **#8**: mid-tone cast 10.3 but paper white
  242.8/239.0/238.0, magnitude 1.5, ratio 0.14 -> the room was warm, the print
  was not. **#19**: mid-tone 1.7, highlights 3.1 pointing the *other* way
  (already slightly blue at 233/233/239) -> correcting it is what turned the
  shirt blue. Worth recording: **#19 already had no colour op** under the
  neutral estimator (1.7 is below the 6.0 threshold; its only op was
  `crop 23%`) - the blue shirt was on the *first*, grey-world sheet, which read
  15.3 and proposed R-18 G+4 B+19. Two mechanisms now agree on it rather than
  one having been needed; **#8** is the case fix-up 1 was genuinely required
  for. The highlight rule also overturned my own reading of **#106**, which I
  had called a genuine cast on both earlier estimators (43.3 -> 33.5): its
  paper white measures 3.0, so it was scene colour too.

- **Fix-up 2 (2026-09-27)** — George's verdict on the fix-up 1 sheet: #8 fine,
  #25 added red to a print that already had an orange tint, #306's deskew
  **tilted the image**. Two changes.
  **(a) Tonal ops opt-in.** `CLEANUP_COLOUR_ENABLED` / `CLEANUP_LEVELS_ENABLED`
  default false; the analyser still measures both and records them under
  `ops_disabled`. The queue is geometry only. All of fix-up 1's code and tests
  stay — this is a switch, not a revert. The 122 existing pending proposals had
  their tonal ops moved to `ops_disabled` rather than being re-analysed.
  **(b) Deskew direction.** Diagnosed first: on #306 `minAreaRect` returned
  centre (359, 513), size 1055x709, angle -87.728 -> +2.272 after
  normalisation, with three of its four corners *outside* the 732x1028 image.
  The mask is not a rectangle — a torn bottom-right corner and edges running
  off the scan — so the minimum *enclosing* rectangle is pinned by the
  outliers, not the print. Not a sign-convention bug: the wrong **source**.
  The angle now comes from the outline's length-weighted edge consensus
  (`edge_orientation`), which reads +0.038° on #306, and a confidence floor
  blocks the deskew when nothing wins the vote. Wrong-direction deskews across
  batches 1-5: **10 of 41 -> 0 of 45**; 7 are now skipped as "print edges
  disagree". Worst offender was #304 (proposed -3.761° on a print tilted
  +0.389°, edge confidence 0.17).
  A second hole closed: the deskew test asserted `abs(abs(angle) - 3.0) <= 0.3`
  — `abs` twice — so a sign error passed. Tests now check direction and
  re-measure the residual tilt after applying the rotation, and there is a
  real-scan fixture (`tests/fixtures/scan_306_straight.jpg`, 299x420) that
  still reproduces the misleading enclosing rectangle.
  Batches 1-5 after both changes: 389 pending, 66 clean, 8 needs_manual,
  2 splits; ops crop 372, deskew 45, split 2.

- **Fix-up 3 (2026-09-27)** — #15's crop removed the left side of a person.
  Diagnosed: the print mask keyed on "darker than bed - 25", so a white curtain
  and a grandmother's white cardigan read as bed; the rectangle started at
  x=383 in a 2000-wide frame against a true edge of x~95 (column profile: bed
  std 1.19-1.55 at x=0-80, print std 7.5-20 from x=100). Two lines of defence:
  a **calm** print mask (near the bed tone AND locally flat AND reachable from
  the scan border) and a **content guard** that pushes every crop edge outward
  until what lies beyond it is genuinely bed.
  Two deviations from the brief, both approved: the specified rule-2
  conjunction ("inside busy AND outside not bed") would not have caught #15 —
  its inside strip is smooth white fabric, energy 18.7 against a 38.6 interior
  — so outside-is-not-bed drives the push alone; and a fixed calmness threshold
  cannot work, because genuine bed runs std 1.2 to 10 across the archive while
  #15's curtain sits at 10.5. Calmness is judged against each scan's own bed.
  The PM's calm-mask pilot initially failed on #15 (edge at 379.6) — **the
  window has to scale with the image**: 7 and 11 px put it at 379, 15 px and up
  put it at 85-91. Now 0.013 x long edge. A 520 px fixture passed while the
  2000 px frame failed, which is the trap.
  Two bugs found by the tests: the guard pushed 36.8 px on **every** edge of a
  clean synthetic scan (the first strip straddles the print's antialiased
  boundary — it now starts one depth out), and edges already at the scan
  boundary were counted as unresolved, which would have sent 356 of 455 scans
  to needs_manual.
  Batch check: crop edges inside the picture **30 of 455 -> 12**; edges
  misplaced at all **106 -> 31**; #15 no longer appears. Crop proposals fell
  372 -> 111, which the stored rectangles justify: of the 325 now-clean scans,
  **323 leave a bed margin of 0.00%** (p99 0.04%) - the print reaches the scan
  edge, so there was never bed to crop - while the 130 pending ones have real
  margins (median 4.84%, p90 13.9%). #15 now removes 18% instead of 36% with
  the grandmother intact.
  Batches 1-5 after: 130 pending, 325 clean, 7 needs_manual (4
  print_edge_unclear), 1 split; ops crop 111, deskew 41.

### Phase 8 — Web: auth (Claude Code, Windows) — spec §7
- Express + EJS. Request-access form → admin email with Approve/Deny (POST-confirm pages, 72 h tokens) → magic links → long-lived HTTP-only session in Postgres.
- Roles admin/contributor; suspension kills sessions, keeps contributions. Service-account token for the desktop app.
- Accept when: full flow works locally with Postmark in dev-log mode; GET on a token link changes nothing; suspended user's session is dead on the next request.
- **Done 2026-09-08.** All 22 tests green (`npm test`). Manual dev-mail smoke: request-access → admin email → POST approve → welcome email → magic-link sign-in. Audit rows produced in order: `auth.request_access` → `auth.approve` → `user.create` → `auth.magic_link.sent (welcome_after_approval)` → `auth.login` → `auth.magic_link.expired_attempt` on replay. Migration 22 adds `access_requests.display_name`. Env additions: `TEST_DATABASE_URL` (shares `photoorg_test`), `BASE_URL`, `ADMIN_EMAIL`, `SESSION_SECRET`, `SERVICE_TOKEN`, `POSTMARK_*`.

### Phase 9 — Web: core API + sync (Claude Code, Windows) — spec §8
- Photos, suggestions, faces, people, comments, likes, albums, audit log, monthly activity report.
- Sync endpoints: push (skips `is_private`, uses `file_version`), pull confirmed values, **pull approved contributions** (file bytes + metadata, marks them pulled). Resumable. Desktop Sync mode wired to them, including the append-only write into `D:\Contributed`.
- **Groups**: `groups`, `group_members` (user, group, role member|moderator), `photo_groups`; visibility middleware applied to every photo list/detail/image/face/search route (`visible_to(user)` = shares a group, or admin); `requireModerator(group)`; moderator endpoints (hide comment, remove photo from group, add member, approve contribution into own group); admin group CRUD; admin bulk assign/unassign; unfiled queue. Sync pushes photo-group assignments from the desktop and pulls web-side changes.
- Contributions API: `contributions` and `contribution_files` tables; chunk-free per-file upload endpoint with sha256 pre-check (`HEAD`) so clients skip what the server has; admin list/approve/reject; duplicate warnings computed on upload (sha256 exact, pHash near).
- Accept when: desktop pushes a 200-photo sample and a re-push sends 0; a private photo is absent from the VM's disk and DB; audit rows exist for every state change in a scripted run.
- **Done 2026-09-14.** All web tests green (61/61) and desktop pytest green (188/188 + 1 skipped). Two new migrations (`phase-9-groups`, `phase-9-contributions`) plus a fix-up to `photo-back-orphan` migration `down` (aborts on orphan rows rather than deleting). Web routes cover `/media/*`, `/api/photos`, `/api/people`, `/api/albums`, `/api/relationships`, contributor writes, admin suggestions/disputes/audit/report/rescan-list/unfiled, groups (with 20 k-cap bulk assign), full `/sync/*` surface, contributions API + minimal `/upload` and `/admin/contributions` pages. Desktop `sync/` mode (push, pull confirmed, pull contributions with append-only manifest check, groups bulk-assign panel). Web `PHOTO_DIR=C:\Photos-web-local\` on the laptop for local end-to-end. Shared `SERVICE_TOKEN` recorded in `GC.md`. Contrib master root `D:\Contributed|contrib` in `MASTER_ROOTS` with icacls deny on the root only so `_incoming/` stays writable.

### Phase 10 — Web: pages (Claude Code, Windows) — spec §10, EJS instead of React
- Group switcher in the header (All my groups / one group); every page respects visibility.
- Browse grid (infinite scroll), photo detail (tag box, date field, like, comments, back + transcription), person page, albums, admin screens, "needs attention" feed.
- **"Who is this?"** — faces George marked `unknown` in the desktop are surfaced to contributors (on the photo page and in a dedicated feed); a contributor's answer becomes a `person` suggestion for admin acceptance.
- **Upload page**, mobile-first (group picker limited to the uploader's groups): camera / gallery picker on phones; drag-drop and folder picker (`webkitdirectory`) on desktop; sequential uploads with per-file progress, retry, and resume; batch note. **Admin approval page**: thumbnails, uploader, dup warnings, approve/reject per file or batch.
- Mobile-first layout throughout; desktop widens the same pages.
- Plain JS only: grid loader, drag-to-tag box, name autocomplete, date parser.
- Accept when: George tags a face and suggests a date from a phone in under 10 seconds each; admin accepts both and the photo's completeness rises.
- **Done 2026-09-17** — George's phone and desktop pass accepted. During the pass fail2ban banned George's IP (admin Browse requested thumbnails for metadata-only photos → 20 × 404); fixed with 200 placeholder images and `has_file` in lists (rule now in CLAUDE.md). Browse + needs-attention strip, photo detail with tagger / date field / like / comments / back, people, albums (read-only), small search, Who is this?, upload + My uploads, full admin area with moderator subset; header group switcher. Shared query layer in `web/services/`; composite keyset cursors; `/media/display` and on-demand face crops; back images now pushed. Web tests 127, desktop 201 + 1 skipped. Lighthouse (mobile, local): accessibility 100, CLS 0 on `/` and a photo page.

### Phase 11 — Search (Claude Code, Windows) — spec §9
- Names incl. maiden and suffix (Jr./II/III — `people.suffix`), nickname table, Metaphone, full text over comments/descriptions/transcriptions, tolerant date ranges, places, attention filters.
- Accept when: "Peggy" finds Margaret; "Schmitt" finds Schmidt; a decade-only photo appears in its decade search.
- **Built 2026-09-17** (George's five searches pending). Two trigger-maintained tables (`photo_search`, `person_search`) plus `place_aliases`, all SQL so desktop and VM stay correct with no app code; Phase 1's `search_tsv` / `search_key` dropped. One parser (`services/search-parse.js`), one service (`services/search.js`): terms AND-ed, layers OR-ed, `why` per hit, relevance + Browse sorts on composite cursors, header autocomplete. Phonetic hits guarded by trigram ≥ 0.3 or a shared 4-letter prefix. Deferred-sweep escape hatch for bulk writers (off by default; trigger cost measured at 4.8 s / 10 000 rows). Web tests 148, desktop 201 + 1 skipped (unchanged — the migration is side-neutral). Deployed to the VM 2026-09-17: migration 4.7 s over 13 257 photos, worst query `Clay` 121 ms, smoke searches all 200 in the caddy log, `/sync/status` id_floor still ok.

### Phase 12 — Download and export (Claude Code, Windows) — spec §11 — **closed 2026-11-05**
- Background zip job with emailed link; Year/Month tree rendered from the DB; Unsorted; optional People tree; backs and private excluded.
- Admin full export (images + `pg_dump`).
- Accept when: a 500-photo zip has the right tree and no backs; whole-archive job runs to completion without the API blocking.
- **Prompt written 2026-10-29** (`prompts/phase-12-download-export.md`); runs after Phase 13 fix-up 1 so the tree is built from clean dates. Decisions in the prompt: a download is a **selection expressed as a filter** the services already understand (never a posted id list), through visibility and group scope; **two paths by size** — ≤ 200 photos / 1 GB streams the zip straight to the response without touching disk, larger becomes a `download_jobs` row built by a child process with a Postmark "ready" email, 72-h expiry computed in SQL, one job per user, and a **disk guard** that refuses what will not fit; a visible photo whose file is not on the VM goes in `MISSING.txt`, never silently absent; tree rules from `capture_date` + precision only when confirmed (`YYYY/MM/`, `YYYY/` for year-only — never an invented January, `1960s/` for decade, `Unsorted/` otherwise), optional `People/` tree, sortable `{date}_{id}` file names, `README.txt` + `manifest.csv` in every zip; download pages answer 200 for not-ready and expired (fail2ban); **the admin full export is a desktop tool** (`export_archive`: images tree + `pg_dump` plain SQL + CSV per table, optional masters), because the laptop holds the complete archive and the VM only the grouped files — the tree logic is one pure module ported once with shared fixtures; **albums become editable on the web for admins** (create / rename / re-order / add / remove) and flow back through `pull_web_origin` and the Phase 15 pair — closes §5 item 11. One question for George in the prompt: **grow the VM root to 160 GB before the full file push**, or accept the disk guard refusing whole-archive jobs until then.

- **Answers given 2026-10-30** (recorded in the prompt): web-born albums read-only on the desktop (Q1); web-only tables exported via a new service-token endpoint into `db/web/` (Q2); full export carries `Private/` top-level, junk in dump only, backs under `backs/` (Q3); no download cap (Q4); disk question deferred, guard stays on (Q0). Plus six smaller decisions in the prompt's Answers section.

- **Built and deployed 2026-10-30** (`1ddf13b`, migration `phase-12-download-export`). Web: `services/downloads.js` + `routes/downloads.js` (selection → visibility/scope → immediate `store` zip or a `download_jobs` row built by `tools/zip-worker.js`, Postmark ready/failed mail, 72 h expiry in SQL, disk guard, one job per user, startup + hourly sweep, `return_to` on `magic_links`), admin album editing (`routes/albums-edit.js`), `GET /sync/export/web_only`. Desktop: `python -m photoarchive.tools.export_archive` + Sync → Export; web-born albums pulled read-only; `album_photos` edits ride `pull_web_edits`. Tree shared via `shared/zip-tree-fixtures.json` (23 JS / 22 Python cases). Tests: web 251 passed; desktop 762 passed / 1 skipped, including an end-to-end album round trip through the real server. Found on the way: every `web_edits` cursor dropped microseconds (a JS `Date`), so each pull re-delivered and re-audited the last edited row — cursors now come from SQL to the microsecond. VM: dump `photoorg-2026-10-30.dump.gz` (10:07) → `04a4b33` → `1ddf13b`, migration applied, `/healthz` ok, `id_floor.ok`, cron line `17 * * * *` sweep installed (crontab backed up to `~/backups/crontab-pre-phase12.txt`; only the photoorg block changed), disk 60 GB free. **Verification 4 partial**: `export_archive` planned 13,534 files (12,686 photos, 0 without a working file) and copied 750 (3 of 55 chunks, ~1 GB) before Claude Code stopped it for low system memory; resumable, so re-running into `D:\PhotoArchive\export-phase12-verify` continues. **Resumed the same day (browser closed): finished, exit 0** — 12,696 copied + 838 already there (the resume held), 0 missing, 0 failed, 885 s for the resumed run, folder **28.4 GB** (`db/` 354 MB: `photoorg.sql` with 45 tables' data, 13 CSVs, 8 web tables incl. 1 comment and 5 web-born suggestions). 848 of 850 backs: the other two belong to deleted fronts (#1864, #2936), kept in the dump. Spot-checks: #4139 → `2004/02/2004-02-11_00004139.jpg` (Bud Roth), #1 → `Unsorted/undated_00000001.jpg` (Batch 00001 #001), #2140 → `Unsorted/` with its six people and *Chuck and Lola Wedding*; exported bytes identical to the working copies. Archive today: 8,570 exact-dated, 4,116 undated, 0 private. **Restore verified**: the postgres password is not recorded and `photo_user` has no CREATEDB, so the dump was restored into an emptied `public` of the throwaway `photoorg_test` (owned by `photo_user`) with `psql -v ON_ERROR_STOP=1 -f db/photoorg.sql` — exit 0, 0 errors, 13 s, as a non-superuser: `photos` 14,466 (12,686 kept), `faces` 23,464, `audit_log` 90,771, head `phase-12-download-export`. Test DB then rebuilt by `test:setup` (0 photos, 35 migrations). **Open for George**: verifications 2 (Album 6 from the phone), 3 (admin "Everything" job, email, re-sign-in, sweep), 4 (finish the export, restore `db/photoorg.sql` as postgres), 5 (web album round trip + pull/push).
- **Verifications 2, 3, 5 done 2026-10-31 → 2026-11-05; Phase 12 closed 2026-11-05.**
  - **2 (phone):** Album 6 from Android Firefox, immediate path: 139 files, 334,842,348 bytes in 65 s, `download.request` + `download.fetched`, 32 `People/` copies across 6 people, no `MISSING.txt`. All 139 land in `Unsorted/` — none of the album's dates is confirmed, and the tree never invents one. 0 4xx from the phone.
  - **3 (background):** "Everything I can see" → job 1: 12,686 in selection, 139 in the zip, 12,547 in `MISSING.txt` (the VM holds files for grouped photos only), README counts and 12,686 manifest rows agree; built in 5 s, ready email, fetched from the emailed link (337 MB). Expiry ran for real: the hourly cron sweep at 03:17 UTC on 3 Nov logged `{"failed":0,"expired":1}`, deleted the zip and kept the row as `expired` with a `download.expired` audit. **Not tested:** page latency during a long job — this one took 5 s; re-check after the full file push.
  - **5 (album round trip):** web-born album 1000000000000 created, three adds, two re-orders, renamed "Testing 2" on the site → pull brought it down whole and read-only (`sync.pull.web_origin` albums 1, album_photos 3, same order); #4093 removed on the site (`album_photo.remove`) → second pull flagged it on the laptop with the web's `deleted_at` (album_photos 1); Album 6 renamed on the desktop ("Summer 1992 - Canada (test)", `album.update` audit 90796, `edited_on_desktop_at` stamped) → push carried name, description and the stamp to the VM.
  - **Found on the way (all fixed, desktop suite 769 passed / 1 skipped):** the first real contribution exposed four Phase 9 faults. (a) The contrib root's documented deny `(WD,AD,DC)` refused every new uploader folder (`6ba8d5c`); root deny is now `(WD,DC)` and the pull locks what it commits itself. (b) The first lock added `D`, which stopped a non-elevated process from listing or reading the folder — George could not open his own upload; now exactly `D:\Photos`'s deny (`9e354f1`). (c) Triage loaded once at app start and hid the newly ingested photos (`09cdeb9`). (d) Ingest ignored the manifest's approved groups, so uploads arrived unfiled and without bytes on the site; now filed at ingest, `tools.contrib_groups` repaired #14468–14471 (`b0c0b54`). The four uploads are on the site in Clay Family with their files.
- **VM disk for the full file push (2026-11-05).** Measured need ~34 GB (29.7 GB working + 0.5 backs + thumbs/display); with the root disk's 61 GB free, an "everything" zip (~38 GB with the guard's margin) would not have fitted after the push. `PHOTO_DIR=/srv/photoorg` moved to its own gp3 40 GB EBS volume (`vol-0f0ca0a1d3790fc8e`, ~$3.20/month; grow with Modify + `resize2fs`); zips build on the root disk via a new `DOWNLOAD_DIR` (`c3a1f75`, deployed, web 252 tests). The service won't start without the volume (`RequiresMountsFor`); reboot tested clean. Details in `GC.md`. **The VM is ready for the full file push.**

### Phase 13 — Metadata writer (Claude Code, Windows) — spec §12 — **closed 2026-10-30**
- Writes confirmed date, people (full names incl. suffix in description, common name in keywords), place/GPS, AI description marked auto-generated, back transcription, and the physical reference (`Batch 00012 #017`, original filename) into XMP so it survives outside this system. Working copies only, asserted in code. Temp-file + atomic replace. Dry-run.
- Accept when: dry-run report matches what exiftool reads back after a real run; an attempt to point it at a master raises.
- **Started 2026-10-29.** Code measured `photoorg` first: 12,686 in scope (12,538 JPEG / 148 TIFF), 8,594 confirmed dates all `exact`, 5,353 photos with a named person, 0 accepted AI descriptions, 0 places, 824 transcribed backs (1 confirmed). Eight questions answered the same day — `exact` = day and no fabricated time of day; common name in keywords, formal name in `PersonInImage`, live variants minus misspellings in the description; **named-face regions written (MWG-RS + `MP:RegionInfo`) in the stored-pixel frame via the inverse orientation**; owned tags replaced wholesale with a dry-run census of pre-existing Picasa/Lightroom values and EXIF-vs-DB date conflicts; no bulk-accept of descriptions (item 19); `Albums:` as the caption line with provenance in `photoarchive:*` fields; `metadata_file_version` so a replaced working file is re-written; exiftool via winget with `-o` to `_tmp/`, never `-overwrite_original`.
- **Built and verified 2026-10-29.** `desktop/src/photoarchive/modes/metadata/` (payload / regions / exiftool / repo / writer / run / ui), CLI `python -m photoarchive.tools.write_metadata`, the **Metadata** sidebar mode, the Sync tab's "Write metadata for N changed photos", migration `phase-13-metadata-writer` (three bookkeeping columns incl. `metadata_file_version`). exiftool 13.59 installed. Tests: desktop 706 passed / 1 skipped (+60: payload 27, writer 30, UI 3), web 208 passed. **Dry run, whole scope** (51 chunks, 516 s): 12,686 would be written, 0 skipped, 0 failed; 2,431 files carry pre-existing values in owned tags — almost all camera captions, 24 with old keywords, 36 unnamed face regions, **none named**; 0 date mismatches. **Real run, Batch 00033**: 97 written in 15 s, second run 0 due; `check_working_files --dry-run` clean; Windows' property system reads People (from the regions) and Tags. Three things the real data caught that the plan did not: **(Q9)** 21 scans had `capture_date_confirmed` from the *scan file's* EXIF — the scanner's clock (`2025-11-23`) or a device set to `1947-01-01` — so a scan's date is now written only when a person set it (`photo.capture_date.set`), and never into a scan's EXIF; **Windows fabricates January 1st** — it reads `xmp:CreateDate` as Date taken and shows `1962` as 1/1/1962 midnight, so partial dates go only to `photoshop:DateCreated` and the description; and **a father and son with identical names** (#2608) were merged into one `PersonInImage` entry by a text de-dup — names are now one per person, and the re-run rewrote exactly the 7 affected files. **Next: the full write (all 12,686) before the group bulk-assignment**, then the VM deploy of the migration. Data fixes for George in People: #1053's nickname `Pete, JR` (suffix typed into the nickname).
- **PM review 2026-10-29: accepted; full write has GO** once George has eyeballed #2608 in Windows Photos and fixed #1053. The "date shows in Windows" check is moot on this archive today — digital files keep their own camera EXIF untouched, and no scan has a human-confirmed date yet — so the first real date write happens when George confirms a scan's date, not in the full pass. **Fix-up 1 — date hygiene** (prompt appended; run after the full write, before Phase 12): Q9 worked around a data fault — ingest confirmed EXIF dates on 21 scans (scanner clocks, a device set to 1947-01-01) and an unknown number of digital photos with unset camera clocks (`2004-01-01 00:00:11`) — and those wrong facts also feed the web page, completeness, decade search and Phase 12's year/month zip tree. Fix-up: an audited `date_hygiene` report + un-confirm tool (old value kept as a `date` suggestion), a **Clear confirmed date** edit path on desktop and web, and an ingest guard so scan EXIF dates and unset-clock dates arrive as suggestions, never facts.
- **Full write done 2026-10-29: all 12,686 photos carry their metadata.** George fixed #1053 (person 3: nickname `Pete`, suffix `JR`) first; Batch 00033's 16 affected files re-wrote, then the full pass. The first attempt was killed for low memory at 10,284 (`job_runs` 42, marked failed); nothing was half-written — the five files in flight had intact working copies and stayed due — and the resume (`job_runs` 43) wrote 2,396 in 602 s with **6 failures, all faults in the files' own metadata**: Photoshop's duplicate XMP property / empty `xmpMM:History` (#6249, #6250, #8735, #8747) and a truncated PreviewIFD (#10162) made exiftool keep the old XMP block, so the hash check refused the file; a bad MakerNotes offset (#4403) made it refuse the write outright. Fix: one retry with `exiftool -m`, through the same decode-and-hash check, noted in the audit row (test `test_a_minor_fault_in_the_files_own_xmp_is_written_past_and_noted`); `job_runs` 44 wrote all 6. Afterwards 0 due, `check_working_files --dry-run` post-conditions 0. 139 grouped photos re-push their bytes on the next push. **VM deployed the same day** (fresh `pg_dump`, `32ff5c2` → `f348921`, `phase-13-metadata-writer` the only migration, restart, `/healthz` ok, `id_floor.ok`). **Next: fix-up 1 (date hygiene), then Phase 12.**
- **Fix-up 1 done 2026-10-30 (date hygiene).** 24 ingest-confirmed dates un-confirmed (21 scanner clocks, 3 unset camera clocks; rules c/d flagged none), audited, old values kept as suggestions; writer re-wrote exactly the 3 digital ones. Clear-confirmed-date edit path on both tiers; ingest guard for scan / unset-clock / implausible EXIF dates; Sync tab crash-on-finish found (lambda slot on the worker thread) and fixed with a one-job slot and crash logging. VM: 139/139 grouped photos synced. Phase 13 closed; web deployed 2026-10-30 (`04a4b33`, no migration).
- **PM review 2026-10-30: accepted, fix-up 1 closed.** All six items met; the Sync-tab root cause (a window update issued from the worker thread, which Qt answers by killing the process with no traceback) is proven by a test that failed on the old code. Two deviations accepted: the un-confirm reason lives in the suggestion payload (no `details` column, no migration), and a laptop-set date cleared on the web comes back as `source='import'` because the web cannot see who set it — the laptop's audit still holds the truth. Remaining: Code deploys the web part (code only, no migration), then George clears one date on the site and pulls to prove the round trip; `run-desktop.bat` and the Phase 12 prompt get committed with that deploy. **Next: Phase 12.**

### Phase 14 — Deploy to the VM (George + Claude Code, Windows) — new
- Disk resize, DB + role, `.env`, Caddy site file, systemd unit, log path, Postmark domain verification, nightly `pg_dump`, fail2ban whitelist. Documented in `GC.md`.
- Can be done right after Phase 9 so sync has a real target; pages and search deploy incrementally after.
- Accept when: site answers over HTTPS, desktop sync to the VM succeeds, backup cron has produced one file.
- **Done 2026-09-16.** `https://cyberdinosaurs.com` live, TLS OK, admin bootstrapped, full email round-trip via Postmark. Root FS 30→80 GB. Systemd + Caddy + logrotate + sudoers + cron all installed (templates in `ops/vm/`). Metadata for the full keep set + files for one test group (Clay Family / Album 6) pushed and idempotent (second push 0 files). `/sync/status` matches the laptop.

### Phase 15 — Corrections (Claude Code, Windows) — new 2026-10-03, built 2026-10-08, **closed 2026-10-29**
- **Why:** a master folder named `Canaca` became an album name and 139 pending description suggestions; fixing it took hand SQL that landed in the wrong database and cost an evening. George's ruling, now a CLAUDE.md Inviolable: **every human-visible text is editable in the UI that owns it, with an audit row carrying previous/new, and the correction reaches every copy through sync with no further step.** A field with no edit path is a bug.
- **Desktop:** a Corrections sidebar entry — find & replace across albums, pending suggestions, people (all name fields + variants), places (+ aliases), back transcriptions and `physical_ref_note`, grouped by where the text lives, with Preview, Apply (one `correction.replace` audit row per changed row + a batch id) and a session-independent **Undo this correction** that reads the audit; an albums editor (rename, soft-delete, reorder, remove a photo); direct edits on the screens that lacked them (album name, suggestion text in the preview's Suggestions block, place editor).
- **Web:** inline edit of a pending suggestion's text before accepting (`suggestion.edit`); admin bulk find & replace over pending suggestions with the same preview/apply/undo shape; an admin People editor; comment edit by the author or an admin (`comment.edit`, "(edited)" marker, web-only). Album rename on the web stays deferred unless it falls out of the LWW work.
- **Deploy is step 1** (open item 17): the VM gets `phase-7-cleanup` and this phase's migrations plus the current web code; `/sync/status` → `id_floor.ok`; one full push with zero failed stages.
- **Decisions taken in the prompt's Answers (2026-10-04; 8–9 on 2026-10-08):**
  - **`updated_at` cannot carry LWW on the web** — every `/sync/*` upsert sets it, so on the VM it means "when a push last touched this row". New column pair **`edited_on_web_at` / `edited_on_desktop_at`** on `suggestions`, `people`, `person_name_variants`, `places`, `albums`, set only by human edits (Corrections, People editor, album editor, web editors), never by jobs or sync — the third member of the `tombstoned_at` family, documented beside it in CLAUDE.md. The push never overwrites a field whose row the web edited later than the desktop's human edit; the pull brings the web's text down; **ties go to the web** (it is the copy a relative sees).
  - **No invented caption field.** A photo's words are its pending `description` suggestion; `physical_ref_note` is editable as itself; `description_ai` is untouched.
  - **Master-derived columns are shown, not edited.** `photos.source_folder`, `photos.scan_batch`, `photo_masters.master_path` appear in find & replace as a read-only group ("mirrors the master disk") with a count and no checkbox.
  - **Undo never clobbers newer work.** It restores only rows whose current value still equals what the correction wrote; anything edited since is skipped and listed by id.
  - **`album_photos` and `photo_places` gain soft-delete + `updated_at`** so removals sync like `photo_groups`; **`/sync/place_aliases`** is added (closes the `place_aliases` half of item 11).
  - **Find & replace stays within each tier's own text** — desktop on desktop-owned rows, web bulk on pending suggestions only; comments and group text are edited one at a time. The desktop never holds web-authoritative text it must not push.
  - **Comments:** author edits own, admin edits any, moderators keep hide/unhide only; `comments.edited_at` drives the "(edited)" marker.
  - **Code runs the VM deploy itself** with George approving each prompt. `journalctl -u photoorg` is empty by design — the unit appends to `/var/log/photoorg.log` — noted in GC.md.
- **Accept when:** pytest + npm test green; a harmless desktop correction pushes, shows on the site, undoes, pushes and shows again, audit rows reported; deploy done and one full push with zero failed stages pasted; CLAUDE.md carries the rule; commit `Phase 15: corrections`.
- **Built 2026-10-08.** One migration (`phase-15-corrections`): the
  `edited_on_desktop_at` / `edited_on_web_at` pair on the five editable
  tables, the `sync_web_edit_wins(web, desktop)` function that is the only
  statement of the LWW rule, soft-delete + `updated_at` + trigger on
  `album_photos` and `photo_places` (with `refresh_photos_search_now`
  re-created so a removed album or place leaves the search vector),
  `person_name_variants.updated_at`, and `comments.edited_at`. `down`
  round-trips; it deletes soft-deleted join rows rather than dropping the
  column, because resurrecting a membership somebody removed would be a
  silent re-add.
  - **Desktop:** `modes/corrections/` — `targets.py` (pure: every place
    text lives, three row shapes), `repo.py` (search / preview / apply /
    audit-driven undo), `albums.py`, `places.py`, `ui.py` (three tabs).
    Registered between People and Sync. `faces/repo.py`'s person edit and
    variant add now stamp `edited_on_desktop_at` too.
  - **Sync:** push sends the human-edit stamp on all five tables, the
    soft-delete flags on both join tables, and a new `place_aliases`
    stage that sends **every** desktop place's whole alias set — an
    alias-less place included, since "the last alias was removed" is the
    one state a soft-delete column would otherwise have carried.
    `pull_web_edits` brings the web's wording down before the push, paging
    on a composite `(edited_on_web_at, id)` cursor.
  - **Web:** `services/corrections.js` + `/admin/corrections` (admin-only
    bulk find & replace, same preview/apply/undo shape), inline text edit
    on the suggestions queue, admin People editor (`PATCH /api/people/:id`
    plus variant add/rename), comment edit for the author or an admin with
    an "(edited)" marker, `/sync/place_aliases`, `/sync/pull/web_edits`,
    and the Phase 15 guards inside the five `/sync/*` upserts. Every reader
    of `album_photos` / `photo_places` across `services/` now filters
    `is_deleted = false`.
  - **Two bugs the tests caught, both worth remembering.** (a) An alias's
    text is part of its primary key, so correcting it renames the row and
    the audit entry's key is stale — undo silently skipped every alias it
    should have restored until `repo.key_after_write` existed. (b) `_apply`
    and `_undo` both re-run the search afterwards, so a single status label
    wiped the result of the action a moment after showing it; the status
    line is now the Phase 7 two halves, decision on the left and context
    on the right.
  - **One test had to be taught to see through an interpolation.**
    `sync-resync.test.js`'s structural sweep reads `routes/sync.js`'s
    source; the new guards reach the SQL through a `keepWebEdits()` call,
    so the sweep expands it with the route's own exported helper and
    asserts nothing is left unexpanded. A sweep that cannot see through an
    interpolation is a blind spot, not a pass.
  - **Tests:** desktop +45 (`test_corrections.py` 21,
    `test_corrections_sync.py` 15, `test_corrections_ui.py` 9), web +35
    (`test/corrections.test.js`), covering preview/apply/undo per shape,
    the read-only master group having no checkbox, LWW in both directions
    and the tie, a push after a web edit not clobbering it, a desktop
    merge still re-parenting a variant the web renamed, the composite
    cursor paging past a shared timestamp, place-alias round trips
    including the empty set, join-table removals reaching the site, and
    the comment edit permission matrix.
- **Fix-up 1 (2026-10-08) — the last real deletes, and the `down`
  precedent.** PM review of `2b59e6d` accepted the build and named three
  things to close first; the scoping prompt is appended to
  `prompts/phase-15-corrections.md`.
  1. **`person_name_variants` gets soft-delete.** A nickname removed on the
     desktop went on showing on the web forever — the `album_photos` fault
     with a different table name, and exactly what the Inviolable names.
     `is_deleted / deleted_at / deleted_by` + a live partial index; the
     desktop's People sidebar and Corrections both soft-delete with a
     `person.variant_remove` audit row; the web gets `DELETE
     /api/people/:id/variants/:variantId` (admin only) which stamps
     `edited_on_web_at`; `is_deleted` joins `WEB_EDITABLE` so
     `sync_web_edit_wins` settles a removal exactly as it settles a rename
     — the one soft-delete the cross-tier LWW decides, because the web can
     make it too. A merge moves live variants only. Re-adding flips the
     flag back on the same row. `person_search`'s `variant_tokens` CTE
     filters the flag, so a removed nickname stops finding the person.
  2. **`place_aliases` gets the same treatment.** The route's real `delete`
     is gone: it now flags what the laptop no longer sends and un-flags
     what it does, so a correction, a removal and a restore all travel on
     one route. The per-alias write had to become update-then-insert
     because the unique is on `lower(alias)` — a case-only rename slips
     past an `on conflict (place_id, alias)` upsert and then violates
     `place_aliases_ci_uq`.
  3. **`down` aborts, it does not delete.** Phase 15's own migration had
     `delete from … where is_deleted` in `down`, which is a real delete.
     Both migrations now follow the `photo-back-orphan` precedent: raise
     with the counts and a remedy. Phase 15's `up` is byte-for-byte
     unchanged, because the laptop's three databases have already applied
     it and the VM must apply the same thing.
  Item 4's two checks both passed with no code change: re-adding a photo to
  an album or place already flips the flag (desktop and sync), and Phase
  11's statement triggers on both join tables already cover UPDATE, so the
  laptop's `photo_search` refreshes on a soft-delete. Tests now assert
  both. Tests: desktop +14 (`test_corrections_fixup1.py`), web +10
  (`test/corrections-fixup1.test.js`).
- **Deployed and closed (2026-10-29).** Step 1 finally ran: the three
  migrations, the current web code, `id_floor.ok`, and a push with **0 failed
  stages** (13,290 photos / 13,533 masters / 34,822 suggestions in 255.9 s).
  Verification 3 round-tripped a real correction through the site —
  `Summer 1992 (SYNCTEST) - Canada` read off `cyberdinosaurs.com/albums`,
  then read back reverted after the undo, with all four audit rows and
  `edited_on_desktop_at` carried across. One prod bug fixed on the way: the
  500 page threw `ReferenceError: user is not defined`, because
  `express.urlencoded` sits above the session and `layout.ejs` reads `user`
  unguarded — `middleware/layout.js` now defaults it, with a test that trips
  the real parser. Every acceptance item is met.

## 5. Open items for George
- **Candidate fix-up 12 — shared VLM inbox on the mini.** classify, describe and estimate_date all upload the same 1024-px JPEGs to three per-job inboxes (3 × ~2.5 GB, ~40 min each). One shared inbox with per-job result files, swept only when all three results are collected, would make it one upload. Do it before the next model / prompt-version rerun; not while a queue is running. (2026-09-16)

1. Create the GitHub repo and push the skeleton (Phase 0).
2. Confirm the masters have a backup.
3. ~~Pick the archive's domain name~~ — cyberdinosaurs.com.
4. Move the inference service to the M6 (config change + model re-download). M6 arrived and being set up 2026-09-28.
5. ~~Hand over `classify`, `describe`, `estimate_date` to the mini~~ — all three complete and collected (confirmed 2026-09-29).
6. Bulk-assign the ~12,800 unfiled photos to groups from the desktop Groups panel.
7. Full 28 GB file push once Phase 7 cleanup and the mini jobs are done (uncheck `files_only_for_grouped`).
8. UptimeRobot monitor on `https://cyberdinosaurs.com/healthz` — no hurry.
9. Off-site backup of the VM's nightly pg_dump (S3) — no hurry.
10. Refresh the fail2ban whitelist IP in GC.md if the ISP changes it.
11. ~~Album editing on the web needs album changes pulled back to the desktop (Phase 10 shipped albums read-only)~~ — **closed by Phase 12 (2026-10-30):** admins create / rename / remove / re-order albums and add / remove photos on the site; web-born albums come down through `pull_web_origin` (read-only on the laptop), edits to desktop-born albums through `pull_web_edits` (album row and `album_photos` row each carry the human-edit pair). Original note: Phase 15's LWW carries a *web* edit of an album's name down to the laptop, but nothing yet lets the web create or re-order albums, so the page stays read-only and the desktop's Corrections > Albums tab says so on screen. ~~`place_aliases` (Phase 11) needs the same treatment: no sync route yet~~ — **closed 2026-10-08:** `/sync/place_aliases` ships in Phase 15 and replaces a place's whole alias set, so corrections and removals both travel.
15. **Backs are out of scope for Phase 7 cleanup** (639 back-shaped scans excluded, same rule Dedupe uses). Deskew/crop for backs needs its own pass — the transcription is already captured, so this is cosmetic; schedule after Phase 12.
16. Cleanup's cross-restart undo is manual (from `WORKING_DIR/_versions/` + the `cleanup.accept` audit row); the recipe is in `GC.md`. A UI for it only if George ever wants one.
12. ~~Phase 10 phone checklist~~ — done 2026-09-17.
17. ~~**Resolved 2026-10-29.**~~ The VM took `phase-7-cleanup`,
`phase-15-corrections` and `phase-15-fixup-1` in one window (migrations 0.7 s)
and is now on `ca0dcf0`; the per-`region_key` uniques replaced the global
`master_path` one, and the first clean push in 25 days carried 13,533 masters
including 49 split children with **0 failed stages**. **The premise of the
block was wrong** — the deploy was deferred for three weeks because remote
writes had been refused on 2026-10-04 and nobody re-tested; running the same
runbook from Claude Code on 2026-10-29 was not refused at any step. Re-test a
tooling refusal before planning around it. Original note follows.
**The VM has not run `phase-7-cleanup`** (its last migration is
`phase-11-search`; the VM is on `a2732c7`, 17 days behind `main`). **Corrected
mechanism (2026-10-04):** the `/sync/photo_masters` 500 is *not* the missing
`region` column as first reported — `/var/log/photoorg.log` shows
`duplicate key value violates unique constraint "photo_masters_master_path_key"`
on a Phase 7 split child. The VM still holds the **old global unique** on
`master_path`; Phase 7's migration is what replaces it with a per-`region_key`
one. Same root cause, different mechanism. Everything else now pushes past it
(fix-up 2), but masters metadata, split children and tombstones cannot reach
the site until Phase 7's migration and the current web code are deployed.
A pre-deploy dump exists (`~/backups/photoorg-2026-10-04.dump.gz`, 08:12).
~~**George must run the deploy** — remote writes are refused for Claude Code
(see GC.md "Remote writes are blocked").~~ **Phase 15 answer 7 (2026-10-04):
Code runs the runbook itself and George approves each prompt** — dump (taken)
→ `git pull` → migrations (Phase 7 cleanup + Phase 15) → restart →
`/sync/status` → one full push with zero failed stages. It is step 1 of
Phase 15 and has not happened yet. The companion "why is the journal
silent" question is **answered and closed**: the unit logs to
`/var/log/photoorg.log`, so `journalctl` never had the app's output.
**2026-10-08:** answer 7's arrangement cannot work — the auto-mode
classifier refuses `[Remote Shell Writes]` before George sees any prompt.
**George runs the one-liner Code prepares** (runbook dump line first, then
`git pull --ff-only` → `migrate:up` → `npm ci` → restart → `/healthz`),
**after fix-up 1 is pushed**, so one window takes `phase-7-cleanup`,
`phase-15-corrections` and `phase-15-fixup-1`. Code then verifies read-only
(`pgmigrations`, `/sync/status`, `/var/log/photoorg.log`, caddy 4xx) and
runs the zero-failed-stage push.
18. **`sync_state.json`'s pull cursors are not keyed by the target web's
identity** (recorded 2026-10-08, Phase 15 fix-up 1, when Code rightly declined
to rehearse Phase 15's push against the laptop web). `push()` pulls
unconditionally, so pointing the desktop at a second web server — the laptop's
local one, say — would apply that server's facts into `photoorg` and advance
the VM's cursors, making the next real pull skip rows. Key the state file by
the `/sync/status` identity (the shared-DB guard already fetches it) if a
second target ever exists; until then the desktop points at the VM only, and
this is harmless.
14. Search name strip shows phonetic-only people for ordinary words ("Christmas" → Christina). Harmless (score 50, never displaces hits); if it annoys anyone, hide phonetic-only people from the strip when the same term produced full-text hits. Phase 11 fix-up when convenient.
13. ~~**Resolved 2026-10-02 (Phase 7 fix-up 7).**~~ Root cause: ingest parsed exifread's `Rotated 90 CW` against an exiftool-vocabulary table, so `orientation` was NULL for every photo ever ingested; the fix-up 6 backfill had nothing to key on. Now: 8,672 orientations backfilled, 235 photos' dims corrected, 280 boxes rescaled, 6 cleanup-mapped boxes fixed (Samara restored), `check_working_files` post-condition = 0. Needs one push to reach the site. Original: 235 photos (EXIF 6/8, `orientation` NULL, raw dims stored) slipped past the fix-up 6 backfill; 280 face boxes in the wrong frame, 95 labelled. Fix-up 7 in the Phase 7 prompt repairs them. Original note — check `photos.orientation` on the desktop: Code found no photo with orientation set in the 408-photo local copy. Either the sync omits the column or the fix-up 6 backfill missed. `select orientation, count(*) from photos group by 1` on `photoorg`; phone photos should show 6/8 as well as 1.

19. ~~Bulk-accept AI descriptions into the files?~~ **Closed 2026-11-10.** All remaining items below are done: written into every file (fix-up 3 re-wrote them again), pushed, and both halves of the site loop verified live (Progress 2026-11-10). **Accepted 2026-11-05 (Phase 13 fix-up 2): 12,637 into `description_ai`, 256 imports rejected.** Remaining: (a) ~~finish the writer run~~ done 2026-11-05 (all 12,641 written, 0 due, integrity clean); (b) push (143 grouped files re-send their bytes, every photo's metadata carries the description up); (c) verification 3: open one scan (#1 is written) and one digital photo in Windows Properties and paste the description; (d) verification 4 on the live site: as the test contributor, *Suggest a description* on a Clay Family photo; as admin, accept it from the queue (it answers "already has a description" → **Replace**); push (it pulls first) → the photo is writer-due → write → push; then one **Edit description** as admin, same path. Claude Code's read-only query of the live `users` table was refused, so it did not run the loop. **Decided 2026-11-05: accept them all** — George reviewed samples and the full set via the export review page; corrections happen on the site afterwards. Built as **Phase 13 fix-up 2** (`prompts/phase-13-metadata-writer.md`): accept the ~12,677 ai suggestions into `description_ai`, reject the ~256 folder-name imports as redundant (the import album already names the event in the file), full writer re-write, and a verified/added description edit path on the site. Runs before the group bulk-assignment. Original note: **Bulk-accept AI descriptions into the files?** 12,933 `description` suggestions are pending and 0 accepted, so Phase 13's first write carries no descriptions (answer 5, 2026-10-29). If George wants the AI text in the files, the cheapest moment is **after Phase 13 closes and before the group bulk-assignment** — every later accept re-writes and re-pushes the file. His call; nothing is built for it yet.

20. **24 files carry old Picasa/Lightroom keywords** ("Fall Area Camporee", "Oshkosh 2009") that Phase 13 replaces in the working copies (the masters keep them; the dry-run census lists the files). If those events matter, George creates the two albums from the desktop and adds the 24 photos — a two-minute job, not an import tool.

21. *(fix queued: Phase 9 fix-up 3, 2026-11-05.)* **Bug — Metadata panel's batch box wants the full batch name** (George, 2026-10-29). The field is labelled `Batch:`, so George typed `00033`; `scan_batch` holds `Batch 00033`, nothing matched, and the run reported an ordinary-looking "0 due" (`job_runs` 38, scope 0). Fix: accept the bare number (prefix `Batch ` when the text is all digits) or offer the batch names as a completer, and say "no photos in batch '…'" when the scope is empty rather than "0 due". The CLI's `--batch` has the same exact-match behaviour.

22. **Bug — a QThread is destroyed at quit when the app closes within ~2 s of starting** (found 2026-10-30 by fix-up 1's new Qt message handler). The 07:20 `--smoke` run logged `CRITICAL qt: QThread: Destroyed while thread '' is still running` as it exited: some mode starts a `BackgroundJob` at construction (the Metadata panel's due count is the likely one — it takes ~1.3 s) and nothing joins it on close. It is the same abort class as the Sync tab's, harmless in normal use (nobody quits that fast) but it would hide a real shutdown crash. Fix: give that mode `running_job()` / `shutdown()` like Sync, so `MainWindow.closeEvent` joins it.

23. **Deferred from Phase 12 verification + test leftovers (2026-11-05).** (a) Page latency while a long zip job builds was untestable — the whole-archive job finished in 5 s with only 139 files on the server; during the first real whole-archive job after the full file push, time a page request while it runs and record it here. (b) ~~Album 6 was named "Summer 1992 - Canada (test)" on both tiers.~~ **Done (confirmed 2026-11-15): the "(test)" rename is reverted.** Its description ("Ben, Patty, Lola, Chuck, Rebecca, George, Dorothy") stays as George's own unless he says otherwise. (c) ~~The web-born test album "Testing 2" (id 1000000000000, 2 photos) is still live — soft-delete it on the site, or keep it as a sandbox.~~ **Done 2026-11-15: George removed it on the site.** The soft-delete reaches the laptop on the next pull and marks its photos (incl. #14470) writer-due; the write + push then scrub "Testing 2" from those files' Explorer Titles.

24. **Groups-panel findings (PM review, 2026-11-05, while walking George through bulk-assign).** (a) `resolve_photo_ids` (`sync/bulk.py`) does not exclude `is_private`, so a year/batch bulk-assign would put a private photo into a group — the model forbids that ("a private photo is in no group"); `unfiled_ids` right next to it excludes private correctly. 0 private photos today, so latent, but fix before the bulk assignment: add `is_private = false`. (b) `unfiled_ids()` exists but the Groups tab's filter dropdown has no "unfiled" option, so "assign everything to one group" takes ~60 exact-match operations instead of one. (c) The `scan_batch` filter is exact-match — the same trap as item 21's Metadata batch box (`00020` matches nothing, `Batch 00020` required) with the same silent 0. Fold (a)–(c), plus item 21, into a small Groups/usability fix-up before the bulk assignment. **Written as Phase 9 fix-up 3 (2026-11-05)**, which also adds George's assignment workflow: a people-names filter with an only-unfiled restriction, so rules run as a first-wins cascade (“these people → Arbuckle; those people → Clay Family unless already grouped”), with preview-before-apply.

25. **No desktop edit path for an accepted description** (Phase 13 fix-up 2, by design for now). George corrects descriptions on the site (Edit description / accepting a member's suggestion), and both come down through `pull_confirmed`. The desktop shows `description_ai` but cannot change it, and Corrections' find & replace does not cover it (its description target is pending suggestions only). If a typo ever spans many descriptions (a Canaca-style bulk fix), add `photos.description_ai` as a Corrections target. It must stamp the photo so the push and the next pull agree; `photos` has no `edited_on_*` pair today.

26. **Sync tab UI: one Pull button, plain results** (George, 2026-11-10: "this UI is horrible"). Three pull buttons whose names don't say what they bring (he pressed *Pull approved contributions* waiting for an accepted description), results shown as raw dicts (`done: {'contributions': 0, 'files': 0}`), and a *Write metadata* button that silently hides at 0. Written as **Phase 9 fix-up 4** in `prompts/phase-09-web-core-sync.md` — **deferred to Phase 16 by George (2026-11-10)**: the Pull rework happens inside the full desktop UI rework, not piecemeal; the fix-up text stays as the spec and is collected in `prompts/phase-16-desktop-ui.md` (the Phase 16 backlog) with the rest of the shell items. The prompt file also holds George's uncommitted fix-up 3 (the Groups cascade); commit them together.

27. ~~**Pillow 13 breaks 16-bit TIFF saves**~~ **Fixed 2026-11-16, cap lifted.** `render._save` no longer passes `mode=` — Pillow infers `I;16` / `L` / `RGB` from the array on 12 and 13 alike (the 16-bit TIFF round trip is bit-exact on both), and `_save` raises if the inferred mode is not the one `_pil_mode_for` expects. The three uint8 preview/hash `fromarray` calls dropped `mode=` too (deprecated since Pillow 12), and `test_face_orientation` reads pixels through numpy instead of `getdata()`. Cleanup + face + metadata tests pass on 12.3 with Pillow deprecations as errors; the full desktop suite is 784 passed / 1 skipped on Pillow 13.0.0, which the desktop venv now runs. Original note: (found 2026-11-16 by the desktop move). A fresh venv picked up Pillow 13.0.0 and `test_a_sixteen_bit_greyscale_tiff_stays_sixteen_bit` failed: `Image.fromarray(img_arr, mode="I;16")` in `modes/cleanup/render.py` `_save` raises "Invalid mode for data type" — accepting a cleanup on any 16-bit greyscale scan would fail the same way. `desktop/pyproject.toml` now caps `Pillow<13` (the desktop venv runs 12.3.0, suite green). Fix `_save` for 13 (let Pillow infer the mode from the uint16 array) and lift the cap. The same run warns that `Image.getdata` goes in Pillow 14.

28. **Sync → Groups list is empty until Refresh is pressed** (George, 2026-11-16: "No groups are listed on the Sync tab."). `SyncMode._refresh_groups` (`modes/sync/__init__.py`) runs only from the tab's Refresh button and after a bulk Assign/Unassign. Nothing loads the list at startup or when the tab is shown, so it looks as if there are no groups. The data is fine: `group_summary` returns Clay Family (143 photos, 2 members) and 12,547 unfiled. The label also still says "Groups on this laptop:". This is in the Phase 16 backlog, but it's a one-line fix (refresh on first show) if George wants it sooner.

29. **QThread destroyed at quit in long sessions, too** (widens item 22; found 2026-11-16 on the desktop). `photoarchive.log` has `CRITICAL qt: QThread: Destroyed while thread '' is still running` at 09:38 and 12:52, from two sessions that had each been open for an hour or more. Neither logged "Photo Archive exiting". So this isn't only the "quit within 2 s" case: some background job is still unjoined at close in normal use, or the process was killed. Ask George how those windows were closed. Then find which mode holds a live `BackgroundJob` without `running_job()`/`shutdown()` (Metadata panel's due count first, then Faces/Cleanup previews).

## 6. Risks

- Volume: ~17k files means every review UI must be keyboard-first and resumable, or George will not finish. Triage exists to shrink the set before faces and cleanup run.
- Inference throughput: 5–15 s per image × ~10k keep-set images is days, not a night. Batch runner must be restartable and jobs prioritised (backs first, then faces, then describe, then date).
- Disk: full-resolution working copies plus derived versions plus thumbnails. Budget 2× the masters' size on the laptop and on the VM.
- Scanning continues: ingest, triage, and sync are all incremental by design; new batches are just another run.
- **Id-range partitioning (Phase 9 fix-up 1).** Desktop-born rows use low ids, web-born rows start at `WEB_ID_FLOOR`. George's DBA instinct: this will bite eventually. Known failure modes: a third writer appears (second web instance, a script inserting directly); a DB restore or `setval` resets the VM sequences below the floor; an int4 table gets close to the floor; someone forgets the rule. Mitigations in place: one shared constant, sync refuses to cross the floor in both directions, tests seed overlapping ids. Escape hatch if it bites: add `origin text` + `origin_id` columns and migrate to UUID/ULID primary keys — contained because every cross-machine id passes through the sync layer. Check `/sync/status` sequence positions after any VM restore.
