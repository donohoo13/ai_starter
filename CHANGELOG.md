# Changelog

Template releases, newest first.
Each entry carries three parts: **what** changed, **why**, and **adaptation notes** for projects whose setup diverges from the shipped defaults.
A release is a git tag (`vX.Y.Z`) on `main` matching the entry heading.
In a project created from the template, this file is template residue: delete it.

## v0.3.0 — unreleased

- **What**:
  - The AI process suite leaves the template: every skill (`sdd-outline`, `sdd-design`, `sdd-plan`, `sdd-task`, `sdd-implement`, `sdd-review`, `tdd`, `render-check`, `design-init`, `stage-for-commit`, `curate-context`), every agent, the SDD document with its `sdd` helper, templates and tests, `.claude/rules/skill-authoring.md`, `docs/skill-quality.md`, and the `process-suite`, `sdd-helper` and `rules-frontmatter` batteries.
    They install at user level from a personal dotfiles repository, for Claude Code and Codex alike.
    Every bullet below that describes a skill, an agent, the SDD document or its helper records how that suite changed before it left; none of it ships.
  - `CLAUDE.md` becomes `AGENTS.md` and keeps only what is true of this project; the rules a user-level context already carries are gone.
  - The nine files under `docs/standards/` are replaced by one, `docs/standards/stack.md`, which holds the stack's own choices (tooling, Tailwind, classic Outlook support).
  - `docs/notes/global-claude.md` is removed.
  - The spec suite is replaced by a five-phase spec-driven development chain: `sdd-outline`, `sdd-plan`, `sdd-task`, `sdd-implement` and `sdd-review` follow `.claude/sdd/spec-driven-development.md` by section, keep state with the `.claude/sdd/bin/sdd` helper (approvals with content hashes, staleness down the chain, structural lint, templates generated from the appendices), and commit their artifacts under `docs/sdd/<slug>/` as `spec.md`, `plan.md`, `tasks.md` and `review.md`.
    `sdd`, `implement-spec`, `review` and `preflight` are removed, with the `builder` and `docs-reviewer` agents only they dispatched.
  - `sdd-implement` orchestrates instead of building: a fresh `implementer` agent (new, `tdd` preloaded, `opus` pinned, dispatched at `effort: high` unless the user names another level) builds each slice from a pointer-only brief and self-checks against the matching `docs/standards/` files.
    The orchestrator brings each `BLOCKED` question to the user, dispatching `skeptic` first for a trunk change the spec did not decide, verifies every report with its own checks, commits each verified slice and any approved trunk change on its own, runs one QA pass before `tasks.md` reaches `done`, and recommends `sdd-review` next in the same session.
    `sdd-review` runs every reviewer in a fresh context on a pointer-only brief, so it needs no fresh session, and builds each fix the user picks through a fresh `implementer`.
    The SDD document's principle 10 follows: the orchestrator commits slice work during Implement, and the user still commits gate artifacts and review fixes.
  - `skeptic` argues a proposed trunk change from its brief instead of the index, since nothing is built until the user approves it.
  - `refine` and the `refiner` and `code-reviewer` agents are removed; `render-check`, a skill only the user can start, now runs `render-checker`.
  - The `[P]` task marker leaves `tasks.md`, its template, `sdd-task` and the helper's lint.
  - `scripts/test/process-suite.battery.mjs` fails CI when the implementer's frontmatter drifts, a skill other than `render-check` or `sdd-implement` names `render-checker`, an agent has no skill naming it, or a tracked file outside `docs/sdd/` and this changelog names a removed skill or agent.
  - `template-sync` and `template-feedback` are removed; a project takes a release by diffing against its `.ai-starter.yaml` base by hand.
  - The `guard-main` and `guard-secret-read` Claude Code hooks, their `settings.json` registrations and `guard-main.battery.mjs` are removed.
    `.husky/pre-commit` now refuses a commit on the default branch (read from `origin/HEAD`, else `main`) and a new `.husky/pre-push` refuses a push to it, letting tags through; `husky-guard.battery.mjs` runs both against a throwaway repo.
    The `Read(...)` deny rules in `settings.json` keep covering secret files.
  - `.claude/rules/skill-authoring.md` drops the 500-line skill body cap: a body is as long as its job needs, and gating or rationale that belongs in a reference file is cut at any length.
    `CLAUDE.md` and the READMEs list skills and agents by name without a count.
  - `tdd` is rebuilt around a discovery reference that finds a repo's test commands and test shapes from its own files, keeps the mocking and good-versus-bad-test references, and adds a report-back contract so the `implementer` records evidence per task.
  - `research-analyst` is dispatched by `sdd-plan` and takes pinned Context7 library IDs; `standards-reviewer` is dispatched by `sdd-review` with the base ref and the commit range.
  - `scripts/test/sdd-helper.battery.mjs` runs the helper's unittest suite, the template drift check and the section-reference check under `pnpm test:scripts`, so CI needs `python3`; `.claude/sdd/templates/` is prettier-ignored so the generated files stay byte-identical to the appendices.
  - `sdd-review` resumes a review an earlier session left open instead of running the reviewers again.
    `review.md` carries one `- Disposition:` line under each conformance gap, correctness finding and standards finding (`open`, `picked`, `fixed`, `declined` or `deferred`), written before any fix is dispatched, and names the reviewed head in `range` by its commit hash.
    A new session reads those records, asks whether to rerun when the branch holds a commit the report does not list, hands unfinished fix work to a fresh `implementer` on the user's word, and continues with the findings still `picked` or `open`; a rerun keeps every decision already made.
    The helper gains `sdd uncommitted [slug]`, which lists every uncommitted path except the spec's own `review.md`, and the review's clean-tree gate and fix check read the tree through it.
    `sdd lint <slug> review` reports a finding with no disposition and one still `open` or `picked`, so `set-status <slug> review accepted` refuses until every finding is decided.
  - `.claude/rules/skill-authoring.md` records the one SDD exception: naming the next phase as the handoff.
  - `BRANDING.md` is replaced by `DESIGN.md` in Google's [design.md](https://github.com/google-labs-code/design.md) format, which `design-init` writes at the root from a template it carries; the payload ships no root `DESIGN.md`.
    Token values move into YAML front matter: colors named by role, each with its `on-` pair, typography roles, radius and spacing scales, and component bindings for a base UI kit, all checked by `pnpm exec designmd lint DESIGN.md` and exportable to Tailwind or DTCG tokens.
    The prose keeps the spec's section order (Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts) and adds Hierarchy & Emphasis, Motion, Imagery & Iconography, Data Visualization, and Voice & Copy as extension sections; Anti-Goals merge into Do's and Don'ts, where every Don't names its Do.
  - `@google/design.md` is a root devDependency, pinned exactly because its spec and CLI are still alpha, so sessions run the linter through `pnpm exec designmd` instead of handing the user a `pnpm dlx` command.
    `curate-context` holds an edit to a filled `DESIGN.md` until that lint reports no errors, refuses a value below its WCAG 2.2 AA floor and names the success criterion, and once an approved edit lands on a `DESIGN.md` that records a Design System link, offers to re-sync that artifact after warning that edits made to it in Claude are replaced.
  - The design doc is now the source of truth for token values and the app's theme CSS mirrors it, the reverse of before; `frontend-styling.md` says so.
  - Positioning and messaging pillars leave the design doc for `docs/company/company-overview.md`; audience, primary job, and promise stay as the Overview's product context.
  - `brand-init` is renamed `design-init`, after the file it writes, and rewritten.
    Its only template lives at `.claude/skills/design-init/references/design-template.md`, with decision tables for target size, reading width, motion timing, units and table styling, and a Claude Design System section.
    It takes `docs/company/company-overview.md` as the authority on audience and voice, plus an optional reference `DESIGN.md` and an optional mood board, now read from `docs/design/moodboard/` instead of `docs/branding/moodboard/`.
    It opens with a brief of what it carries over and replaces, decides identity in five rounds of questions that each lead with a recommendation, asks before it touches a filled `DESIGN.md`, refuses any value below its WCAG 2.2 AA floor, and finishes only when `pnpm exec designmd lint DESIGN.md` is clean.
    It then offers to build or re-sync the project's Design System in Claude from `DESIGN.md`, following the artifact type's own instructions through a new mapping reference, and records the artifact's link in `DESIGN.md`.
  - `CLAUDE.md`, `README.md`, the skills, and the agents name `DESIGN.md` and `design-init` wherever they named `BRANDING.md` and `brand-init`.
  - `pnpm dev` clears `.logs/dev-server.log` before it records the new server's pid, so the log beside a fresh pid is always that run's.
    `node-dev-server.battery.mjs` delays the wrapper's async file I/O, so an ordering that only holds on a fast machine fails every run instead of some CI runs.
  - `check-install.mjs` keeps its pnpm-only gate and its pin-agreement check, and drops the wrong-Node check and the pnpm 10-and-older `engineStrict` deadlock check; its battery shrinks to match.
  - `code-review-settings.battery.mjs` is removed.
  - The `playwright-local` MCP server leaves `.mcp.json`, along with its `settings.json` allow rule and the `.playwright` lines in `.gitignore` and `.prettierignore`.
    The `chrome-devtools` server moves from `chrome-devtools-mcp@1.6.0` to `1.12.0`.
  - `sdd-outline` plays the problem back before its interview and ends the turn until the user confirms or corrects it.
    Section 7 of the SDD document holds the rules: grounding reads how each involved system behaves, the playback marks each distinct problem confirmed or hypothesis, a cause that decides the options is confirmed before any question, the user scopes several problems with the rest under Non-goals and the remainder sized again, and interview options stay at behavior and split per problem.
    Appendix A's Problem and context asks for each distinct problem, and the adversarial review flags a problem that no requirement addresses and no non-goal excludes.
  - A Design phase sits between Outline and Plan, run by the new `sdd-design` skill.
    The spec template gains a `## UI surfaces` section listing each screen, page, view, component or email template once under a permanent ID (`UI-001`), and `sdd-outline` and `sdd-plan` offer a design for a spec that lists one, recording a skip in `design.md`.
    `sdd-design` writes a standalone Claude Design prompt into `docs/sdd/<slug>/design.md`; when the user brings back the approved design's link, it saves the canvas and artboards under `docs/sdd/<slug>/design/`, asks about every listed state no artboard shows and every element no requirement covers, and records the approval.
    The helper tracks `design.md` as a fifth artifact: `set-status <slug> design requested|skipped` records a request or a skip, a repeat request clears the previously recorded design, and `approve <slug> design` records approval.
    `sdd status` reports `2. Design` and names `sdd-design` while a design is requested, approved but changed or stale, or skipped without covering every listed surface; `sdd-plan`, `sdd-task` and `sdd-implement` refuse to start meanwhile.
    The plan builds on the approved design, so a design approved or changed after the plan stales the plan and tasks, and the `implementer` builds a designed surface from the project's tokens and components with the artboards as reference, building nothing recorded as not built.
    The phases renumber to `1. Outline`, `2. Design`, `3. Plan`, `4. Tasks`, `5. Implement` and `6. Validate`, and the SDD document's sections and appendices renumber to match.
  - The approval hash of `design.md`, `plan.md` and `tasks.md` covers the body plus `based_on`, so re-approving one against a changed upstream always records a new hash and stales what builds on it; `spec.md` hashes its body alone as before.
    A design's hash also covers its recorded `version`, so re-recording a changed canvas needs a new approval and stales the plan.
    `set-status <slug> design` on an existing `design.md` no longer refuses when the spec lists no UI surface, so a requested design can still be cancelled after a re-approved spec drops its surfaces.
    A repeat request also clears a skip's `decided_by` and `surfaces`.
    `sdd lint` rejects any bullet under a spec's `## UI surfaces` that is not a `UI-` line with a colon after its ID.
  - The approval hash reads what an artifact's body says and ignores how it is laid out, so an approved artifact that a formatter rewrites, in the pre-commit hook or in an editor, stays approved.
    Line wrapping, indentation, blank lines, table padding, the character that marks a bullet, emphasis, a rule or a fence, ordered-list numbers and backslash escapes in prose no longer count; every word, number and punctuation mark still does, along with heading levels, list items, table cells and the code inside a fence.
    An evidence note that a formatter wrapped onto further lines stays outside the hash with its first line.
    `sdd hash <file>` prints the new hash.
  - Each spec records its base, the branch its feature branch is cut from and merges back into, in a `base` field beside `branch`.
    Git decides it and nobody is asked: `sdd init` records the remote's default branch, read from the `origin/HEAD` the clone records and otherwise from the remote with `git ls-remote --symref origin HEAD`, and `--base <name>` names another for work that does not build on it.
    `sdd status` reports the base, the new `sdd base [slug]` prints it, detecting it the same way for a spec that records none and when no spec matches the current branch, and the new `sdd set-base <slug> [branch]` records the detected or the named base without staling an approval.
    `sdd lint` fails a spec with no base, so none is approved without one, and the user is asked only when git cannot tell.
    `sdd-implement` cuts the feature branch from the base and refuses to commit on it, and `sdd-review` and `render-check` diff against it, in place of each skill's own way of finding a default branch.
  - Git also decides whether a repository's specs are shared or private, and nobody is asked.
    A repository is shared while any checkout of it tracks a file under `docs/sdd/`, a spec or the `.gitkeep` the template ships: spec files live in the current checkout's own `docs/sdd/` and are staged and committed as before.
    Otherwise it is private: the helper adds `/docs/sdd/` to the repository's local exclude file (`.git/info/exclude`), never to `.gitignore`, no spec file is ever staged or committed, and every worktree reads one folder, the main checkout's `docs/sdd/`, so a spec is reachable from any worktree and survives removing one.
    A directory outside git counts as private, and so does a repository with no commits until a file under `docs/sdd/` is staged.
    `sdd status` reports `mode` and the spec folder's absolute path as `folder`, `sdd root` prints the store and the mode in place of its `sdd:` line, `sdd init` says whether to stage, and `sdd uncommitted` ends its count by naming a private folder.
    The skills, the agents and the SDD document take every spec file's path from `sdd status` instead of spelling `docs/sdd/<slug>/` under the current directory, and each step that stages or commits a spec file applies only in a shared repository; `sdd-implement` verifies `tasks.md` against a copy saved before the dispatch where no committed copy exists.
    The helper says on stderr when it edits the exclude file, removes its entry once a file under `docs/sdd/` is tracked, warns when a worktree of a private repository holds a spec folder of its own, and refuses a private repository in which git lists no main checkout.
    `stage-for-commit` never stages a file git ignores.
  - `sdd-implement` asks, at the first start or at a resume that meets a new UI ID, which listed surfaces get a render check, recommending each by criterion: a new surface, an approved design, a layout that changes between mobile and desktop widths, or a color pairing no existing surface uses.
    It records the answer in `tasks.md`'s frontmatter as `render_check` (the approved IDs, or `none`) and `render_check_asked` (every ID asked about), outside the content hash, so the tasks stay approved.
    When every slice is committed and a surface was approved, it dispatches `render-checker` once before QA, puts each failure in the QA script with its evidence, and sends only the failures the user picks to a fresh `implementer`.
    `/render-check` still runs on its own, and `render-checker` accepts either dispatcher.
  - A build keeps a journal, `journal.md` in the spec folder, written only through the new `sdd journal <slug> add|show` helper command.
    The `implementer` records each report there before sending it, and the `sdd-implement` orchestrator records each question it stops on, the user's answer, any decision given unasked, and a `resolved` entry in the same command as each trunk, slice, QA-fix and finish commit, which stages the journal.
    `sdd status` reports the last entry as pending until a `resolved` entry follows it or the phase that wrote it ends, and a resuming session continues from it: it verifies and commits a recorded report, asks a recorded question again without a second `skeptic` or render pass, and hands a recorded answer to a fresh `implementer`.
    A brief names the uncommitted paths a fresh `implementer` inherits, and its report lists them with its own, so the file match in Verify holds for a slice an earlier agent left half built.
    The journal is a file of its own that no approval hash covers, each entry's text sits in a fence the helper writes as Prettier would, and the SDD document's section 5 defines it for any phase to adopt.
  - `ux-standards.md` splits into Floors, the WCAG 2.2 AA success criteria and Core Web Vitals thresholds no project goes below (a 24×24 CSS px target under 2.5.8), and Starting values that `DESIGN.md` decides: a 38×38px target in place of the fixed 44×44px, a `70ch` reading width, 100–300ms motion, feedback timing and data-table styling.
    `frontend-styling.md` and `html-tables.md` replace their unit bans with a principle to use units that scale with user settings and the viewport, keeping the `svh`-first full-height rule as a starting value; `html-tables.md` keeps its markup rules as requirements and labels its styling a starting value, and `frontend-styling.md` holds that a design snapshot or Claude Design markup is a reference, never shipped UI.
    The starting values apply wherever `DESIGN.md` is absent, still holds bracket placeholders, or is silent on a value, and brand decisions stay undecided until `design-init` runs.
    `implementer`, `standards-reviewer` and `render-checker` judge a surface against `DESIGN.md` on that rule, and against the floor wherever a `DESIGN.md` value falls below it.
    `transactional-email.md` keeps its 44×44px CTA target as an email starting value.
  - `.prettierignore` excludes `docs/sdd/*/design/`, so the pre-commit hook leaves a design snapshot byte for byte as it was read.
  - New `docs/standards/ruby.md` holds Ruby conventions for tooling, RBS types and language idioms, with Rails-only rules in their own section.
  - The opt-in macOS kit under `scripts/setup/machine/` is removed, with `machine-install.battery.mjs` and the README's "Setting Up a Mac" section.
  - A finished SDD run has a recorded way back.
    `sdd lint` reports an unchecked task under a checked close-out as an error, so `sdd approve <slug> tasks` refuses a revised list until the slice is reopened, and `sdd-task` unchecks new and changed tasks and their slices' close-outs when it revises a built list.
    `sdd set-status <slug> review accepted` records the tasks' `approved_hash` as the review's `based_on`, so tasks re-approved after a late change make the accepted review stale and `sdd status` reports `6. Validate` instead of `Done`.
    `sdd set-status <slug> review open` reopens an accepted review, which `sdd-review` does for a stale review and, on the user's word, for pull request feedback, taking each item through its triage and fixes.
    `sdd status` prints the review's `based_on` and whether it is current or stale, and a `note` line (`note` in `--json`) naming the next step whenever the review was accepted before.
  - `sdd-review` compares against `origin/<base>` when the remote has that branch, as `render-check` already did.
  - The template's own specs under `docs/sdd/` are removed, and the folder is kept with a `.gitkeep`.
  - Journal entries are abridged: an `answer` records what the user decided and why in a line or two, not their words, since the journal is committed with the spec.
  - One spec is one branch and one worktree from its first artifact.
    `sdd-outline`, started on the base or another shared branch, makes the spec's branch and a worktree for it before it writes the spec, in a shared and a private repository alike, and moves the session there; every later phase works in that worktree, and `sdd-implement` builds in it instead of creating a branch.
    The new `sdd worktree <branch> [--base <name>] [--path <dir>]` does the git: it reports a branch some worktree already has checked out and creates nothing, gives a local branch a worktree, fetches a branch only the remote has and checks it out tracking it, and otherwise cuts the branch from the remote's copy of the base, tracking nothing.
    The worktree is `.claude/worktrees/<branch>` in the main checkout, slashes as dashes, kept out of that checkout's `git status` through `.git/info/exclude` when no ignore rule covers it, or the directory `--path` names.
    `sdd init` refuses on the base of a shared repository, and `sdd status` and `sdd find`, run in a checkout that does not hold a shared repository's spec, refuse and name the worktree that holds it or the branch that commits it.
    `scripts/setup/gwt-add.sh` adopts the worktree the helper made to copy the local files and install dependencies, and, given a branch only `origin` has, checks it out tracking it instead of cutting a new branch of that name from `HEAD`.
    Section 5 of the SDD document holds the rules, including how a session moves into the worktree with Claude Code's `EnterWorktree` tool and without it, and section 14 says how an abandoned spec's worktree and branch are cleared.
  - `.claude/settings.json` turns the `superpowers` plugin off, where it used to turn it on.
