# Betűvető — Development Roadmap

> **Purpose of this document.** A comprehensive, batch-by-batch implementation plan for
> evolving Betűvető from a single-user demo into a multi-user, multi-language word game
> with an admin interface and mobile distribution.
>
> **Audience.** Each batch is written so it can be handed to an AI coding assistant
> (Sonnet/Opus class) or a junior developer as a self-contained work order: explicit
> scope, acceptance criteria, files to touch, and known gotchas. Batches are ordered by
> dependency — do not skip Batch 0 and 1; almost everything else builds on them.
>
> **Revision (2026-07, PR #7 discussion):** target architecture changed from
> "HF Space + SQLite" to **Vercel + Supabase**. The architectural-decisions section and
> Batches 1, 2, 7 and 8 were rewritten accordingly; Batch 0 still targets the current
> FastAPI app (it closes live security holes and defines the contract for the port).
>
> **Revision (2026-07, Neon switch):** the free Supabase allocation is committed to another
> project, so persistence + auth move from Supabase to **Neon** (serverless Postgres, which
> now bundles a free managed auth service — 60k MAU, Google OAuth). Realtime (Batch 7) moves
> to **Ably**, since neither Neon nor Vercel provides it. Batches 1.1–1.2 shipped on Supabase
> (#9, #10); Batch **1.5** re-points them to Neon. Rationale, free-tier numbers and the
> anonymous-auth caveat are in the architecture decisions below.
>
> **Status legend:** `[ ]` not started · `[~]` in progress · `[x]` done

---

## Current state (as of 2026-07, for orientation)

| Component | Location | Notes |
|---|---|---|
| Backend API | `backend/main.py` | FastAPI, single file, ~320 lines. **One global `GameState` shared by every visitor.** No DB, no auth, no tests. |
| Frontend | `frontend/` | React 19 + Vite 7 + Tailwind 3, PWA plugin configured. All persistence in `localStorage`. Timer, high scores and "failed words" learning live **client-side only**. |
| Word list | `data/magyar-szavak.txt` **and** `backend/data/magyar-szavak.txt` | ~161k Hungarian words, duplicated in two places. |
| Legacy app | `streamlit_app.py`, `game_logic.py`, root `requirements.txt` | Old Streamlit version; logic duplicated from `backend/main.py` and already drifted. |
| Deploy | `.github/workflows/hf_sync.yml`, `backend/Dockerfile` | Push-to-main syncs backend to a Hugging Face Space (port 7860). Frontend deploys via Vercel's GitHub integration (config not in repo). **The target architecture below retires the HF Space in Batch 1.** |

**Core loop today:** backend picks a random word of length 7, sends the scrambled letters
(*and the solution, and the full list of findable words*) to the client; client submits
guesses; score = length²; 3-minute countdown runs in the browser; a "failed word"
reappearance system (weight multipliers) lives in backend process memory and is lost on
every restart.

**Progress since this snapshot:** Batch 0 shipped (#8). Batch 1.1–1.2 (Postgres schema,
wordlist importer, TypeScript Vercel API) shipped on Supabase (#9, #10) and are being
re-pointed to Neon in Batch 1.5. The table above describes the *starting* point, kept for
orientation.

---

## Architectural decisions (locked in for all batches)

These are decided once, here, so individual batches don't re-litigate them:

1. **Hosting: Vercel + Neon (both free tier).** The frontend (static build) and the game
   API (TypeScript serverless functions) live on Vercel — the frontend already deploys
   there. Postgres **and** auth come from one **Neon** free project (Neon Auth is a managed
   Better-Auth service, 60k MAU, Google OAuth built in). Realtime — needed only for
   multiplayer (Batch 7) — comes from **Ably**, because neither Neon nor Vercel provides it.
   The Hugging Face Space and `hf_sync.yml` are retired at the end of Batch 1.
   *Why not Supabase (the prior pick):* its free allocation is committed to another project.
   Neon is a clean swap — same Postgres, keeps the whole relational plan — and actually
   removes Supabase's 7-day-pause chore (Neon scales to zero and resumes on the next query).
   *Why not HF for the backend:* free HF Spaces have ephemeral disks (no DB), ~48 h sleep
   with slow cold starts, and no custom domain (needed for the Android TWA in Batch 9).
2. **Backend language: TypeScript.** Batch 1 ports the ~320-line FastAPI app to Vercel
   API routes (`api/` directory). One-time cost, paid exactly when the backend was due a
   restructure anyway; afterwards the whole stack speaks one language and the platform's
   Auth/Realtime SDKs are first-class. The Python backend (`backend/`) is deleted once
   the port is verified against the Batch 0 contract tests.
3. **Database: Neon Postgres.** Schema lives as plain SQL migrations in `migrations/`,
   applied by a small postgres.js runner (`npm run db:migrate`) — there is no Supabase CLI.
   Serverless functions query through **postgres.js** against Neon's pooled connection
   string (`prepare:false`, since the pooler is PgBouncer transaction-mode) — no driver swap
   was needed from the Supabase build, which already used postgres.js. (Neon's
   `@neondatabase/serverless` HTTP driver is an option if per-invocation connection setup
   ever becomes a bottleneck.) **The security boundary is that the client never receives DB
   credentials at all** — every query runs in a Vercel function holding `DATABASE_URL`, so no
   table of answers is ever client-readable. (Postgres RLS is therefore optional here —
   defense-in-depth, not load-bearing as it was under Supabase's anon key.)
4. **Identity: anonymous-first via a signed device cookie; Neon Auth reserved for Google.**
   **Confirmed 2026-07-24:** Neon's managed Better Auth does not support anonymous sessions
   (the `anonymous` Better Auth plugin isn't in Neon's supported-plugin list or roadmap).
   So Batch 2 mints its own signed, HTTP-only anonymous cookie for device identity — nobody
   is ever forced to sign in to play — and Neon Auth is reserved for the Google OAuth
   *identity link* in Batch 8 (an upgrade for cross-device continuity, never a login wall).
5. **Server-authoritative game state.** After Batch 1, the client never receives the
   target word or the solution list during an active game, and the server enforces the
   timer and computes all scores. Serverless statelessness makes this structural: there
   is no process memory to lean on — all game state lives in Postgres.
6. **Language/wordlist model:** every game row references a `wordlist_id`; word data
   lives in a `words` table, not in flat files at runtime. Flat files remain the *import*
   format. Each word row stores a `signature` (its letters sorted alphabetically,
   indexed): the findable words for a board are exactly those whose signature is a
   multiset-subset of the board's letters — enumerable as ~100 signature combinations for
   a 7-letter board — so possible-words is one indexed `WHERE signature IN (...)` query
   instead of a 161k-row scan per game start (which would eat the serverless time budget).
7. **Multiplayer transport: Ably** (free tier: 6M messages/month, 200 concurrent
   connections), room-based, co-op. Vercel functions cannot host WebSocket servers and Neon
   has no realtime, so Ably fills the gap — guesses still go over REST, and the API route
   publishes progress to the room channel. Only introduced in Batch 7.
8. **Android: PWA → Trusted Web Activity (Bubblewrap)**, not a native rewrite. See the
   challenge notes in Batch 9.
9. **API versioning:** all new endpoints under `/api/v1/`; keep old paths as thin aliases
   until the frontend is migrated, then delete them.
10. **Free-tier operating notes (know these, don't fight them):**
    - Neon free tier: 0.5 GB storage, 100 compute-hours/month, scale-to-zero with near-
      instant resume, up to 100 projects. **No inactivity pause/delete** — so, unlike
      Supabase, no keep-alive cron is needed.
    - Vercel Hobby is **non-commercial** — fine for a free game; revisit on monetisation.
    - The function timeout (10 s default) is the compute budget — hence the signature
      design in (6); no endpoint may scan the full wordlist per request.
    - Ably free tier (Batch 7): 6M messages/month, 200 concurrent connections — ample at
      hobby scale, but keep messages coarse (progress updates, never keystrokes).

---

## Batch 0 — Bug & security fixes (do first, no new features)

*Goal: the existing single-player game becomes correct, honest and safe to expose
publicly — without changing its feature set. Everything here is independently shippable.*

*Note: these fixes target the current FastAPI app even though Batch 1 ports it to
TypeScript — they close live security holes now and, together with 0.10's tests, define
the behavioural contract the port must preserve. Keep each fix minimal accordingly; skip
container/infra polish that the migration makes moot (flagged per item).*

### 0.1 `[x]` Stop leaking the solution to the client
- `POST /api/game/start` returns `target_word` in its response (`backend/main.py`,
  `start_new_game`) — anyone with DevTools sees the answer instantly.
- `GET /api/game/state` returns `current_word`.
- `GET /api/game/possible_words` returns the **full solution list at game start**; the
  frontend only needs the *count* while playing and the word list only *after* the game ends.
- **Fix:** remove `target_word`/`current_word` from live responses; split possible-words
  into `GET /api/game/possible_words/count` (allowed any time) and the full list only
  when `game_active == False`. Frontend: track "was this word failed before" via a
  server-set flag (`is_previously_failed` already exists) instead of comparing against
  `target_word`; fetch the full remaining-words list only on game end.
- **Accept:** with a game in progress, no API response contains the target word or any
  unfound word.
- **`is_previously_failed` removed 2026-07-30** (Batch 10, product decision — see item 3's
  updated note): per-word failure history is no longer shown to players at all, so the
  flag this acceptance criterion built on no longer exists. `game/start` never leaked the
  target word to begin with either way; this item's own accept condition still holds.

### 0.2 `[x]` Fix the shared-global-state hazard (interim mitigation)
- One `GameState()` instance serves all clients: two simultaneous visitors overwrite each
  other's word, and `POST /api/game/reset` lets anyone kill anyone's game. The real fix
  (per-session games) is Batch 1; the *interim* fix is to key game state by a
  server-generated `game_id` (random UUID returned by `/start`, required by
  `/guess`, `/rescramble`, `/state`), stored in an in-process dict with a TTL sweep
  (games expire 30 min after start). This is ~60 lines and removes the worst hazard now.
- Also add a `threading.Lock`/per-game lock around mutations — FastAPI runs handlers
  concurrently.
- **Accept:** two browsers can play different games at the same time without interfering;
  a `guess` with an unknown/expired `game_id` returns 404.

### 0.3 `[x]` CORS misconfiguration
- `allow_origins=["*"]` together with `allow_credentials=True` is an invalid and unsafe
  combination (browsers reject it the moment credentials actually matter).
- **Fix:** read allowed origins from env (`CORS_ORIGINS`, comma-separated; default
  `http://localhost:5173`). Keep `allow_credentials=True`.
- **Accept:** requests from unlisted origins are rejected; local dev still works.

### 0.4 `[x]` Enforce the timer server-side
- The 180 s countdown exists only in React state; the API happily scores guesses forever.
- **Fix:** store `started_at` and `duration_seconds` per game; `/guess` rejects (with a
  clear `game_ended: true` payload) once expired. Return `ends_at` (epoch seconds) from
  `/start` so the client clock just renders it — this also fixes drift on tab-sleep.
- **Accept:** a guess sent 181 s after start scores 0 and reports the game ended,
  regardless of client behaviour.

### 0.5 `[x]` Replace the "1-letter guess = reveal" hack
- `guess_word` treats any single-character guess as "give up and reveal" — an accidental
  single letter + Enter silently ends the game and marks the word as failed.
- **Fix:** dedicated `POST /api/game/give_up` endpoint; single-character guesses become a
  normal "too short" validation error (min length 3, see 0.6). Frontend: an explicit
  "Feladom" (give up) button behind a confirm.
- **Accept:** no guess input can end the game; give-up works via its own endpoint.

### 0.6 `[x]` Minimum word length inconsistency (2 vs 3)
- `get_possible_words` counts words of length ≥ 3, but `/guess` accepts and scores any
  dictionary word ≥ 2 (frontend blocks only length < 2). Finding a valid 2-letter word
  breaks the found/total counter and the "all words found" bonus logic.
- **Fix:** single `MIN_WORD_LENGTH = 3` constant enforced in `/guess` and reflected in the
  frontend; message "Legalább 3 betűs szót adj meg."
- **Accept:** 2-letter guesses are rejected; `foundWords.length` can never exceed
  `possibleWordsCount`.

### 0.7 `[x]` Validate `target_length` input
- `POST /api/game/start?target_length=...` accepts any int (also unbounded via the JSON
  body variant). **Fix:** FastAPI `Query(ge=5, le=10, default=7)` / pydantic
  `Field(ge=5, le=10)` — this also pre-builds the contract for Batch 2's length option.

### 0.8 `[x]` Frontend robustness fixes
- `JSON.parse(localStorage.getItem(...))` in `App.jsx` (mount effect) has no try/catch —
  one corrupted value white-screens the app. Wrap in try/catch, fall back to `[]`.
- `startGame()` fallback in `api/client.ts` fires a *second* `/start` if the first
  returned non-OK — with the query-param endpoint working, delete the `/api/game/start/body`
  compatibility fallback (and the backend twin endpoint) entirely.
- `is_seven_letter` (backend) is hardcoded to 7; use `len(word) == len(current_word)`
  ("found the target-length word") so it survives the word-length option. Rename the
  response field to `is_full_length`.
- `handleSubmit`'s `useCallback` closes over `recordFailedWord` without listing it —
  convert `recordFailedWord` to `useCallback` and add it to the deps (currently a
  stale-closure landmine for future edits).
- **Accept:** `npm run lint` passes with react-hooks rules satisfied; corrupted
  localStorage does not crash the app.

### 0.9 `[x]` Repository hygiene
- Delete the duplicated wordlist: keep `data/magyar-szavak.txt` as the single source; the
  Dockerfile/HF workflow already copy `data/` in — make `backend/data/` go away (adjust
  `WORDLIST_PATH` default and `hf_sync.yml` if needed).
- Remove the legacy Streamlit app (`streamlit_app.py`, `game_logic.py`, root
  `requirements.txt`, Streamlit vars in `.env.example`) — it duplicates game logic that
  has already drifted. If sentimental, move to `legacy/` with a README note; do not keep
  it importable.
- Rewrite `README.md`: it currently claims "React 22", "OpenClaw AI integration" and cuts
  off mid-sentence at "## Development Setup". Document: what the game is, how to run dev
  (`run_dev.sh`), how deploy works, where the wordlist comes from (and its licence — verify!).
- Dockerfile hardening: **skip** — the HF Space and its Dockerfile are retired in
  Batch 1 (see architecture decisions); don't invest in the container.
- Add `LICENSE` file (decide: MIT for code; document wordlist licence separately).

### 0.10 `[x]` Minimal test harness + CI
- pytest is already in `backend/requirements.txt` but there are zero tests.
- **Add:** `backend/tests/` with FastAPI `TestClient` covering: start→guess→score flow,
  can-form logic (including Hungarian accented letters ÁÉÍÓÖŐÚÜŰ and double letters),
  timer expiry, invalid `target_length`, unknown `game_id`. A GitHub Actions workflow
  (`ci.yml`) running `pytest` + `npm run lint` + `npm run build` on every PR.
- Write the tests against the **HTTP surface** (requests/responses), not Python
  internals: they double as the behavioural contract for the Batch 1 TypeScript port,
  where they get translated to Vitest and must pass against the new API unchanged in meaning.
- **Accept:** CI is green and required; every later batch adds tests to this harness.

---

## Batch 1 — Foundations: port to Vercel + Neon

*Goal: the load-bearing migration everything else depends on. No user-visible features,
but after this batch the app runs on the target architecture with real persistence, and
the HF Space is gone. Requires Batch 0 (especially 0.10's contract tests) to be done first.*

*Note: 1.1–1.2 were first built on Supabase (#9, #10); 1.5 re-points persistence to Neon.
The schema and API logic are Postgres-generic and carry over — only the driver, migration
runner, auth wiring and env vars change.*

### 1.1 `[x]` Postgres schema + wordlist importer  _(built on Supabase in #9; DB re-pointed to Neon in 1.5)_
- Commit SQL migrations (in `supabase/migrations/` as shipped; moved to `migrations/` in 1.5) for:
  - `players(id UUID pk references auth.users, created_at, display_name nullable, is_admin bool default false, preferred_length int nullable)`
  - `games(id UUID pk, player_id fk nullable, wordlist_id fk, target_word, target_length, started_at, ends_at, ended_at nullable, final_score, found_count, possible_count, status enum[active,finished,abandoned,given_up])`
  - `game_guesses(id, game_id fk, word, correct bool, score, created_at)` — needed later for review/anti-cheat and "words found" history.
  - `word_stats(player_id, word, times_failed, times_solved, last_failed_game_seq)` — replaces the in-memory `failed_words` dict, per player.
  - `wordlists(id, code e.g. 'hu', name, active)` and `words(id, wordlist_id, word, length, signature, active bool default true, source enum[original,suggested], created_at)` — index on `(wordlist_id, signature)` and `(wordlist_id, length, active)`.
- **Security boundary: the client never gets DB credentials** — all access is via the API
  functions holding `DATABASE_URL`. (Under Supabase this was enforced with RLS deny-all +
  service-role key; on Neon the client simply never connects to Postgres, so RLS is optional
  hardening.)
- Importer script `scripts/import-wordlist.ts` loading `data/magyar-szavak.txt` into
  `words` (idempotent batch upserts), computing `signature` (sorted letters) per word.
- **Gotcha for the implementer:** normalise words to `NFC` + uppercase on import **and**
  on every guess (`word.normalize('NFC').toUpperCase()`), so composed vs decomposed `Á`
  compare equal; Hungarian uppercasing is locale-safe in JS but be explicit about NFC.
- **Bug found and fixed 2026-07-30:** `normalizeWord()` only ever checked length, never
  content — hyphenated compounds and multi-word phrases in the Hungarian source
  dictionary ("ADÓ-VEVŐ", "BIMBÓS KEL") were imported as ordinary active words (2,882 of
  them, live in production, spanning every playable board length). Any one could be
  picked as a game's target, scrambling a hyphen/space onto the board that the on-screen
  keyboard has no key for — an unplayable puzzle. Fixed with a Unicode-letters-only check
  (`\p{L}`, not a hardcoded per-language charset, so a genuine loanword letter like
  "DOPPELGÄNGER"'s Ä still passes) in `normalizeWord()`, plus `migrations/0011` to purge
  the words already imported before the fix. `scripts/verify-db.ts` now asserts zero
  non-letter words as a standing invariant.

### 1.2 `[x]` Port the API to TypeScript Vercel functions  _(DB driver swapped to Neon in 1.5)_
- Recreate the FastAPI endpoints as Vercel API routes under `/api/v1/` (thin aliases at
  the old paths until 1.3 lands). Same behaviour as the post-Batch-0 app; game state
  lives in the `games` table — there is no in-process state at all.
- Possible-words is computed **once at game start** via the signature-subset query
  (enumerate multiset subsets of the board's letters, length ≥ 3, one `WHERE signature
  IN (...)`) and stored on the game row (`possible_count`; the word list itself can be
  recomputed at game end — do not send it to the client while active, per 0.1).
- Guess check = single indexed lookup in `words` (active only), then the can-form check
  against the game's letters, then insert into `game_guesses` — all in the function.
- Port the Batch 0 pytest contract tests to Vitest; they must pass unchanged in meaning.
- **Accept:** full game flow works against a Vercel preview deployment; a redeploy
  mid-game loses nothing.

### 1.3 `[x]` Frontend cutover + retire the Python stack
- Frontend and API are same-origin: dropped `VITE_API_BASE_URL` and the Vite dev proxy in
  favour of `vercel dev` (`vercel.json` gained a `devCommand` that runs the Vite dev server
  and lets `vercel dev` proxy to it; `run_dev.sh` is now just `exec npx vercel dev`).
  Verified locally: `/api/v1/health`, `/api/words/count`, and the frontend all serve
  correctly from one `vercel dev` origin. The `/api/game/start/body` fallback was already
  gone (0.8).
- Deleted `backend/` and `.github/workflows/hf_sync.yml` (CI's backend pytest job dropped
  too). Updated README/`frontend/README.md`/`.env.example` for the new stack.
- **Not done by this PR:** the Hugging Face Space itself still exists on HF's side — this
  repo no longer pushes to it, but deleting the Space is a separate action on that account.

### 1.4 `[x]` Ops & backups
- **No keep-alive needed** — Neon has no inactivity pause; it scales to zero and resumes on
  the next query. (This item existed only for Supabase's 7-day pause; dropped.)
- `/api/v1/health` (one cheap `select 1`) shipped, covered by the contract suite, verified
  live against a Neon-backed preview.
- Backups: **intentionally deferred**, per this item's own condition — there's no score
  data yet (Batch 2 identity hasn't shipped). Revisit the monthly `pg_dump` GitHub Actions
  backup once real player/game data exists to protect. (The earlier blocker — the push
  token lacking the `workflow` scope — is resolved; the token now has it.)
- **Backup shipped 2026-07-25** (unblocked: Batch 2 identity has since landed, so there's
  real player data to protect): `.github/workflows/backup.yml`, monthly `pg_dump` against
  the Neon pooled connection string, uploaded as a 90-day workflow artifact. Pins
  `postgresql-client-18` from the PGDG apt repo rather than Ubuntu's default (checked live:
  the Neon project is on Postgres 18, and a mismatched `pg_dump` major hard-errors).
  **Needs one manual step before it's live:** add a `DATABASE_URL` repository secret
  (Settings → Secrets and variables → Actions) — a workflow can't create its own secret.
  Use `workflow_dispatch` to run it once by hand and confirm before trusting the cron.

### 1.5 `[x]` Re-point persistence from Supabase to Neon
*The old Supabase DB was paused and unrecoverable, so this was a from-scratch build on
Neon — nothing to migrate data-wise.*

**Prep:**
- From-scratch schema `migrations/0001_init.sql` (consolidates the two Supabase-era
  migrations), de-Supabased: `players.id` is a standalone UUID (no `auth.users` FK; Batch 2
  links it to Neon Auth), and RLS is dropped (optional on Neon — see decision 3).
- `scripts/migrate.ts` + `npm run db:migrate`: a postgres.js runner with a
  `schema_migrations` tracking table. **No driver swap** — the DB layer already uses
  `postgres` (postgres.js), which talks to Neon's pooled endpoint directly; `prepare:false`
  stays correct (Neon's pooler is also PgBouncer transaction-mode).
- De-Supabased the tooling: removed `supabase/`, the `supabase` CLI dependency and script;
  re-pointed `import-wordlist.ts` / `verify-db.ts` (dropped the RLS check) and the `lib/db.ts`
  comments; updated `.env.example` (single `DATABASE_URL`, no `SUPABASE_*`) + README.

**Apply — done 2026-07-24:**
- Neon project created (`eu-central-1`); pooled connection string set as `DATABASE_URL`
  locally and as `DATABASE_URL` on Vercel (Production + Preview + Development).
- `npm run db:migrate` → `npm run db:import` (155,107 words, same count as the Supabase
  build) → `npm run db:verify` (schema, RLS-dropped tables, and the signature-subset index
  scan all green).
- **Accept, verified:** `db:verify` passed, and the Batch 0/1.2 HTTP contract suite (37
  tests) passed against a live Vercel preview backed by Neon
  (`API_BASE_URL=<preview> VERCEL_AUTOMATION_BYPASS_SECRET=<secret> npm test`) — same
  deployment-protection-bypass gotcha as the Supabase round applied here too.

---

## Batch 2 — Player identity (anonymous), server high scores, word-length option

### 2.1 `[x]` Anonymous identity via a signed cookie (Neon Auth reserved for Google, Batch 8)
- **Confirmed 2026-07-24 (see architecture decision 4): Neon's managed Better Auth does not
  support anonymous sessions.** Its documented supported-plugin list (Admin, Email OTP, JWT,
  Magic Link, Organization, Open API, Phone Number) does not include Better Auth's
  `anonymous` plugin, and it isn't on Neon's roadmap either (only "other plugins based on
  demand"). Note: Neon's `@neondatabase/auth` SDK has an unrelated `allowAnonymous` option —
  that issues anonymous JWTs for RLS-based *public read access*, not a persistent per-device
  user account with an upgrade path, so it isn't a substitute here.
- On first visit, the API mints a signed, HTTP-only anonymous cookie (device identity, like
  a save file) and resolves or creates the matching `players` row from it. No UI, no consent
  friction. Neon Auth is reserved for the Google OAuth upgrade in Batch 8.
- **Shipped 2026-07-24:** `lib/auth.ts` (UUID + HMAC-SHA256, timing-safe verification) wired
  into `POST /api/game/start` — resolves an existing `bv_anon` cookie or mints a fresh one,
  creates the `players` row on first mint, threads `player_id` into the `games` insert, and
  echoes `player_id` in the response (not the signed token itself). Verified live: a
  two-request contract test proves the same `player_id` comes back on a repeat visit with
  the cookie. **Not yet done** — deferred to when it's needed: the optional display-name
  input below, and reading/creating identity anywhere other than game start (2.2/3.3 will
  need it there too).
- Optional display name: small "name yourself" input (stored on `players.display_name`,
  max 20 chars, strip/validate; profanity filtering is out of scope — admin can edit in Batch 5).
- **Challenge to the original idea:** *don't start with Google OAuth.* It adds a consent
  screen, GCP project and redirect-URI config for zero gameplay value at this stage.
  Anonymous identity delivers per-player scores/stats immediately; OAuth arrives in
  Batch 8 as a ~10-line *identity link* on the same user ("keep my progress across devices").

### 2.2 `[x]` Server-side high scores
- `GET /api/v1/scores/top?length=7&wordlist=hu&period=all|week|day` → top N
  (score, display_name, date). Written automatically when a game finishes (server
  computes final score — client totals are never trusted).
- Frontend: high-score panel (there is already a hidden/commented block in `App.jsx`);
  show global top 10 + "your best". Keep the existing localStorage scores as a fallback
  display until this ships, then delete that code.
- **Anti-cheat baseline (cheap, do now):** scores only from server-recorded guesses;
  rate-limit `/guess` (e.g. 3/s per player — cheapest implementation: count the player's
  `game_guesses` rows from the last few seconds before accepting) so dictionary-dump
  bots don't own the board. Perfect anti-cheat is explicitly out of scope.
- **Shipped 2026-07-24:** `GET /api/v1/scores/top` + `lib/scores.ts`, top 10 + `your_best`
  (identity resolved server-side from the signed cookie, never a client-supplied
  `player_id` — prevents guessing another player's best). Reuses `games_leaderboard_idx`
  as-is. Frontend high-score panel wired up; localStorage top-3 kept as an offline/error
  fallback. **Not yet done — deferred on purpose:** the anti-cheat rate-limit bullet above
  (kept `guess()` free for the same-round completion-bonus work below); a period selector
  in the UI (`period` is implemented and tested on the API, just not exposed yet).
- **Rate limit shipped 2026-07-25** (unblocked: the completion-bonus work above has since
  landed): 3 correct guesses/second/player in `guess()`, checked *after* the guess is
  already committed rather than before. That ordering wasn't a style choice — a
  concurrency test during this batch (`Promise.all` firing 8 correct guesses on one board
  at once) showed the naive check-then-insert version doing nothing at all: every
  concurrent request read "0 so far" before any had committed, so all 8 passed. Counting
  post-insert (and deleting the offending row on rejection) means every sibling's commit
  is visible by the time each one checks, so the surviving rate really is bounded even
  under true concurrency. The same test also surfaced a pre-existing, unrelated bug it
  happened to make visible: `found_count = found_count + 1` was computed in JS from a
  stale pre-request read, so concurrent guesses on the same board could overwrite each
  other's increment. Fixed alongside (not introduced by this item) by making the
  increment — and the persisted `final_score` on the game-ending guess — a single atomic
  `UPDATE ... RETURNING`, sourced from a fresh sum over `game_guesses`/`game_hints` rather
  than the JS-held pre-request numbers.

### 2.3 `[x]` Word length option (5–10)
- Backend already parametrised after 0.7. Frontend: a length selector on the
  new-game modal/start screen (default 7, persisted per player in DB `players.preferred_length`).
- High scores are **per length** (a 10-letter board yields far more points — never mix boards).
- Timer scales with length: suggest `duration = 120 + 15 × (length − 5)` seconds
  (config values, admin-editable in Batch 5).
- **Accept:** each length 5–10 has words available (verify against the wordlist and hide
  lengths with < 500 candidate words), separate leaderboards render correctly.
- **Shipped 2026-07-24:** length selector (5–10, default 7) wired to game start; timer
  ceiling now `durationForLength` (`120 + 15 × (length − 5)`); `players.preferred_length`
  persisted via `GET`/`PATCH /api/v1/me/preferences`; selector only offers lengths with
  ≥500 candidate words. **Visible behaviour change riding along:** default (length-7) game
  duration dropped from 180s to 150s — this is exactly the roadmap formula above, not a
  bug, but worth knowing if it looks surprising later.

---

## Batch 3 — Gameplay depth: hints, totals & bonus, stats

### 3.1 `[x]` Hint option (at a cost)
- Design (keep it simple, one hint type first):
  - `POST /api/v1/game/{id}/hint` reveals the **first letter of one random unfound word**
    (prefer longer words). Response: `{letter, position: 1, word_length, cost}`.
  - Cost: deduct `hint_cost` points (default 10, config) from the running score; floor at 0.
    Alternative costs (time penalty, limited hint count) are config knobs, not new code paths.
  - Record hints in a `game_hints` table (needed for fair leaderboards).
- Leaderboard policy: hinted games still count, but show a 💡 marker; keep it simple —
  a separate "pure" board is a config toggle for later, not a launch requirement.
- Frontend: hint button with cost label, disabled when score < cost or no unfound words.
- **Shipped 2026-07-25:** `game_hints` migration (`migrations/0002_hints_and_reports.sql`),
  `lib/hints.ts`'s `useHint()` (plain `HINT_COST = 10` constant, per 3.2's precedent —
  becomes admin-editable in Batch 5), `POST /api/v1/game/{id}/hint`. Cost is deducted by
  keeping `raw_guess_score`/`hint_cost_total` as separate components and flooring at 0 at
  every point of use (`lib/game.ts`'s `effectiveScore`) rather than as one pre-floored
  column — a single floored value would let the score visibly jump back down on the next
  guess once hints had driven it to 0 (`max(0,x)+s ≠ max(0,x+s)` for `x<0`). Leaderboard
  (`lib/scores.ts`) gained a `hinted` boolean per entry. Frontend: hint button (disabled
  once every word is found; **not** disabled by score, on purpose — a first pass also
  disabled it whenever the running score was under the hint cost, which is *every* fresh
  game at 0 points, so the button was unusable until the player had already found
  something. The browser check against the preview deployment caught this: the button
  never became clickable on a new game. Removed — the server's own floor-at-0 already
  does the job that condition was trying to). A `hintPenalty` state is subtracted from
  the client's own locally-summed score at display time (the client never learns the
  server's total mid-game — same pre-existing local-score-computation shape 3.2 already
  flagged), and a toast shows the revealed letter.

### 3.2 `[x]` Total word count + completion bonus (server-side)
- The client already shows found/total and grants `+timeLeft` bonus — but computes it
  locally. Move to server: when `found_count == possible_count`, server ends the game and
  adds `remaining_seconds × completion_multiplier` (default 1) bonus. Return the final
  breakdown so the UI can celebrate honestly.
- Show possible-count per game start (from 0.1's count endpoint).
- **Shipped 2026-07-24, pulled forward out of order** (built alongside Batch 2's
  remainder, ahead of 3.1/3.3): `guess()`'s existing `gameEnded` block (which already set
  `status='finished'`/`final_score` on a full clear) now adds
  `remaining_seconds × COMPLETION_BONUS_MULTIPLIER` (plain constant `1` for now — Batch 5
  makes it admin-editable) and returns a `completion_bonus` field; the frontend celebration
  now displays the server's number instead of its own local `+timeLeft` calculation.
- **Pre-existing issue surfaced, not fixed here (out of scope for this item):** the
  frontend's own score display uses JS string length for a word, which can diverge from
  the server's Hungarian-aware letter count for digraphs (`cs`, `sz`, …) — whoever next
  touches score display should know this predates 3.2 and isn't something it introduced.

### 3.3 `[x]` Player stats page (small, high-value)
- `GET /api/v1/me/stats`: games played, average score per length, longest word found,
  completion rate, personal failed-words list (server-side now, from `word_stats` —
  replaces the localStorage "Előzmények" feature; migrate then delete the local version).
- **Shipped 2026-07-25:** `lib/word-stats.ts` — this is where `word_stats` first gets
  *written* (it existed as a table since Batch 1.1 but nothing populated it until now):
  `recordSolved`/`recordFailed`, called from `lib/game.ts` at every terminal transition —
  the target word found (`guess()`), a full timeout, or `give_up()`. The timeout case
  needed a real fix, not just a hook: the frontend never calls `getGameState`, it calls
  `getPossibleWords()` the instant its own countdown hits zero, so that's where a
  stale-`active` row actually gets finalized in practice (alongside `guess()` and
  `give_up()`) — extracted into a shared `finalizeExpiry` so all three agree. `GET
  /api/v1/me/stats` reads a no-identity request as an empty sheet (same convention as
  `lib/players.ts`'s `getPreferredLength`), not an error. Riding along: `is_previously_failed`
  (returned since Batch 0.1, always hardcoded `false` before this) is now a real lookup
  against `word_stats`. **Migration decision (per discussion):** no one-shot migration of
  existing localStorage failed-words data — dropped in favour of starting the server-side
  list fresh, since anonymous-cookie identity (Batch 2.1) is new enough that little of
  the old local history is meaningfully tied to a durable player anyway. Frontend: the old
  "Előzmények" panel is gone, replaced by a "📊 Statisztikám" panel (games played,
  completion rate, avg score per length, longest word, failed words with counts).
  **Revised 2026-07-30** (Batch 10, product decision — see item 3's updated note): the
  per-word failed-words list and the `is_previously_failed` flag were both removed from
  this endpoint/panel entirely — this isn't an educational/practice game, so no per-word
  history is shown to players. `longest_word_found` stays in the response (not currently
  displayed, kept as a candidate data source for a future fun-fact highlight) but the
  panel is otherwise just games played / completion rate / avg score by length now.

---

## Batch 4 — Community word curation (flag wrong / suggest missing)

*Rationale: with a 161k-word scraped list, curation is the highest-leverage quality
feature for a Hungarian word game. Ship it before the admin UI so the queue has content.*

### 4.1 `[x]` Flag an accepted word as wrong
- In the found-words chips and end-of-game "missing words" list, add a small ⚑ on each
  word → `POST /api/v1/words/{word_id}/report {reason?: string}` (player-authenticated,
  one report per player per word).
- Table `word_reports(id, word_id, player_id, reason, created_at, status enum[open,accepted,rejected])`.
- **Auto-inactivation rule (per the product idea):** when an active word accrues
  **≥ 2 open reports from distinct players**, set `words.active = false` and it stops
  appearing in future games/possible-word lists immediately; it stays flagged for
  admin decision (reactivate or delete) in Batch 5. Target words of *active* games are
  not yanked mid-game.
- **Challenge — email vs DB:** skip auto-email. Email infra (SMTP creds, deliverability,
  spam folders) is pure overhead when Batch 5 gives the admin a queue with a badge count.
  If a nudge is wanted later, a weekly digest cron is a one-day add-on — record
  everything in DB now, decide about email never.
- **Shipped 2026-07-25, one deliberate deviation from the spec above:** the endpoint is
  `POST /api/v1/words/report {word, wordlist?, reason?}` rather than path-based
  `{word_id}/report` — the frontend never receives word ids anywhere in the existing API
  surface (found-word chips, possible-word lists, and guesses are all plain text), so
  routing by id would mean threading ids through every response just for this one
  feature. `lib/word-reports.ts` resolves the id server-side from `{wordlist, word}`
  instead. `word_reports` migration in `migrations/0002_hints_and_reports.sql`;
  auto-inactivation counts `count(distinct player_id)` so one player double-reporting
  can't retire a word alone. `lib/game.ts`'s `guess()` keeps a game's own target word
  guessable even if it gets deactivated mid-game by this mechanism (an explicit exception
  for `word = game.target_word`); a *non-target* findable word deactivating mid-game is
  not specially handled (documented as an accepted, rare edge case in that function).
  Frontend: a ⚑ button on both found-word chips and the end-of-game missing-words list,
  simplified to no reason-collection UI for v1 (the API accepts one, just not surfaced).

### 4.2 `[x]` Suggest a missing word
- After a rejected guess ("Nincs ilyen szó"), offer "Szerinted létező szó? Beküldöm" →
  `POST /api/v1/words/suggest {word, wordlist?}`.
- Inserts into `words` with `active=false, source='suggested'` + a row in
  `word_suggestions(word_id, player_id, created_at, status)`. Validation: length 3–15,
  Hungarian alphabet only, not already present (case/NFC-normalised).
- Rate-limit: max 10 suggestions/player/day.
- Optional delight (deferred, not done): when an admin approves a suggestion, the
  suggesting player sees a "your word was added!" toast on next visit — revisit once
  Batch 5's review queue exists to actually approve anything.
- **Shipped 2026-07-27:** `lib/word-suggestions.ts`'s `suggestWord()`, wired as the
  `words` dispatcher's new `suggest` action (the api/v1/[...path].ts catch-all from the
  dispatcher-consolidation prep work). Deviates from a literal reading of "not already
  present" being an error: mirrors 4.1's report endpoint in treating "already in the
  dictionary" *and* "already suggested by someone else" as the same non-error `{suggested:
  true, already_present: true}` outcome (200), not a 409 — the player tried to help either
  way, so there's nothing to flag as wrong. Rate limit uses the same insert-then-count-
  then-undo-if-over shape as 2.2's guess rate limit, for the same concurrency-safety
  reason. Frontend: a small "Szerinted létező szó? Beküldöm" prompt appears under the
  guess input after a rejected guess, replaced by a brief non-error-styled thanks
  confirmation on submit (deliberately not reusing the red shake error toast — a
  confirmation isn't a mistake to flag).

---

## Batch 5 — Admin interface

### 5.1 `[x]` Admin auth & shell
- `players.is_admin` flag (set manually in DB for the first admin — Neon's SQL editor / any
  Postgres GUI covers emergency data fixes until this batch ships).
  Admin endpoints under `/api/v1/admin/*` guarded by a check on the flag; **admins must
  log in via Google OAuth once Batch 8 lands — until then, a long random admin token in
  env (`ADMIN_TOKEN`) sent as a header is acceptable and simple.**
- UI: a separate route in the existing React app (`/admin`), not a separate deployment.
  Plain tables and forms; do not add a component library for this.
- **Shipped 2026-07-27:** gates on `ADMIN_TOKEN` alone (`lib/admin.ts`, timing-safe
  compare, sent as `x-admin-token`) — `players.is_admin` stays unused until Batch 8 makes
  it per-authenticated-player; there's no admin *session* concept for it to gate yet.
  `requireAdmin()` wraps every `/api/v1/admin/*` route in the dispatcher at one point, so
  a future route can't add itself without the check. No `react-router`: the frontend had
  zero routing before this, and `/` vs `/admin` is one static split with no nested or
  dynamic routes, so `main.jsx` checks `window.location.pathname` directly — tabs inside
  the admin panel are component state, not sub-routes. `AdminApp.jsx`: a token-entry form
  (stored in this browser's `localStorage`, never sent anywhere but the API) gating a
  read-only view of 5.2 item 1's word review queue (open reports + suggestions), pulled
  forward into this PR so the shell has real data to show rather than a placeholder page.

### 5.2 `[x]` Admin features (in priority order)
1. `[x]` **Word review queue:** open reports and suggestions; approve/reject; reactivate
   auto-inactivated words; edit/delete words; search the wordlist.
   **Shipped 2026-07-27** (`lib/admin-queue.ts`): listing (5.1) plus accept/reject on
   reports (accept deactivates the word and closes its open reports; reject reactivates
   it and closes them — both in one transaction), a standalone `reactivate` endpoint
   independent of report status, and approve/reject on suggestions (approve activates the
   word; reject leaves it inactive). Re-resolving an already-closed report/suggestion is a
   409, not a silent no-op.
   **User-tested live, one fix applied:** the reports table's first button labels read as
   status descriptions rather than actions (unlike the suggestions table's clear
   first-person verbs) — relabeled with an explicit tooltip; backend itself was confirmed
   correct throughout via direct API calls. **Raised by the user during this testing, not
   yet actioned:** the shared `ADMIN_TOKEN` header is a burden to retrieve/rotate for
   day-to-day use — candidate for email+passkey or magic-link admin login (Neon Auth
   supports Magic Link; see architecture decision 4), which would mean pulling some of
   Batch 8's Neon Auth integration forward for admins specifically, ahead of player-facing
   Google OAuth. **Confirmed 2026-07-28:** Managed Better Auth + the Magic Link plugin are
   now enabled in the Neon console (10-minute link expiry, new-user signup allowed) —
   still not scoped/built, and not yet confirmed whether that also fully provisions
   Better Auth itself; a design discussion for a future session, not started this one.

   **Design sketch, 2026-07-28 (design only — not built; adds a new auth capability, so
   implementation needs a separate explicit go-ahead):**
   - **Scope boundary vs. Batch 8:** this pulls forward *only* the admin slice of Neon
     Auth. Add a nullable `players.auth_user_id text unique` column now (small migration),
     populated only for the handful of admin rows; Batch 8 later reuses the same column
     for every player via Google OAuth + the anonymous-merge rule already specified there.
     Naming it generically now (not `admin_auth_user_id`) avoids a rename later.
   - **Admin accounts stay manually provisioned**, same bootstrap pattern as `is_admin`
     (5.1: "set manually in DB for the first admin"). No self-service admin signup: an
     admin's `auth_user_id` is set by direct SQL against Neon Auth's user id after their
     first magic-link sign-in, not by any in-app flow. Neon Auth's own "new-user signup
     allowed" toggle only controls who can *authenticate* — it doesn't grant admin
     capability by itself (see next point), so it can stay on without being a privilege risk.
   - **Authentication vs. authorization stay separate**, the same shape Batch 8 already
     uses: Neon Auth proves "this session owns this email"; the app's own check (`is_admin`
     on the `players` row linked via `auth_user_id`) is what actually gates
     `/api/v1/admin/*`. Anyone can complete a magic link; only a linked, flagged row can
     act as admin.
   - **Transition, not a cutover:** keep `ADMIN_TOKEN` valid in parallel with the new
     session check in `lib/admin.ts` (`isAdminAuthorized` accepts either) until the new
     flow is confirmed working end-to-end — a same-day atomic cutover risks locking out
     the only admin if the new mechanism has an edge case nobody's hit yet. Retire
     `ADMIN_TOKEN` in a follow-up PR once that's confirmed.
   - **Resolved 2026-07-28 (checked Neon's docs directly):** the console toggle already
     exposes a usable hosted flow — no need to run a Better Auth server ourselves.
     - **Client:** `@neondatabase/auth` (the standalone SDK; `@neondatabase/neon-js` bundles
       it with a Data API client this project doesn't use — no reason to pull that in
       alongside the existing `postgres.js` access in `lib/db.ts`).
       `authClient.signIn.magicLink({ email, callbackURL })` sends the email; confirmed to
       work with a plain Vite/React client, not Next.js-only.
     - **Server-side session verification** (the actual unknown): `jose`'s `jwtVerify()`
       against `NEON_AUTH_JWKS_URL`, checking the issuer against `NEON_AUTH_BASE_URL`.
       EdDSA public-key verification — no shared secret to manage, which fits this
       codebase's existing pattern of Vercel functions holding exactly one DB credential
       and nothing else sensitive.
     - **Correction, checked directly against this project's Vercel setup:** env vars do
       **not** auto-inject here. That behavior depends on the Vercel↔Neon *marketplace*
       integration, which this project doesn't have — `DATABASE_URL`/`DATABASE_URL_UNPOOLED`
       are plain manually-set env vars (`vercel env ls` / `vercel integration ls` confirmed
       no installed resources), not integration-managed. `NEON_AUTH_JWKS_URL` and
       `NEON_AUTH_BASE_URL` have to be copied from the Neon console's Auth section and set
       by hand (`vercel env add`), same as `DATABASE_URL` always has been. Both values are
       public (a JWKS endpoint and an issuer URL, not secrets), so this is low-stakes, just
       manual. Installing the marketplace integration instead was considered and rejected —
       it would also change how `DATABASE_URL` itself is provisioned on a project that
       already works, a real infra change for convenience this doesn't need.
     - **Update 2026-10-26 — the above is out of date for the database variables.** The Vercel
       project is linked to Neon through the marketplace integration (`filter_project_envs`
       shows `DATABASE_URL`/`DATABASE_URL_UNPOOLED` carrying an integration configuration id
       for Production, a per-branch Preview database each, and `DATABASE_URL_UNPOOLED` for
       Development). Confirmed in practice: after the production password reset Vercel picked
       up the new value and only a redeploy was needed. Still set by hand: the Development
       `DATABASE_URL` and all `NEON_AUTH_*` / `VITE_NEON_AUTH_URL` values. `POSTGRES_URL` is
       unset, so `DATABASE_URL` is what `lib/db.ts` uses.
     - **Data lands in `neon_auth.*`** inside this project's own Neon database, not a
       separate managed store — consistent with the "one Postgres, no separate auth
       store" shape the rest of this app already has.
     - Sources: [Neon Auth overview](https://neon.com/docs/auth/overview),
       [Magic Link plugin guide](https://neon.com/docs/auth/guides/plugins/magic-link),
       [Neon Functions authentication](https://neon.com/docs/compute/functions/authentication),
       [Auth in Vercel previews](https://neon.com/blog/auth-that-just-works-in-vercel-previews).
   - **New risk surfaced by that check, not previously known:** every relevant package is
     still **beta** as of 2026-07-28 (`@neondatabase/auth` 0.4.2-beta,
     `@neondatabase/neon-js` 0.6.2-beta, `@neondatabase/auth-ui` 0.2.1-beta — checked via
     `npm view`, not just docs copy). Shipping production admin auth against a beta SDK
     carries real API-stability risk. The blast radius is genuinely small here (a handful
     of admin accounts, `ADMIN_TOKEN` staying as a parallel fallback per the transition
     plan above), which argues for accepting it — but that's a call for whoever's
     resourcing this, not a default to wave through silently.
   - **Soft risk, not a blocker:** the only official worked example
     (`neondatabase/neon-js`'s `neon-auth-magic-link-example`) is Next.js. The
     JWKS-verification and client-SDK calls above are framework-agnostic in principle, but
     nobody's confirmed them working against this repo's hand-rolled
     `api/v1/[...path].ts` dispatcher specifically — first real implementation PR should
     expect some trial and error here, not a copy-paste.
   - **Frontend shape (not yet built, see blocker below):** `AdminApp.jsx`'s token-entry
     form becomes an email-entry form → "check your email" state → session established
     when the link is followed. Cross-origin matters here: Neon Auth's base URL is a
     different registrable domain from `betuveto.vercel.app`, so a session cookie the
     callback sets is never attached to `/api/v1/admin/*` fetches automatically — the
     client reads the session token via the SDK's `getJWTToken()` and sends it explicitly
     as `Authorization: Bearer <token>`, the same shape `AdminPlayersPanel.jsx` already
     uses for `x-admin-token`.

   **Backend verification prep shipped 2026-07-28** (PR #33, `0264bd9`):
   `migrations/0008_players_auth_user_id.sql`, `lib/neon-auth.ts` (the `jose`/JWKS
   verification above), `lib/admin.ts`'s `isAdminAuthorized` split into token-or-session
   (both independent — a missing/misconfigured `ADMIN_TOKEN` no longer denies the Neon Auth
   branch, and vice versa). Contract test added: a garbage `Authorization: Bearer` value
   401s the same as a wrong `x-admin-token`. None of this touches account creation or
   linking, so it isn't on the vulnerability below — verified live in production
   (migration applied, both no-credential and garbage-bearer-token requests 401).

   **Frontend flow deliberately held back, same session:** installing
   `@neondatabase/auth` in `frontend/` (needed for the client-side magic-link trigger)
   pulled in a **critical, currently unpatched** advisory —
   [GHSA-qq9h-g4jm-xgf3](https://github.com/advisories/GHSA-qq9h-g4jm-xgf3), account
   takeover via pre-account hijacking on magic-link/email-OTP sign-in, in the `better-auth`
   version this SDK bundles (vulnerable range `>=1.1.3 <1.6.22`; installed via
   `@neondatabase/auth@0.4.2-beta` was `1.4.18`; `npm audit` reports no fix without a
   semver-major SDK bump). Attack shape per the advisory: an attacker registers an account
   for the victim's email via email+password sign-up *before* the victim ever completes a
   magic link; the passwordless flow later verifies that email without stripping the
   attacker's pre-set password or revoking their session. **Confirmed with the user
   2026-07-28: hold the frontend piece** until `better-auth` patches past 1.6.21 (or
   Neon's SDK bumps its pin) rather than accept this specific CVE — a materially different,
   more specific risk than the general beta-API-stability risk accepted earlier in the same
   conversation. `@neondatabase/auth` was installed, found vulnerable, and removed from
   `frontend/package.json` again in the same session — never merged.

   **Frontend shipped 2026-08-20 — hold lifted, CVE confirmed patched.** Re-checked before
   resuming, not assumed: `npm view @neondatabase/auth@latest dependencies` now shows
   `better-auth@1.6.23` (past the vulnerable `<1.6.22` range), and a real `npm audit`
   against a fresh install shows no trace of GHSA-qq9h-g4jm-xgf3 — confirmed by the number,
   not just "should be fixed by now." Also found, not previously known: `NEON_AUTH_JWKS_URL`
   / `NEON_AUTH_BASE_URL` / `VITE_NEON_AUTH_URL` had never actually been set on Vercel
   (`vercel env ls` showed nothing) despite the backend prep above shipping against them —
   and zero `players` rows had `is_admin` or `auth_user_id` set, confirmed by direct query.
   Both fixed this session: the three env vars set (all three environments, `--no-sensitive`
   — the plain `vercel env add` default is the same "permanently unreadable" Sensitive type
   this project already hit once with `ADMIN_TOKEN`, so this is now a standing thing to
   check every time a new non-secret env var gets added here); the admin-row link is a
   manual SQL step by design (see below), not automated.
   `frontend/src/neonAuth.js` (`createAuthClient(VITE_NEON_AUTH_URL)`, `null` when the env
   var is absent so the app still renders the token-only path if it's ever unset again).
   `AdminApp.jsx`'s login screen gained an email-entry form above the existing token field
   (`signIn.magicLink({email, callbackURL})` → "check your email" state); the `token` prop
   threaded to all 4 admin panels became `authHeaders` (`{'x-admin-token': ...}` or
   `{Authorization: 'Bearer ' + jwt}`, whichever credential is live) — mechanical but
   touches all 4 panel files plus `AdminApp.jsx` itself, since `ADMIN_TOKEN` stays valid in
   parallel per the transition plan above.
   **Deliberately not automated: linking a Neon Auth identity to `players.is_admin`.**
   Neon's console has new-user signup enabled, so *any* email can complete a magic link —
   `is_admin` is the entire security boundary, and auto-granting it on first sign-in would
   be a privilege-escalation hole open to the whole internet. `players.auth_user_id`/
   `is_admin` are set by one manual `UPDATE` after the admin's own first real sign-in, same
   bootstrap pattern as `is_admin` always had (5.1) — no in-app flow grants either.
   **Real, unplanned bundle-size regression caught and fixed before merge, not shipped
   broken:** `@neondatabase/auth` alone roughly doubles the built JS (measured: ~320kB ->
   ~650kB minified) — and `main.jsx` imported `AdminApp` unconditionally, so every *player*
   would have downloaded the whole admin auth SDK on every visit for a feature only an
   admin ever uses. Fixed with `React.lazy(() => import('./AdminApp.jsx'))` — the admin
   panel (now including the auth SDK) becomes its own chunk, fetched only when a browser
   actually requests `/admin`; the *player*-facing bundle came out smaller than before this
   item (AdminApp's own code was previously bundled into every player's download too, not
   just the auth SDK). Riding along: `vite.config.js`'s PWA `globIgnores` now excludes the
   `AdminApp-*.js` chunk from the service worker's precache list — it has no offline mode
   either (an admin needs a live DB connection regardless), so precaching it would only
   cost every player background bandwidth for a page they'll essentially never visit.

   **STATUS CORRECTION, 2026-08-21, then FIXED same day (PR #49, #50).** After PR #48, in
   incognito, the admin dashboard rendered *briefly* before a real
   `/api/v1/admin/dashboard` 401 logged the user back out, even after the admin `players`
   row was linked via manual SQL. Root cause found by shipping diagnostic logging first
   (PR #49: a `console.error` inside `verifyNeonAuthToken`'s previously-silent catch, no
   behavior change) rather than guessing further, then reading the real error straight
   from Vercel's production runtime logs after one real sign-in attempt — not from
   decoding a JWT by hand. The actual error: `JWTClaimValidationFailed: unexpected "iss"
   claim value`. `NEON_AUTH_BASE_URL` carries `/neondb/auth` (needed to build the
   JWKS/session API URLs), but Neon signs the token's `iss` as just the bare host —
   `verifyNeonAuthToken` was reusing the same string for both, so the issuer check
   rejected every real token. **Fixed (PR #50):** `lib/neon-auth.ts` now derives the
   issuer as `new URL(NEON_AUTH_BASE_URL).origin`. Confirmed live: the admin signed in
   again after deploy and the dashboard now stays loaded. `ADMIN_TOKEN` remains the
   parallel fallback path per the original transition plan, unaffected throughout.
   **Edit/delete words and search-the-wordlist shipped 2026-07-28** (`lib/admin-words.ts`):
   `searchWords` (substring match, or latest-added with no query), `editWord` (renormalize,
   409 on a spelling collision), `deleteWord` (hard delete — cascades its reports/
   suggestions). Both refuse to touch a word that is the *current* target of an active
   game (scoped by wordlist_id): `games.target_word` is a text snapshot, not a foreign
   key, so mutating the `words` row would silently strand that game.
2. `[x]` **Config editor:** hint cost, completion bonus multiplier, guess rate limit, min
   word length, and the timer formula move from hardcoded constants to an admin-editable
   `config` table; edits take effect without redeploy.
   **Shipped 2026-07-28** (`lib/config.ts`, `migrations/0005_config.sql`): reads cached at
   module scope for 30s so the guess/hint/start hot paths don't hit the DB every request —
   an edit propagates to other warm instances within that window, not instantly everywhere
   (a PATCH only clears the cache on the instance that served it). Falls back to the
   compiled-in default for any missing/malformed key. `lib/words.ts`'s `durationForLength`
   and `lib/game.ts`'s `findableWords` now take the relevant values as parameters instead
   of reading module constants, keeping `words.ts` DB-free per its own stated invariant.
   **Real bug caught before merge:** the first version wrote
   `JSON.stringify(value)::jsonb`, which double-JSON-encoded the value (postgres.js's own
   jsonb parameter serialization already encodes it) — a PATCH looked like it succeeded
   but the column silently held the *string* `"99"` instead of the number `99`, so every
   read fell back to the default. Caught by querying the preview DB directly after a PATCH
   kept reading back stale well past the 30s cache TTL; fixed with `sql.json(value)`, the
   same helper `lib/admin.ts`'s `logAdminAction` already used for its own jsonb column.
3. `[x]` **Score/player maintenance:** view players, edit/delete suspicious leaderboard
   entries, rename inappropriate display names. **Shipped 2026-07-28**
   (`lib/admin-players.ts`): player search/list with a games-played + best-score
   aggregate per row, rename (20-char cap — not tied to any existing enforced limit, since
   the player-facing "name yourself" input this number came from was never built);
   leaderboard-entry listing broader than the public per-length top-10, and a `disqualify`
   action per game. **Deliberately not built: merging duplicate players (anonymous +
   OAuth).** That's the exact operation Batch 8's Google OAuth merge rule already
   specifies (orphaned-anonymous-player stats merge additively into the Google-linked
   player) — building a separate version here would either duplicate that logic or
   pre-empt a design that batch hasn't landed yet. Revisit as part of Batch 8, not before.
   **Design choice:** disqualifying a game sets a new nullable `games.disqualified_at`
   (`migrations/0006_games_disqualified.sql`) rather than a new `status` enum value —
   keeps the game's real lifecycle status distinct from an admin's later leaderboard
   decision, and avoids touching the `games_status_check` constraint or auditing every
   `status === 'active'` branch in `lib/game.ts` for a new possible value. `lib/scores.ts`
   excludes disqualified games from both the public top-N and `your_best`; the row and its
   `game_guesses` history stay intact, only leaderboard visibility changes.
4. `[x]` **Dashboard:** games/day, DAU, most-failed words, report queue size.
   **Shipped 2026-07-28** (`lib/admin-dashboard.ts`): read-only, no `admin_audit_log`
   writes (nothing to attribute). Games/day + DAU as one 30-day zero-filled series —
   `generate_series` left-joined against `games` on a per-day `started_at` range (not
   `date_trunc(started_at) = d`), so the query stays index-backed via a new
   `games_started_at_idx` (`migrations/0007_dashboard_indexes.sql`) instead of a
   sequential scan. Most-failed words aggregated across `word_stats`
   (`sum(times_failed)` grouped by word — one word's failures are spread across many
   players' rows). Queue counts use a second new partial index mirroring
   `word_reports`'s existing one. Verified with the full contract suite (76/76) against
   the PR's own preview deployment, then again live in production.
- **Audit:** every admin mutation writes to `admin_audit_log(admin_id, action, payload,
  created_at)`. **Shipped 2026-07-27** (`migrations/0004_admin_audit_log.sql`) — `admin_id`
  stays null for now: the interim `ADMIN_TOKEN` auth (5.1) has no per-admin player
  identity to attribute an action to, only becoming meaningful once Batch 8's Google OAuth
  gives admins a real logged-in identity. `logAdminAction` moved to `lib/admin.ts` on
  2026-07-28 so every admin-mutating module (queue, words, config, players) shares one
  writer instead of reimplementing it per file.

---

## Batch 6 — Internationalisation: English (and the door to more languages)

### 6.1 `[x]` Wordlist plumbing (mostly done in Batch 1 schema)
- Add `en` wordlist. **Source & licence matter:** use a public-domain/free list —
  ENABLE (public domain) or SCOWL (permissive) are the standard choices; filter to 3–15
  letters, lowercase-only entries (drops proper nouns), no diacritics. Document the
  choice and licence in `data/README.md`. Also *verify and document the licence of the
  existing Hungarian list* — currently unstated in the repo.
- Language selector on the start screen; game rows already carry `wordlist_id`;
  leaderboards are per wordlist+length (already keyed that way from Batch 2).
- **Shipped 2026-07-29:** `data/english-words.txt` — the `word-list` npm package
  (sindresorhus, MIT, SCOWL-derived, 4.1.0), chosen over ENABLE/raw SCOWL because it's
  already exactly the shape 6.1 asks for (lowercase-only, no proper nouns, no diacritics,
  word-game-oriented) and its licence is unambiguous; full attribution and the Hungarian
  list's honest "provenance unknown, licence unverified" status (Batch 0.9's TODO,
  confirmed still unresolvable) both in `data/README.md`. `game/start`, `words/count`, and
  `words/lengths` now take a `?wordlist=` param (defaulting to `hu`); a start-screen
  selector added alongside the existing length selector, restarting only when it's safe to
  (mirroring the length selector's own rule) and re-fetching available lengths per
  wordlist (English clears the >=500-candidate bar at every length 5–10, same as Hungarian).
  **Two pre-existing gaps surfaced and fixed while wiring this up, not introduced by it:**
  (1) `word_stats` was keyed only on `(player_id, word)` since Batch 1.1 — harmless with
  one wordlist, but a spelling common to two languages (1,970 exist between these two
  lists, e.g. "ALMA") would have merged its failed/solved counts across languages the
  moment a second wordlist existed. Fixed in `migrations/0009` — added `wordlist_id`,
  widened the primary key to `(player_id, wordlist_id, word)`, existing rows backfilled to
  `hu`. Not covered by an automated regression test: forcing the *same* spelling to land as
  the server's randomly-chosen target in both an independent hu draw and an independent en
  draw isn't practically triggerable through the black-box contract suite without enough
  retries to make it slow and flaky; the fix follows directly from the primary-key change
  and was reviewed at the migration/code level instead. (2) `lib/db.ts`'s `wordlistId()`
  cache held only its last-seen code — harmless when 'hu' was the only code ever requested,
  but would have thrashed (missed on every call) once 'hu' and 'en' requests interleave
  within one warm serverless instance. Changed to a `Map`.

### 6.2 `[x]` UI string i18n
- All user-facing strings are currently hardcoded Hungarian in `App.jsx` **and in backend
  response `message` fields.** Two rules for the implementer:
  1. Backend stops sending display strings — it returns machine-readable codes
     (`result: "not_in_dictionary" | "cannot_form" | "already_guessed" | ...`) and the
     frontend maps codes → localised text. (This also cleans up the API.)
  2. Frontend: `react-i18next` with `hu` and `en` JSON catalogs; language auto-detected,
     overridable, persisted per player.
- Keyboard handling: the accepted-keys whitelist in `App.jsx` hardcodes the Hungarian
  alphabet — derive it from the active wordlist's alphabet (serve alphabet metadata with
  the wordlist).
- **Shipped 2026-07-29/30:** `lib/game.ts`'s `guess()` now returns a `result` code
  (`time_expired | too_short | not_in_dictionary | cannot_form | already_guessed | correct`,
  the last two also carrying `total_score`/`min_length` since those were previously only
  readable from the now-removed prose); `giveUp()`/`rescramble()` drop `message` entirely
  (their other fields — `target_word`, `scrambled_letters` — already carry everything the
  frontend needs). `lib/hints.ts`'s two displayed 400s (`game_not_active`,
  `no_hintable_words`) became codes in the existing `detail` field rather than a new one,
  since that's the only `detail` the frontend actually reads (`client.ts`'s `getHint()`).
  Every other `detail` field across the API was left as English prose on purpose — a
  repo-wide audit (`client.ts`'s error handling) found the frontend never surfaces them to
  the player at all, so translating unseen text isn't this item's job.
  `frontend/src/i18n/` (`react-i18next` + `i18next`, no `-browser-languagedetector`: the
  existing mount effect that already resolves `preferred_length` now also resolves
  `preferred_language` the same way — player preference, then `navigator.language`, then
  `hu` — one fewer dependency for a single comparison). `players.preferred_language`
  (`migrations/0010`, independent of a game's wordlist per the roadmap's own separation of
  6.1 vs 6.2) read/written via the existing `/me/preferences` route. `wordlists.alphabet`
  (added in 6.1's migration 0009) now also served on `game/start` and drives the keyboard
  whitelist directly, replacing the hardcoded Hungarian one.
  **Real, adjacent bug caught and fixed while wiring the alphabet through, not a planned
  part of this item:** `lib/word-suggestions.ts` validated every suggested word against a
  hardcoded Hungarian-only alphabet regardless of `wordlistCode` — a real functional bug
  once English suggestions became possible (e.g. "QUIZ" would have 422'd). Fixed to
  validate against the target wordlist's own `alphabet` column instead.
  **Two pieces of dead/vestigial frontend logic found and simplified while touching this
  code, not new scope:** the bottom-of-page inline error banner was unreachable in
  practice (the full-page error screen above it always intercepts first, since
  `startNewGame`'s catch sets `error` and `isLoading` in the same React batch) — kept
  as a safety net but its `error.includes('újrakeverve')` styling check (which nothing had
  set for a long time) was removed rather than translated meaninglessly.
  **Deliberate architecture note:** `startNewGame` stores a translation *key* in `error`
  state (not pre-translated text) and stays a dependency-free, stable `useCallback` — it's
  relied on as a `useEffect` dependency (the mount effect), and letting it depend on `t`
  would mean every language switch recreates it, re-fires that effect, and silently
  restarts the player's in-progress game. Every other handler (`handleSubmit`,
  `handleUseHint`, etc.) is only ever an event-handler prop, never an effect dependency, so
  those safely call `t()` directly and list it in their own deps.

### 6.3 `[x]` Further languages (design note, no build work — nothing to ship, closed 2026-07-30)
- After 6.1/6.2, a new language = wordlist file + import + JSON catalog. German/Spanish
  need no code. **Warning for future implementers:** languages with digraph collation
  (Hungarian already: `cs`, `sz`…) are handled letter-by-letter here by design — do not
  "fix" collation in `_can_form_word`. Languages with non-Latin scripts (grapheme
  clusters) would need review of letter-splitting (`split('')` in JS is not
  grapheme-safe) — defer until such a language is actually requested.

---

## Batch 7 — Multiplayer (co-op rooms)

*The biggest batch. Do not start until Batches 0–3 are done and stable.*

### 7.1 `[x]` Design (as specified) — **written 2026-09-15, see [`docs/multiplayer.md`](./docs/multiplayer.md)**
- 2+ players work **simultaneously on the same board**. Each player finds words
  privately; others see **how many** words each player found and their score — **not
  which words** (until game end, when everything is revealed).
- Same scramble, same timer for all (server clock, already authoritative after 0.4).
- Decide-and-document (recommendations): a word found by two players counts for **both**
  (pure co-op/race feel, simpler; "first-finder-only" is more cut-throat and needs
  claim-ordering — make it a room option later, not now). Completion bonus splits when
  the room *collectively* finds all words.
- **Design outcome (2026-09-15):** a room is modelled as an *ad-hoc daily puzzle* — a
  `rooms` row holds the shared board + deadline (the `daily_puzzles` shape), every member
  plays an ordinary `games` row with a new `games.room_id` (the `daily_puzzle_id` shape),
  and the only new logic is a collective-clear / everyone-done hook. Guess, hints,
  rescramble, give-up, expiry, `word_stats` and achievements are reused unchanged. Full
  data model, API contract (snapshot shape), lifecycle hooks and the transport analysis are
  in the design doc. **All four open decisions were made by the owner on 2026-09-15**
  (doc §7): **D1 polling-first** (Ably optional later — this supersedes architectural
  decision 7 for v1), **D2 equal bonus split** on a collective clear, **D3 room games off
  the single-player leaderboards**, **D4 host leaving cancels the room**. 7.2 is unblocked.
- **Second mode added 2026-09-15 (owner's request): competitive (`rooms.mode = 'versus'`),
  chosen by the host at room creation.** Same shared board and deadline, but no
  collective clear and no shared bonus — highest personal score wins, the clock is only
  the boundary. Live view = names, found counts, scores plus word-agnostic **badges**
  (🎯 full word found · ½ / ¾ / ✔ cleared · 💡 hint used · 🏳️ gave up), individual
  guesses stay hidden until the end-of-game reveal (which shows everything, ranked).
  Defaults D5–D8 in the design doc §7. Co-op (`'coop'`) stays the default mode.

### 7.2 `[x]` Implementation plan — ordered work orders, one PR each
*Written for a Sonnet-class implementer: each item names its acceptance check. Do them in
order; 7.2.1 is the `App.jsx` refactor this batch was designated to carry (see the
"Frontend refactor" bullet in Batch 10) and everything after it builds on that seam. The
contract for every item is [`docs/multiplayer.md`](./docs/multiplayer.md) — read §3–§7
before starting any of them (§7 holds the owner's D1–D4 answers; they are settled).*

- `[x]` **7.2.0 Display-name preference.** Shipped PR #72 (`60112ce`), 2026-09-16. `PATCH/GET
  /api/v1/me/preferences {display_name}`, validation shared with `lib/admin-players.ts`'s
  `renamePlayer` via a new `lib/players.ts` `normalizeDisplayName`. A set name shows on the
  leaderboards instead of "Névtelen játékos" (no leaderboard code change needed — it already
  read `display_name`). Verified live.
- `[x]` **7.2.1 `useGame` extraction (no behaviour change) + E2E coverage first.** Shipped
  PR #73 (`9f7f71e`), 2026-09-16. `frontend/src/components/useGame.js` now owns the game
  state machine; `App.jsx` no longer owns any game-state `useState`. `e2e/game.spec.ts`
  extended first, as specified — two of the three new tests caught real test-authoring bugs
  against the *pre*-refactor code before the extraction even started. Verified live.
- `[x]` **7.2.2 Migration 0020 + `lib/rooms.ts` (lobby).** Shipped PR #74 (`f314cf4`),
  2026-09-16. Lobby lifecycle only (`createRoom`/`joinRoom`/`leaveRoom`/`getRoomSnapshot`);
  `playing`/`finished` are coded defensively for 7.2.3+ but not reachable yet. Migration
  applied to prod immediately on merge. Contract suite 82/82. Verified live: a real
  create(versus)→join→snapshot-from-both-sides→host-leave-cancels round trip against
  production.
  - **Same-session finding, since fixed (PR #75):** the CI E2E job broke for 6 straight runs
    after 7.2.1 merged — not infra flakiness, a real bug. 7.2.1's own new "language switch"
    E2E test durably wrote `preferred_language='en'` to the one pinned player identity CI
    reuses across every run forever (Batch 10 item 11), so the first green run of that test
    silently broke every run after it for every PR. Any future E2E test that touches a real
    persisted player preference must not do this — see
    `betuveto-ci-e2e-github-actions-flake` in memory for the full trail and the fix pattern
    (stub the persisting network call, don't rely on a restore-at-the-end that a thrown
    assertion could skip).
- `[x]` **7.2.3 Start + shared deadline + lazy room expiry.** *(PR #82, 2026-09-30 — see the 7.2 delivery note below)* `startRoom` (host only, ≥2
  members): uniform-random target, `findableWords`, one multi-row `games` insert with
  `room_id` and the shared `ends_at`; snapshot gains `your_game` while playing; snapshot
  finalizes an over-deadline room via the existing `finalizeExpiry` per member game then
  `finishRoom(…, 'expired')`. Contract tests: every member's `your_game` has the same
  letters and `ends_at`; a `duration_seconds`-shortened room (test-only override, same as
  `game/start`) expires and every member game reads `expired`.
- `[x]` *(PR #83)* **7.2.4 Collective clear (co-op) + everyone-done (both) + bonus + exclusions.**
  Hooks in `guess()` and `giveUp()` per design §4 — the collective-clear check runs **only
  when `rooms.mode = 'coop'`**; `checkAllDone` runs in both modes (give-up *and* a personal
  full clear); `finishRoom` race-safe via the `status = 'playing'` UPDATE guard; bonus per
  D2 (co-op only); `room_id is null` in `lib/scores.ts` and the `full_clear*` skip in
  `lib/achievements.ts`. Contract tests: (co-op) two players whose finds together cover
  the board end the room `cleared` with the bonus on both; (versus) the same two players'
  finds do **not** end the room and no bonus is paid; a room game never appears on
  `/scores/top`; the existing concurrency test pattern (`Promise.all` guesses) applied to
  two co-op members finding the last word simultaneously — exactly one `finishRoom` wins.
- `[x]` *(PR #83, with 7.2.4)* **7.2.4b Badges + ranking in the snapshot.** Per-member `badges[]` (design §1:
  `full_word`, `half_cleared`, `three_quarters_cleared`, `all_cleared`, `hint_used`,
  `gave_up`) derived at read time from the member's game row, `game_guesses` and
  `game_hints` — no stored state; `reveal.members[].rank` per the §1 tie-break (score ↓,
  found_count ↓, earlier `ended_at`). Contract tests: a member who found the target shows
  `full_word` and nobody else does; a hint shows `hint_used`; the ranking orders a
  higher score first and breaks a tie on found_count. Small; can ride with 7.2.4.
- `[x]` *(PR #84)* **7.2.5 Frontend lobby.** `RoomPanel` in `<SettingsPanel>` (display name, **mode
  toggle — "Together" / "Against each other" with a one-line explanation each**, create,
  join), `useRoom` polling hook (3 s, paused on `document.hidden`, stops on finished),
  lobby view in place of the pre-game board (shows the mode to joiners), `?room=CODE` deep
  link, share-link copy. i18n `room.*` block hu + en. Headless check against the PR
  preview with two browser contexts.
- `[x]` *(PR #85)* **7.2.6 Frontend in-game + end.** Room start via `useGame.beginFromStartResponse(
  snapshot.your_game)`; opponent strip with badge icons (design §1) — plus the
  collective-progress counter **in co-op only**; `👥 CODE` / `⚔️ CODE` board badge by
  mode; ranked end-of-game comparison view from `snapshot.reveal` (🏆 on rank 1 in
  versus); rematch (`POST /rooms/{code}/rematch`, `next_room_code` pointer, same mode).
  E2E: a two-context Playwright test per mode — create, join, start, one find each,
  reveal shows both names (and, in versus, the ranking).
- `[x]` *(PR #86)* **7.2.7 Admin.** Rooms-per-day on the dashboard; `room_id` in the game drill-down.
- **7.2 delivery note (2026-09-30, PRs #82–#86, one stacked session):**
  - **Refactor riding along (7.2.3):** the shared game primitives (`loadGame`,
    `findableWords`, `finalizeExpiry`, `finalizeWordStats`, …) moved to `lib/game-core.ts`
    so `lib/game.ts` can call the room hooks in the new `lib/room-lifecycle.ts` without an
    import cycle. `game.ts` re-exports the public names.
  - **Migration 0022** (`rooms.end_reason`, `rooms.bonus_per_member`): the reveal needs
    both, and neither is derivable afterwards.
  - **D2 as built:** the divisor is the members *still playing* when the room clears, not
    every member. Someone who gave up or cleared personally doesn't take a share.
  - **D9 (new, owner 2026-09-30):** no answers before the room ends — see Batch 12.
  - **Beyond the design doc:** `your_game` is a full start-shaped payload (`alphabet`,
    `rules`, `ui`, …), with letters from the member's own row so a rescramble survives
    polling. `room_found_count` is co-op only. Only the highest clearance badge is listed.
    `guess()` returns `room_finished`. The rematch endpoint shipped with 7.2.4. Leaving a
    playing room is a 409 (give up instead).
  - **Known limitation:** reloading mid-round rebuilds the board but not your local list
    of found words (a single-player reload has the same gap); the server still counts them.
  - **E2E:** `frontend/e2e/rooms.spec.ts` (two browser contexts per mode) is opt-in via
    `ROOM_E2E_URL`. It refuses to run against production, since it writes players and
    rooms. CI's E2E still targets the production API, which has no room routes until this
    ships.
- `[ ]` **7.2.8 (optional — D1 chose polling-first; only on the owner's later request) Push layer.** Server: publish `room_updated` from the
  start / guess / finish hooks via Ably's REST endpoint (server key on Vercel, owner
  step); `POST /rooms/{code}/realtime-token` gated on membership; client: ably-js, message
  = "refetch the snapshot" (event-as-poke), polling kept at 15 s as fallback. No data-model
  change.
- Historical note: the "cheap precursor" this section once suggested — a daily puzzle — has
  since shipped as Batch 10 item 1 (PR #62) and is the pattern the room design copies.

---

## Batch 8 — Google OAuth (identity upgrade) 

### 8.1 `[x]` Google sign-in via Neon Auth identity linking
- "Keep my progress" links a Google identity to the current user via **Neon Auth** (Better
  Auth's account-linking) — history and scores are kept because the user id doesn't change.
  On a new device, signing in with Google resolves to the already-linked user — cross-device
  continuity is the entire point of this batch. (One-time setup: GCP OAuth client + enabling
  the Google provider in Neon Auth.)
- Batch 2 uses the signed-cookie identity (Neon Auth has no anonymous sessions, confirmed —
  see architecture decision 4), so this batch is where Neon Auth is first introduced: link
  the Google login to the cookie's `players` row on first sign-in.
- Merge rule — the only real code in this batch: if the *new device* accumulated
  anonymous games before signing in, linking fails (the Google identity already belongs
  to another user); instead sign in and merge the orphaned anonymous player's stats into
  the Google-linked player (keep both game histories; `word_stats` rows merge
  additively), then delete the orphan. Write this as an explicit, tested service
  function; it's the fiddliest part.
- Admin login switches from `ADMIN_TOKEN` header to `is_admin` on the Google-linked player.
- Keep anonymous play fully functional forever.
- **Built 2026-11-09 (PR feat/8-google-signin), decisions:** admin login stays on Magic Link
  (no `is_admin` move); built before the closed test; the Google email is never stored in
  our DB (only `players.auth_user_id`, reused from migration 0008). Merge is the SQL
  function `merge_players()` (migration 0028), tested in-process with PGlite
  (tests/merge-players.test.ts); the link decision is the pure `planLink()`
  (lib/account-link.ts). Endpoints: `POST /api/v1/account/link` (Bearer Neon JWT),
  `POST /api/v1/account/sign-out`; `google_linked` on GET /me/preferences. Real sign-in can
  only be checked on prod (Google redirect URI is prod-only). **Verified live 2026-11-09** by
  the owner (link + Settings email display, #140); consent screen still shows "neon.tech".

---

## Batch 9 — Android app

### 9.1 `[x]` PWA hardening first
- `vite-plugin-pwa` is configured but the manifest references `pwa-192x192.png` /
  `pwa-512x512.png` that **do not exist in `frontend/public/`** — create real icons
  (+ maskable variants), add offline fallback page, verify Lighthouse PWA pass,
  add install prompt UX.
- **Shipped 2026-07-24:** real icons (from an earlier PR) plus `navigateFallback:
  '/index.html'` with an `/api/` denylist in the Workbox config (confirmed present in the
  built service worker, live in production), an `OfflineNotice` banner, and an
  `InstallPrompt` component that captures `beforeinstallprompt` at module scope (survives
  the loading-screen race) with a localStorage-dismissed flag; iOS Safari shows nothing
  since it never fires that event. **Not yet done:** the actual Lighthouse PWA audit needs
  a real browser against a live deployment — still pending, do it by hand when convenient.

### 9.2 `[ ]` Play Store via Trusted Web Activity
- Attach a custom domain to the Vercel project first (free on Hobby) so the TWA is bound
  to a domain you control, not `*.vercel.app`.
- Use **Bubblewrap** to wrap the (HTTPS-hosted) PWA as a TWA; add
  `assetlinks.json` to the frontend host; produce a signed AAB.
- **Challenge to the original idea:** a *stand-alone native* Android version means a
  second codebase (or a React Native port) for a game whose UI is a text input and
  buttons — permanent double maintenance for near-zero UX gain. TWA gives Play Store
  presence, home-screen icon, full-screen play, and reuses every batch above. Only
  revisit native if a hard requirement appears (offline single-player with bundled
  wordlist is the one plausible one — and even that is achievable in the PWA service
  worker by caching a wordlist slice).
- One real cost to note: Play Store TWA requires the site to stay up; offline play
  requires the service-worker wordlist work either way.

---

## Batch 10 — Backlog / ideas

**Sequencing agreed with the user 2026-07-28/29** (was "unordered; pull into batches as
desired" — now ordered below). Rationale: lead with the daily puzzle rather than cheaper
items first, because the roadmap's own 7.2 note already frames it as the best
value/effort ratio in this whole list (~10% of multiplayer's effort, delivers much of its
social value, creates a retention loop that nothing else here does) — cheap-but-smaller
items shouldn't bury the one item that's both cheap *and* high-value. Order isn't a hard
dependency chain (most items are independent); it's a priority queue, revisit freely.

1. `[x]` **Daily puzzle + streaks** (see 7.2 note — arguably belongs before multiplayer).
   **Shipped.** One shared board per calendar day per (wordlist, length) — every player
   who starts today's puzzle for a combo gets the same scrambled letters and target word.
   Playing it creates an ordinary `games` row with a new nullable `games.daily_puzzle_id`;
   every existing mechanic (guess / give_up / hints / server timer / lazy expiry) operates
   on it unchanged. New: `migrations/0018_daily_puzzles.sql` (`daily_puzzles`,
   `daily_results`, the `games` column), `lib/daily.ts`, `GET /api/v1/daily` +
   `POST /api/v1/daily/start`, a `<DailyPanel>` inside `<SettingsPanel>`, and a 🗓️ badge
   on the active board.
   **Design decisions (confirmed with the project owner 2026-08-29, recorded here):**
   - **per-(wordlist, length) puzzle**, not one global canonical daily.
   - **day boundary Europe/Budapest**, computed in SQL as `(now() at time zone
     'Europe/Budapest')::date` — no timezone arithmetic in JS.
   - **"completed" = the target word was found**, not `status='finished'`. A Betűvető game
     only reaches `finished` on a full board clear (`found_count >= possible_count`),
     which is rare — keying the streak on that would make it near-unreachable. Completion
     is derived from "the target was among the correct guesses" at the terminal
     transition.
   - **one graded attempt per day**: replayable for fun, but only the first attempt to
     reach a terminal state writes `daily_results` (`insert … on conflict (puzzle_id,
     player_id) do nothing`). A replay's start response carries `daily.already_graded:
     true` so the frontend can say so.
   - **streak** = consecutive Budapest days with *any* completed daily; the current run
     may end **today or yesterday** (so it doesn't read 0 before you've played today), a
     ≥2-day gap breaks it. `best` is the longest such run ever.
   **Implementation notes / gotchas:**
   - The daily target is a **plain `order by random()`** pick over active words — *not*
     `startGame`'s `pickPersonalizedWord` (that biases per-player and would either favour
     whoever loaded first or re-pick per player).
   - Generation is race-safe: `insert … on conflict (puzzle_date, wordlist_id,
     target_length) do nothing` then unconditionally `select` the row back and use *that*
     — never the pre-insert pick (same class as the `found_count` check-then-act bug).
   - The **item-14a hidden-selector forcing is re-applied on the daily path** (`lib/daily.ts`
     `resolveDailyAxes`), so a hidden length/wordlist can't be bypassed via `/daily/start`.
   - Grading is one `insert` inside `finalizeWordStats` (`lib/game.ts`) — the single hook
     all three terminal transitions (full clear / lazy timeout / give-up) already funnel
     through. `final_score` is re-read from the `games` row there (every caller has
     written it by the time the hook runs). Anonymous players (`player_id is null`) aren't
     graded — a streak needs a stable identity.
   - Daily duration is the full length-scaled clock with no client override (a daily is
     once-a-day and shared; the shorter-timer path `game/start` has for tests isn't
     needed).
   - Contract tests (`tests/contract.test.ts`, Batch 10 item 1 section) are gated
     `if (IS_PRODUCTION) return` — a test run against production would mint that day's real
     `daily_puzzles` row.
   - **Frontend refactor NOT done here** — see the "Frontend refactor" bullet below. Daily
     mode reuses the whole existing game state machine (`startNewGame` gained one `daily`
     flag that swaps the start endpoint; nothing else changed), so unlike item 15 it did
     not force the `App.jsx` → `components/` split. That leaves the split with **no
     remaining carrier in Batch 10** — a deliberate handoff fact, not an oversight.
2. `[x]` **Difficulty rating per word** — % of games where the target was found; feed back
   into word selection ("easy mode" picks well-known words). Data starts accruing the
   moment Batch 1 lands, so log now, build later. Pairs naturally with the 5.2 item 4
   dashboard already shipped — a "hardest words" view is a small extension of the
   existing "most-failed words" query in `lib/admin-dashboard.ts`.
   **Shipped:** `word_stats` (written since Batch 3.3, only ever for a game's *target*
   word) already *is* this data — `lib/word-stats.ts`'s new `getHardestWords()` /
   `pickEasyWord()` aggregate it across all players, scoped per wordlist, gated behind a
   `MIN_ATTEMPTS_FOR_DIFFICULTY = 5` floor so a word tried once or twice can't read as an
   artificial 0%/100%. New index `migrations/0012` matches the `group by (wordlist_id,
   word)` both queries share. Admin dashboard: a new "hardest words" (lowest success rate)
   section alongside the existing "most failed" (raw count) one — **real pre-existing bug
   fixed in the same PR:** `most_failed_words` was never scoped by wordlist, so a spelling
   shared between hu/en (e.g. "ALMA") silently merged its counts across languages, the same
   bug shape `getMyStats`'s `failed_words` had (fixed in PR #37) — never caught here since
   it's an admin-only view. Easy mode: `POST /api/v1/game/start?difficulty=easy` biases
   target selection toward words with a proven ≥60% aggregate success rate; falls back to
   the normal uniform-random pick (silently, not an error) whenever nothing yet qualifies
   for a given wordlist+length. The response's `difficulty` field always echoes the actual
   outcome, never just the request, so the frontend's toggle can't claim an easy-mode game
   that quietly wasn't one. Frontend: a session-local (not persisted) "Könnyű mód" checkbox
   next to the length/wordlist selectors, same "restart only if safe" rule as those.
   **Known limitation, confirmed live 2026-07-30, not just a slow warm-up:** checked
   production directly post-merge — `hardest_words` is empty and every `difficulty=easy`
   request falls back to `normal`, because `most_failed_words`' own top row sits at
   `times_failed: 1`. `MIN_ATTEMPTS_FOR_DIFFICULTY = 5` (`lib/word-stats.ts`) needs 5
   attempts on one exact word, but uniform-random selection across ~152k (hu) / ~270k (en)
   words means most words are picked at most once at this project's traffic — this is the
   steady state at hobby scale, not a cold start that resolves itself given time. Both
   features are correct and live but currently do nothing observable. Before relying on
   either: lower the threshold (weakens the anti-noise guarantee it exists for), or seed
   difficulty from a different signal (e.g. word frequency in the source corpus) instead of
   live-play volume — a decision for whoever picks this up next, not made here.
3. `[x]` **Spaced-repetition polish** — the failed-word reappearance system is a genuinely
   distinctive learning feature; once server-side (Batch 1), expose it: "words you're
   practising" panel, per-word progress.
   **Shipped as a UI-only panel first (same day), then reversed and rebuilt server-side
   (same day, product correction) — this item's final, actual scope is the second entry
   below.**
   - **First shipped, UI only per this item's original text — confirmed with the user
     first:** a pre-existing comment in `lib/game.ts`'s `startGame` (predating that
     session) described this item differently — as server-side weighting of target-word
     draws toward a player's own past failures. Asked which was intended rather than
     silently picking one; user confirmed UI-only at that point. Built a "🎯 Gyakorlásra
     váró szavak" (words to practice) panel reusing `getMyStats`'s `failed_words`, no new
     endpoint. Verified (including an actual headless-Playwright click-through against
     production once the user pointed out Playwright was available, not just the Chrome
     extension — a local `vercel dev`/`vite` bug this surfaced, unrelated to any of this
     session's changes, is recorded in this project's session memory, not repeated here)
     and shipped.
   - **Reversed the same day:** the user pushed back — this is not an educational/practice
     game, and revealing any per-word history to players (which words they failed, a
     "previously failed" badge, a practice list) was a design mistake to have overlooked,
     not a feature to keep. The UI-only interpretation confirmed above turned out to be
     the *wrong* one after all; the pre-existing `lib/game.ts` comment's server-side
     framing was actually closer to the real intent, just under-specified. Removed
     entirely: the practice panel, the general stats panel's failed-words list, and the
     `is_previously_failed` "previously missed" badge (Batch 0.1) — all deleted from both
     the frontend and the API response (`getMyStats`, `game/start`), not just hidden.
     `longest_word_found` was kept (backend field only, not currently displayed) as a
     candidate data source for a *future*, different kind of feature: a non-exhaustive,
     occasionally-surfaced "did you know" highlight (e.g. fastest solve, longest streak)
     between turns — explicitly not built this session, a later idea only.
   - **What actually replaced it — real server-side personalization, word_stats' original
     stated purpose (its own table comment since migrations/0001: "feeding the failed-word
     reappearance weighting") finally built:** `lib/word-stats.ts`'s `recordSolved`/
     `recordFailed` now also stamp `mastered_at_game_number` (migrations/0013) — this
     player's total game count, snapshotted the moment their own solve rate for a word
     first reaches 90% (no minimum-sample floor, deliberately different from
     `MIN_ATTEMPTS_FOR_DIFFICULTY`'s cross-player noise guard elsewhere in the same file —
     a single personal solve is already a legitimate "don't show me this again" signal),
     cleared back to null if a later failure drops the rate back below 90%. New
     `pickPersonalizedWord()` is the new default target picker (replacing the old plain
     `order by random()`): prefers a word this player has never had as a target before,
     excludes any word currently in that player's own ~100-game mastery cooldown, one
     query (`LEFT JOIN` + `order by (ws.word is null) desc, random()`). "Easy mode"
     (item 2) now also respects the same cooldown. **Performance verified against
     production before shipping, not assumed:** `EXPLAIN ANALYZE` at the widest real case
     (English, length 9, ~41k candidate words) — tens of milliseconds, same order of
     magnitude as the plain `order by random()` query already running on every game start
     since Batch 1; the new `LEFT JOIN` against `word_stats` (currently ~100 rows) adds
     negligible cost. None of this is visible to the player — no badge, no panel, no
     history — it only changes which word gets picked.
   - **Known correction, flagged by the user right after this shipped — fixed
     2026-08-19.** "Mastered" had been computed as an aggregate ratio (across every time
     this exact word was ever this player's target, was it found ≥90% of those times)
     instead of the intended per-game, letter-weighted check: within a *single* game, do
     the words the player found add up to ≥90% of the total letters across every findable
     word on that board (e.g. finding 45 of a board's 50 total-letters-across-possible-
     words qualifies) — a near-full-clear in one sitting, not a repeated-encounter solve
     rate. Fixed: `lib/words.ts`'s new pure `letterClearFraction(possible, found)` computes
     that fraction (unit-tested in `tests/words.test.ts`, including a case that pins the
     letter-weighting itself — missing a long word must hurt more than missing a short
     one). `lib/game.ts`'s `finalizeWordStats` (replacing the old `recordFailureIfNeeded`)
     runs it once at each of a game's three true terminal transitions — a full clear inside
     `guess()`, a lazily-discovered timeout in `finalizeExpiry`, or an explicit `giveUp` —
     and calls `lib/word-stats.ts`'s new `applyGameMastery`, which always overwrites
     `mastered_at_game_number` from *this* game's fraction (qualifying game → stamp the
     current game count; non-qualifying → clear to null) rather than deriving it from
     `times_solved`/`times_failed`. `recordSolved`/`recordFailed` are now pure counters, no
     longer mastery-aware. No new migration — `mastered_at_game_number` (migrations/0013)
     is unchanged; only how it's written changed.
4. `[x]` **Accessibility pass** — the letter buttons and animations need ARIA labels,
   focus order, reduced-motion support (`prefers-reduced-motion` for confetti/shake). A
   correctness gap, not a nice-to-have — cheaper the sooner it's done.
   **Shipped:** most of this item's own examples turned out already done, incrementally,
   across many earlier batches never tracked against this checkbox — letter buttons are
   real `<button>`s with `aria-label`s, the board/score/timer/selectors already carry ARIA
   roles and labels, and `index.css` already has a blanket
   `@media (prefers-reduced-motion: reduce)` rule (neutralises every CSS animation/
   transition site-wide, not just shake) plus the confetti/explosion already skip
   themselves in JS when it's set. Three real, previously-unaddressed gaps found and
   fixed instead: (1) `<html lang="hu">` was hardcoded in `index.html` and never updated
   when a player switches UI language (ROADMAP 6.2) — now a `useEffect` on `i18n.language`
   keeps it in sync, covering every way the language can change (selector, saved
   preference, browser-language fallback). (2) Three transient toasts (rejected-guess
   overlay, hint result, word-suggestion prompt/thanks) had no `aria-live`/`role`, so a
   screen reader announced nothing when they appeared — added `role="alert"` to the
   guess-rejection toast (urgent) and `role="status" aria-live="polite"` to the other two
   (informational). (3) `ConfirmationModal` had no dialog semantics at all: no
   `role="dialog"`/`aria-modal`/`aria-labelledby`, no focus moved into it on open, no
   Escape-to-close, and no focus restored to the trigger on close — all four added.
   **Real bug caught while building the fix, not shipped broken:** an initial version put
   `onClose` in the focus-management effect's own dependency array; the game timer
   re-renders `App` (and recreates its inline `onClose`) every 500ms while a game is
   active — exactly when this modal can be open — so that version would have stolen focus
   back to the cancel button and reset `previouslyFocusedRef` twice a second. Fixed with
   the standard latest-ref pattern (`onCloseRef`, updated every render but not in the
   effect's deps) so the effect only re-runs when `isOpen` itself actually flips.
   Initially verified only via typecheck/lint/build plus a manual trace of the re-render
   timing above — **later confirmed by an actual headless-Playwright click-through against
   production**, same session: `role="dialog"`/`aria-modal="true"`/`aria-labelledby` all
   present, focus lands on the Cancel button on open, Escape closes it, and focus returns
   to the "Új játék" trigger afterward — the exact behaviour the fix above was for. `<html
   lang>` sync and the `role="alert"` guess-rejection toast were confirmed the same way.
   Still not covered by this pass: global tab order was reviewed by inspection and judged
   already correct (not changed), not exercised interactively.
   Batch 6.2's mid-game language-switch UI and Batch 9.1's Lighthouse PWA audit remain
   unverified interactively — both are candidates for the same headless-Playwright-against-
   production approach that verified this item and item 3 above.
5. `[x]` **E2E smoke test** — one Playwright test (start game → guess a word → see score)
   in CI; catches the "white screen" class of regressions that has already happened once
   in this repo's history.
   **Shipped 2026-08-20:** `frontend/e2e/game.spec.ts` + `frontend/playwright.config.ts`.
   Runs against this PR's own bundle via `vite preview` (a static-file server — the local
   `vite dev` byte-offset bug this project's own memory documents can't apply there), with
   `/api` proxied to the live production API (`vite.config.js`'s new `preview.proxy`) —
   a preview deployment sits behind this project's Vercel SSO wall, which CI has no bypass
   secret for, and there's no local API server to test against since Batch 1.3's cutover
   to same-origin Vercel functions. The target word is computed the same way
   `tests/contract.test.ts` already does: read the board's own letters off the rendered
   page, then find a real word the shared Hungarian wordlist says the board can spell —
   deterministic, no server-side knowledge needed. **Deliberate tradeoff, not hidden:**
   every CI run of this job now writes one real (harmless) test game into production, and
   a production outage would fail this job even with entirely correct code — accepted
   since the existing contract suite already writes real data when pointed at a live
   deployment, and there was no lower-risk target available (see above).
   **Side effect flagged, not fixed here — tracked as Batch 10 item 11:** every CI run
   mints a fresh anonymous player and plays one real game, so `games/day`/DAU on the
   dashboard now partly count CI traffic, not people — at this project's actual traffic,
   CI runs could dominate both numbers. No filtering (e.g. by a marker on the row, or the
   anonymous-player pattern CI uses) has been built yet; item 11 above is that decision,
   made and scoped.
   **Hardened 2026-08-20, PR #47:** the original version picked its guess as the *first*
   dictionary-file match for the board and asserted the live API would accept it — but the
   flat file and the `words` table can drift (word maintenance, 5.2 item 1, deletes a row
   without touching the file; this repo already hit exactly this divergence once, PR #27's
   `total_words` assertion). A stale first-match candidate would fail *persistently* for a
   subset of boards, not flakily — indistinguishable from a real regression. Now tries up
   to 5 candidates per run, only failing if the live API rejects every one.
   **Two real bugs caught while writing this, not shipped broken:** (1) Playwright's
   default browser locale isn't Hungarian — the test initially failed because the UI
   rendered in English (`navigator.language` fallback, ROADMAP 6.2), silently using the
   wrong aria-label strings; fixed by pinning `use.locale: 'hu-HU'` in
   `playwright.config.ts` rather than depending on the runner's environment. (2) A found
   word renders as one combined text node ("SZÓ (9 pont)"), not the bare word — an
   `exact: true` text match failed for a reason that had nothing to do with whether the
   guess actually worked; switched to a substring match.
   **Also fixed, same session, not scoped to this item:** adding `@playwright/test` hit
   the exact npm 10/11 lockfile-drift issue from item 2 (see 5.2's history) —
   `frontend/package-lock.json` regenerated with `npx npm@10.8.2 install` to match CI's
   npm version, confirmed with a local `npm ci`. A new root `vitest.config.ts` scopes
   `test.include` to `tests/**/*.test.ts` explicitly — Vitest's default recursive
   `**/*.{test,spec}.*` glob was also matching `frontend/e2e/*.spec.ts` (a *Playwright*
   suite, meant to run via `npx playwright test`, not vitest) and crashing on it.
6. `[x]` **Definition lookup** — link found/missed words to a dictionary at game end.
   **Shipped 2026-08-03:** each word chip shown after a game ends now links to its
   language-appropriate Wiktionary entry (Hungarian or English, determined by the active
   wordlist rather than the interface language). Links open safely in a new tab and have
   localised accessible labels.
   **Correction, same day, before merge:** the first draft built the URL from the game's
   internal (uppercase) word form; Wiktionary page titles are case-sensitive and lowercase
   for ordinary words, so every link 404'd. Confirmed live (curl) that the uppercase form
   404s and the lowercased form 200s for several Hungarian entries, then lowercased in
   `definitionUrl` and fixed the unit test, which had been asserting the broken (uppercase)
   URL as correct. **Known residual gap:** lowercasing also erases proper-noun casing, so a
   proper noun in the wordlist would still link to a 404 — accepted, not fixed, since there's
   no information left post-normalization to recover correct casing.
7. `[x]` **Dark mode** (Tailwind `dark:` variants; persist per player). Good vehicle to
   finally do the frontend refactor below, since it touches most of `App.jsx` anyway.
   **Shipped 2026-08-29 (PR #56).** Three-way theme (light / dark / system),
   `players.preferred_theme` (`migrations/0016`, null = system), synced through
   `/me/preferences` and localStorage-mirrored the same way `preferred_language` is.
   `tailwind.config.js` gained `darkMode: 'class'` and the `game-*` palette now resolves
   through CSS custom properties (`index.css` `:root` / `.dark`), so one block re-themes
   every `*-game-*` utility — the `dark:` variants in `App.jsx` are only for the
   non-token colour classes (chips, panels, letter tiles, toasts). An inline pre-paint
   script in `index.html` sets `.dark` from localStorage before first paint (no flash).
   `useTheme` hook + `ThemeToggle` in a new `frontend/src/components/` dir;
   `ConfirmationModal` / `OfflineNotice` / `InstallPrompt` moved into it.
   **Refactor: only started, not finished.** The `App.jsx` → `components/` split named
   above got the `components/` dir + hook + the three trivially-standalone components;
   the Board / GuessInput / Timer / Scoreboard + `useGame` extraction was **deliberately
   left** — fusing that rewrite with a feature PR is the anti-pattern the "never
   standalone" rule guards against. Best paired with the daily-puzzle item (item 1),
   which restructures game state anyway. **Admin panels are light-only for now** —
   `main.jsx` strips `.dark` on `/admin` before paint rather than ship a half-dark admin
   screen; drop that line when the admin panels get their own dark pass.
8. `[x]` **Sound effects + toggle.** **Shipped 2026-08-29 (PR #57).** Four short cues
   (rising blip on a find, C-major arpeggio on a full clear, low buzz on a bad guess,
   soft ping on a hint) **synthesised with the Web Audio API** — no audio files to
   license, bundle, or PWA-precache. `players.sound_enabled` (`migrations/0017`,
   null = off — browsers block pre-gesture audio and unprompted sound is a poor
   surprise), `/me/preferences` + localStorage. `components/sound.js` (pure synth,
   AudioContext created lazily inside the first user gesture), `components/useSound.js`
   (stable `play(name)` that no-ops while disabled), `components/SoundToggle.jsx`
   (🔊/🔇 in the header). `useSound` is lifted into `<App>` since `<SoundToggle>` flips
   the value `App`'s own `play()` reads.
9. `[x]` **Observability** — structured logging + error tracking (Sentry free tier).
   Originally scoped as "before multiplayer debugging is needed" — moved up: bugs
   already slipping through unnoticed in production cost something *now*, not just once
   Batch 7 starts, and it's a few lines to wire.
   **Shipped 2026-08-29 (PR #58).** `lib/log.ts`: one JSON line per event to
   stdout/stderr (thin wrapper over `console` — Vercel already captures per-invocation
   output, only structure was missing). `lib/http.ts`'s `methodHandler` 500 catch —
   where every unexpected throw in the whole `/api/v1` surface lands — now emits
   `unhandled_route_error` with method/url/stack; `lib/neon-auth.ts`'s Magic-Link debug
   line is now `neon_auth_verify_failed`. Client still gets only a bare
   `"Internal error."`. `lib/observability.ts`: `captureException()` is a no-op unless
   `SENTRY_DSN` is set; when set, `@sentry/node` is dynamic-`import()`ed on the *first*
   error (its OpenTelemetry weight never touches a happy-path cold start) and each
   capture awaits a 2s flush (serverless functions freeze on response). `main.jsx`:
   `if (import.meta.env.VITE_SENTRY_DSN) import('@sentry/react')…` — a build-time
   constant, so with no DSN Vite drops the branch and the `@sentry/react` chunk is never
   emitted (player bundle byte-unchanged). Both DSNs are a documented manual step for the
   project owner (`.env.example`); nothing needs them to ship. `tests/http.test.ts`
   covers the 500 path. **Not done:** converting the frontend's many `console.error`
   calls to structured logging, and any Sentry breadcrumb/context enrichment — the
   backend 500 funnel was the high-value target; the rest can follow if it earns its
   keep.
   **DSNs configured + redeployed 2026-08-29** (`SENTRY_DSN` via the Vercel↔Sentry
   marketplace integration — Prod/Preview/Dev; `VITE_SENTRY_DSN` added by hand for
   Production; empty-commit `8fc0571` forced the build). Frontend wiring confirmed from
   the build log: with `VITE_SENTRY_DSN` truthy, Vite stops eliminating the branch and
   emits the `@sentry/react` chunk (`index-nZorJP2U.js`, **482 kB / 160 kB gzip**) —
   which now lazy-loads on **every** player visit (the DSN-gated `import()` always runs).
   That roughly doubles a player's JS download. **Follow-up worth doing:** switch
   `main.jsx` from `@sentry/react` to `@sentry/browser` with a hand-picked integration
   set (drop the React error-boundary/profiler helpers we don't use) to cut that chunk
   substantially; or gate it behind an opt-in rather than load-always. Backend
   (`@sentry/node`) stays lazy-loaded on the first error only, so it adds nothing to a
   happy-path cold start.
   **Follow-up shipped 2026-09-13:** swapped `@sentry/react` for `@sentry/browser` in
   `main.jsx` — this app renders no `ErrorBoundary`/profiler and needs no react-router
   integration, so nothing behavioural was lost. **Measured, not assumed — the win is
   real but modest, not "substantial":** the chunk went from 482 kB / 160 kB gzip to
   453.96 kB / 150.85 kB gzip (~6%). Most of the weight is `@sentry/core`'s own default
   instrumentation (global error/promise-rejection handlers, breadcrumbs, fetch/XHR
   wrapping) — the actual error-tracking mechanism, which ships regardless of which
   wrapper package is used; the React bindings were the smaller slice all along.
   Stripping default integrations further would mean losing automatic error capture,
   defeating the point of having Sentry — not done. The "gate behind an opt-in" half of
   the original follow-up is unaddressed, and is the one lever left if this chunk size
   still needs to come down.
10. `[x]` **Achievements** (first 10-letter word, 7-day streak, full clear without
    hints…). **Shipped 2026-09-01 (PR #65).** `migrations/0019_player_achievements.sql`
    (`player_id`, `achievement_key`, `unlocked_at`, PK on the pair, `on delete cascade` —
    no new tracking columns), `lib/achievements.ts` (code-defined catalog of 8 +
    predicates), `GET /api/v1/me/achievements`, a badge grid in `<StatsPanel>`, an unlock
    toast in `App.jsx`, `achievements.*` i18n block (hu/en, ~19 keys/lang).
    **Product decisions (confirmed with the project owner 2026-09-01):**
    1. Starter set = all 8 as proposed: `first_word` · `ten_letter_word` · `full_clear` ·
       `full_clear_no_hints` · `daily_streak_7` · `daily_streak_30` · `games_100` ·
       `daily_both_wordlists`.
    2. Display: a section inside the existing `<StatsPanel>` drawer (not its own panel).
    3. Unlock feedback: a toast at game end listing anything newly unlocked, auto-cleared
       after 7s. Frontend re-fetches `/me/achievements` on the game-end transition and
       diffs against the last-seen set — no threading through the guess/give-up responses.
    4. Anonymous players: full catalog visible, nothing unlocks (`evaluateAchievements`
       no-ops without `player_id` — a stable identity is required, same as streaks).
    5. **Award-forward-only** — no retroactive backfill on deploy (no production-data
       write). The cumulative predicates (`games_100`, streaks, `daily_both_wordlists`)
       still catch up naturally on a player's next terminal game because they count
       current state; the point-in-time ones (`first_word`, `ten_letter_word`,
       `full_clear*`) only fire on a game played after this shipped.
    **Design notes:**
    - Single write hook: `evaluateAchievements` is called at the end of `lib/game.ts`'s
      `finalizeWordStats` (after the daily-result grade, so a just-completed daily counts
      toward streak achievements). That hook runs at a game's *terminal* transition only
      (full clear / lazy timeout / give-up), so `first_word` means "ended a game in which
      you found ≥1 word", not "found a word this instant" — a bounded delay, accepted to
      keep the per-guess path untouched.
    - `full_clear` is read from `games.status = 'finished'`, **not** a
      `foundWords.length >= possible.length` comparison — a findable non-target word can be
      deactivated mid-game (item 4.1), shrinking `possible` and making a give-up/timeout
      falsely satisfy the length check. `full_clear_no_hints` checks the real
      `game_hints` row count, not `hint_cost_total` (admin-editable, can be 0).
    - `computeStreak` + `dayNumber` were extracted from `lib/daily.ts` into a new
      `lib/streak.ts` so `lib/achievements.ts` can reuse them without the
      `daily.ts → game.ts → achievements.ts` import cycle (`achievements.ts` imports
      `GameRow`/`Reply` from `game.ts` as `import type` only, so no runtime cycle there).
    - Badge/toast copy is deliberately word-agnostic ("Found a word of at least 10
      letters", never the word) per the standing no-player-facing-word-history rule.
11. `[x]` **CI-minted players flagged out of dashboard metrics** — closes the gap item 5
    above already flagged and left open: every CI run of the E2E smoke test mints a real
    anonymous player and plays one real game against production, so `games/day`/DAU on the
    admin dashboard (5.2 item 4) already silently include CI noise today, independent of
    any of items 12/13 below. Tag that player at creation (a marker column or a known
    `display_name` pattern) and have dashboard queries exclude it by default. Cheapest item
    in this batch and fixes existing numbers rather than adding a new capability — do this
    one first.
    **Shipped 2026-08-21 (PR #51):** `players.is_ci` (`migrations/0014`), set by hand only
    — never via the API, same bootstrap pattern as `is_admin` (5.1) — so nothing can grant
    itself exclusion from the dashboard's own metrics. `lib/admin-dashboard.ts`'s daily
    query excludes `is_ci` players in the `left join`'s own `on` clause (not a `where`),
    so a day whose only games were CI's still zero-fills correctly instead of disappearing.
    **Design chosen over a client-supplied marker (weighs a real tradeoff, not a default):**
    the E2E test now reuses one **pinned player identity** across every CI run — a single
    pre-signed `bv_anon` cookie stored as the `E2E_CI_PLAYER_COOKIE` GitHub Actions secret,
    injected via `page.context().addCookies()` before `page.goto()`
    (`frontend/e2e/game.spec.ts`), falling back to the old fresh-mint behaviour when the
    secret is unset (local runs). A client-trusted marker would let any client exclude
    itself from metrics by just claiming to be CI; a pinned identity is instead a known,
    already-flagged row the server recognizes — same trust shape as `ADMIN_TOKEN`, just
    lower stakes. This also incidentally fixes the *bigger* half of the pollution problem:
    DAU no longer grows by one on every CI run, since every run now hits the same identity
    instead of minting a fresh one.
    **Verified live, not just via CI going green:** a direct query against production's
    `games`/`players` (bypassing the dashboard endpoint, running the exact same SQL
    `lib/admin-dashboard.ts` runs) confirmed the exclusion mechanism itself works — **at
    the moment checked, mid-session**, every game played in production that day had been
    CI traffic (13 games, 10 distinct players), and the filtered query correctly reported
    0/0 while the unfiltered one reported 13/10. The pinned identity itself was exercised
    for real (one direct API call, one standalone Playwright script, one actual `npx
    playwright test` run — 4 games total) and confirmed to accumulate against the *same*
    player id every time, not mint a new one. **That 0/0 snapshot is not current — see the
    note below**, added after the rest of this session's own contract-suite runs (against
    both preview and production, for items 12/13) put real, un-flagged noise back into the
    same day's numbers. The exclusion mechanism's correctness isn't in question; only the
    specific numbers reported here were a point-in-time fact, not a standing guarantee.
    **Gap it left open — RESOLVED 2026-08-29 (PR #55).** As shipped, this item pinned
    only *one* identity — the E2E smoke test's. Every contract-suite run against a live
    deployment (the standard PR-verification step) still minted ~100+ ordinary,
    un-flagged anonymous players via `start()` / `startUntil()`'s retry loops. Fixed by
    giving `tests/contract.test.ts` a second pinned identity: `start()` (and so
    `startUntil`) attach a `CONTRACT_CI_PLAYER_COOKIE` env var — a pre-signed `bv_anon`
    value for a player row flagged `is_ci = true` in production — when it is set, so
    every board probe reuses that one identity. Deliberately **not** applied to
    `completeSmallGame` / `startWithCookie` / the direct-mint tests or the two
    `startDashboardVisibleGame` dashboard tests: each asserts on fresh-player state
    (`your_best.final_score` exact match, "mints a cookie on first visit", "a game today
    is visible in games/day"), so a fresh identity is the correct fixture there — leaving
    a bounded ~12 minted players per full run — ~14 with `ADMIN_TOKEN` set, which also
    runs the two `startDashboardVisibleGame` tests — down from 100+ (measured on the
    verification run, which had no `ADMIN_TOKEN`), and that residue is principled, not
    unfinished. A verification run with the pinned cookie set attributed 31 games to the
    pinned identity. (The in-code comment in `tests/contract.test.ts` says "~12"; it
    predates this `ADMIN_TOKEN` nuance.)
    **Backfill (user-approved, both the mint and the historical UPDATE):** the pinned
    identity was bootstrapped in production (`02f522a7…`, `is_ci = true`), then 186
    historical contract-suite player rows from the 2026-08-19 and 2026-08-21 dev sessions
    were flagged `is_ci = true` — every day in a 12-day window other than those two had
    zero games, so there was no organic-traffic baseline to confuse them with, and 176 of
    the 186 had exactly one game; 3 more with sub-6-second multi-game bursts
    (`completeSmallGame` loops) plus this session's own 12 verification-run players and 2
    debug curls were flagged too. Result: 2026-08-19 / -20 / -21 / -29 all now read
    **0 non-CI games / 0 DAU** on the dashboard. Reversible `UPDATE`, nothing deleted.
    Going forward every contract-suite run against production still adds ~12 principled-
    residue players; eliminating those would require weakening the fresh-player
    assertions, which is out of scope.
    **Backfill (explicitly requested, not just going-forward):** 11 historical CI-minted
    player rows from before this fix (2026-08-20 through this session) were identified by a
    gameplay-shape heuristic (exactly one game, one correct guess, no display name — the
    E2E test guesses a *findable* word, never the target, and never finishes/gives up the
    game) and cross-checked against real `E2E smoke test` job start times from `gh run
    list` — every candidate's `players.created_at` landed within ~1-2 minutes of an actual
    CI run, with no unmatched candidates or unmatched runs. All 11 flagged `is_ci = true` (a
    reversible `UPDATE`, nothing deleted). **Known limitation of the heuristic, flagged
    honestly:** a real player who starts a game, finds exactly one word, and never returns
    would look identical to this pattern — accepted given the strength of the timestamp
    cross-match and the low cost of being wrong (one player's stats silently excluded from
    an internal aggregate view, nothing player-visible, fully reversible).
12. `[x]` **Drill to individual game** — an admin detail view for one game's full
    guess-by-guess timeline. `game_guesses` already stores every guess with a timestamp;
    this is a join by `game_id`, no new data collection. Admin-only, so it doesn't conflict
    with the standing player-facing rule against showing a player their own word history
    (Batch 10 item 3) — that rule is about what a *player* sees, not admin visibility.
    **Shipped 2026-08-21 (PR #52):** `GET /api/v1/admin/games/{id}`
    (`lib/admin-players.ts`'s `getGameDetail`) returns the game's metadata (including
    `target_word` — deliberately revealed, since an admin reviewing a game for
    correctness/abuse needs the answer), its `game_guesses` timeline, and any
    `game_hints` taken. No new migration — pure read over existing tables. Frontend: an
    inline "Részletek" expand under each row of `AdminPlayersPanel.jsx`'s existing
    leaderboard-entries table, toggled per row rather than a modal (this admin shell's
    established "no component library" convention).
    **Verified before merge, not just CI going green:** the full 94-test contract suite
    (including a new end-to-end test for this route: gates on admin auth, checks the
    timeline against a real completed game via `completeSmallGame()`, confirms 404 on an
    unknown id) ran clean against this PR's own preview deployment.
    **Gotcha hit while verifying, worth recording:** `vercel env pull` never returns
    `VERCEL_AUTOMATION_BYPASS_SECRET` for *any* environment — it's a dashboard-only value
    (confirmed again this session; the existing gotcha note below already said so, easy to
    forget mid-session) — always read it from the repo's own root `.env`, not a
    per-branch pulled file, regardless of which preview URL you're hitting.
    **Verified live in production, not just preview:** the same query `getGameDetail` runs
    was run directly against production for a known real game, confirming it returns the
    same shape (including the target word) against live data.
13. `[x]` **Player stat drill-down** — avg game duration/player, avg games/player, and
    time-bucketed views (month/quarter, hour-of-day) on the admin dashboard (5.2 item 4).
    Mostly free: `games.started_at`/`ended_at`/`player_id` already exist, this is SQL
    aggregation on data already collected. Includes geolocation, scoped to **country-level
    only** (Vercel populates geo headers on every request automatically, no GeoIP
    service/cost needed) — deliberately not city/precise-coordinate, since nothing yet
    needs finer granularity and it's otherwise PII-adjacent data with no clear use.
    **Dashboarding-approach decision made with the user 2026-08-21:** build 2-3 reusable
    query+chart primitives inside the existing hand-rolled admin dashboard (one
    time-bucketed-metric query, one distribution query, reused per stat) rather than either
    self-hosting a BI tool (Metabase/Grafana/Redash — a new service to run and maintain,
    disproportionate ops for this project's traffic, and this machine can't run heavy
    stacks locally anyway) or adding a hosted analytics SDK (e.g. PostHog — would cover
    most of this item near-free, but is a new third-party dependency and the first time
    player behavior data would leave the project). Revisit the SDK option if the in-house
    primitives start feeling like real duplicated effort.
    **Shipped 2026-08-21 (PR #53):** `lib/admin-dashboard.ts` gained `player_stats` (avg
    games/player; avg game duration as a **two-level average** — each player's own average
    duration, then averaged across players, so one hyperactive player's game count can't
    dominate the figure the way a flat total-seconds/total-games ratio would),
    `games_by_month`/`games_by_quarter` (one shared `date_trunc`-based query, the field
    name binds as an ordinary parameter so no raw SQL interpolation was needed to reuse it
    across both granularities — the "one time-bucketed-metric query" from the decision
    above), `games_by_hour` (a second primitive, `extract(hour ...)`, all days combined —
    an engagement-pattern view rather than a trend line), and `countries` (the "one
    distribution query" primitive, top 15 by game count). `migrations/0015` adds nullable
    `games.country`, captured at `game/start` from Vercel's `x-vercel-ip-country` request
    header, never echoed to the client. Every new query excludes `is_ci` players
    (Batch 10 item 11), same as the existing daily series — CI noise would have skewed a
    per-player average or the country distribution the same way it skewed games/day. Item
    12's per-game detail view also gained `country`, for consistency. Frontend: new
    dashboard sections in `AdminDashboardPanel.jsx`, reusing a small new `BucketBarTable`
    component for the three time-bucketed views (same CSS-bar style already used
    elsewhere, no chart library).
    **A first live-verification pass was wrong, corrected the same session, not glossed
    over:** the 95/95 contract-suite run against production right after merging looked
    clean, but a direct query afterward showed every one of the last 56 games (including
    the suite's own) had `country = null` — the feature was silently non-functional, not
    working as the passing suite implied. Root cause found by adding temporary diagnostic
    logging (`console.error` dumping the actual `x-vercel-*` header set, mirroring the
    Magic Link bug's own resolution approach elsewhere in this project) to a disposable
    branch/PR (#54, closed without merging, branch deleted) rather than guessing further —
    the header (`x-vercel-ip-country: "HU"`) and the capture code were both confirmed
    correct on that deployment. The real cause: the contract suite had been pointed at
    `betuveto.vercel.app` before the just-merged deployment had finished rolling out to
    that alias, so those 56 games were served by the *previous* deployment, which had no
    country column write at all — a deployment-propagation timing gap, not a code bug. A
    fresh request minutes later correctly recorded `country = 'HU'`, and a final contract
    run (95/95) confirmed the deployed code is genuinely correct. **Process lesson:** the
    contract test's own assertion (`toHaveProperty("country")`) only checks the key
    exists, which a permanently-null column would also satisfy — it did not catch this,
    direct production data did. Worth remembering for any future "did this actually write
    real data" question: check the data, not just that the endpoint responds.
14. `[x]` **Admin: UI-language override + player-facing element visibility toggles**
    (requested 2026-08-29, deferred by the requester to a later session). Two related
    admin controls:
    - **Admin panel in English.** `AdminApp` and the 5 `Admin*Panel` files are
      hardcoded Hungarian and don't use `react-i18next` at all (see the note in
      `main.jsx`). Add a language switch scoped to the admin shell — either wire the
      admin components into the existing i18next setup with their own catalog namespace,
      or a lighter admin-only string map. Independent of the player's `preferred_language`
      (Batch 6.2); this is the operator's choice for the admin tools.
    - **Show/hide player-facing UI elements from the admin.** Let the admin allow/disallow
      display of the start-screen controls — the length selector (ROADMAP 2.3), the
      easy-mode / difficulty toggle (Batch 10 item 2), the wordlist selector (6.1), and
      whatever else is worth gating — so the game can be simplified for a given audience
      without a redeploy. Natural fit for the admin-editable `config` table (Batch 5.2
      item 2): new boolean keys (e.g. `ui.show_length_selector`), read by `game/start` or
      a small public `/config` read and consumed in `App.jsx`. Decide whether "hidden"
      also *forces* a default server-side (a hidden length selector should still pin a
      length) or only removes the control. Keep the keys few and specific; this is a
      curation lever, not a general CMS.

    **Shipped 2026-08-30 as two PRs, both verified live.** Split on advisor's call —
    they're independent features sharing only this bullet, with very different blast
    radius. The checkbox closes because both landed.

    **14a — visibility toggles (PR #60).** `lib/config.ts` gains a `UiConfig` alongside
    `GameConfig` — `show_length_selector` / `show_wordlist_selector` / `show_easy_mode`
    booleans + `default_length` + `default_wordlist` — stored in the same `config` table
    under `ui.`-prefixed keys. **No migration:** `getUiConfig()` falls back to
    "show everything" for unseeded rows (its own per-key validation degrades a malformed
    edit to the default, same as `getConfig`), so an un-migrated environment is unchanged.
    **"Hidden also forces a default"** (the user's answer to the open question above):
    `lib/game.ts`'s `startGame` overrides the client's value *and* any saved per-player
    preference for a hidden control, before the range check — a hidden control is a fixed
    axis for everyone, not just a removed widget. The `game/start` response gained a `ui`
    object (three booleans; the forced values ride the existing `target_length` /
    `wordlist` / `difficulty` echoes). `GET`/`PATCH /api/v1/admin/ui-config` (own route,
    since the values are booleans / a wordlist code, not the non-negative numbers
    `updateConfigValue` takes); an "Játékos-felület elemei" section in
    `AdminConfigPanel`; `SettingsPanel` renders each game control only when visible and
    drops the whole "Game" section when all three are off. Contract test asserts
    `game/start?target_length=9` comes back with the *configured* length, not 9, when the
    selector is hidden (value-checked, per item 13's lesson) — skips against production
    since it toggles a player-visible setting, restores in `finally`. Verified on the
    preview (69/69 suite incl. that test, plus a direct `game/start?target_length=10&wordlist=en`
    → forced `6`, plus a headless click-through of the admin toggle hiding/showing the
    player's selector). **Production `ui.*` config deliberately left at defaults** — hiding
    a control there is a real behaviour change for players, the user's call, not a
    verification step. Prod verified at defaults: `game/start` returns the `ui` object
    all-true, `target_length` honoured.

    **14b — admin-shell language switch (PR #61).** The admin panel (login, tab bar, all
    five `Admin*Panel` screens — every header, button, status line, confirm dialog, error
    message) was hardcoded Hungarian. Now a small admin-only string map:
    `frontend/src/admin/adminI18n.js` (hu/en catalog ~120 keys with shared `common.*` /
    `err.*` groups, `translate()` with `{{var}}` interpolation, `useAdminT()` context
    hook, `adminLocale()` for `Date#toLocale*`) + `AdminLangProvider.jsx` (split out so
    each file has one export kind — Vite fast-refresh rule). A language `<select>` in the
    admin header, persisted in `localStorage` (`bv_admin_lang`), **independent of any
    player's `preferred_language`**. **Deliberately not react-i18next:** the player app
    owns one shared i18next instance (`main.jsx`) and `changeLanguage` on it is global —
    the roadmap text above names "a lighter admin-only string map" as exactly this
    alternative. `AdminApp` became a thin `<AdminLangProvider><AdminAppInner/>` wrapper.
    14a's section labels moved into the same catalog (`ui.*` keys). Frontend-only, no
    migration. Verified: full hu↔en flip across all five panels + login on the preview;
    the login screen confirmed rendering in English from a stored pref on production.
15. `[x]` **Start-screen UI cleanup — move non-core controls into a settings panel**
    (requested 2026-08-29, deferred by the requester). The play screen currently stacks
    every control above the board. Move everything not needed for the core loop —
    **language, dark/light theme, word length, wordlist, leaderboard toggle, stats
    toggle** — behind a single entry point (hamburger / gear menu → slide-over or modal
    settings panel), leaving the board, guess input, score, timer and action buttons as
    the default view. Pairs naturally with item 14 (both reshape the same surface) and is
    a good vehicle for part of the `App.jsx` → `components/` refactor below. Two
    behaviour issues to fix as part of this, since they live in the same handlers:
    - **Bug: changing the display language starts a new game.** It shouldn't — language
      is pure presentation. Likely cause: the mount `useEffect` in `frontend/src/App.jsx`
      (the `init()` effect) lists `i18n` in its dependency array and calls
      `startNewGame(initialLength)` in its body, so a `handleLanguageChange` →
      `i18n.changeLanguage()` re-render re-fires the "first load" effect. Fix: run that
      effect once on mount only (drop `i18n` from the deps / guard with a ref) —
      `startNewGame` is already a stable `[]` callback, and the code's own comment already
      claims a language switch must not restart the game, which the deps array contradicts.
    - **Feature: confirm before a game-restarting selector change.** Changing word length,
      wordlist, or easy mode can restart the game and lose progress. Route those through
      the same `ConfirmationModal` the "Új játék" button already uses when
      `foundWords.length > 0 && !isTimeUp`. Note the current handlers *silently defer* the
      change to the next "Új játék" instead of restarting when a game is in progress —
      decide whether the wanted UX is confirm-then-restart-now, or keep the defer but
      surface it (right now a mid-game length change looks like it did nothing).

    **Shipped 2026-08-30 (PR #59), verified live.** New `frontend/src/components/
    SettingsPanel.jsx` — a right-side slide-over (role="dialog" + focus/Escape handling
    mirroring `ConfirmationModal`) opened by one ⚙️ gear button in the header. Everything
    listed above moved into it: UI language, theme (`<ThemeToggle>`), sound
    (`<SoundToggle>`), word length, wordlist, easy mode, and the leaderboard + stats
    panels (extracted as `HighScoresPanel.jsx` / `StatsPanel.jsx`, rendered inside the
    drawer under their toggles). Default play view is now just board / input / score /
    timer / actions + the 🌱 easy-mode *indicator* (kept — it reports the server's actual
    pick, not a control).
    - **Language-restart bug — root cause was not the one the note above guessed.** The
      `init()` effect's dep array *did* list `i18n`, but the reason that mattered is
      `react-i18next@17`: its `useTranslation()` returns a **fresh wrapper object**
      (`Object.create` on the instance, rebuilt on every `languageChanged` event) rather
      than the stable singleton earlier majors returned — so the line's own comment
      ("listing it here … without causing repeated restarts") was true when written and
      silently broke on a minor-version bump. Fixed by making the effect `[]` (mount-only,
      `// eslint-disable-next-line react-hooks/exhaustive-deps`); `let cancelled` still
      covers StrictMode's double-invoke. Lesson: don't list a third-party hook's return
      value to satisfy exhaustive-deps — its render-identity stability isn't part of the
      hook's API contract.
    - **Selector-change UX: confirm-then-restart-now** (user's pick). `handleLengthChange`
      / `handleWordlistChange` / `handleEasyModeChange` now funnel through a shared
      `requestRestart(run)` → a single `pendingConfirm` `{message, run}` gate that also
      replaced the old `isNewGameModalOpen`. Mid-game (`foundWords.length > 0 && !isTimeUp`)
      it opens the existing `ConfirmationModal`; Cancel leaves the game, the `<select>`
      value (it's controlled, so it snaps back) **and** the saved `preferred_length`
      untouched — the preference is now written only in the applied path, not eagerly.
    - `useTheme` lifted into `<App>` (same pattern as `useSound`) and `<ThemeToggle>` made
      presentational — otherwise the hook's one-time server-`preferred_theme` fetch would
      only fire when the drawer is first opened, not on load.
    - Verified: lint / build / typecheck / unit tests green; E2E smoke test green;
      20-check headless click-through against the **Vercel preview** and again against
      **production** post-deploy — drawer contents, no-restart-on-language-switch (board
      unchanged, zero `/api/game/start`), confirm/cancel selector flow.
    - **Refactor status:** this took `HighScoresPanel` / `StatsPanel` / `SettingsPanel`
      out of `App.jsx` (~80 lines lighter). Board / GuessInput / Timer / Scoreboard +
      `useGame` still unextracted — was expected to land with the daily-puzzle item (1),
      but see item 1's shipped note: daily mode reused the game state machine wholesale
      and did not force it either.
16. `[x]` **Wordlist-language flag indicator** (requested 2026-08-30, deferred by the
    requester). Show a small flag / language marker on the play screen **only when the
    wordlist being played differs from the display language** — e.g. Hungarian UI but the
    English wordlist selected → a small 🇬🇧 / "EN" marker near the board; nothing shown
    when the two match. Now that the wordlist selector lives behind the ⚙️ settings drawer
    (item 15), a UI-language / board-language mismatch is no longer visible at a glance, so
    this is a cheap clarity fix.
    - Both axes are already separate and already on the client: `i18n.language` (UI
      language, Batch 6.2 `players.preferred_language`) vs. the board's wordlist code
      (`gameWordlist` / `selectedWordlist` state, Batch 6.1 — already used for
      `localeCompare` collation per the PR #37 follow-up). The render condition is just
      `wordlistCode !== i18n.language`.
    - Same visual treatment as the existing 🗓️ daily badge / 🌱 easy-mode indicator on the
      board. Keep the wordlist-code → marker mapping in one place so Batch 6.3's third
      language is one new row.
    - Purely presentational: no endpoint change, no migration. Needs a localised
      `title` / `aria-label` naming the language (item 4 accessibility standard).
    - **Resolved with the requester 2026-08-30: a styled two-letter pill** ("HU" / "EN"),
      not an emoji flag — regional-indicator flag emoji fall back to letter pairs on
      Windows Chrome, and "which English flag" has no clean answer.
    **Shipped 2026-08-30 (PR #63).** A neutral pill centred above the scrambled letters,
    rendered only when `gameWordlist !== i18n.language` (both already client-side —
    Batch 6.1 / 6.2). New `wordlistPill` i18n block (`title` + a `lang.{hu,en}` exonym
    map, one row per future wordlist for Batch 6.3); `title` + `aria-label` both say e.g.
    "Board language: English". Presentational only — no endpoint, no migration. Verified:
    lint / typecheck / unit / build / E2E green, plus a headless check of both states
    (hu/hu → no pill; hu-UI + en-board → "EN" pill with the localised label).
17. `[x]` **Config change shouldn't auto-start the next game — require an explicit start**
    (requested 2026-08-30, deferred by the requester). Was: confirming a game-restarting
    selector change (word length / wordlist / easy mode — routed through
    `ConfirmationModal` since item 15) *immediately* started a fresh game with the
    server-owned countdown already running. Now: a config change (and first page load)
    leaves the player on an **empty board** that stays inert until they start a game.
    **Decisions (resolved with the requester 2026-08-30):**
    - **Empty board, not blurred letters.** Pre-game shows an empty placeholder board (the
      real letters aren't known until `game/start`) with a subtle "breathing" attention cue
      toward the start button. No countdown shown or running.
    - **Start = the existing "Új játék" button** — no new "Start" control. A config change
      just updates the selected value and drops to the pre-game board; "Új játék" (already
      the fresh-game action) is what calls `game/start`.
    - **The gate applies on first page load too** — the app opens on the pre-game board
      rather than auto-starting.
    - **Approach (a): defer the `game/start` call until start is pressed.** Chosen over
      (b) a nullable-`ends_at` migration (correct but expensive — touches every server-side
      timer path: `effectiveStatus` / `finalizeExpiredGame` / `guess`) and (c)
      blur-the-real-letters-while-the-clock-ticks (silent time loss). If the empty-board
      interim proves unsatisfying, (b) is the documented next step.
    - **Server-timer note (verified 2026-08-30):** `games.started_at` is `not null default
      now()` and `game/start` stamps `ends_at = now() + duration` at insert (`lib/game.ts`),
      so the clock genuinely can't be paused client-side — hence (a) defers the call itself.
    - Pre-game, the guess input / submit / scramble / give-up / hint controls and the
      timer block are all gated off (no active game to act on); the E2E smoke test
      (`frontend/e2e/game.spec.ts`, which assumes "auto-starts on load") clicks the start
      button before reading the board.
    **Shipped 2026-08-30 (PR #64).** New `preGame` state in `App.jsx` (starts `true`).
    `startNewGame` clears it; a new `enterPreGame()` (the reset half of `startNewGame`,
    no `/start` call) sets it — the three config-change handlers now call that instead of
    `startNewGame`, and the mount effect no longer auto-starts (just `setIsLoading(false)`
    once prefs are loaded). Pre-game the board renders `selectedLength` dashed placeholder
    `<div>`s (not buttons), a "press Új játék" hint, and a single `animate-breathe` start
    button that *is* `handleNewGameClick`; the timer block, progress line, guess input,
    submit / scramble / give-up / hint and the item-16 pill are all gated on `!preGame`.
    New `breathe` keyframe in `tailwind.config.js` — **box-shadow glow only, no
    `transform: scale`**, because a scaling interactive element fails Playwright's
    "element is stable" actionability check (and wobbles under the cursor). `preGame.hint`
    i18n key (hu/en). Verified: lint / typecheck / unit / build / E2E green; headless
    check confirmed **zero `game/start` calls on first load or on a config change** (only
    on the "Új játék" click), the placeholder count tracking `selectedLength` (7 → 6 → 9),
    and no timer pre-game. The mount-spinner sub-text ("Játék indítása…") is left as-is —
    it still fits the mid-session "Új játék" path and is a sub-second flash on load.
- **Frontend refactor** (not separately numbered — explicitly not a standalone task) —
  `App.jsx` is a ~1200-line single component; split into `components/` (Board, GuessInput,
  Timer, Scoreboard, Modal…) and a `useGame` hook *as part of* whichever numbered item
  substantially touches `App.jsx` first — never standalone (those go badly with AI
  implementers; always pair refactors with a feature that exercises them).
  **Status after Batch 10:** item 7 (dark mode) did the trivial-component slice, item 15
  extracted the three settings panels, item 1 (daily puzzle) added only a `daily` flag to
  `startNewGame`. **No Batch 10 item remains as a carrier.** The next item anywhere in the
  plan that reshapes game state (a plausible one: multiplayer, 7.2 — it rebuilds scoring
  and adds an opponent sidebar) should absorb the `useGame` + Board/GuessInput/Timer/
  Scoreboard extraction; until then `App.jsx` stays monolithic by explicit decision.
  **Update 2026-08-30:** new backlog item 17 (explicit Start gate) reshapes the
  game-start path and timer lifecycle and is the nearest plausible carrier for a scoped
  `useGame` + Timer + Board slice — *contingent on item 17's (a)/(b)/(c) decision*: under
  option (a) it barely touches game state and isn't much of a carrier.
  **Caveat on that decision:** the file was ~640 lines when the "never standalone" rule
  was written and is ~1200 now, with daily state added as a fifth concern (game / timer /
  hints / panels / daily). 7.2 is Batch 7 — the largest feature in the plan — so "wait for
  a carrier" is a long hold. If `App.jsx` keeps growing before then, treat the pairing
  rule as due for review rather than a hard block: a deliberately-scoped extraction paired
  with a *smaller* App.jsx-touching item (or even a carefully-reviewed standalone slice)
  may become the lesser risk.
  **Partial extraction shipped 2026-09-13, as exactly that carefully-reviewed standalone
  slice** (confirmed with the project owner given the long wait above): `Board`,
  `GuessInput`, `Timer`, and `Scoreboard` moved into `components/` as pure presentational
  components — props in, JSX out, each still calling its own `useTranslation()` per this
  codebase's existing extraction convention (see `StatsPanel.jsx`). **`useGame` is
  deliberately NOT extracted** — every state variable, `useCallback`, and `useEffect`
  stays in `App.jsx` exactly as before; only four leaf render blocks moved out. This was
  a scoped choice, not a partial attempt at the full goal: `handleSubmit` alone closes
  over 6+ pieces of state plus 4 setters, and this file's own history already shows two
  real bugs from exactly this kind of dependency-array re-derivation (the `i18n`
  wrapper-identity bug at the mount effect, `ConfirmationModal`'s `onClose`-in-deps bug)
  — moving that logic into a new hook boundary is where a silent regression would hide,
  and nothing in this repo's test coverage (one E2E smoke test, no hint/give-up/daily
  coverage) would catch it. `useGame` + full state extraction is still 7.2's to carry.
  App.jsx: ~1451 → ~1341 lines. Verified: lint/build clean, E2E smoke test green
  (exercises Board + GuessInput + Scoreboard via the real find-a-word flow), plus a
  headless click-through on the PR's own preview for what E2E doesn't cover (pre-game
  placeholder count tracking `selectedLength`, timer counting down, hint toast, give-up
  reveal, zero `game/start` calls on a language switch — the item-15 regression class).
  **Merged 2026-09-15 as PR #69** after that click-through was actually run against the
  preview (5/6 script checks; the 6th was a regex in the ad-hoc script expecting "point"
  where the copy says "pts", not a product issue) and re-verified on production post-merge.
  **`useGame` + the remaining state extraction is now 7.2.1's first work order** — see
  Batch 7.2 for why room mode needs that seam before any room code lands.
  **DONE — shipped as 7.2.1, PR #73, 2026-09-16.** `App.jsx` no longer owns any game-state
  `useState`; `frontend/src/components/useGame.js` is the seam 7.2.6's room start builds
  on. The "Frontend refactor" bullet is fully closed — no carrier still owed.
- **Privacy page + data deletion endpoint** (not separately numbered — sequenced by a hard
  constraint, not priority) — **shipped 2026-09-01 (PR #66)**, ahead of Batch 8 rather
  than at the deadline (it was the clean pick for a `/next-batch` slot).
  - **`DELETE /api/v1/me`** (`lib/account.ts`) — identity from the same signed `bv_anon`
    cookie every other `/me` route uses. Deliberately a thin wrapper over one
    `DELETE FROM players`: the existing FK actions do the fan-out —
    `word_stats` / `word_reports` / `word_suggestions` / `daily_results` /
    `player_achievements` are `ON DELETE CASCADE`; `games.player_id` (and
    `admin_audit_log.admin_id`) are `ON DELETE SET NULL`, so games stay as anonymous
    history; `game_guesses` / `game_hints` hang off `games(id)` and are untouched. **No
    migration** — every one of those clauses already existed. Response clears the cookie
    (`Max-Age=0`), and a no-identity call is a 200 no-op that still clears it.
  - **`/privacy`** — a static page (`frontend/src/components/PrivacyPage.jsx`), routed by
    the same `window.location.pathname` check in `main.jsx` as `/admin` (no router lib;
    `vercel.json`'s existing SPA catch-all rewrite already serves it). Factual copy on
    what's stored / not stored / where / retention, plus the "Delete my data" control
    (confirm → `DELETE /api/v1/me` → "start fresh" link). `privacy.*` i18n block, hu/en.
    Linked from `<SettingsPanel>`'s footer.
  - Contract tests: no-identity no-op + a full mint→give-up→`DELETE`→stats/achievements-
    read-empty round-trip (self-cleaning, so safe against any deployment).

---

## Batch 11 — Review backlog (whole-codebase design/review pass, 2026-09-15)

*Findings from a full read of `lib/`, `api/`, `migrations/`, `frontend/src/`, the tests, CI
and the docs. Sized for a Sonnet-class implementer; each is independent unless noted.
Items marked `[x]` were fixed in the same PR as this section (trivial, behaviour-preserving
or an outright bug). Nothing here blocks Batch 7.*

**Fixed in the review PR**
- `[x]` **11.1 Error-screen retry could never recover.** `App.jsx`'s error screen passed
  the click event into `startNewGame(length, …)`, so the retry hit
  `game/start?target_length=[object Object]` → 422 → the same error screen. Now calls
  `startNewGame(selectedLength, selectedWordlist, selectedEasyMode)`.
- `[x]` **11.2 The guess rate-limit 429 still returned hardcoded Hungarian prose** ("Túl sok
  tipp…") despite 6.2's result-code convention; now `detail: "rate_limited"`. The frontend
  already keyed its copy off the status code, so no client change.
- `[x]` **11.3 Dead export** `handler()` in `lib/http.ts` (nothing imported it since the
  dispatcher consolidation) removed.
- `[x]` **11.4 Docs drift** in `README.md` (`api/` described as "one handler per endpoint,
  10 functions" — it has been one dispatcher since Batch 4.2; "Neon also provides the auth
  in Batch 2" — identity is the signed cookie; Node 18+ — Vite 7 needs ≥ 20.19; word counts
  predating the 2026-07-30 purge; no mention of the E2E job) and `.env.example`
  (`POSTGRES_URL` "injected by the Neon integration" — the integration is linked but
  injects `DATABASE_URL`, not `POSTGRES_URL`; see the 2026-10-26 update under ROADMAP 5.2's correction).

**Correctness / consistency (small, do any time)**
- `[x]` *(12.5, PR #80)* **11.5 Admin-editable knobs are still hardcoded in the client.** `HINT_COST = 10`
  and `MIN_GUESS_LENGTH = 3` in `App.jsx` mirror `config` *defaults*; an admin change to
  `hint_cost` / `min_word_length` (Batch 5.2 item 2) leaves the hint button label and the
  client-side "too short" pre-check wrong. Fix: echo `hint_cost` and `min_word_length` in
  `game/start` (and `daily/start`) responses next to `ui`, store them in game state (7.2.1's
  `useGame` is the natural home), and drop the two constants. While there, branch
  `handleSubmit` on `response.result` (`too_short` / `cannot_form` / `not_in_dictionary`)
  instead of the `valid`/`can_form` booleans — today a server `too_short` reads as "not in
  the dictionary".
- `[x]` *(12.5, PR #80)* **11.6 Give-up uses `window.confirm`.** Every other destructive action goes through
  `<ConfirmationModal>` (Batch 10 item 4 gave it dialog semantics); give-up should too.
  One-line change once `pendingConfirm` is reachable from `handleGiveUp`.
- `[x]` *(12.5, PR #80)* **11.7 "Névtelen játékos" is server-side and Hungarian-only** (`lib/scores.ts`,
  `lib/daily.ts`): an English UI shows a Hungarian placeholder on the leaderboards. Return
  `display_name: null` and let the client render `t('highScores.anonymous')` (add the key,
  hu + en). Contract tests that assert the string need the same update.
- `[x]` *(PR #89. As built: `authorizeAdmin()` returns `{ adminId }` or null; a bare id-or-null would have locked token admins out. The Magic Link path is unit-tested only.)* **11.8 Audit log never records *who*.** `admin_audit_log.admin_id` stays null even
  for a Magic-Link session, which *does* carry a player id (`lib/admin.ts`
  `hasValidAdminSession` resolves the linked row). Have `isAdminAuthorized` return the
  admin's player id (or null for the shared token) and thread it into `logAdminAction`.
- `[x]` *(12.5, PR #80 — field removed)* **11.9 `getState` echoes `guess_count: found_count`.** Mislabelled and unused by the
  frontend (it never calls `GET /game/{id}`); remove the field, or make it a real count of
  `game_guesses`. Pure cleanup.
- `[x]` *(PR #104, migration 0024. EXPLAIN ANALYZE on a production-copy Neon branch instead of production (owner-approved 2026-10-15): the planner seq-scanned the **whole** `game_guesses` table (890 rows, 0.12 ms), not one player's history, because the time filter is the selective one. After `game_guesses_correct_recent_idx (created_at) where correct`, the default planner uses an index scan.)* **11.10 Rate-limit query shape.** `guess()`'s anti-cheat count joins every game the
  player ever played and then filters `created_at >= now() - 1s`; correct, but it is a
  per-player scan that grows with history. A partial index `game_guesses (created_at)
  where correct` keeps it O(recent). Check with `EXPLAIN ANALYZE` on production first
  (the 2026-07-30 `pickPersonalizedWord` note shows the routine).
- `[x]` *(PR #88: left in place, with a comment in `lib/admin-dashboard.ts`)* **11.11 `games.status = 'abandoned'` is a dead enum value** — nothing writes it (the
  sweeper 0.2 mentioned was never needed once expiry became lazy). Either drop it from
  the check constraint in the next schema migration that touches `games`, or leave it with
  a comment; don't build a sweeper.

**Tech stack / ops (checked 2026-09-15)**
- `[x]` *(12.4, PR #79 — pinned **24.x**, see 12.4)* **11.12 Node 20 reached end-of-life on 2026-04-30; CI still pins it** (`ci.yml`,
  three jobs) and the repo has no `engines` field, so Vercel's function runtime is
  whatever the dashboard default is (unverified this session — check Settings → Node.js
  version). Move CI to Node 22 (LTS to 2027-04), add `"engines": {"node": "22.x"}` to the
  root `package.json`, regenerate both lockfiles with the matching npm (see the
  npm-10-vs-11 lockfile gotcha in memory / PR #68). **Confirm-first:** this edits the CI
  pipeline and the runtime; do it as its own PR, nothing else in it.
- `[x]` *(deleted 2026-10-01, owner-approved)* **11.13 `HF_TOKEN` is still a repository secret** from the Hugging Face sync retired
  in Batch 1.3 (`gh secret list`). Delete it — owner action, nothing in the repo reads it.
- `[x]` *(stale — Batch 10 item 9 records both DSNs set on 2026-08-29)* **11.14 Sentry DSNs (Batch 10 item 9) — unverified whether they were ever set** on
  Vercel (the CLI wasn't available in the review session). If not, either set them (free
  tier) or accept "structured logs only" and say so in `.env.example`.
- `[ ]` **11.15 `@neondatabase/auth` is still a beta line** (`^0.5.0-beta`). Keep the
  `ADMIN_TOKEN` fallback until the SDK is GA; re-run `npm audit` on every bump (this repo
  already held a release once for a CVE in exactly this package).
- `[ ]` **11.16 Stack is otherwise current and fit:** React 19 / Vite 7 / Tailwind 3
  (Tailwind 4 exists; migrating buys nothing here — don't), postgres.js 3 with
  `prepare:false` against Neon's pooler, vitest 3, Playwright 1.62, Sentry 10. Backups:
  the monthly `pg_dump` workflow has run green on 2026-08-01 and 2026-09-01. Not a task —
  recorded so the next review doesn't re-derive it.
- `[x]` *(PR #88. Side effect: the untracked `frontend/.gitignore` is now committed.)* **11.17 `.gitignore` tidy-up:** it lists `.gitignore` and `.git/` (no-ops), and
  ignores `lib/` (a Python-era rule) then re-includes it — a new `lib64/`-style
  directory would silently vanish. Replace the Python block with the two rules this repo
  actually needs (`venv/`, `word-game-env/`, `__pycache__/`). Also the `backend/`, `dist/`,
  `venv/`, `word-game-env/` directories in the working tree are untracked leftovers, not
  repo content — safe to delete locally, nothing to commit.

**Test coverage gaps (to close alongside the features that touch them)**
- `[ ]` **11.18** No frontend unit tests at all; the contract suite (82 tests) is the real
  safety net. **7.2.1's E2E extension is done** (`e2e/game.spec.ts` now covers hint,
  give-up, and a mid-game language switch, up from one scenario — see 7.2.1); a
  two-browser-context test still arrives with 7.2.6. Don't add a frontend unit-test
  framework just to have one — the pure helpers in `api/client.ts` (`canFormWord`,
  `calculateScore`) duplicate `lib/words.ts`, which is already unit-tested.
- `[x]` *(PR #103. As built: a contract-suite check, not a tsc one, because handlers return `Reply.body: unknown`. `tests/client-shape.ts` reads client.ts with the TypeScript compiler API, and the suite's `call()` checks every 2xx response of a mapped route for the interface's required fields. Mutation-checked on live responses. It fires when the suite runs against a deployment; see D-14b.)* **11.19** `client.ts` interfaces vs. real responses are still unchecked by `tsc`
  (the only caller is `.jsx`) — the PR #37 lesson stands. Any item above that changes a
  response shape must update `client.ts` by hand.

**Ideas (unsized, not scheduled — the owner picks)**
- `[x]` *(PR #90. As built: date · length · found/total · score · 🎯 if the target was found · streak · link. The API gained `your_result.found_count`.)* **11.20 Shareable daily result** — a Wordle-style "🗓️ 2026-09-15 · 7/41 words · 🔥 5"
  text/emoji card behind a Share button on the daily panel (Web Share API with clipboard
  fallback). Word-agnostic by construction, so it respects the no-word-history rule, and
  it is the retention loop the daily was built for.
- `[x]` *(built 2026-10-29, migration 0026; frequency import is an owner-run step)* **11.21 Corpus-frequency difficulty signal** (already noted in `lib/word-stats.ts`): the
  live-play `MIN_ATTEMPTS_FOR_DIFFICULTY` gate is structurally unreachable at this traffic,
  so easy mode and "hardest words" are inert. A word-frequency list (hu: e.g. the
  Hungarian Webcorpus frequency data; en: the `word-list` source has none — use a public
  unigram frequency list) imported into a `words.frequency_rank` column would make both
  features real at zero traffic. Licence check first, like `data/README.md` does.
  *Licence check done 2026-10-15:* `wordfreq` (pypi; code Apache-2.0, **data CC BY-SA 4.0**,
  Hungarian "small" list only; last release 3.1.1, Nov 2023) is the practical source.
  hermitdave/FrequencyWords is also CC BY-SA 4.0 (OpenSubtitles). The Hungarian Webcorpus
  record on meta-share says CC BY, but no working download was found. A rank file derived from
  wordfreq would be CC BY-SA, which is fine in this MIT repo as a separately-licensed data file
  with attribution in `data/README.md`. **Bigger gap:** `magyar-szavak.txt` itself still has
  unknown provenance. **Owner decided 2026-10-29:** the `wordfreq` CC BY-SA licence is
  accepted (11.21 is unblocked: import a rank file + attribution in `data/README.md`), and the
  Magyar Ispell check is agreed in principle; details (source, what to do with mismatches)
  are to be discussed in a later batch (see 16.9).
- `[x]` *(host hand-off built 2026-10-29; **multi-round rooms NOT built**, rematch covers play-again)* **11.22 Host hand-off and multi-round rooms** — the two v1 simplifications in
  `docs/multiplayer.md` most likely to be asked for after the first real session.
  *Deferred 2026-10-15 (owner): wait for the owner's first real two-browser room session.* That session is now under way: see Batch 15, which overlaps (leave / left alone / D4).
  **Decided 2026-10-29 (owner, all three recommendations):** a leaving lobby host hands the room to the
  longest-waiting member (supersedes D4); any member may start a rematch; the host also gets Leave
  game mid-round; hand-off only on an explicit leave, no silence timeout. As built: docs/multiplayer.md §9.
- *(Owner 2026-10-01: skip for now, too close to the no-per-word-history rule.)* **11.23 "Did you know" highlight** from `longest_word_found` (kept in `/me/stats` for
  exactly this) — one line on the stats panel, rotating, never a list.

---

## Batch 12 — Launch readiness (wider test audience, planned 2026-09-30)

*Goal: make the app safe and understandable for a test with tens to low hundreds of
invited players (shared link, not a public post), then ship multiplayer (7.2.3–7.2.7) as
one unit on top. Owner decisions 2026-09-30: rooms are in scope for the test; stay on
`betuveto.vercel.app` (the anon cookie is domain-bound, so a later domain move would
strand testers' progress — decide before any public launch); rule **D9** below; Node 22
and backup encryption approved as their own PRs; feedback by pre-filled email.*

- `[x]` **12.1 Encrypted weekly backup.** The repo is public and a public repo's workflow
  artifacts are downloadable by any signed-in GitHub user — the monthly `pg_dump` artifact
  was uploaded unencrypted. Now weekly, encrypted with `gpg` to
  `.github/backup-public-key.asc` (public-key encryption: the runner needs no secret; the
  private key is held by the owner only). Restore steps in README. Privacy-page retention
  copy updated. **Owner step:** delete the pre-2026-09-30 plaintext artifacts.
- `[x]` *(PR #77)* **12.2 Word-report abuse limits.** Identity is a free anonymous cookie, so "2
  distinct players" can be one person with two browsers. Reports count toward
  auto-inactivation only from established players; per-player daily report cap;
  threshold admin-editable. **As built:** a trusted reporter = ≥3 finished games with ≥1
  found word; threshold 2 → 3; 20 reports/player/rolling 24 h (429). All three knobs are
  admin config (0 disables each), and no migration was needed.
- `[x]` *(PR #78)* **12.3 Security headers, error boundary, link-preview meta.** nosniff,
  Referrer-Policy, frame-ancestors/X-Frame-Options and Permissions-Policy in `vercel.json`.
  No script-src CSP yet: the inline theme script, Sentry and the admin auth SDK would need
  allow-listing first. The top-level `ErrorBoundary` reports to Sentry. OG/Twitter tags
  point at the production domain.
- `[x]` *(PR #79)* **12.4 Node runtime (= 11.12).** Planned as Node 22. The PR's first
  Vercel build logged "Node.js version changed from 24.x to 22.x": production was already
  running Node 24 (the dashboard default), so 22 would have been a downgrade. Now pinned to
  **24.x** (`engines`, Active LTS to 2028-04), and CI runs 24 too. **Owner approved Node 24
  on 2026-10-01.**
- `[x]` *(PR #80)* **12.5 Tester polish:** 11.5, 11.6, 11.7 (+11.9), a how-to-play dialog
  (header button, never auto-opened), and a feedback mailto link driven by
  `VITE_FEEDBACK_EMAIL` at build time. **Owner step:** set that variable on Vercel
  Production and redeploy; the link stays hidden until then.
- `[x]` *(PR #81, migration 0021)* **12.6 Identity-mint throttle.** At most
  `identity_mints_per_ip_per_hour` (default 30, admin config) fresh identities per client
  address per hour. Only an HMAC of the IP is stored, purged after 24 h (disclosed on the
  privacy page). Fails open without the table. The contract suite mints many identities from
  one IP, so disable the cap on the target DB before a full run (README).
- `[x]` *(PR #92, migration 0023)* **12.7 In-app feedback instead of the mailto link.** 12.5's link needed `VITE_FEEDBACK_EMAIL`, but any `VITE_*` value is baked into the public bundle, so the address would have been published to every visitor and to scrapers. The owner chose (2026-10-02) not to publish one. Now: a short form in the help dialog → `POST /api/v1/feedback` (mints an identity through the 12.6 throttle like game/start; 1–2000 chars; 5 per player per rolling 24 h) → a **Feedback** tab on the admin dashboard (open/all, mark as done, audit-logged). Stored with page URL, user agent and UI language; no IP. Cascades on account deletion; the privacy page says so. The settings-footer mailto link is removed and `VITE_FEEDBACK_EMAIL` retired. The route answers 503 until 0023 runs, but run the migration **before** merging.
- **Shipped 2026-10-02.** Production migrations 0021/0022 ran first. Then #76–#91 were merged in order with merge commits; main's tree equals the tested #91 tip. Live checks: security headers present, the bundle has the help dialog and Share button, and the CI E2E passes against production. Still to check by hand: a two-browser room round, Share after a real daily, one Magic Link admin change recording `admin_id`, and the first weekly `.gpg` backup artifact.
  **Stacked-chain lesson:** don't use `gh pr merge --delete-branch` on a stack in this repo. With "automatically delete head branches" off, deleting a PR's base branch makes GitHub *close* the PR stacked on it (it happened to #77, which was reopened). Instead, retarget each PR with `gh pr edit N --base main`, merge, and delete branches only after the whole chain has landed.
- **Merge order / owner steps (historical):** the PRs are stacked #76 ← #77 ← … ← #86 ← #87 (docs) ← #88 ← #89 ← #90 ← #91 (Wave C, 2026-10-01: 11.17, 11.8, 11.20, docs). Wave C adds no migrations.
  **Previews for #84 onward run on the production DB** (their per-branch Neon DBs were never created). Wave C was verified in-process against a preview-branch DB instead. Fix the project-wide Preview `DATABASE_URL` before anyone tests on a preview.
  **Use merge commits, not squash.** A local dry run showed squash-merging the chain
  conflicts from #80 onward, because later PRs edit lines earlier ones introduced. Merge
  commits applied cleanly all the way, with a final tree identical to the top branch (so
  did "#76 squashed first, the rest merge commits"). **Production migrations first**: 0021
  is a new table and 0022 two nullable columns, so the current code ignores both. Running
  `db:migrate` from the top branch *before* merging removes any window where the room
  routes select columns that don't exist yet.
- **D9 (owner, 2026-09-30) — no early reveal in rooms.** A room member's `give_up` and
  `game/{id}/possible_words` withhold the word list until the *room* is finished (both
  modes); the reveal arrives through the room snapshot. Otherwise a member could give up,
  read every answer and feed it to a teammate or a second identity. Implemented in 7.2.4.

---

## Batch 13 — Owner test-pass findings (2026-10-03)

*From the owner's hands-on pass on production after Batch 12 + rooms went live. Bugs first:
13.1 blocks rooms, display names and feedback for every player.*

**Bugs**
- `[x]` *(PR #93. As built: game keys are ignored for Ctrl/Cmd shortcuts, other text fields and anything inside an open dialog. Enter/Space press a focused button except in the play area (`[data-game-keys]`: board, guess box, Keverés/hint/give-up), where they still drive the guess. Two E2Es: typing into the feedback and room-name fields, and Keverés+Enter at phone width, which was mutation-checked.)* **13.1 Keystrokes in any text field are swallowed by the game (blocks rooms, display
  name, feedback).** Root cause (found 2026-10-03): `useGame.js`'s global `keydown`
  handler only exempts `#guess-input`. Every alphabet letter typed into any other input or
  textarea becomes a guess letter, and `preventDefault()` stops it reaching the field.
  Backspace/Enter are hijacked everywhere too. Symptoms: the room name and the settings
  display name can't be typed; the feedback box stays empty, so its Send button looks
  permanently "disabled". The code comment even says "unless a real input already has
  focus", but the check doesn't do that.
  Fix: return early when `e.target` is an `INPUT`/`TEXTAREA`/`SELECT`/contentEditable
  (other than the guess input), and ideally whenever a modal/dialog is open.
  **Test lesson:** 12.7's click-through used Playwright `fill()`, which sets the value
  without key events, so it couldn't catch this. New E2E for text fields must type with
  `pressSequentially()`/`keyboard.type()`. Add a regression E2E that types a room name and
  a feedback message key by key.
- `[x]` *(PR #94. Root cause: since Batch 10 item 17 the app opens without game/start, the only source of `uiConfig`. `words/lengths` now also returns `ui` with the forced values, applied on mount.)* **13.2 Admin "hide word length" didn't take effect.** The owner set
  `show_length_selector` off; the selector/length still behaved as visible. To check:
  the 30 s config cache (lib/config.ts) vs. a real bug. The server forces
  `ui.default_length` in game/start and daily/start, while the client reads `uiConfig` only
  from a game-start response (App.jsx:344, SettingsPanel.jsx:119), so the settings panel
  may show a stale value until the next game start. Also check rooms
  (`lib/rooms.ts` echoes it, but does createRoom force the length?).
- `[x]` *(PR #95. **Owner decision 2026-10-03: confirm-always**, not next-game: any running game now asks, even with 0 words found; the old check needed ≥1 find. Room create/join and the daily ask too.)* **13.3 Changing dictionary or word length mid-game still stops the running game.**
  Batch 10 item 17 was meant to fix this (an explicit start). Either a regression or
  incomplete. Wanted: a confirmation dialog ("this ends the current game"), or, if that's
  complicated, apply the setting **at the next game** only. Recommended default: the
  setting applies at the next game, with a one-line note under the selector. Simplest, and
  never destroys a game.

**Features**
- `[x]` *(PR #96)* **13.4 Feedback link in Settings too**, not only in the help dialog (12.7 removed the
  settings-footer mailto; add a "Visszajelzés küldése" entry that opens the same form).
  Depends on 13.1.
- `[x]` *(PR #97. `POST /admin/words/bulk`; inactivate/reactivate apply to all selected words, since an inactive live target stays guessable; delete skips live targets: running games' and, since a review follow-up, today's daily puzzle's, a gap the single delete had too. One audit row per changed word. The review queue keeps per-report actions (D-13b: decided no).)* **13.5 Admin word review: multi-select + bulk actions.** Checkboxes on the admin
  words list (and the review queue), select all / none, and one action for all selected
  (inactivate, reactivate, delete where allowed). It must respect the existing rule that a
  live game's target is never yanked. One audit-log row per word, or one row with the id
  list.
- `[x]` *(PR #98. Read-only `GET /admin/words/suspicious`, ≤200 rows + per-reason totals; heuristics in `lib/suspicious-words.ts`; thresholds per D-13a.)* **13.6 "Select suspicious" heuristics** in the same admin view, pre-ticking clearly
  wrong words for review (never auto-applying). Traits requested by the owner: vowels only
  (csak magánhangzó), consonants only (csak mássalhangzó), too short, non-Hungarian
  characters (Q/W/X/Y or anything outside the hu alphabet), 3+ vowels in a row, 4+
  consonants in a row. **Design note:** count Hungarian digraphs/trigraphs (cs, dz, dzs, gy,
  ly, ny, sz, ty, zs) as ONE consonant, or real words like "legszebb" or "ország" will be
  flagged. Make the thresholds parameters. Pairs naturally with the Magyar Ispell
  hardening run (memory: wordlist hardening). The heuristics catch the obvious ones and
  hunspell the rest.

**Content (backlog)**
- `[x]` *(PR #99, on Opus. Also two factual privacy fixes, hu + en: account deletion removes feedback, and feedback can come from Settings.)* **13.7 Hungarian language-quality review** of the how-to-play text and the privacy
  page (hu locale). **Always run this on Opus** (owner instruction): a native-quality
  editorial pass, not a literal translation check.

**Merged and live 2026-10-15** (owner, merge commits; main's tree identical to #101's).
Live checks: `words/lengths` returns `ui`, `/admin/words/suspicious` answers 401, and
the production bundle has `data-game-keys`.

**Built 2026-10-03 (one long session), as stacked PRs #93 ← … ← #101:** 13.1–13.7, plus
#100, an `npm audit fix` without `--force` (dev tooling only; root 22 → 13 advisories,
frontend 19 → 5; production dependencies at 0 before and after). #93 was flagged for an
early merge on its own. All of it was verified on #98's preview (a branch DB that is a copy
of production, so it had the real hidden-length config): the full contract suite (98/99; the one failure was a test bug, fixed in #97 and re-run green)
and a headless click-through.

- **D-13a (decided 2026-10-06, owner):** 13.6 thresholds raised to the recommendation,
  4+ vowels / 5+ consonants. The first spec (3+ / 4+) flagged 1,492 of the 152k hu words:
  foreign letter 912 (mostly real loanwords like TAXI and EXPOZÍCIÓ), 3+ vowels 379 (mostly
  compounds), 4+ consonants 257 (loanwords like ABSZTRAKT), consonants only 11
  (abbreviations). The new defaults leave ~26 run hits, nearly all Latin taxonomy. Still
  adjustable per scan.
- **D-13b (decided 2026-10-06, owner): no** bulk resolve in the review queue. The Words
  tab with the suspicious scan covers the need.
- **Also decided 2026-10-06:** the privacy page says plainly (in three places) that deleting
  your data deletes your feedback. Easy mode stays hidden (`ui.show_easy_mode = false`)
  until the difficulty signal is real (11.21).
- **Neon branch slots ran out again** during this session: #100/#101's previews got no
  branch DB (they fail closed, so no production fallback). Prune the per-PR Neon branches
  once the stack is merged, or enable the integration's auto-delete.
- **Gotcha recorded:** `words.id` is a bigint, which postgres.js returns as a *string*. The
  bulk endpoint accepts numeric strings; any new code comparing ids must `Number()` them.

**Verified by the owner on production 2026-10-03:** daily → Share works; a Magic Link admin
change was made (`admin_audit_log.admin_id` still to be confirmed, since Claude is blocked
from production reads; see the owner action items).

---

## Batch 14 — Wider-audience tail (2026-10-15)

*A /long-batch with no stated goal. The owner took the default goal: tidy the tail before the
first real room session. Independent PRs off main, not a stack: #102, #103, #104, plus this
docs PR. 11.10 and 11.19 are recorded in Batch 11.*

- `[x]` *(PR #102)* **14.1 Display-name blocklist** (the UGC gap from the store-readiness
  analysis). Display names are the only player-written text other players see. PATCH
  /me/preferences, room create and room join answer `422 {detail: "name_not_allowed"}`,
  shown as localised copy. The admin rename tool is exempt, so it can fix false positives.
  Lists: LDNOOBW hu + en (CC BY 4.0, vendored at a pinned commit, attribution in
  `data/README.md`). Match rule in `lib/name-filter.ts`, chosen by measuring against our
  own wordlists:
  - substring matching hit 269 hu + 735 en real words, so it was rejected;
  - 5+-letter entries match as word prefixes, which catches Hungarian endings, unless they
    begin a real dictionary word (then exact only);
  - short entries match whole words only;
  - leetspeak is folded and spaced-out spellings are collapsed.
  **Known limitation:** short roots with endings ("faszom") pass, because their prefixes
  collide with real words. A scan of the production players (read-only, on a branch copy)
  blocked 0 of the 5 existing named players.
- `[x]` **14.2 Custom domain `betuveto.tmsso.com`** (2026-10-24). Attached to the Vercel project
  with a DNS-only CNAME at Cloudflare (a proxied record would block Vercel's certificate
  issuance). `betuveto.vercel.app` keeps serving the same app and database, so nothing is
  redirected: the anon cookie is host-bound, and a redirect would strand testers' progress.
  Code: the `og:url`/`og:image` tags use the new domain, and the production guards in
  `tests/contract.test.ts` and `frontend/e2e/rooms.spec.ts` now cover **both** hosts.
  **Owner step:** add `https://betuveto.tmsso.com` as a trusted domain in the Neon Auth
  console, then check the admin Magic Link login from the new address.
  **Open:** a vercel.app → new-domain redirect needs an identity-transfer step first.
  **D-14b (2026-11-11): the owner chose option C, a plain redirect** (one Vercel domain
  setting: betuveto.vercel.app → betuveto.tmsso.com, set from the CLI/API), **to be validated
  by a reviewer LLM before it is applied.** **Applied 2026-11-11** (after PR #146 moved the E2E
  proxy target to betuveto.tmsso.com): betuveto.vercel.app now answers 308 → betuveto.tmsso.com,
  set via a `vercel api` PATCH on the project domain. The production-guard host lists in the
  tests keep both hosts on purpose. Claude had advised against it for two reasons:
  - **Progress lost:** `bv_anon` is host-bound, so vercel.app players arrive as new players
    unless they linked Google first.
  - **Installed copies break:** the PWA service worker serves pages from cache
    (`navigateFallback`), so the redirect never reaches those page loads. The cached app's API
    calls and its `sw.js` update check are redirected cross-origin and fail, which can leave
    installed copies stuck.

  Claude's alternatives:
  - **A:** leave both hosts serving the app (recommended).
  - **B:** a hand-over PR. vercel.app keeps `/api` and `/sw.js` and passes the player id to
    tmsso.com in a short-lived signed link, then redirects page loads only.

  The reviewer should weigh those two failure modes against the cost of B.
- **D-14a (DECIDED 2026-10-27, owner took the recommendation: relax the cap on previews only; built, `allowIdentityMint` returns early when `VERCEL_ENV=preview`):** contract-suite runs on per-PR previews hit the identity-mint
  throttle (`identity_mints_per_ip_per_hour`, default 30; one full run mints more). Earlier
  sessions set it to 0 on the throwaway branch DB, but the auto-mode classifier now blocks
  that write. Options:
  - a permission rule for host-allow-listed branch-DB config writes;
  - the owner runs a one-liner per branch;
  - relax the throttle when `VERCEL_ENV=preview` (a security-behaviour change).

  Until decided, preview verification runs targeted test subsets inside the hourly window.
- **D-14b (DECIDED 2026-10-27, owner took the recommendation: run it against the PR preview; built as the `contract` CI job. Needs the repo secret `VERCEL_AUTOMATION_BYPASS_SECRET`, skips with a notice without it, and skips PRs that add a migration):** CI's `npm test` has no `API_BASE_URL`, so the contract suite
  (and with it 11.19's shape check) only runs when someone points it at a deployment.
  Option: a read-only CI job against production, or one against the PR's preview once it
  is ready. The suite is already production-safe by design.

---

## Batch 15 — Room test notes (owner, 2026-10-25)

*From the owner's planned dual-player test. Recorded as stated; built in PRs #107 (15.2–15.4, migration 0025) and #108 (15.1). The as-built contract is in docs/multiplayer.md §8. The
D-15 forks were all decided on 2026-10-25 (see below).
Related: 11.22 (host hand-off, deferred until a real room session, which this is) and D4
(host leaving cancels the room) overlap with 15.2 and 15.4; settle them together.*

- `[x]` *(PR #108)* **15.1 Co-op visibility option, set by the host at room creation.** Two variants of
  co-op: **shared** (everyone sees the words already found) or **private** (everyone plays
  their own game without seeing others' words; the room still ends once the union of finds
  covers the board, which is today's behaviour). In *both* variants everyone sees every
  player's points and the number of words left to find. Needs a migration (a
  `rooms.visibility`-style column), so it falls under the migration deploy-ordering rule.
  Shared mode deliberately relaxes docs/multiplayer.md §1 ("never which words until the
  game ends"); that doc and D9 must say so.
- `[x]` *(PR #107)* **15.2 In co-op, non-hosts see "Leave game" instead of the settings button.**
  Cost to settle first: `SettingsPanel` also holds theme, sound, language, stats and the
  leaderboards, so replacing the button takes those away from joiners for the whole room
  (D-15e).
- `[x]` *(PR #107)* **15.3 "Játékszabály" shows the rules that actually apply to each player.**
  `HelpPanel` is static text plus two numbers (min word length, hint cost). It should
  describe the current context: single / daily / co-op shared / co-op private / versus,
  including the shared deadline, the time-bonus split, and what leaving does.
- `[x]` *(PR #107)* **15.4 "Left alone" prompt.** When every other member has left or given up, the
  remaining player gets a dialog: continue as an individual game, or finish. The timer keeps
  running while it is shown; the player gets +5 s for the interruption.
- **15.2 and 15.4 are one feature:** a mid-play "Leave game" is what creates "left alone".
  Define leave once. Cheapest fit to today's model (`leaveRoom` returns 409 while playing):
  **leave = give up + exit**, the leaver's finds still count toward the co-op union.
- **Build constraints found while scoping (not decisions):**
  - **D9 leak.** If the room finished when the others are done, the leavers would get the
    reveal (remaining words, target) while the last player is still playing. The room must
    stay unrevealed until the lone player's game ends, then reveal as usual.
  - **Shared deadline vs. +5 s.** Lazy expiry finalises every member game at `rooms.ends_at`.
    A per-player extension is killed unless expiry respects the per-game deadline (or the
    room deadline moves, safe only when exactly one member is still active). Granting it
    needs an idempotency guard so it can't be repeated.
  - **Presence.** `online` is lobby-only and `done` means the member's game is terminal; there
    is no in-game presence, so "dropped connection = left" would be new infrastructure.
  - **Shared mode and races.** If a found word is claimed once, two simultaneous correct
    guesses need a unique `(room, word)` claim, not today's per-game uniqueness.
- **Decided (owner, 2026-10-25):**
  - **D-15a** Shared (reveal) mode: words already visible score nothing for anyone else; the
    first finder scores, and a repeat is refused ("already found by Anna"). Private
    (no-reveal) mode keeps "a word found by two players counts for both".
  - **D-15b** 15.2 and 15.4 also apply to versus rooms; 15.1 stays co-op only. *(default)*
  - **D-15c** A dropped connection does **not** count as "left"; the player can reconnect and
    resume their game (verify the snapshot-based resume works after a reload, in both
    modes). Only an explicit leave or give-up counts. The room deadline still bounds a
    player who never returns.
  - **D-15d** The +5 s is granted once, when the prompt appears. *(default)*
  - **D-15e** A joiner's settings panel keeps only what cannot stop or change the game:
    theme, sound, UI language (independent of the wordlist, migrations/0010) and feedback.
    It hides the game section (length / wordlist / easy mode), the daily panel and the room
    panel. "Leave game" is its own button. *(Assumption, easy to flip: the read-only stats
    and leaderboards views stay, since they cannot affect the round.)*
  - **D-15f** The continued solo game stays off the single-player leaderboards. *(default)*
  - **D-15g** "Finish game" = give-up, same as the existing button. *(default)*
- **Status:** all D-15 forks answered and built. The owner's feedback-form
  check passed on 2026-10-25.

---

## Batch 16 — Store readiness (Google Play first; owner asked 2026-10-29)

*Turns the gap analysis (dev review 2026-10-02) into work. **Scope decision (D-16a):** Google
Play via a Trusted Web Activity (the existing PWA in a Chrome-backed shell) comes first; Apple is
a later, separate decision (a Capacitor/WKWebView wrapper risks rejection under guideline 4.2
unless it adds native value, has its own cookie jar so players get a new identity, costs
$99/yr, and needs Sign in with Apple once any other login is offered). The custom domain
(`betuveto.tmsso.com`) and the in-app account deletion + privacy page already exist. Items marked
**owner** need the owner's accounts or judgement; the rest are Claude-buildable.*

- `[x]` **16.1 Terms of use page** (`/terms`, hu + en, linked next to the privacy link). Stores
  often expect one; the wording needs the owner's sign-off. Small. **Built 2026-10-29 (PR #116):**
  static route like /privacy, names no person ("the project"/"the operator"), contact = in-app
  feedback. **Wording signed off by the owner 2026-10-29** after a Hungarian subject–verb agreement pass.
- `[x]` **16.2 Player-facing "report this name"** for display names shown on leaderboards and in
  rooms. The profanity filter is in (Batch 13/14 name filter); stores want a report path for
  user-generated content too. Reuse the existing report queue + admin triage. Small–medium.
  **Built 2026-10-29 (PR #117):** a ⚑ next to named entries on the all-time and daily leaderboards
  and in the room lobby → `POST /api/v1/report-name`. Stored as a feedback row
  (`[name report] "<name>" (<place>)`), no migration; the admin resolves it in Feedback and renames
  in Players. Shares feedback's 5/day cap. Verified on the preview with two players.
- `[~]` **16.3 Lighthouse PWA audit** (9.1's pending half), by hand against betuveto.tmsso.com, then
  fix what it flags. Needs a real browser. **2026-10-29:** Lighthouse 12 has no PWA category any
  more; Chromium's own installability check (`Page.getInstallabilityErrors`) on the live site
  reports no errors, a valid manifest and an active service worker. Lighthouse mobile: performance
  92, accessibility 95, best practices 100, SEO 100. Manifest now has an explicit `id: '/'`
  (PR #118). Only finding: white button text on the accent blue is 3.15:1; PR #121 darkened it to
  #2272b8 (5.0:1), approved by the owner and merged 2026-10-29. Dark-mode buttons
  (~2.5:1) need their own token. **2026-11-03 (PR #125, built, awaiting merge):** an axe
  `color-contrast` audit on a preview found three failures: the green guess-submit button
  (2.1:1 light, 1.74:1 dark; Lighthouse missed it because it audited the button while
  disabled) and the dark-mode blue (2.54:1). New fill tokens `game-button`/`game-go` (dark mode
  needs a light accent for links but a dark fill under white labels); an E2E runs axe in both
  themes and asserts the theme it audits. See D-16d.
- `[x]` *(2026-12-05, via PWABuilder instead of Bubblewrap; see below)* **16.4 Bubblewrap project, signed AAB, TWA scope.** Scope `/` with `/admin` excluded.
  Use Play App Signing; the upload key goes in the password manager (the lost backup key is the
  cautionary tale). *(owner: Play developer account, one-time $25.)*
  **Done 2026-12-05 (owner):** personal developer account, public developer name "tmsso".
  App `com.tmsso.betuveto` created (Hungarian default, Game, free). PWABuilder package
  (version 1.0.0.0, code 1, standalone, host betuveto.tmsso.com, start `/`) uploaded to the
  closed testing track with Play App Signing; the upload keystore is in the owner's password
  manager. **Open:** PWABuilder's default scope is `/`, so `/admin` is NOT excluded as planned
  here; harmless (admin needs Magic Link login), but decide whether it matters.
- `[x]` *(PR #156, 2026-11-22)* **16.5 `/.well-known/assetlinks.json`** on the domain (Digital Asset Links), using the
  SHA-256 fingerprint of the Play App Signing key, so it can only be finished after 16.4 has
  produced a Play Console app. Needs a `vercel.json` header/route check so the file is served
  as JSON without a redirect. **Plumbing done 2026-10-29 (PR #118):** the file is served as `[]`
  with `application/json`, 200 and no redirect (checked with curl on the preview); the real
  statement waits for the signing fingerprint. Steps in `docs/play-store.md`.
  **Done (PR #156):** App signing key SHA-256 `2A:6D:…:13:F0` live; Google's Digital Asset
  Links API returns it for the site. Still to confirm on a phone: no URL bar in the installed app.
- `[~]` **16.6 Play Console paperwork** *(owner, Claude drafts text from the privacy page)*:
  **2026-11-10: PR #126 MERGED** — screenshots and feature graphic regenerated with the
  2026-11 design (teal/paper, Baloo title). **2026-11-11 (PR #145):** the Data safety draft now
  declares the email and user IDs of the optional Google sign-in, and "Delete my data" also
  deletes the Neon Auth user, which meets Play's account-deletion rule. Originally
  **2026-11-03 (PR #126):** listing assets ready in `docs/play-store/`:
  5 portrait screenshots per language (1080×1920 JPEG), a 1024×500 feature graphic per language,
  full hu + en descriptions; generator in `frontend/play-assets/` (refuses production; never run
  by CI). Also manifest screenshots and `theme_color` #2272b8. Uploading is the owner's step.
  Data safety form, IARC content rating questionnaire, store listing (hu + en descriptions,
  screenshots, icon). **Drafts in `docs/play-store.md` (2026-10-29),** derived from the schema,
  not only the privacy page. Play requires a public developer email on the listing (Help
  10840893): the owner needs a dedicated address, kept only in Play Console.
  **2026-12-05:** forms filled by the owner and the closed-test release SENT FOR REVIEW. PR #157
  replaced the feature graphic (hu: BETŰVETŐ letter pile + words; it used to read "SZÓJÁTÉKŐ")
  and fixed the Data safety draft (Crash logs + Diagnostics purpose = Analytics, per Google's
  definition). Decisions taken in the form: display name is Collected, not Shared (player-visible
  by user action is exempt); account creation = OAuth only; deletion URL = /privacy; no
  partial-deletion option; Play Games Services skipped (no native code in a TWA). Still to
  do: the English listing translation; check /privacy states the backup retention period
  (Play asks for it on the deletion URL).
- `[ ]` **16.7 Closed test: >= 12 opted-in testers for 14 consecutive days** before production
  access (new personal accounts since 2023-11-13; Play Console Help 14151465, verified
  2026-10-02, re-check at the time). A TWA shares Chrome's cookies, so existing testers keep their
  identity. *(owner: recruit testers.)*
  **Set up 2026-12-05:** testers via Google Group betuveto-testers@googlegroups.com (members can
  post, only managers view; also the feedback address); countries: Hungary's neighbours, UK, US,
  Spain. Waiting for the first review; then recruit, 14 days from the 12th opt-in.
- `[ ]` **16.8 Security hardening before wider reach.** CSP `script-src` (12.3 deferred it: needs
  the inline theme script, Sentry and the Neon Auth SDK allow-listed); rotate the bypass
  secret if not yet confirmed; `@neondatabase/auth` is still beta (11.15); confirm Sentry
  scrubs PII and has no session replay; consider an IP/2FA posture for `/admin`; `npm audit`
  in CI. Done already: rate limits, security headers, encrypted backups with a restorable
  key, Neon production password rotated (2026-10-26). **2026-10-29:** CSP `script-src 'self';
  object-src 'none'; base-uri 'self'` shipped as **Report-Only** (PR #119; inline theme script
  moved to `/theme-init.js`; E2E fails on any violation); flip to enforcing after the owner's
  clean-console day incl. the admin Magic Link login. `npm audit` gate in CI (PR #120) with an
  allow-list: the SDK upgrade to 0.6/0.7 beta was **not** done (owner confirmed 2026-10-29), because both still pull
  better-auth 1.7.6 (fixes 1 of 12 findings) and previews can't test the admin login; the
  remaining high/critical advisories are better-auth server-side flaws (Neon hosts that server)
  and zod (admin chunk only, validates Neon Auth responses). Live Report-Only sweep found one
  violation: zod's `new Function("")` feature probe on `/admin`; zod catches it and falls back, so
  enforcing is safe (one console line remains). CI's E2E can't see it (no auth URL in CI builds). Sentry: no replay, no `sendDefaultPii`. `main` branch protection
  on (required CI checks, no reviews, admins exempt). No Vercel log drains exist (checked); the
  privacy page now names Sentry and lists rooms, reports and suggestions. Still open: IP/2FA
  posture for `/admin`; Sentry's "prevent storing IP addresses" setting (owner).
  **2026-11-03:** Vercel runtime errors showed 20 `neon_auth_verify_failed` "Invalid Compact JWS"
  on `/admin` in October. The Neon Auth SDK puts the JWT into `session.token` only when the
  get-session response has a `set-auth-jwt` header; otherwise the opaque session token stays
  there, the API rejects it and the admin page wipes the login. **PR #124 (built, awaiting
  merge; needs the owner's Magic Link test):** the page sends only JWT-shaped tokens, falling
  back to `/token` (JWT in the body), else "sign in again"; the API logs non-JWT bearers as
  `neon_auth_not_jwt` (error level on purpose: stderr is the only log that outlives the Hobby
  plan's 1-hour retention). Check the count a week after merge. Which October requests were
  this bug and which were bots is unverified. **CSP enforcing deferred again:** the owner's
  console-day status was not given on 2026-11-03.
  **2026-11-11, PR #146 (merged, verified live):** `script-src` CSP now **enforcing**; game
  routes (`/game/{id}/...`) return 404 unless the cookie's player owns the game; a cross-site
  write guard returns 403 (Sec-Fetch-Site, then Origin); a per-player game-start cap (config key
  `game_starts_per_player_per_hour`, default 120; CI players and previews exempt; no automated
  test covers it); the guess UPDATE only touches `status='active'` games; weekly encrypted
  backups go to the private repo `tmsso/betuveto-backups` (falls back to the public artifact
  until the owner runs `scripts/setup-backup-deploy-key.sh`). Privacy page: operator, rights
  and children sections; Terms no longer claim open-source word lists. Sentry "prevent storing
  IP addresses" done (owner). Still open: IP/2FA posture for `/admin`; retiring the legacy
  `ADMIN_TOKEN` path; a Vercel Firewall rate-limit rule (owner decision).
  **PR #147 (merged):** the guess input marks typed letters the board cannot supply.
  **2026-11-12, backups:** the scheduled run had failed silently since 2026-11-09 (stale
  `DATABASE_URL` Actions secret; owner refreshed it and set the deploy key). Backups now land
  in the private repo; the 8 old encrypted artifacts on this public repo were deleted.
  **PR #150 (merged, verified from main):** every run restore-tests the dump in a throwaway
  Postgres 18 (row counts vs production, 20/20 tables exact), a failed run opens an issue that
  @-mentions the owner and the next green run closes it (failure path tested via #149), and
  `scripts/check-backup-decrypt.sh` lets the owner check the private key decrypts the newest backup.
  **2026-11-19:** `ADMIN_TOKEN` removed from the Production env (owner) and production redeployed
  via PR #151, so only Magic Link admin sessions work on production (previews keep the token);
  the token login UI is still to be removed. A week of runtime errors showed 0
  `neon_auth_not_jwt`/`neon_auth_verify_failed`, so not_jwt now logs at warn (#151). Vercel
  Firewall rule **"API rate limit per IP (production)"** published (owner): `/api/` on
  production, 300 requests per 60 s per IP, fixed window, answers 429; a room player polls about
  20/min.
  **Round closed (2026-11-19, evening):** (a) **done, PR #155 (merged, live):** the token login
  is gone (API ignores `x-admin-token`, admin page is Magic Link only, a build without Neon Auth
  says sign-in isn't configured, the old localStorage key is cleared). The 12 token-only contract
  cases went with it (CI never had the token). New `tests/admin-words.test.ts` covers the admin
  word writes on PGlite instead. Previews have no admin login now (accepted). Owner: delete the
  Preview `ADMIN_TOKEN` env var; sign in once on production to confirm Magic Link still works.
  (b) **done, PR #153 (merged, live):** `tests/game-start-cap.test.ts` runs the cap's exact query
  on PGlite plus every decision branch. (c) backup private key: the owner found a copy (saved
  2026-10-29), but importing it fails with "Invalid armor header" / CRC error. Diagnosis is in
  progress.
  **Also 2026-11-19, PR #154 (merged, live):** word reports and suggestions now send the game's
  wordlist. Before, they always went to `hu`, even from an English game. A Hungarian board no
  longer offers the suggest link for words with Q/W/X/Y, which the server refuses by design
  (owner's "MIX" report), and a refused suggestion now gets a clear message.
  **New D-16.8e (open):** about 2,761 abandoned games keep `status='active'` forever (seen on a
  production copy). `lib/admin-words.ts` treats them as live targets, so editing or deleting such
  a word answers 409 indefinitely. *Recommended:* add `ends_at > now()` to `isActiveGameTarget`
  and the bulk-delete query (a code fix, no production write). The alternative is an owner-run
  sweep of the stale rows to `expired`.
- `[x]` *(done 2026-11-21: PR #152 + production apply)* **16.9 Wordlist provenance and licence.** `magyar-szavak.txt` has unknown provenance, a
  real risk once distributed through a store. Check against Magyar Ispell (hunspell; GPL/LGPL/MPL)
  plus frequency; inactivate rather than delete. **Agreed in principle 2026-10-29; details to be
  discussed in a later batch.** Pairs with 11.21 (licence accepted, ready to build).
  **2026-11-11 finding:** the hu list's source gist carries **no licence**, and the
  Blkzer0/Wordlists repo has none either (rejected as a replacement). Plan: rebuild the hu list
  against Magyar Ispell (hunspell hu_HU) and inactivate non-matching words; its own batch, not a
  chore. `data/README.md` now records the provenance (PR #146).
  **Execution plan (written 2026-11-19 for a lower-tier model; owner asked for it).** One session,
  1 PR plus an owner-run production step. Read this whole item first; STOP at each gate.
  - **Facts (verified 2026-11-19):** `data/magyar-szavak.txt` has 161,744 lowercase words, ~120k of
    length 5-10 (the target range). An inactive word is neither a target nor an accepted guess
    (`lib/game.ts` ~line 282 keeps only the *current* target guessable), so every inactivation is
    player-visible. `words.source` has a CHECK of `'original'|'suggested'`: do not invent a new
    value, so no migration. `scripts/import-wordlist.ts` never touches `active` on re-import, so an
    inactivation survives re-imports. `.env`'s DATABASE_URL is PRODUCTION: read-only use only, and
    the auto-mode classifier blocks even reads, so the owner runs every production command.
  - **Owner pre-step (before the session):** `sudo apt install hunspell hunspell-hu` (Debian's
    `hunspell-hu` 25.2.3 *is* Magyar Ispell; small package, no Docker). Check:
    `echo almafa | hunspell -d hu_HU -l` prints nothing.
  - **Step 1, local, no database:** add `scripts/check-wordlist-hunspell.sh` (or `.ts`): run the hu
    list through `hunspell -d hu_HU -i utf-8 -l` (prints the words it does NOT accept), join with
    `data/frequency-hu.tsv`, and write `data/wordlist-review/hu-not-in-ispell.tsv` with columns
    `word  length  zipf(or empty)`. Print counts: total rejected, rejected per length 5-10, and
    how many rejected words have zipf >= 3. Spot-check ~30 rejected words and ~30 accepted ones by eye
    and note obvious false positives (valid compounds hunspell rejects).
  - **GATE A (owner decision, STOP and ask, with the numbers):**
    - D-16.9a Scope: inactivate every rejected word *(recommended)*, or only lengths 5-10.
    - D-16.9b Frequency rescue: keep rejected words with zipf >= 3, which wordfreq sees in real text
      (slang, newer words) *(recommended: keep)*.
    - D-16.9c Never inactivate `source='suggested'` rows (admin-approved player suggestions) or rows
      that are already inactive *(recommended; not really optional)*.
    - D-16.9d Missing Ispell words (reverse import): *not now (recommended)*; a separate item.
    - Sanity check before agreeing: active words per length 5-10 after the change must stay large
      (each length >= 3,000, a guideline: daily/room/personalised picks need a deep pool).
  - **Step 2, the PR:** commit the final list as `data/wordlist-review/hu-inactivate-<date>.txt`
    (this file is the record of what was switched off; reverting = setting them active again) and
    `scripts/apply-wordlist-inactivation.ts`:
    - It defaults to `--dry-run`, which prints counts only.
    - `--apply` updates `active=false` in batches of 2,000 inside a transaction, limited to
      `wordlist code 'hu' and active and source = 'original'`.
    - It skips any word that is the target of an `in_progress`/active game (reuse the
      `isActiveGameTarget` idea from `lib/admin-words.ts`).
    - It writes ONE `admin_audit_log` row (`action 'wordlist_ispell_inactivate'`, payload: count +
      the list file's sha256, `admin_id` null).
    - It also takes `--revert <file>` to set them active again.
    - Add a unit test for the pure parts (file parsing, batching).
    Update `data/README.md` (hu section: what was done, with the Ispell attribution: László Németh
    and Ferenc Godó, tri-licence GPL 2/LGPL 2.1/MPL 1.1) and this item. Usual CI and the ship-pr flow.
  - **Step 3, owner-run (production write, STOP and hand over):** first against the PR's Neon
    preview branch DB (check its host is NOT the production endpoint; see the preview-fallback
    gotcha), then production:
    `node --env-file=.env --import tsx scripts/apply-wordlist-inactivation.ts data/wordlist-review/hu-inactivate-<date>.txt --dry-run`,
    then the same with `--apply`. Claude gives the exact commands.
  - **Verify (Claude, after the owner reports):** have the owner run a read-only count of active hu
    words per length 5-10 and compare with the dry-run numbers. Check the admin word search shows a
    sample word inactive. Play one game on production; check `get_runtime_errors` is quiet the next day.
  - **Licence honesty:** after this, every *active* hu word is one Magyar Ispell accepts, but the
    selection still comes from the unlicensed gist. Say exactly that in `data/README.md`; do not
    claim the list "is" Ispell-derived. A full rebuild *from* Ispell (affix expansion) is the
    licence-clean route if ever needed: a separate, larger item.
  - **Step 1 result (2026-11-19, `scripts/check-wordlist-hunspell.ts`):** 152,228 game words after
    the importer's normalisation (the raw file's 161,744 lines include duplicates by case, hyphens
    and lengths outside 3-15). Hunspell, asked about the *lowercase* form so proper nouns count as
    rejected, rejects **11,370** (`data/wordlist-review/hu-not-in-ispell.tsv`; 1,282 contain
    Q/W/X/Y). Per length 5-10, rejected/total: 1,204/6,525; 1,328/10,171; 1,384/15,141;
    1,382/20,190; 1,293/21,975; 1,210/21,697. Even with nothing rescued, every length 5-10 keeps
    >= 5,300 active words, so the sanity guideline holds.
    - **D-16.9b (frequency rescue) is backwards:** the 917 rejected words with zipf >= 3 are mostly
      first names, places and English (PÁL, ÁGNES, EGYIPTOM, THOMAS, AVENUE, PERFECT): frequent in
      text, not game words. New recommendation: **no blanket frequency rescue.**
    - **Compounds are the real false positives:** 2,078 rejected words split into two parts hunspell
      accepts (`split` column, e.g. `kéz+írat`). Many are genuinely wrong under the current rules,
      which write them apart (`nagy méretű`, `széles körű`, `légi forgalom`, `sorban állás`,
      `szén-dioxid`), so a split alone is no reason to keep a word either.
    - **New D-16.9e (owner asked for an LLM screen, 2026-11-19):** Claude screened **all 11,370**
      rejected words, first the 2,959 rescue candidates (zipf >= 3 or a split), then, at the
      owner's request, the other 8,411 (mostly technical terms, Latin taxa and the given-name
      register). It kept confident standard common words, technical terms included. A second pass
      ran every keep through `hunspell -a` and dropped those whose suggestion is the same word
      apart from accents or doubled letters, i.e. a non-standard spelling (ÁRBOC → árbóc,
      KÉZÍRAT → kézirat, MAMMUT → mamut, ZSÜRI → zsűri; 204 dropped). Result: **1,403 keeps**
      (`data/wordlist-review/hu-ispell-rescue-keep.txt`; doubtful = out) and **9,967 words to
      inactivate**. Per length 5-10, inactivated: 1,147; 1,249; 1,253; 1,186; 1,092; 976.
    - **Gate A decided (owner, 2026-11-19):** D-16.9a all lengths; D-16.9b no frequency rescue;
      D-16.9c never touch `source='suggested'` or already-inactive rows; D-16.9d no reverse
      import now; D-16.9e the screened keep list above. The licence-honesty line becomes "every
      active hu word is Ispell-accepted, except the 1,403 listed ones".
    - **Step 2 built (2026-11-19, PR #152):** `data/wordlist-review/hu-inactivate-2026-11-19.txt`
      (9,967 words) + `scripts/apply-wordlist-inactivation.ts` (dry run default; `--apply`/`--revert`
      need `--confirm-host`; one audit row holding the exact words; `--revert` restores exactly
      those). Verified on the PR's Neon preview branch (a production copy): apply 9,959 → revert
      9,959 → apply 9,958; a wrong `--confirm-host` is refused. Active per length 5-10 after:
      5,378 / 8,922 / 13,891 / 19,004 / 20,883 / 20,723.
    - **Finding:** 2,761 games on that copy are stuck at `status='active'` (abandoned; 2,451 more
      than a day past `ends_at`, only 62 live). The script therefore counts a game as in play only
      while `ends_at > now()`. `lib/admin-words.ts isActiveGameTarget` has the same flaw: an admin
      edit or delete of such a word answers "try again once it ends" forever. Separate small item:
      either add the `ends_at` condition there or sweep the stale rows to `expired`.
    - **Step 3 + Verify done (2026-11-21):** the owner ran the dry run and `--apply` against
      production (host `ep-frosty-surf-…-pooler`): **9,961 inactivated**, 0 skipped as in-play, 6
      absent/already inactive/suggested; one `admin_audit_log` row (id 51, `wordlist_inactivate`,
      9,961 words, `admin_id` null by design). #152 merged after the apply. A read-only check
      matched the apply's per-length counts exactly (3-15: 624 / 1,955 / 5,378 / 8,922 / 13,888 /
      19,004 / 20,883 / 20,724 / 17,860 / 13,748 / 9,541 / 6,020 / 3,715) and sample words
      (AGYŐ, REFRESHFUL inactive; ABIOGENETIKUS kept). Remaining checks: one production game by the
      owner, `get_runtime_errors` on 2026-11-22; an optional `--apply` re-run (expected no-op).
      Undo: the same command with `--revert --confirm-host <host>`.
- `[x]` **16.10 Identity continuity.** An anonymous cookie means lost progress on reinstall or a
  new device. Batch 8 (Google sign-in) is the fix; sequence it before or alongside the closed test
  if testers will switch devices. **Done 2026-11-10/11:** 8.1 Google sign-in live (#139, #140),
  verified by the owner. Follow-ups: a brand-new visitor can save a display name (#142); merging
  a phone's games into an account asks first from 5 games, 1 for an admin account (#143, #144;
  the owner tested the admin path 2026-11-11); the phone keyboard no longer opens on load (#144);
  "Delete my data" removes the Neon Auth user too, admin accounts refused (#145). Open: the Google
  consent screen names "neon.tech" (the Neon Auth callback host). Researched 2026-11-11 in
  `docs/research/google-consent-neon-domain.md`: Google shows the redirect host until the brand is
  verified; Neon Auth has no custom domain. Path: verify tmsso.com in Search Console, then Verify
  Branding (owner); fallback if refused: Google ID-token sign-in on our domain (unverified on Neon).
  **Fixed 2026-11-21 (owner):** tmsso.com verified in Search Console (Cloudflare DNS TXT), Verify
  Branding passed with neon.tech still in Authorized domains (kept: it is the OAuth redirect host),
  branding published; the Google consent screen now shows "Betűvető". No code change, no fallback needed.
- **Open forks:**
  - **D-16b** Offline play: a TWA needs the site up; offline needs a service-worker wordlist
    slice (9.2 note). *(Default: not for the first release.)*
  - **D-16d — moot (2026-11-08):** the design refresh replaced the palette. Original note
    (2026-11-03, PR #125): the green guess-submit button becomes darker in **light** mode too (#2ecc71 →
    #15803d), because the light green also failed AA (2.1:1). This goes beyond the approved
    dark-mode change. If rejected, #126's screenshots must be regenerated.
  - **D-16c** Order. *(Default: 16.1, 16.2, 16.3, 16.8 first, all useful without a store; then
    16.4-16.7; 16.9/16.10 in parallel.)*

---

## Challenged / rejected ideas (and why)

| Original idea | Verdict | Reasoning |
|---|---|---|
| Backend on HF Space | **Replaced with Vercel + Neon (Batch 1)** | Free HF has ephemeral disk (no DB), ~48 h sleep with slow cold starts, no custom domain (blocks the Batch 9 TWA). Once the DB is external anyway, HF is just a slow Python host. |
| Supabase for DB/Auth/Realtime | **Swapped to Neon (+ Ably for realtime)** | Free Supabase allocation is committed elsewhere. Neon is a clean Postgres swap that keeps the whole relational plan, bundles free managed auth (60k MAU, Google), and drops the 7-day-pause chore. Realtime (Batch 7 only) → Ably free tier. |
| Google OAuth as primary identity | **Deferred to Batch 8** | Anonymous identity delivers per-player features with zero friction; OAuth is a cross-device *upgrade*, not a gate — and Neon Auth identity-linking keeps it small. |
| Auto-email for reported words | **Rejected in favour of DB + admin queue** | Email infra is disproportionate overhead; the Batch 5 queue with badge count covers the need. Weekly digest is a cheap later add-on if wanted. |
| Stand-alone native Android app | **Replaced with PWA→TWA** | Second codebase for a text-input game; TWA gets Play Store presence reusing everything. Revisit only for offline-first requirement. |
| Multiplayer early | **Kept, but sequenced late (Batch 7)** | It's the largest feature and depends on sessions, server-authoritative scoring, and identity. The daily puzzle (7.0/Batch 10) delivers social value years earlier in effort-terms. |
| Word length 5–10 | **Accepted as-is** | Good bounds; verify per-length word availability and keep leaderboards per length. 7 stays default. |
| Words marked ≥2× inactivated | **Accepted, tightened** | "≥ 2 distinct players, open reports" to prevent one user double-reporting; never yank a live game's target. |

---

## Suggested delivery order & sizing

| Batch | Rough size | Depends on |
|---|---|---|
| 0 — Bugs & security | S–M (each item ≤ ½ day) | — |
| 1 — Foundations (Vercel + Neon port) | M–L | 0 |
| 2 — Identity + scores + length | M | 1 |
| 3 — Hints + bonus + stats | S–M | 2 |
| 4 — Word curation | M | 2 |
| 5 — Admin | M | 4 |
| 6 — English / i18n | M | 1 (2 for prefs) |
| 7 — Multiplayer (co-op + competitive) | L–XL (7.1 done; 7.2.0–7.2.7 ≈ 9 PRs, 7.2.8 optional) | 0–3, D1–D4 answered |
| 8 — Google OAuth | S | 2 |
| 9 — Android (TWA) | S–M | stable deploy |
| 10 — Backlog | à la carte | varies |
| 11 — Review backlog (2026-09-15) | S each | — |
| 12 — Launch readiness (2026-09-30) | S each | — |
| 13 — Owner test-pass findings (2026-10-03) | S each | 12 |
| 14 — Wider-audience tail (2026-10-15) | S each | 13 |
| 15 — Room test notes (2026-10-25) | M (one migration, leave flow, rules text) | 7.2 |
| 16 — Store readiness (2026-10-29) | M–L, partly owner tasks | 8 (for 16.10), domain |

**Working agreement for AI-assisted delivery:** one batch item = one PR; every PR adds or
updates tests in `backend/tests/`; every PR updates the checkbox here. Batches 0 and 1
must not be parallelised with anything else.
