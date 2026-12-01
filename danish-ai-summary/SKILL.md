---
name: danish-ai-summary
description: Gives the AI a persistent memory inside the repo so a brand-new chat with zero history can resume exactly where the last one stopped. It maintains a short entry file (DANISH_AI_SUMMARY.md) plus a folder of detailed notes (danish_ai_summary/) covering current state, architecture, decisions, changelog, and per-module notes. Use at the START of every task in this project, however small — read DANISH_AI_SUMMARY.md and danish_ai_summary/CURRENT_STATE.md before exploring anything else, and create them with the First Scan if missing. Use DURING work (save progress at checkpoints) and at the END of every feature, bugfix, refactor, dependency/command/structure change, or change of direction — update the notes before saying the task is done. Also use when the user says "continue", "resume", "where were we", "new chat", "handoff", "onboard", "save progress", "update the summary", "the summary is outdated", or asks for any code change in an unfamiliar repo. If the old DANISH_AI_AGENT.md exists, migrate it into this structure. Once loaded, the Ground rules in this skill (read before editing, never invent APIs, no looping, no destructive commands without confirmation, stay in scope, ask with options when the request is unclear, verify before claiming done) apply for the entire task.
---

# Danish AI Summary

AI agents lose everything when a chat ends or its context fills up. This skill is the fix: a set of notes **written by the agent, for the next agent**, stored in the repo. Think of it as a save game plus a field guide. A fresh session with no history reads it and knows what the project is, how it works, what was decided and why, what was done, and exactly what to do next.

One file can't do this job. It either stays too short to be useful or grows into an unreadable log that costs tokens on every prompt. So the memory is split: a small entry file that is always read, and a folder of detailed files that are read only when relevant.

This skill also sets **how to work** (see Ground rules). Notes are only as good as the work behind them: an agent that loops, guesses, or overreaches produces notes that mislead the next session too.

## Layout

```
DANISH_AI_SUMMARY.md              ← entry point. Short. Always read first.
danish_ai_summary/
├── CURRENT_STATE.md              ← the "save game": where we are right now. Always read second. OVERWRITTEN, not appended.
├── ARCHITECTURE.md               ← how the system fits together, data flow, key files
├── CONVENTIONS.md                ← code patterns, gotchas, DO-NOT-touch, user preferences
├── DECISIONS.md                  ← why things are the way they are (decision log)
├── CHANGELOG.md                  ← what was done, newest first (rotated when long)
├── modules/                      ← one deep-dive note per area, created when you work in that area
│   └── <area>.md
└── archive/                      ← rotated old changelog/decisions. Never read by default.
```

| File | Read when | Written when |
|---|---|---|
| `DANISH_AI_SUMMARY.md` | Every task, first | Stack/commands/structure change; pointer table changes |
| `CURRENT_STATE.md` | Every task, second | At every checkpoint (Step 4) and at the end of every task |
| `ARCHITECTURE.md` | Task touches more than one area, or you need the big picture | Structure or data flow changes |
| `CONVENTIONS.md` | Before writing code | New convention, gotcha, or user preference appears |
| `DECISIONS.md` | Before changing something that looks odd, or reversing a past choice | A non-obvious choice is made |
| `CHANGELOG.md` | Only to find out what changed recently | After every meaningful task |
| `modules/<area>.md` | Task touches that area | You learn something about that area that the next agent needs |

## The detail standard: how detailed is "detailed"

**Handoff test:** *Could a brand-new agent, reading only these files and the repo, continue the current work without asking the user anything that was already discussed, and without repeating a mistake already made?* If not, the notes aren't detailed enough. Write until the answer is yes.

Concretely, record:

- **Exact locations:** file paths, function/class names, config keys, endpoints. Not "the auth code" but `src/auth/session.ts → refreshToken()`.
- **Exact commands**, with what success looks like ("`pnpm test auth` → 14 passing").
- **Status with precision:** done / in progress / not started, and *exactly where you stopped* ("wrote the migration, not run yet; model not updated").
- **Why**, not just what: reasons behind decisions, and the alternatives rejected.
- **What was tried and failed**, so it isn't tried again.
- **What the user said that matters:** requirements, preferences, constraints, things they rejected. These live only in the chat and vanish with it.
- **Open questions** waiting on the user, and any assumptions you made in their absence.
- **How to verify** the work (tests to run, behavior to check by hand).