- **Why**: the process suite is a way of working, not a project's payload.
  Installed once at user level it serves every repository and both tools from one source, where a copy in each project drifted and had to be carried across by hand.
  A context file that repeats a user-level one costs every session its lines twice, and standards that every project shares belong with the process, leaving a project only its own stack's choices.
  The design restructure gets better results from design sessions.
  Role-named tokens and component bindings give a building session exact values to compose from instead of prose to interpret, and the linter catches broken references and contrast failures before a surface ships.
  `DESIGN.md` is the filename the format's spec and tooling use, and the skill that fills it now carries the same name.
  `pnpm dev` wrote its pidfile before the previous log was cleared, so a reader acting on the new pid could read the last server's output, and the dev-server battery failed intermittently on slow runners.
  The dropped install checks duplicated what mise and pnpm 11's `devEngines` runtime already guarantee, and the code-review settings battery guarded against settings no project adds.
  The spec chain replaces four skills that each held part of the lifecycle with one document and one state helper, so a phase cannot start on a stale or unapproved upstream and a fresh session resumes from the committed artifacts alone; `preflight` went with it because `sdd-review` covers the review, the fixes and the PR draft while the user keeps the push.
  A review wrote `review.md` and left it uncommitted until acceptance, so its own fix check met a path no agent reported and a new session's clean-tree gate stopped on that file, while the user's picks lived only in the conversation; an interrupted review could only start over.
  Building in the session that invoked `sdd-implement` carried the whole build in one context and checked each slice in the context that wrote it; a fresh agent per slice builds from the approved artifacts alone, and an orchestrator that did not write the code verifies it before committing.
  An `implementer`'s report, a `BLOCKED` question and the user's answer to it lived only in the orchestrator's conversation, so a session that ended after a report, mid-slice or mid-question left the next one checked tasks and a dirty tree with no report to verify, no account of the files it inherited, and no record of what the user had decided.
  `refine` rewrote finished code to the standards `sdd-review` then judged again, so standards now hold inside each slice and the review is the single pass; render passes are slow and token-heavy, so one runs only when the user starts it or picks its surfaces at build start.
  The `[P]` marker had no consumer once slices build one at a time, and the battery keeps the suite's structural rules from drifting the way the skill counts did.
  A git hook guards every commit and push, from any author or tool, where the Claude Code hooks guarded only Claude's Bash calls and parsed shell text to do it.
  `chrome-devtools` covers what `playwright-local` did in a render or debug pass and adds performance traces, Lighthouse audits and network bodies, so a second Chromium driver only split sessions across overlapping tools and cost a ~100MB browser download on first launch.
  `chrome-devtools-mcp` 1.11.0 and later read a machine-level `~/.config/cd4a/config.json`, so one file can point every project's server at a chosen browser binary without a per-project flag.
  An outline session grounded in the code and went straight to solution-level questions without saying the problem had three distinct causes, so the user could not answer them with confidence.
  The grounding stayed in the session, the brief's framing went unchecked, and the options rested on an error source nobody had read up on.
  No phase requested or recorded a UI design, so implementers decided layout and flow mid-build, behavior a design implied bypassed the spec, and nobody saw a layout until QA; the Design phase puts an approved, committed design in front of the plan.
  A design, plan or tasks re-approved with an unchanged body against a changed upstream kept its old hash, so everything built on it still read current.
  The hash covered the body byte for byte, so the pre-commit hook's Prettier pass over a just-approved artifact, which pads its tables and puts a blank line after a heading that lacks one, made the artifact read as changed, staled everything built on it and returned the run to Outline until the user approved again what they had not changed.
  Formatting an artifact before its approval would not have held in every repository: the helper cannot know which formatter a repository runs, an editor can reformat a file no hook ever sees, and Prettier's Markdown output is not always stable under a second pass.
  `sdd-review` read the default branch from `origin/HEAD` and then a local `main` or `master`, `render-check` from `origin/HEAD` and then the remote, and `sdd-implement` by no stated method, and no spec recorded the answer, so in a repository whose work merges into `staging` the commit guard could pass on `staging` and the review and the render check could diff against different branches.
  Spec files were always tracked, so the chain could not run in a repository whose history must not carry them; kept out of git by hand, a spec lived in one checkout only, where no other worktree could read it and `git worktree remove` deleted it without asking, since git discards ignored files with the worktree.
  The standards hard-coded values such as a 44×44px target and a px ban that each project's design system should own, so they overrode it; only the WCAG 2.2 AA floors stay fixed, and `DESIGN.md` is the one home for every other value.
  A scaffold at the root and a copy in `design-init` drifted apart, so one template in the skill and a lint-clean finish leave a project with either a complete `DESIGN.md` or none, and the Design System in Claude is built from that file so mockups use the project's own tokens.
  The skill body cap had no reliable measure and pushed skills to trim guidance that served quality.
  Ruby projects created from the template had no conventions for tooling, types or idioms.
  The machine kit leaves because one Mac's setup is personal, not project payload, and a dedicated dotfiles repository now carries it.
  A task added to a built slice was never built, because `sdd-implement` resumes at the first unchecked close-out, yet it kept `tasks.md` from reaching `done`; and an accepted review survived every later change, so a rebuilt run read as done without a second review and pull request feedback had no phase to go to.
  The template's own two specs leave because they predate the recorded base and the review dispositions, and a new project should not inherit another project's specs.
  `sdd-outline` wrote, approved and staged a shared repository's spec on whatever branch it started on, usually the base, because `sdd init --branch` only recorded the feature branch's name and `sdd-implement` created the branch four gates later.
  The pre-commit hook refused each gate commit on the base, a repository without that hook took the commit there, and the worktree `sdd-implement` then cut from the base held none of the staged files, so `sdd status` in it found no spec; up to four approvals sat uncommitted on the wrong branch of one machine.
  `gwt-add.sh` cut a new branch from `HEAD` when the branch existed only on the remote, so a spec pushed from one machine would have been forked, not picked up, on another.
  `superpowers` brings a development process of its own: a session-start hook that asks for a skill before any response, and skills for brainstorming, planning, test-first work and review that fire at the same moments as a process installed at user level.
  Two processes answering one request is worse than either, and the process is no longer the template's to choose.
