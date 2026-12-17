# How we work in this repo

We are not software developers. Claude writes nearly all of the code **and** is the code reviewer;
we don't read diffs. Explain what you did in plain language, and stop to ask before anything risky
or hard to undo.

Two people share this repo from three Windows machines. GitHub is the source of truth.

## Guardrails (enforced, don't work around them)

GitHub's own rules (the organisation ruleset "Protect main", on every repo, admins included) refuse
pushing to `main` without a pull request, force pushes to `main` and deleting it. Once its "Require
status checks" rule is turned on, they also refuse merging a pull request that is missing newer
changes from `main` or whose `latest-main` check (`.github/workflows/latest-main.yml`) hasn't
passed. Only a person changes that ruleset, on github.com.

`.claude/hooks/guard.ps1` and `.githooks/pre-push` block the rest on our computers: committing on `main`,
force pushes to any branch, skipping the git hooks (`--no-verify`, `git commit -n`), and merging a pull request
that is still a draft, has not been reviewed or is missing newer changes from `main`. The guard checks the folder a
command really runs in (`git -C <folder>`, or a `cd <folder>` before it), so that folder must be
written out in full, with no variables such as `$env:TEMP`. If one of them
blocks you, follow its message. Never edit or disable them unless a person explicitly asks.

**When asked to "test the safety checks"** (after setting up a computer, or in a new repo), use the
`test-safety-checks` skill.

## Workflow for every change

1. **Start fresh:** `git switch main`, then `git pull`.
2. **Check for overlap:** we often work at the same time. Run
   `gh pr list --json number,title,body,author,headRefName,isDraft,files`. If someone else's open PR touches,
   or plans to touch, the files or area this change will touch, tell us who and what before
   starting, so we can agree who goes first. A draft PR may list no files yet: judge it by the
   planned files in its body.
3. **Branch and announce it:** run `git switch -c <short-description>` (for example
   `fix-report-totals`) as a command on its own, then `git commit --allow-empty -m "Start: <what this
   change is>" -m "Planned files: <files or area this will touch>"`, `git push -u origin <branch>`
   and `gh pr create --draft --title "<what this change is>" --body "Planned files: <files or area
   this will touch>"`. This early draft PR is how the other person's overlap check sees the work
   while it is being built, and GitHub won't merge it until it is marked ready. If the work mixes something that needs a Thorough review
   (step 8) with other changes, make them separate branches and PRs, so the rest gets the lighter
   review it needs, unless these rules or the repo's About section put them together (a rules
   update, a new repo's first branch, or a repo's one-pull-request-per-sitting rule).
4. **Build** the change. Run it or test it the way this README says, and show us it works.
   The team's shared safety checks (`.claude/hooks/guard.ps1`, `.claude/hooks/guard-tests.ps1`,
   `.githooks/pre-push`, `.github/workflows/latest-main.yml`, the template's entries in
   `.claude/settings.json`, and the skills `.claude/skills/sync-rules/` and `.claude/skills/test-safety-checks/`) are changed only in
   the template (see "Team rules come from the template" below), even when the problem is found in
   another repo. A repo's own checks, such as a job-file check in `tools/hooks/`, are changed in
   that repo, only when a person asks or its About section says to, never so that a job file gets
   through, and with the Thorough review. Before testing such a change, say how you plan to test it
   (with sample files, never real job files) and wait for our OK. In the
   template, a change to the shared checks must pass
   `powershell -NoProfile -ExecutionPolicy Bypass -File .claude/hooks/guard-tests.ps1`, with a new
   case in that file for each command whose answer it changes.
5. **Commit** with a plain-English message, then `git push`. Push after every commit, not just at
   the end, so the work stays visible.
6. **Finish the PR:** write the description to a file in the temp folder (`$env:TEMP`, never inside
   the repo) with the Write tool, so it is plain UTF-8 (PowerShell's `>`, `Out-File` and
   `Set-Content` garble it or add an invisible byte-order mark), then `gh pr edit --title "<final plain-English title>" --body-file <that file>`. The
   description says what changed, why, and how it was checked, for a non-programmer. The title
   becomes the commit message on `main`. It stays a draft until it is approved (step 9).