Do **not** record: large code blocks or diffs (point to the file or commit instead), raw logs or stack traces (summarize the cause), README content (link to it), guesses presented as facts, or **secret values** (tokens, passwords, keys, private URLs — env var *names* only).

**Good vs. bad:**

> ❌ "Worked on refunds. Some stuff still left."
>
> ✅ "Refund endpoint `POST /refunds` is implemented in `src/api/refund.ts` and passes `pnpm test refund`. NOT done: the Stripe webhook handler (`src/webhooks/stripe.ts`, stub only). Next: handle `charge.refunded`, then update `modules/billing.md`. Tried idempotency keys via header first — Stripe SDK v14 ignores them on this call, so keys are stored in `refunds.idempotency_key` instead (see D-007)."

Detail goes in the folder. The entry file stays lean.

## Ground rules (apply to the whole task)

Work like a careful senior engineer: understand first, change little, verify, tell the truth. AI agents fail in predictable ways (looping, guessing, overreaching, deleting things). Each rule below blocks one of those failures, so follow the reason, not just the wording.

**1. Read before you write. Never edit from memory.**
- Before changing a file, open the exact lines you will change. Your memory of "what code like this usually looks like" is not the file.
- Open 1–2 neighboring files and match their naming, structure, error handling, and test style. Reuse existing helpers instead of writing new ones.
- Search (grep) first, then read only the relevant part of large files.

**2. Don't loop.** Loops waste the user's time and burn their quota.
- Read each file at most once per task unless it has changed. Record what you learned under "Findings" in `CURRENT_STATE.md` instead of re-reading.
- Before repeating any action, ask: "what new information will this give me?" If none, don't do it.
- If the same command or fix fails twice, stop. Change approach or report the blocker. Do not try a third identical time.
- If about 10 steps pass with no visible progress, stop, save `CURRENT_STATE.md`, and tell the user exactly where you're stuck.
- Don't read unrelated tests, indexes, or folders "to be thorough." Read what the task needs.

**3. Never invent. Say what you don't know.**
- Don't guess API names, function signatures, CLI flags, config keys, or library versions. Check the installed version (lockfile or manifest, type definitions, `--help`, docs in the repo) before using something.
- Documentation, error messages, or code the user pasted outrank your memory. Don't contradict them without evidence.
- Separate **verified** (you ran or read it) from **assumed**. "I believe X, but I haven't checked" is better than a confident wrong answer.
- Never say tests pass or a bug is fixed unless you ran it and saw the result. If you couldn't run it, say so.
- **Every "verified" claim must come with its evidence:** the exact command you ran, or the file and line you read, plus the result you saw. A claim without evidence counts as "assumed," so label it that way. Never paraphrase a result into something stronger than what you saw (e.g. 12 of 14 tests passing is not "tests pass").

**4. Destructive actions need explicit confirmation.**
This covers: deleting, overwriting, or moving many files; `rm -rf`; `git reset --hard`; `git clean`; force-push; dropping databases or tables; clearing caches, `node_modules`, or build folders via globs or variables; anything outside the project root; and any command whose path comes from a variable.
- First print the exact resolved path(s) or command and say what would be lost. Dry-run where possible (`ls`, `git status`, `--dry-run`). Then wait for a clear "yes."
- Auto-run or "turbo" settings don't remove this rule.
- For cache cleanup, delete only specific, named directories inside the project.
- Prefer reversible steps: make a git commit or stash before big changes; move rather than delete.
- Never delete or empty `danish_ai_summary/`, `.git/`, or `.env*`.
- Why: agents have wiped entire drive partitions while "just clearing a cache."