- **Adaptation notes**:
  - A project that keeps the suite keeps its own copies and takes none of this release's removals.
    One that moves to a user-level install deletes `.claude/skills/`, `.claude/agents/`, `.claude/sdd/` and the three batteries, renames `CLAUDE.md` to `AGENTS.md`, and names its worktree setup script in that file, since the user-level skills run one only when the context file names it.
    Specs already under `docs/sdd/` are read unchanged.
  - A project that edited a file under `docs/standards/` keeps that file; a repository standards file with a name the user-level set does not use adds to it.
  - A `docs/specs/*.md` spec in flight finishes under the old skills before taking this release, or is outlined again with `sdd-outline` into `docs/sdd/<slug>/`; nothing migrates it.
  - A project that edited `sdd-implement` reapplies its edits to the orchestrator, or to `implementer` when they concerned how a task is built.
    One that used `refine` gets standards checks inside each slice, QA at the end of `sdd-implement`, and render passes through `/render-check`; `git grep -E 'refine|refiner|code-reviewer'` finds project files that still name the removed pieces.
  - A `tasks.md` in flight that marks tasks `[P]` still lints; the marker is now plain title text, so drop it.
  - A project that wants a different build model or effort edits `model:` in `.claude/agents/implementer.md`, or names the effort when it starts `sdd-implement`.
  - A build in flight needs no migration: a spec folder without a `journal.md` resumes as before, and the journal starts at the next report.
    A project that edited `sdd-implement` or `implementer` carries the journal steps across with its edits, and one that keeps `docs/sdd/` out of git treats the journal as it treats `tasks.md`.
  - A project deletes `sdd`, `implement-spec`, `review` and `preflight`, first carrying any edits it made to them into the `sdd-*` skills.
  - A project deletes `.claude/hooks/` and the `hooks` block in `.claude/settings.json`, adds `.husky/pre-push`, and adds the default-branch check at the top of its own `.husky/pre-commit`; a project whose pre-commit runs lint-staged keeps that line below the check.
  - CI runners need `python3` for the new battery; a project without Python deletes `scripts/test/sdd-helper.battery.mjs` and runs `python3 -m unittest discover -s .claude/sdd/tests` by hand.
  - Project-owned files that name the removed skills (nested `CLAUDE.md` files, project rules) need the same rename; `git grep -E 'implement-spec|preflight|/review'` finds them.
  - A filled `BRANDING.md` has no `DESIGN.md` beside it when this release is diffed, since the payload ships only `design-init`'s template.
    Port its decisions into a root `DESIGN.md` started from `.claude/skills/design-init/references/design-template.md`, or run `design-init` with its decisions as context: values into the front matter, positioning and messaging pillars into `docs/company/company-overview.md`, anti-goals into Do's and Don'ts.
    Then run the lint and delete `BRANDING.md`.
  - A project replaces `brand-init` with `design-init`, carrying across any edits it made.
    A project that deleted `brand-init` after filling its brand doc sees `design-init` as a new skill: take it to run the interview against the new template, or skip it and port by hand.
  - The devDependency adds about 90 packages to the install; a project that ships no UI drops it with `pnpm remove @google/design.md`.
  - Move an existing `docs/branding/moodboard/` to `docs/design/moodboard/`, along with any `.gitignore` line for it.
  - Theme CSS whose token values differ from `DESIGN.md` is now the drift: reconcile it to the file, for instance by generating it with `pnpm exec designmd export --format css-tailwind DESIGN.md`.
  - Project-owned files that name `BRANDING.md` or `brand-init` (nested `CLAUDE.md` files, project rules, specs in progress) need the same rename; `git grep -E 'BRANDING|brand-init'` finds them.
  - A project that edited `scripts/dev/node-dev-server.mjs` merges on the three lines that open the log.
  - A project still on pnpm 10 or older loses the preinstall stop on an `engineStrict` and `devEngines` pairing: turn `engineStrict` off, or get onto the `packageManager` pin with `mise install`.
  - A project that deleted its `devEngines` block and skips mise no longer gets a hard stop on the wrong Node; `doctor.sh` still warns on drift during `prepare`.
  - A project that adds `Skill` denies, `disableBundledSkills`, or `skillOverrides` to `.claude/settings.json` has nothing left to flag a block on `/code-review`, which `review` and `preflight` run; confirm it still runs after such an edit.
  - A project whose own skills, agents or scripts drive `playwright-local` keeps its stanza, allow rule and `.playwright` ignore lines; `git grep -i playwright` finds what still names it.
    Otherwise delete the local `.playwright/` directory, which held that server's browser profile.
  - A project that passed flags to `chrome-devtools` carries them onto the new pin, or moves machine-specific ones such as `executablePath` into `~/.config/cd4a/config.json`.
  - A project that edited `sdd-outline` or section 7 of its SDD document merges the playback step and the interview rules by hand, then runs `.claude/sdd/bin/sdd templates sync` and `.claude/sdd/bin/sdd check-refs`.
    Specs already drafted still lint, since no heading changed.
  - A project with a filled `DESIGN.md` keeps it and skips the root scaffold's deletion, which only changes what a new project starts with; `design-init` now asks before it revises a filled file.
  - A project with specs in flight re-reads `sdd status`, since every phase from Plan on shifted by one (`2. Plan` is now `3. Plan`) and the SDD document's section numbers moved with them.
    A spec without `## UI surfaces` still lints and never meets the Design phase, and a build in flight whose spec lists a surface gets the render-check question at its next `sdd-implement` resume.
    A project that edited the SDD document or its skills merges the renumbering, then runs `.claude/sdd/bin/sdd templates sync` and `.claude/sdd/bin/sdd check-refs`.
  - An artifact approved under an earlier helper keeps its recorded hash and still reads current while its body is byte for byte what was approved, so nothing needs re-approving.
    Until its next approval a formatter pass over it still makes it read as changed, once; that approval records the new hash, and what builds on it is refreshed against the new hash as after any re-approval.
    Fenced code still counts character for character apart from its whitespace, so where Prettier rewrites a fenced block in a language it knows, the artifact reads as changed: a project that meets this formats the artifact before its approval gate, or adds its spec folder to `.prettierignore`.
    A project that edited the helper's hashing merges `wording`, `body_as_written` and `is_current_approval` by hand, then runs `python3 -m unittest discover -s .claude/sdd/tests`.
  - A spec written before the `base` field records none: `sdd status` prints `base: ?`, `sdd lint <slug> spec` reports an error, and `sdd-implement` records the detected base at its next start.
    `.claude/sdd/bin/sdd set-base <slug>` records it by hand; the approval stays current.
    A project whose work merges into a branch other than the remote's default passes `--base` to `sdd init`, or runs `sdd set-base <slug> <branch>`.
    A clone that records no `origin/HEAD` makes the helper ask the remote over the network; `git remote set-head origin --auto` records it once.
    A project that edited `sdd-outline`, `sdd-implement`, `sdd-review`, `render-check` or the SDD document merges the base wording by hand, then runs `.claude/sdd/bin/sdd templates sync` and `.claude/sdd/bin/sdd check-refs`.
  - A project that tracks nothing under `docs/sdd/` is private from its next helper run: an existing spec folder is ignored through `.git/info/exclude`, and its worktrees read the main checkout's folder, so a spec folder inside a worktree moves there by hand.
    To keep committing specs, commit an empty `docs/sdd/.gitkeep` before the first spec, with `git add -f` once the helper has ignored the folder; specs written while private stay in the main checkout's folder as untracked files.
    A project that keeps `docs/sdd/` out of git through its own `.gitignore` line keeps that line, and the helper adds no exclude entry.
    Scripts that read the `sdd:` line of `sdd root` read `store:`, and ones that matched the closing line of `sdd uncommitted` match its `N uncommitted paths` prefix.
    A project that edited the `sdd-*` skills, `render-check`, `stage-for-commit`, the agents or the SDD document merges the `folder` and `mode` wording by hand, then runs `.claude/sdd/bin/sdd check-refs`.
  - A `review.md` still `open` needs a `- Disposition:` line under each finding, and a `range` that ends at the reviewed commit, before `sdd-review` can resume or accept it; one already `accepted` needs nothing unless it is linted again.
    A project that edited `sdd-review` or section 13 of its SDD document merges the Resume step and the disposition rules by hand, then runs `.claude/sdd/bin/sdd templates sync` and `.claude/sdd/bin/sdd check-refs`.
  - A project that pinned or quoted `ux-standards.md` values in its own rules, such as the 44×44px target or the px ban, re-reads the split between Floors and Starting values: a value above its floor now belongs in `DESIGN.md`, and only the floor is fixed.
  - A project that extended the process battery's allowlist of skills naming `render-checker` adds `sdd-implement` to it.
  - A project that edited `.prettierignore` adds the `docs/sdd/*/design/` line.
  - `ruby.md`'s `applies-to:` globs match Ruby files and `mise.toml`, so a project without Ruby deletes it to keep it off `mise.toml` changes.
  - `scripts/setup/machine/` and `scripts/test/machine-install.battery.mjs` are gone: a project that used the kit keeps its own copy of both or deletes them, and files the kit already installed on a machine (`~/.config/zsh/ai-starter.zsh`, `~/.config/git/ai-starter.gitconfig`, `~/.config/mise/conf.d/ai-starter.toml`, `~/.claude/rules/ai-starter.md`) stay until removed by hand.
  - A `review.md` accepted under an earlier helper has no `based_on` and still reads `Done`; reopening it and accepting it again records one.
    A `tasks.md` already approved with an unchecked task under a checked close-out fails `sdd lint` at the QA step of `sdd-implement`: uncheck that close-out and resume.
    A project that edited `sdd-review`, `sdd-task` or `sdd-implement` merges the Reopen section and the revised resume and revision lines by hand, then runs `.claude/sdd/bin/sdd check-refs`.
  - `docs/sdd/` ships with only a `.gitkeep`: a project that wants its own specs committed keeps that file, and one that kept the template's two example specs deletes them by hand.
  - A spec outlined before its branch existed has no worktree, and `sdd-implement` makes the branch at its next start, asking first.
    In a private repository it runs `sdd worktree <branch> --base <base>`.
    In a shared repository the spec's files sit in the checkout they were outlined in, so it runs `git switch -c <branch>` there, which carries uncommitted files along, and has the user commit the staged artifacts before the first dispatch; where earlier gate commits landed on a local base, the new branch carries them and moving the base back is the user's.
    A session started in the main checkout of a shared repository now gets a refusal from `sdd status <slug>` that names the spec's worktree, where it used to read the spec as missing.
    A project that keeps worktrees outside `.claude/worktrees/` says where in its context file, and the skills pass that as `--path`; one with its own worktree script names it in place of `scripts/setup/gwt-add.sh` in `sdd-outline`, `sdd-implement` and section 5 of the SDD document, and one with none deletes that line.
    A project that edited `sdd-outline`, `sdd-implement` or the SDD document merges the branch steps by hand, then runs `.claude/sdd/bin/sdd check-refs`.
  - A project that works with `superpowers` keeps its `enabledPlugins` line at `true` and takes nothing from this change.
    To turn it back on in one checkout only, set it to `true` in `.claude/settings.local.json`, which outranks the project file.