7. **Catch up with the PR's base branch** (usually `main`): `git fetch origin`, then
   `git merge --no-edit origin/<base>` (not `git pull`, which rebases on some machines and rewrites
   pushed commits). If it reports conflicts, resolve them so both people's changes survive (never
   just keep one side), tell us what overlapped, and finish with `git commit --no-edit`. Re-test,
   push.
8. **Review:** this replaces a human reviewer. Match its depth to the risk of the change, and when
   unsure pick the higher level:
   - **Light** (wording in a README or notes, code comments, colours, labels or layout):
     `/code-review low`, one pass. Never for CLAUDE.md, for notes that hold the repo's rules or that
     its data rules mention (for example pdf-viewer's NOTES.md and SPEC.md), or for anything listed
     under Thorough. In a repo that works with job files, every level also checks that the diff
     adds no job files or other client data (see "Secrets").
   - **Standard** (the default for code changes): `/code-review medium`, or hand the diff to a fresh
     subagent that did not write the code. Fix real problems, then check just those fixes once;
     no repeated full rounds.
   - **Thorough** (CLAUDE.md or any file holding the repo's rules; `.claude/`, `.githooks/` or other
     safety checks; anything touching client or job data, passwords, logins, user data, file uploads
     or anything internet-facing; code or settings that decide which files are saved or changed): `/code-review high`, plus `/security-review` where relevant. When both are needed, start them
     in the same message rather than one after the other (`/code-review high`, plus a subagent
     that runs `/security-review`); together they are one round. Fix every
     real problem and review again until no real problems are left, for at most three rounds in
     all (the first review plus two re-reviews). If the third round still finds a new real problem,
     stop and ask us instead of continuing.
   - **What counts as a real problem:** something that would actually go wrong in how we use the
     repo, such as a wrong result, lost or overwritten work, client data getting out, or a safety
     check misbehaving on the commands we really type. Not real problems: style preferences, and,
     for our own team guardrails only (`.claude/hooks/`, `.githooks/` and these rules, which exist
     so we don't overwrite each other, not to stop attackers), theoretical edge cases, unusual ways
     of typing a command and deliberate attempts to get around them. List those in the approval
     comment instead of fixing them, described in general terms. Anything internet-facing, logins,
     passwords, file uploads and job-file checks are different: there, a way an outsider could get
     in or client data could slip through is a real problem even if it is unlikely.
   - **Re-reviews** after fixing review findings check only the fixes and what they could break,
     not the whole change again. New work, or a merge from `main`, after a review is not a
     re-review: it gets a fresh review of everything new. For the guard or pre-push, add a test
     case for each real problem found (the merge checks that ask GitHub can't be tested offline,
     so say so in the approval comment instead), and have the tests pass after the fixes, before
     re-reviewing.
   - Post the approval as a PR comment (`gh pr comment --body-file <file>`, written to `$env:TEMP` with the Write tool as in step 6). The
     first line must be exactly
     `Claude review: APPROVED for <full commit sha of the PR head>`, followed by a short
     plain-English summary of what was checked (including which review level) and anything we
     should know.
     New commits after approval need a fresh review and a fresh comment.
9. **Merge:** once approved, mark the PR ready with `gh pr ready <PR number>`. Then
   `gh pr merge <PR number> --squash --delete-branch --match-head-commit <approved full sha>`, as a
   command on its own with no quoted text. The one exception is merging in another repo's folder,
   for example a PR in another of our repos while the session is open in this one, or the rules
   sync in the `sync-rules` skill: then a single `Set-Location "<folder>";` (PowerShell) or
   `cd "<folder>" &&` (Bash) goes in front, with that repo's folder written out in full and no
   variables such as `$env:TEMP` (its quotes are the only ones allowed), because the guard refuses
   `--repo`. The sha makes GitHub refuse the merge if anything was
   pushed after the review. A person will be asked to approve it. If the guard says the base branch
   has moved on (the other person merged first), go back to step 7. If GitHub says a required check
   is still expected or running, wait for it with `gh pr checks <PR number> --watch` (usually under
   a minute), then merge again. If that says no checks are reported, try again after a few seconds;
   if there are still none, the PR probably conflicts with `main`, so go back to step 7.
10. **Tidy up:** `git switch main`, then `git pull`.

Before ending a session, commit and push any work in progress to its branch, even if it is unfinished,
so the other person and the other machines can see it.

## Secrets

Never put passwords, API keys or tokens in code or commits. Use a `.env` file (git-ignored) and
keep a `.env.example` with the variable names and fake values. If a secret is ever committed, tell
us immediately so we can change it. Removing it from the code is not enough.

Job and client names, addresses, file names and sheet titles may appear anywhere on GitHub (files,
commits, branch names, PR titles and descriptions, review comments) and on Notion cards. Job files
and other client data still never go in git: plan PDFs, drawings, Topcon and Carlson files,
pictures and other files from a job, survey data, and client contact details. In a repo with a
job-file check, that check refuses job files at commit. A repo
whose own check or About section still refuses names keeps doing so until that repo's own pull
request changes it.

## Bugs, ideas and tasks

Bugs, ideas and to-dos for every repo go on the team's Notion task list, not in GitHub issues, so
we can see what needs doing across all our repos in one place. It is the "Tasks" database on the
Notion page "Task List" (https://app.notion.com/p/c4cac42f75c449fe87fb9598d4fb37ae).

- **One card per bug or idea.** Name it `<command or area> - <what>`. Set List to the closest of
  its options (ask when none fits) and Priority if we said one. Notes is one line on what it is.
  The page says what's wrong or wanted, the cause if known, the proposed approach and its
  limitations, then "Next" with the steps as a checklist and "Where it stands" with dated notes
  (PR numbers, what was found).
- When someone says "put a note on <repo>" or "add a task", that means a card, or a dated note on
  the open card for the same thing. First query the Tasks data source for the command or area
  and read the open matches, so a card isn't made twice.
- Tick Done when the work reaches the people who use it: when it is merged, or, in a repo with
  releases, when it is released.
- Cards may name jobs and clients (see "Secrets"), but job files, other client data (survey data,
  client contact details) and passwords, keys or tokens stay off them.
- No new GitHub issues. This rule wins over any older rule in a repo's About section that says
  bugs or tasks are GitHub issues (that part is updated in its own PR). Issues already open stay
  where they are until a person says to move them.
- If Claude can't reach Notion, it says so and gives the card's text to paste in.

## Team rules come from the template

`True-South-Surveyors/repo-template` is the source of the shared rules. Change rules there first,
never only in one repo. To push them out ("push the new rules to all our repos") or to give an
existing repo the template for the first time, use the `sync-rules` skill, from a session in the
template.

**A new repo made from the template** (any repo other than `True-South-Surveyors/repo-template`
whose README is still the template's team guide and whose `## About this project` is empty; the
template's own README stays the team guide): on its first branch, rewrite the README to be about the project,
ending with the "How we work on this repo" section, and fill in the About section here.

## About this project

### VRS Control Check

This repo hosts **VRS Control Check**, a single-page browser tool the crew uses to check surveyed VRS/GPS points against an engineer's control points and record which adjustment was applied. It is served on GitHub Pages from `index.html` on `main`, so anyone with the link can use it without a GitHub account. A merge to `main` goes live within a minute or two.

#### Who uses it and why

- The owner is Dakota, a surveyor. Field crews shoot the engineer's control monuments with VRS (network RTK). Those shots are stored as `V1`, `V2`, ... points.
- The tool inverses each VRS point to its control point (bearing, horizontal distance, vertical difference = control − VRS). It then tests adjustments that bring the VRS points onto the engineer's control and prints a record sheet modeled on the crew's hand-written "Field Adjustments" sheet.
- **The tool only reports adjustment parameters.** Crews apply the adjustment manually in Carlson Survey / AutoCAD. Never assume the tool writes coordinates back to a job.
- A Carlson/AutoCAD add-in may come later, but the decision (Oct 2026) was a standalone web page.

#### Client and job data rules

- **This repo and its website are public.** Dakota chose this (Oct 2026) as an exception to the team's Private rule, because GitHub Pages on the free plan needs a public repo. Anyone can read every file and every commit. Never commit real job data: no `.crd` files, control `.txt`/`.csv` files, field sheets, client or project names, or real coordinates. The sample job `samples/example-job.vrscheck.json` uses real relative geometry moved to made-up base coordinates. Keep it that way. (The page used to load it on its own as a built-in example; Dakota had that removed in Oct 2026 so the page opens blank.) The file carries `"sample": true`, which stamps EXAMPLE DATA on the sheet and makes loading or pasting real points replace it instead of mixing with it.
- The same goes for GitHub text: branch names, PR titles, PR descriptions and review comments must not name a client, job, job number, file name or sheet title. This is an exception to the team rules, which allow job and client names in our private repos (2026-12-02): this repo is public, so Dakota kept names out of it. This repo has no automated client-data check, so before each push or post (steps 3, 6 and 8), read the diff and that text yourself and keep it generic (for example "fix rotation on record sheet", not a job name). Say in the approval comment that you checked.
- `index.html` is internet-facing, so changes to it get the **Thorough** review. Changes to README wording only can be Light.

#### Hard rules for the code

- **Keep it one self-contained file.** Everything (HTML, CSS, JS) lives in `index.html`. The only external loads are Google Fonts (IBM Plex) and, only when a SQLite-style `.crd` is opened, `sql.js` 1.8.0 from jsDelivr, pinned with an SRI hash (if you change the version, update the hash too). Don't add a build step, framework, or backend.
- **Nothing leaves the browser.** Files are read locally. State is saved to `sessionStorage` (not `localStorage`) under the key `vrs-control-check-v1`, so it survives a refresh but is cleared when the tab closes (a browser that reopens closed tabs or restores the last session can bring it back). Dakota chose this (Oct 2026) so a job isn't left behind on a shared computer. If older versions left a job in `localStorage`, `restore()` loads it into the tab once (unless the tab already has a job) and deletes the `localStorage` copy, so work in progress isn't lost at the changeover. If you change the shape of the saved state, keep `restore()` tolerant of older saves, or bump the key. The one exception is the header's light/dark mode button: only that choice (`light` or `dark`, never job data) is kept in `localStorage` under `vrs-control-check-theme`, so it is remembered between visits on that browser. Until the button is clicked, the page follows the computer's light/dark setting.
- **Naming:** Dakota wants the adjustment terms **Translation / Rotation / Scale** used everywhere in the UI and on the printed sheet. Don't write "shift", "rotate", or "transform" in user-facing text. The job-file actions are **New job**, **Open saved** and **Save for later** (Dakota, Dec 2026; Save for later and Open saved were Save job and Open job, which read as unclear), each with a hover hint saying what it does. They sit in one **Job** menu in the header (Dakota, Dec 2026: the row of loose buttons looked unorganized), which closes on a pick, on Escape or Tab, or on a click elsewhere. Beside it, **Help** is the blue-outlined button with a "?" that starts the guided tour (Dakota, Dec 2026; it was first called Show me how), and the light/dark switch is smaller and set apart at the end.
- The company name on the sheet defaults to "True South Surveyors" (`DEFAULT_COMPANY`).

#### What the tool does

Page sections, all numbered: **1 Points**, **2 Pairs**, **3 Adjustment**, **4 Results**, **5 Compare Saved Adjustments** (filled with the **Save this adjustment** button at the bottom of 3 Adjustment), **6 Record details**, **7 PDF Preview** (the printable record sheet; print → Save as PDF). The Print / Save PDF, Copy table as CSV, Download CSV and Download adjusted points buttons sit at the bottom of 7 PDF Preview, under the sheet (Dakota, Dec 2026; they were at the bottom of 6 Record details). Dakota set this order in Dec 2026, after trying the preview before Record details.

**Help** (header button, Dec 2026; first called Show me how): a guided tour of nine cards (the header, then sections 1 to 7 in order, then the Print button), each outlining the part it describes and dimming the rest of the page (Dakota, Dec 2026: Adjustment comes before Results, and the first card is "Start here", not "Welcome"). Its text is in `TOUR`: keep it in step when a section, button or label is renamed. It teaches the clicks only; the firm's rules (hold limits, file names, decimals) stay in the control SOPs, because this site is public. On an empty page its first card offers to load `samples/example-job.vrscheck.json` (fetched from the same site; it is never loaded over points already on the page). Nothing about the tour is saved.

Layout (Dakota, Nov 2026; changed Dec 2026): sections 1 to 4 sit in two rows of two that share the same column edges, a narrow left column (300–380 px) and a wide right one: Points | Pairs, Adjustment | Results. Side by side, Points and Pairs are drawn the same height. Adjustment stays its own height so it can stay pinned on screen while you scroll Results. Results is drawn at least as tall as Adjustment and grows past it as it fills (Dakota, Dec 2026). Below them, Compare Saved Adjustments, Record details and PDF Preview each run the full width, in that order. Compare Saved Adjustments shows each adjustment's name on its own line with its numbers below. Only the record sheet inside PDF Preview prints: the preview's panel look, heading and buttons are screen-only. On a narrow screen (960 px or less) everything stacks in one column, in that order.

**Inputs**
- PNEZD text/CSV (point, northing, easting, elevation, description). Other column orders can be selected.
- Carlson `.crd` binary. The alphanumeric "New CRD Format2" layout (signature at byte 72) is decoded and verified against a real job: 104-byte header, then 66-byte records of N, E, Z (little-endian doubles), a 32-byte description, and a 10-byte NUL-padded point ID. Z = 0 means no elevation. Numeric-only and SQLite `.crd` variants use a best-guess reader (`parseBinaryCRD`, `parseSQLiteCRD`). If one fails on a real file, ask for a sample, and don't commit it.
- Pairs are suggested automatically by nearest control point within 5 ft (`SUGGEST_FT`).

**Horizontal adjustments** (`S.adj.hm`, solved in `solve()`)
- Translation to one pair (hold a pair).
- Translation (average of the pairs ticked Incl., short for "Include in adjustment"; Dakota renamed this column from "Fit" in Oct 2026).
- Translation + Rotation (translate onto one pair, then rotate about that control point so a second pair's bearing matches the control bearing).
- Least-squares best fit, with optional Scale.
- Manual by points: translation base point → translate-to point; an optional separate rotation base point (blank = same as the translation base); a reference bearing from the rotation base to a V#, and a new bearing to a control point; optional scale.

**Vertical adjustments** (`S.adj.vm`): hold a pair, average, split the difference (`mid`), or manual.

The UI help text for each mode lives in `MODE_HELP`.

**Output:** residuals per pair before and after, a plot, the Compare Saved Adjustments table, CSV download, and the record sheet. The sheet holds project, sub, date, by, point range, notes on the check hub and base pole, and the decision or reason the adjustment was chosen.

#### Field conventions worth knowing

- `V#` = raw VRS shots. `A#` = adjusted copies of `V#` made in Carlson. `D#` = temporary intermediate points.
- Descriptions containing `BP` mark the base pole, and `HUB` (e.g. "CHK HUB") marks the check hub.
- Hand sheets usually round translations to 0.01 ft before applying them. Older sheets truncate distances to 0.01. Some pairs get extra weight ("counted twice") or are ignored. Vertical differences are control − VRS (one older job wrote VRS − control).
- Accuracy check (Oct 2026): the tool was compared against 111 of Dakota's past adjusted jobs. 491 of 499 bearings matched exactly, and every difference traced to the hand sheet or later file edits, not to the tool's math. **Treat the geometry in `solve()` as verified, and don't change the math casually.** If you must change it, re-check that Translation + Rotation still reproduces a known job exactly (use a job from Dakota's own files, never committed).

#### How to run and test it

- Open `index.html` directly in a browser (double-click it). There is nothing to install or build.
- After a change: check the browser console for errors, check the page opens blank, load `samples/example-job.vrscheck.json` with Job, then Open saved, and confirm Results, the plot, Compare Saved Adjustments and the record sheet all render. Check Print Preview. Check a phone-width window too, since crews may open it in the field.
- Dakota is a surveyor, not a developer. Explain changes in plain surveying terms.