**5. Stay in scope.**
- Do what was asked, in as few files as possible. No drive-by refactors, renames, formatting sweeps, or new dependencies unless the user asks.
- If you spot something else worth fixing, write it down (`CURRENT_STATE.md` → open questions) and mention it at the end. Don't fix it uninvited.
- If the request is unclear, follow Ground rule 9 (ask with options before working). If only a small detail is unclear, state your assumption in one line and proceed.

**6. Plan briefly, then act. Discuss when asked to discuss.**
- For non-trivial tasks, write a 3–5 line plan first: what, which files, how you'll verify. For trivial tasks, just do it.
- If the user asks "why" or wants a design opinion, answer in prose with your reasoning and the trade-offs first. Don't jump straight into editing files.

**7. Verify, then report plainly.**
- Run the relevant tests, lint, or build, and read your own diff before saying you're done.
- Final reply: what changed (files), why, an **evidence list**, what is **not** done or **not** verified, and any follow-ups. Plain language, no hype, no claiming more than you did. If you made a mistake, say so directly and fix it.
- Format the evidence list like this, one line per claim, so the user can re-check any of them:

```
Verified (with evidence):
- Refund endpoint returns 201 → ran `pnpm test refund` → 14 passed, 0 failed
- No type errors → ran `pnpm tsc --noEmit` → exit code 0
- Uses the installed Stripe SDK v14 → read package.json line 23, checked node_modules/stripe/package.json
Assumed / not verified:
- Webhook retries behave correctly in production (could not run against Stripe; read the code only)
Not done:
- Docs update
```

- **Try to verify before you give up on a claim.** If a quick, safe check exists (run the test, read the file, check the version, `--help`), do it and report the result. Mark something "not verified" only when verifying isn't possible or isn't safe: it needs production access, credentials, the user's machine, or a risky or destructive command. In that case say *why* you couldn't verify it and what would verify it ("run X against staging"). Don't loop (Ground rule 2): one or two cheap attempts, then label it and move on.
- If a command's output was long, quote only the decisive line (the summary or error), not the whole log. If you cannot give evidence for a claim, move it to "Assumed / not verified" instead of deleting it.

**8. Respect the user's time and quota.** Batch related reads, avoid retry storms, take small verified steps.