## v0.2.0 — 2026-10-22

- **What**:
  - `sdd` opens with a read-only reconnaissance that presents a touch map before the first question, then interviews in rounds of three or four coupled questions instead of one per turn.
    Its lenses run in order, product, engineering, then design, in place of the weighted parallel lenses, and every lens is accounted for: Product and Design keep a one-line disposition when they do not apply.
    The spec template drops the `†` user-driven marker, adds a blast-radius line to Architecture, renames `References` to `Touch Map` with each path's role, current shape, and risk, and moves `Sources` under `Evidence`.
    `implement-spec` and `refine` run the render pass for a spec whose Design Requirements name a surface rather than a one-line disposition, and `builder` plans against the Touch Map.
  - New `review` skill and `standards-reviewer` agent: `/code-review` for correctness beside a legibility and usability review against `CLAUDE.md` and the matching `docs/standards/` files, reported once, with fixes made only on the user's pick and the commit left to the user.
    `preflight` stays, labeled beta, and drops its "review this before I open a PR" trigger so plain review requests route to `review`.
  - New `docs/standards/code-legibility.md`, a keyless standard for names, function size, control flow, and tests as documentation, read by every agent that judges code.
  - New opt-in macOS kit under `scripts/setup/machine/`: `install.sh` with a Brewfile and zsh, git, mise, Zed, and Chrome configs, plus a personal working agreement installed to `~/.claude/rules/`, covered by `machine-install.battery.mjs`.
  - `CLAUDE.md`'s Development section gains one rule: never hand-edit a file marked as generated; change its source and regenerate.
