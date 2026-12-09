# MathQuest project context (keep this file current)

RULE: after every successfully completed phase (merged, and live where applicable), update the
"Phase log" and "Open items" sections below before reporting the phase as done.
This repo is PUBLIC: never put emails, user ids, billing ids, keys or local backup paths in this file.

## What this is
"Monster Runs" / MathQuest: kid-friendly math runner game growing into a STEAM play-and-learn platform.
An AI agent builds games from a user's prompt. Three roles: student, teacher, parent (adults authorize students).
Also a standalone Spelling Stars page.

## Architecture (current)
- Hosting: GitHub Pages, https://genalpha24.github.io/MathQuest/ (repo GenAlpha24/MathQuest, branch main).
  A Firebase Hosting config for clever-minds.com also exists (PR #14); generateGame CORS allows it (PR #13).
- Client: single-file `index.html` (inline CSS/JS + Firebase ES-module block, SDK 10.12.2 from gstatic CDN).
  No build step, no framework. `questions.js` = question bank (grades Pre-K to 5). `spelling.html` = Spelling Stars.
- Backend: Firebase project `mathquest-ca395` (Blaze). Auth email/password + Anonymous (spelling page).
  Firestore with `firestore.rules` as the security layer (web config is public by design).
- Firestore collections: users, usernames, leaderboard, linkCodes, links, inviteQuota, games, usage, spellingScores.
- Cloud Functions (`functions/`, Node 24, 2nd gen): callable `generateGame` in us-central1, runs as the
  `mq-game-builder@` service account (Vertex AI User, Datastore User, Logs Writer). Gemini via Vertex AI
  (`@google/genai`); model id lives only in `MODEL_ID` in `functions/lib/config.js`; Vertex location `us`.
- Generated games: schema v2, templates quiz, picturequiz, memory, sequence, sort, catch. Pictures are declarative
  JSON (bar chart, pie/pizza, number line, clock, shapes, emoji groups, pictograph...) drawn as SVG by trusted
  client code. Model output is untrusted: validated server-side, rendered via textContent/createElementNS only.
  Custom games never write best score, level, gems or the global leaderboard.
- Offline/local-only fallback must keep working. `deploy/` (old AWS CloudFront/S3) is dead; ignore it.
- Local-only, gitignored: index-Crayon-version.html, index-Original.html. Never commit `functions/.env.*`.

## Role / authorization model
- Role chosen at signup, immutable (no in-app role change; owner-only console steps in README.md).
- Students start pending (play solo, off leaderboard) until linked. Linking: adult invites by userid or email
  (primary), or student enters adult's code and adult approves (fallback). Email normalized lower(trim).
- A linked adult can read a student's profile only after the student accepts or the code request is approved.
- Invite limit: 30 per adult per UTC day, enforced in rules. Legacy role-less docs backfill to student/active.

## Phase log
- Phase 0: repo synced, tooling (Node 26, Firebase CLI, Java 21). DONE
- Phase 1: roles + authorization, PRs #1-#5. DONE
- Phase 1b: parent progress view, invites for active students, consent-gated reads, invite quota, PR #6. DONE
- Chest perks: 7 new perks, PR #7. DONE
- Phase 2: STEAM game builder (generateGame + Create a Game), PRs #8, #9, #10. LIVE (real Gemini calls seen in logs).
- Phase 3: templates + pictures, PR #11; Sort It reliability fix PR #15. LIVE (functions deployed).
  Owner playtest of every template on real devices still pending.
- Grade 3 questions from a PDF: PR #12.
- Spelling Stars: PR #16 (page + spellingScores rules), PR #17 (home button + back link). Rules deployed,
  Anonymous sign-in enabled, public read verified. Owner to confirm a score saves.
- Phase 4 (NOT STARTED): community games, teacher/parent assignments, per-game leaderboards.
  Branch idea feature/community-games. Needs owner decisions first: sharing scope (suggested class/family only),
  moderation (report + adult hide), leaderboard privacy (nicknames, linked students only), student game sharing.

## Open items / known gaps
- FAILING TEST on main: functions/test/e2e.test.js:226 (invalid-once retry for a picture game, TypeError reading
  'kind' of null). Pre-existing before PR #17, likely since PR #15. Undiagnosed: stale test vs live bug.
- Container image cleanup policy not set in us-central1 (CLI warns of small monthly cost).
  Fix: `firebase functions:artifacts:setpolicy`.
- Pre-filter refusals do not use quota; App Check is off (`enforceAppCheck: false`).
- Spelling scores are client-reported (cap 100000), fine for fun only.
- Real-device testing of drag (Order It, Sort It) and Bubble Pop timing.
- Signup failing after Auth account creation but before the profile doc leaves an email that cannot retry.
- Self-asserted users.email; email exposed via usernames/{userid} reads.
- "More obstacles" request was parked (plan rejected, no code).

## Working agreements
- One feature per branch, PR to main; owner merges unless they ask the agent to. Never push to main directly.
- Deploy order: functions and rules FIRST, then merge the client PR.
  Rules: `firebase deploy --only firestore:rules,firestore:indexes --project mathquest-ca395`.
  Functions: `firebase deploy --only functions --project mathquest-ca395 --non-interactive` (without it the CLI
  waits on a cleanup-policy prompt). Verify with `firebase functions:list --project mathquest-ca395`.
- Destructive actions on live data need explicit owner confirmation first.
- Tests (run from repo root; check ports 8080, 9099, 5001, 4400 are free first; stop only stale emulator pids):
  `node --test functions/test/unit.test.js functions/test/visuals.test.js functions/test/templates.test.js`;
  `firebase emulators:exec --only auth,firestore --project demo-mathquest "node --test functions/test/handler.test.js"`;
  with `$env:MQ_MOCK_MODEL='1'`: `firebase emulators:exec --only auth,firestore,functions --project demo-mathquest "node --test functions/test/e2e.test.js functions/test/client.test.js"`;
  `firebase emulators:exec --only firestore --project demo-mathquest "node --test rules-test/rules.test.js"`.
  Last known: 451 / 50 / 43 of 44 (one failing, above) / 69.
- Pages deploys sometimes time out; rebuild with `gh api -X POST repos/GenAlpha24/MathQuest/pages/builds`.
- Windows PowerShell often swallows or garbles git/gh/firebase output: write long output to a file under $env:TEMP
  and read it; re-check with `git ls-remote`, `gh pr list --head <branch> --json number,url,state`.
  Use `gh pr create --body-file <file>`. Watch for an accidental UTF-8 BOM in index.html; it uses CRLF.
- Do not claim runtime verification that was not executed; separate executed from only-traced.