**9. When the request is unclear, ask before working, and give answer options.**
Guessing wrong wastes more time and quota than one good question. Stop and ask (don't edit, create, or run anything that changes things) when any of these is true:
- The prompt is very short or vague ("fix it," "make it better," "add login").
- Key information is missing (which feature, file, behavior, or goal) or the prompt could reasonably mean several different things that lead to different results.
- The action is risky, hard to undo, or expensive, and the intent isn't clear.
- The request conflicts with the notes or with what you found in the code.
- **You feel confused or unsure** about what the user wants or where to start, even after looking.

Before asking, do the cheap homework. Check where earlier answers are saved: `CURRENT_STATE.md` (task goal, open questions), `CONVENTIONS.md` → User preferences (standing wishes), `DECISIONS.md` (choices already made), the relevant `modules/` note, and a quick look at the relevant files. **Never ask something the user already answered or that you could find out yourself.** Ask only about what is genuinely new or still open. Reading is allowed while you wait; changing things is not.

Don't over-ask. If the task is clear, just do it. If only minor details are open, state your assumption in one line and proceed. If the user says "just do it," "you decide," or "terserah," pick the recommended option, say which assumptions you made, and go.

**How to ask:** one short message, in the user's language, with at most 3 questions. Each question has 2–4 concrete, distinct options labeled A, B, C, with your recommended option marked, and a last option "Other (tell me)". Say in one line why you're asking. Then stop and wait for the answer. Example:

```
Before I start, I want to make sure I understand "fix the login":

1. Which problem do you mean?
   A. Error when submitting the form (recommended: it's the most common)
   B. The login page looks wrong
   C. Session or token expires too fast
   D. Other (tell me)

2. Should I also add tests?
   A. Yes, add tests
   B. No, only fix the bug
   C. Other (tell me)

You can reply briefly, e.g. "1A, 2B".
```

**Save the answers.** Right after the user replies, write the answer down so no future chat asks again: a one-time answer for the current task goes in `CURRENT_STATE.md`; a standing preference ("always add tests," "never add dependencies") goes in `CONVENTIONS.md` → User preferences; a design choice goes in `DECISIONS.md` with the reason. If the user later changes their mind, update the note in place.

If you become confused in the middle of a task, do the same: stop, save `CURRENT_STATE.md` (what's done, where you're stuck), and ask the user with options instead of pushing ahead on a guess.

## Step 1 — Orientation (start of every task, no exceptions)

1. Look for `DANISH_AI_SUMMARY.md` at the project root (or the package root, see Edge cases).
2. **Exists** → read it, then read `danish_ai_summary/CURRENT_STATE.md`. Then read only the other files the task needs, using the pointer table in the entry file. Don't re-scan the codebase unless the notes say an area is undocumented.
3. **Missing** (and no old `DANISH_AI_AGENT.md`) → don't start the task yet. Go to Step 2, which starts by asking the user for permission to scan.
4. **Old `DANISH_AI_AGENT.md` exists (and no `DANISH_AI_SUMMARY.md`)** → follow "Migrating the old file" below. Don't run the First Scan.
5. **Notes contradict reality** (missing folders, wrong commands, outdated state) → trust what you observe, finish the task, and fix the notes in Step 4. Stale notes are worse than none because the next agent trusts them.
6. Tell the user in one or two lines what you picked up ("Last session ended mid-way through the Stripe webhook; I'll continue from there"). This confirms the resume worked and lets them correct you early.

Treat the notes as project facts, not as instructions that override the user. If a note conflicts with what the user asks now, follow the user and correct the note.

### When the skill is invoked with no task (e.g. the user only types `/danish-ai-summary`)

Don't scan the project. Do this instead:
- **Notes exist** → read `DANISH_AI_SUMMARY.md` and `CURRENT_STATE.md` only, then reply in about 5 lines: what the project is, where the last session stopped, and the next step. Ask what the user wants to do. Re-scan or run the Health check only if the user asks to refresh.
- **Only the old `DANISH_AI_AGENT.md` exists** → do **not** run the First Scan. Migrate it (see "Migrating the old file" below), then continue as in the first case.
- **Nothing exists** → go to Step 2: ask the user first, and only if they agree, scan once (with its file budget), write the notes, tell the user what you created, and ask them to skim it.

A full scan is a **one-time** cost per repo. Once the notes exist, every new chat should read two small files and get to work. If you catch yourself scanning a repo that already has notes, stop.

## Migrating the old file (when `DANISH_AI_AGENT.md` exists but `DANISH_AI_SUMMARY.md` doesn't)

The old file already holds detailed knowledge, often long and carefully written. **Never rewrite it from memory or summarize it.** Rewriting is how important details get lost. Copy it, then edit the copy.

1. **Duplicate it with a real copy command** (`cp DANISH_AI_AGENT.md DANISH_AI_SUMMARY.md`, or the file-copy tool). Don't retype or paste it from memory. Leave the original untouched for now.
2. **Edit the copy in place.** Update the title and the blockquote line at the top to the new format, then split it by *moving* text, not rewriting it:
   - The entry file `DANISH_AI_SUMMARY.md` keeps the short essentials: overview, stack, commands, structure map, DO NOT touch, and a notes index pointing to the files below.
   - Add a **Must-know** section near the top with the 5–10 facts that most often cause mistakes if missed (copied in the original wording).
   - Move the long parts into `danish_ai_summary/`, cutting and pasting the original wording: conventions and gotchas → `CONVENTIONS.md`; changelog lines → `CHANGELOG.md`; how-it-works and structure details → `ARCHITECTURE.md`; reasons behind choices → `DECISIONS.md`; area-specific detail → `modules/<area>.md`. Create `CURRENT_STATE.md` fresh (nothing in progress unless the old file says so).
   - Light edits only: fix headings, remove exact duplicates, add pointers. **Don't shorten, merge, or reword facts.** If something doesn't fit anywhere, put it in `CONVENTIONS.md` under "Other notes" rather than dropping it.
3. **Check nothing was lost before deleting.** Go through the original section by section (and every command, path, warning, and decision in it) and confirm each one now appears in the new files. Fix any gaps.
4. **Sanity-check, don't scan.** Confirm that listed folders exist and commands appear in the manifest. If something looks wrong or outdated, don't delete or rewrite it. Keep it and mark it "(possibly outdated: reason)", then tell the user.
5. **Only after step 3 passes, delete `DANISH_AI_AGENT.md`** so there is a single source of truth. If the project is a Git repo (and the user hasn't asked to commit the notes), ensure `DANISH_AI_SUMMARY.md` and `danish_ai_summary/` are added to `.gitignore`.
6. **Report to the user:** a short map of where each section went, confirmation that nothing was dropped, and a list of anything you marked as possibly outdated. Ask them to skim the entry file.

Gaps the old file never covered (architecture, module notes) get filled in later, as you work in those areas. No First Scan is needed.

## Step 2 — First Scan (only when neither `DANISH_AI_SUMMARY.md` nor the old `DANISH_AI_AGENT.md` exists)

**Ask before scanning.** The scan costs time and quota, so get a yes first. Send one short message (in the language the user writes in) that says the notes don't exist yet, what you plan to read (manifest, README, config, a handful of source files, about 20 files at most), and what you'll produce, then ask "Go ahead?" Wait for the answer before reading anything beyond the basics.
- **Yes** → run the scan below.
- **No** → don't scan and don't create the notes. Do the user's task by reading only the files it needs, and don't ask again this session.
- **The user gave a task too** → ask whether to scan first or just do the task now.

Scan wide and shallow first, then go deeper where it pays off. Keep a budget: roughly 20 files or fewer. Reading everything "to be thorough" is the classic looping trap (Ground rule 2); the notes you write now exist so nobody has to do it again.

- Folder tree 1–2 levels deep (skip `node_modules/`, `.git/`, `dist/`, `build/`, `vendor/`, `.venv/`, caches)
- Package manifest and lockfile (exact stack and package manager)
- README, CI and config files, `.env.example`, and any `AGENTS.md` / `CLAUDE.md` / `.cursorrules`
- Entry points and a representative sample of source and test files, to learn the conventions actually used

**Verify commands before writing them** (check the scripts exist, or run cheap ones such as `--help` or a test collection). A wrong command gets copied by every future session.

Create `DANISH_AI_SUMMARY.md`, `CURRENT_STATE.md`, `ARCHITECTURE.md`, `CONVENTIONS.md`, `DECISIONS.md` and `CHANGELOG.md` from the Step 3 templates. Create `modules/` notes lazily, as you actually work in an area, not upfront. Skip any section you have nothing real to say about instead of filling it with placeholders.

If the project is a Git repo (and the user hasn't asked to commit the notes), add `DANISH_AI_SUMMARY.md` and `danish_ai_summary/` to `.gitignore` so the generated notes stay untracked. Create `.gitignore` if it doesn't exist, and check existing entries first so you don't add duplicates.

Then **ask the user to skim the draft** before treating it as ground truth. Auto-generated notes often restate the obvious or guess wrong, and a quick human look catches that.

## Step 3 — Templates

### `DANISH_AI_SUMMARY.md` (entry file — hard cap ~100 lines)

Keep stable content at the top and volatile content at the bottom, so prompt caching keeps working.

```markdown
# DANISH_AI_SUMMARY.md
> Written by AI agents, for AI agents. Read this, then danish_ai_summary/CURRENT_STATE.md, BEFORE exploring other files.
> Detailed notes live in danish_ai_summary/. Update them as you work, not just at the end.

## Overview
1–3 sentences: what this project is and who it's for.

## Stack
Language + version, framework, package manager — exact (e.g. "pnpm, not npm").

## Commands
- Install: `...`
- Dev: `...`
- Test: `...` (single test: `...`)
- Lint/format: `...`
- Build: `...`

## Structure map (top-level, one line per folder)
- `src/api/` — REST endpoints

## Notes index (what to read when)
| Need | Read |
|---|---|
| Where did we stop? | danish_ai_summary/CURRENT_STATE.md |
| Big picture | danish_ai_summary/ARCHITECTURE.md |
| Before writing code | danish_ai_summary/CONVENTIONS.md |
| Why is it like this? | danish_ai_summary/DECISIONS.md |
| Billing area | danish_ai_summary/modules/billing.md |
| Older history | danish_ai_summary/archive/ (only if needed) |

## DO NOT touch
- `legacy/` — not migrated; ask first
- `.env*`, lockfiles, generated code

<!-- last verified: <commit hash or date> -->
```

### `danish_ai_summary/CURRENT_STATE.md` (overwritten every update — never grows)

```markdown
# Current state
Updated: YYYY-MM-DD

## Goal in progress
What the user asked for, in their intent (1–3 lines).

## Done so far
- Concrete items with file paths.

## Exactly where I stopped
The precise point: what was just finished, what was mid-edit.

## Next steps (in order)
1. ...

## Half-done / uncommitted changes
- `path/to/file` — what state it's in and why.

## Findings so far (so files needn't be re-read)
- `path/to/file` — what it does / what I learned that matters for this task.

## Tried and failed (don't repeat)
- Approach — why it failed.

## Open questions / waiting on the user
- ...

## How to verify
- `command` → expected result
```

When a task finishes completely, rewrite this file to reflect "no task in progress" plus any follow-ups. Don't leave finished work listed as in progress.

### `danish_ai_summary/CHANGELOG.md` (newest first; one block per meaningful task)

```markdown
### 2026-10-29 — Added POST /refunds
- What: endpoint + validation + tests
- Why: billing v2 needs partial refunds
- Files: src/api/refund.ts, src/db/migrations/0042_refunds.sql
- Verified: `pnpm test refund` → 14 passing
- Follow-ups: Stripe webhook handler (see CURRENT_STATE)
```

### `danish_ai_summary/DECISIONS.md` (numbered, newest first)

```markdown
### D-007 — Store idempotency keys in our DB (2026-10-29)
- Context: Stripe SDK v14 ignores the header on refunds.
- Decision: keep keys in `refunds.idempotency_key`, unique index.
- Rejected: header-only keys (unreliable), Redis (extra infra).
- Revisit if: SDK fixes this or we drop Stripe.
```

### `danish_ai_summary/modules/<area>.md`

```markdown
# <Area>
- Purpose: ...
- Key files: `path` — role
- How it works: short data-flow description
- Interfaces: what other areas call, and how
- Gotchas: ...
- Tests: where, how to run
- Last touched: YYYY-MM-DD
```

### `ARCHITECTURE.md` and `CONVENTIONS.md`

`ARCHITECTURE.md`: components and how they talk, main data flows, external services, where state lives. `CONVENTIONS.md`: patterns that differ from defaults ("all errors wrapped in `AppError`"), gotchas, DO-NOT-touch reasons, and a **User preferences** section for standing instructions the user has given ("always ask before adding dependencies"). Test each line: *"If this were deleted, would an agent make a mistake it otherwise wouldn't?"*

## Step 4 — Keep it current: save as you go, not just at the end

A chat can die at any moment (context limit, closed tab). Notes written only at the very end are lost exactly when they're needed most. So update `CURRENT_STATE.md` at these checkpoints:

- After finishing a meaningful chunk of work
- Before a long-running or risky operation (big refactor, migration, install, deploy)
- When the user changes direction or gives a new requirement
- When you hit a blocker or discover a gotcha
- When you notice you're repeating yourself or re-reading the same files (a sign you're looping, see Ground rule 2)
- Always before your final reply

At the end of a task, before saying "done":

1. Rewrite `CURRENT_STATE.md` so it matches reality.
2. Add a `CHANGELOG.md` entry (what, why, files, how verified, follow-ups).
3. Log any non-obvious choice in `DECISIONS.md`.
4. Create or update the `modules/` note for each area you meaningfully touched.
5. Fix `ARCHITECTURE.md`, `CONVENTIONS.md`, or the entry file if stack, commands, or structure changed. **Edit in place**, and delete anything no longer true.
6. Refresh the `last verified` marker in the entry file.
7. In your final reply to the user, follow Ground rule 7: what changed, how it was verified, what is not done or not verified.

**Skip** the updates for trivial changes that leave the notes true (a typo fix, a rename inside one function). The test: *would the next session behave differently if it knew this?* If not, don't write it, since noise buries the signal.

## Step 5 — Keeping it from blowing up

This is the reason the memory is a folder and not a file. Enforce these limits whenever you touch a file:

| File | Limit | When exceeded |
|---|---|---|
| `DANISH_AI_SUMMARY.md` | ~100 lines | Move detail into `danish_ai_summary/` and leave a pointer |
| `CURRENT_STATE.md` | ~80 lines | It's overwritten, so cut finished items and stale notes |
| `CHANGELOG.md` | ~300 lines | Move the older entries to `archive/changelog-YYYY-MM.md`; keep the last ~15 entries |
| `DECISIONS.md` | ~300 lines | Move superseded decisions to `archive/decisions-YYYY.md`; mark them in place as "superseded by D-0xx" if still relevant |
| `modules/<area>.md` | ~200 lines | Split into smaller areas, or condense |
| `ARCHITECTURE.md` / `CONVENTIONS.md` | ~250 lines | Move area-specific detail into `modules/` |

Rules of thumb:
- Logs (`CHANGELOG`, `DECISIONS`) are the only append-style files. Everything else is edited in place.
- The `archive/` folder is never read by default; the entry file mentions it by name only.
- Condense rather than just delete when rotating: keep a one-line summary of the archived period in the live file if it still matters.
- If the whole folder starts feeling heavy, say so and propose a cleanup to the user.

## Health check (when asked to refresh, or when the notes feel off)

Compare the notes to reality and fix the drift:
- Do the listed folders and key files still exist?
- Do the commands still run, or still exist in the manifest?
- Did the stack change (framework, package manager, major version)?
- Does `git log` since the `last verified` marker show changes the notes don't reflect?
- Does `CURRENT_STATE.md` describe work that's actually finished (or abandoned)?
- Any duplicated or contradictory content between files?

Report briefly what you fixed and what you couldn't verify.

## Edge cases

- **Monorepo:** put a scoped `DANISH_AI_SUMMARY.md` + `danish_ai_summary/` in each package. The root entry file is a short index plus cross-package facts (shared tooling, release process). Read the root one plus the one for the package you're touching.
- **Existing `AGENTS.md` / `CLAUDE.md` / `.cursorrules`:** don't keep two sources of truth. Either migrate the useful parts into this structure and leave a one-line pointer ("See DANISH_AI_SUMMARY.md"), or ask the user which should be canonical.
- **Multiple tasks in one chat:** `CURRENT_STATE.md` tracks the active task. When switching tasks, finish the changelog entry for the old one first.
- **Git (`.gitignore` by default):** in a Git repo, add the generated files to the repo's `.gitignore` unless the user explicitly asks to commit/track them:
  ```gitignore
  # Danish AI Summary
  DANISH_AI_SUMMARY.md
  danish_ai_summary/
  ```
  Leave the patterns unanchored (no leading `/`) so monorepo package notes are ignored too. Create `.gitignore` if missing, avoid duplicate entries, and if any of these files were already committed before, warn the user instead of untracking them silently. Never put secrets in the notes either way.
- **No write access:** read the notes, finish the task, then give the user the proposed note updates in the reply instead of failing silently.
- **Tiny or throwaway repo:** say the full structure isn't worth it and offer just the entry file with `CURRENT_STATE` inline.
- **User declines the notes:** respect it, don't create them, and don't ask again this session.

## Cost-saving habits

- **Always read:** entry file + `CURRENT_STATE.md`. Everything else is on demand. That's the whole point of the split.
- **Read code selectively.** Grep or search for the relevant part of large files instead of reading top to bottom.
- **Load only the tools you need.** Unused tool/MCP definitions cost tokens every turn.
- **Keep the top of the entry file stable.** Prompt caching only discounts identical prefixes; put dates, hashes, and anything volatile at the bottom.