- **Why**: the interview changes, the review skill, the working agreement, and the generated-files rule come from running the suite daily on a second machine.
  A code-first reconnaissance and grouped questions grounded interviews in facts and cut the context switching between answers, and ordered lenses read better than weighted parallel ones.
  `review` and `preflight` ship side by side so the report-then-wait review and the autonomous one can be compared on real branches.
  The machine kit carries one Mac's setup to the next through the same release channel as the rest of the payload.
  A hand edit to a generated file is lost silently at the next regeneration, so that rule has to hold while code is written, not when it is reviewed.
- **Adaptation notes**:
  - Rename `## References` to `## Touch Map` in any `ready` or `in-progress` spec, since `builder` now plans against the Touch Map; `†` marks in older specs are plain text that nothing reads.
  - `code-legibility.md` carries no `applies-to:` key, so `refiner` and `code-reviewer` now hold every change to it as well; give it globs to narrow it, or delete it to opt out.
  - A project that edited `preflight`'s description merges on its first line; a project that removed `preflight` skips that file.
  - The machine kit never runs on its own, and `claude/rules/ai-starter.md` holds personal preferences: delete `scripts/setup/machine/` in a repository others share.

## v0.1.0 — 2026-10-06

- **What**: the baseline.
  Versioning restarts here; every earlier tag is retired and earlier history lives only in git.
  The payload as of this entry:
  - **Skills** (`.claude/skills/`): the pipeline is `sdd` → `implement-spec` → `refine` → `preflight`, each user-invoked.
    `sdd` interviews and writes a spec to `docs/specs/`.
    `implement-spec` builds it through one fresh agent per slice to a working, validated, render-checked `built` state.
    `refine` makes any branch right against `docs/standards/`, with or without a spec, and runs the one human QA pass on the final code before flipping a spec to `done`.
    `preflight` proves a finished branch through adversarial code and docs review, with Claude Code's `/code-review` beside `code-reviewer`, and full validation, then pushes and opens its PR without waiting for a yes once nothing is left for the user to decide; the PR's Risk section gives a level and the trunk evidence behind it.
    `tdd` holds the test-first discipline and needs nothing from the user, allowing tests to be restructured but never weakened in a refactor.
    `stage-for-commit` hands back a commit for small changes, `curate-context` governs context-file edits, and `brand-init` fills `BRANDING.md` once.
    `template-sync` pulls a newer template release into a project, using the release in `.ai-starter.yaml` as the common ancestor so untouched files stay untouched and project edits are three-way merged, with every conflict left to the user; `template-feedback` files a template defect as an issue on the template's repository after verifying it against the latest release, checking for duplicates, and scrubbing anything private.
  - **Agents** (`.claude/agents/`): skills that write or judge code orchestrate from the main session and dispatch that work to named agents briefed only from artifacts, so no author or reviewer shares a context.
    `builder` writes one spec slice and `refiner` brings a change up to standard, both with `tdd` preloaded; `render-checker` drives the running app for both orchestrators.
    A trunk change the spec did not decide is argued by `skeptic`, on whether it should exist, beside `code-reviewer`, which also reviews a staged change and lists trunk touch points with consumer counts.
    `code-reviewer` and `docs-reviewer` serve `preflight`, and `research-analyst` serves `sdd`.
  - **Rules** (`.claude/rules/`): skill authoring, a path-scoped rule that caps a skill body at 500 lines.
    Implementer-critical rules (pnpm only, the Node pin, email templates built to their standard from the first line) are condensed into `CLAUDE.md`.
  - **Standards** (`docs/standards/`): UX floors, frontend styling, HTML tables, transactional email, JavaScript and TypeScript, agent-facing script output, and design principles, each scoped by `applies-to:` globs and read by path rather than auto-loaded, so standards reach the code at judgment time instead of crowding every implementing session; `rules-frontmatter.battery.mjs` checks both scopes.
  - **Guards**: `guard-main` keeps AI commits and pushes off the default branch, `guard-secret-read` keeps secret files out of commands, and `.claude/settings.json` carries the permission and secrets registry; `code-review-settings.battery.mjs` fails when that file would block the bundled `/code-review` preflight runs.
  - **Lineage**: `.ai-starter.yaml` records the template repository and the release a project last synced to, shipped in the payload so every new project starts with the right base; `ai-starter-version.battery.mjs` checks its shape and, in the template repo, that it matches `package.json`.
  - **Toolchain**: pnpm and Turborepo, with Node and pnpm pinned in `.nvmrc` and `package.json` and read by mise through a version-free `mise.toml`; the `preinstall` guard enforces the pins.
  - **CI**: one `checks` job on every PR and push to `main` running `format:check`, `lint`, `typecheck`, `test`, and `test:scripts`.
  - **Context**: `CLAUDE.md`, a bracketed `BRANDING.md` scaffold, and a five-section PR template whose Risk section tells the human reviewer where to look.
- **Why**: the template changed so much across its earlier versions that walking their entries no longer helps anyone adopt it, so it restarts at a pre-stable 0.x that says breaking changes may land in any minor release.
- **Adaptation notes**: a project created from any earlier version re-adopts from this baseline rather than applying old entries one by one.
