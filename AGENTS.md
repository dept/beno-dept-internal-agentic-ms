# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

## What this repository is

The DEPT Agentic Project Standard: the definition of the `.ai/` context folder, the two agents that
generate and maintain it, the phase prompts that drive a migration, and the scripts that install and
validate it in a target repository. It produces artifacts for other repositories; it has no runtime
of its own. `standards/agentic-project-standard.md` is the formal definition.

## Sharp edges

- **The writing rules live in exactly one file.** `standards/writing-rules.md` holds every rule about
  what may be written into `.ai/`, wiring files and skills. Templates, agents, prompts and logic
  files carry a pointer to it and never a copy. Restating a rule there is the failure the rules
  exist to prevent, and a reviewer will treat a second copy as a defect.
- **One fact has one owning `.ai/` file, and the writer needs a map to find it.** The rule is
  `standards/writing-rules.md` §2 and the topic-to-file map is §4b. §4 answers "what does this file
  own"; §4b answers "where does this fact go", which is the question that actually gets asked, and
  the reason duplication kept shipping when only §4 existed. A change to who owns a topic lands in
  §4b, the owning file's §4 row, and the Phase 2 prompt's per-file list, or the three disagree and
  the prompt wins because it is what an agent reads while writing. `scripts/validate.sh` enforces
  the mechanical half: a `## ` heading in two `.ai/` files fails, a repeated command line warns.
- **Every agent is defined twice.** `agents/<name>.agent.md` is the harness-facing wrapper and
  `agents/<name>/logic.md` is the tool-agnostic workflow. A behaviour change lands in both or the
  two drift.
- **Skill layout:** `.agents/skills/` is the source (Copilot, VS Code, Codex and Cursor read it;
  Codex reads only that path), `.claude/skills` is a relative symlink to it (Claude Code reads only
  that path). `.github/skills/` is the standard 1.x layout and appears only as something to migrate
  away from.
- **The command mirrors are generated, and that is why they are not symlinks.** `.claude/commands/`
  and `.cursor/commands/` are built from `.github/prompts/` by `scripts/mirror-claude.sh`: body
  verbatim, frontmatter reduced to `name`, `description`, `argument-hint`. A prompt cannot be
  symlinked the way an agent can, because `agent:` and `model:` are Copilot-only and a link would
  hand the other harnesses a model id they cannot resolve. Before 2.8.0 the migration wrote plain
  copies, which shipped three identical files per prompt carrying `model: "GPT-5 (copilot)"` into
  Claude Code and Cursor (dtnl-pggm-website#399), with nothing rebuilding or checking them.
  `scripts/validate.sh` now compares each mirror's body and frontmatter keys against its source.
- **Nothing else under `.claude/` is a file.** Both other Claude mirrors are relative symlinks:
  `.claude/skills` -> `.agents/skills`, and `.claude/agents/<role>.md` ->
  `.github/agents/<role>.agent.md`. `scripts/mirror-claude.sh` creates and repairs them, and
  `scripts/install.sh` runs it on install and on every `--update`. Agent frontmatter is
  `description` and `name` only: `tools:` is optional in both harnesses and omitting it means all
  tools, so no harness-specific field remains and one file serves both. The rule is stated once in
  `standards/agentic-project-standard.md` -> Claude Code mirrors.
- **An agent is named by its role alone, and reads by its display name.** The file is
  `.github/agents/<role>.agent.md`, mirrored to `.claude/agents/<role>.md`: discovery, maintainer,
  support, no `-agent` suffix on either side. The `name:` value is the display form
  (`Discovery Agent`, `Maintainer Agent`, `Support Agent`), which is what a human sees in both
  pickers while the filename carries the machine-facing role: a name with spaces and capitals
  registers, whatever the documented lowercase convention says. `.github/agents/` stays the source
  because it is the only repository-level location the GitHub cloud coding agent reads.
  `scripts/mirror-claude.sh` renames legacy sources and removes the stale mirror, so an old name
  never survives as a second registered agent.
- **Wiring layout:** `AGENTS.md` is the one authored wiring file and every harness reads it, Claude
  Code through the `@AGENTS.md` import that is the whole of `CLAUDE.md`. The standard generates no
  `.github/copilot-instructions.md`, no `.github/instructions/*.instructions.md` and no
  `.cursor/rules/*.mdc`. `CLAUDE.md` is a real file, in this repository too, never a symlink: a
  write aimed at it follows the link and overwrites `AGENTS.md`, and a Windows checkout without
  symlink support turns the link into a one-line file holding the path. The `.claude/skills/`
  mirror is the separate case, and it is a symlink.
- **`scripts/install.sh` classifies artifacts.** `ARTIFACTS` is the install list and
  `BOOTSTRAP_ONLY` names the subset that exists only to bootstrap an unmigrated project (the migrate
  prompt and its `ms-migration` command, the discovery agent, phase prompts `01`-`04`,
  `graphify-bootstrap.sh`). A project with a `.ai/.meta.yml` never gets those installed or
  refreshed, so a version refresh does not undo the migrate prompt's Phase 5 cleanup. The installer never deletes: that stays the operator's choice.
- **No plugin jargon in shipped content.** Local Claude Code plugins (ponytail, caveman) prefix
  the comments they write with their own name, and `# ponytail: pinned to :latest` shipped in
  `templates/workflows/maintainer.yml` into every migrated repo, where a client reviewer asked what
  it meant (BENO-Optiver-Website #743). Keep what such a comment says and drop the prefix.
  `.github/workflows/no-plugin-jargon.yml` fails a PR whose added lines outside `.github/` carry
  either word; the changelog is exempt so it can describe the removal.
- **A vendored script is scanned by the client's linters, not just ours.** `scripts/validate.sh`,
  `scripts/mirror-claude.sh`, `scripts/gen-dependabot.sh`, `scripts/graphify-bootstrap.sh`,
  `scripts/confluence-adf.py` and `scripts/branch-hygiene.sh` land inside the target repository, so a client pipeline running
  SonarQube treats them as first-party
  source and raises its shell rules on them: single-bracket `[ ]` tests produced a finding per line
  across the 2.7.3 refresh pull requests. Use `[[ ]]`, and prefer the form a generic shell linter
  accepts over the shortest one, because the finding lands on a client's dashboard where nobody can
  explain it.

- **Nothing in `templates/workflows/` is installed by the installer.** `maintainer.yml`,
  `dependabot-auto-merge.yml`, `branch-hygiene.yml` and `stale-pr-slack.yml` are not in
  `ARTIFACTS`, so no `--update` refresh propagates a change to it and every already-migrated repo
  keeps whatever workflow its migration wrote. That is why 2.6.0's default-branch guard was still
  missing from eight client repos weeks later, and why `scripts/validate.sh` asserts the guard
  instead of the installer fixing it. Adding it to `ARTIFACTS` would overwrite a project's tuned
  schedule and cost gate, so a workflow change is applied per repo by hand, and the check is what
  finds the repos that need it.
- **The changelog is repo-only, and the installer enforces that.** `config/standard-version.yml`
  here holds the full release history; the copy vendored into a target repository holds the
  `standard:` header alone, because `validate.sh`, `scaffold.sh` and `install.sh` read
  `standard.version` and nothing else, while the changelog passed 50 KB and every agent session in
  the client repo paid for it. `trim_version_file` in `scripts/install.sh` cuts it at the
  `changelog:` line on every install and `--update`; `prompts/01-install.prompt.md` states the same
  trim for the in-session bootstrap route that never runs the installer. A change to the format of
  those header fields lands in both.
- **A file-layout change is a breaking change.** Bump `config/standard-version.yml` and add a
  changelog entry naming what moved, so a repository migrated under an older version can be told
  what to do.
- **Patch for a fix, minor for a change.** A correction inside an existing artifact is `x.y.Z`
  (`2.7.0` to `2.7.1`); a new artifact or anything a migrated project must act on is `x.Y.0`; a
  file-layout move stays major. The Versioning section of `README.md` states it once.
- **The Confluence pages are governed by two files, and the split is strict.**
  `docs/confluence-page-standard.md` owns structure (which pages, which sections, in what order);
  `docs/confluence-layout.md` owns rendering (block choice per section, heading depth, canonical
  table columns, panels). Neither restates the other, and both are vendored into target repos by
  `scripts/install.sh` and fetched by `prompts/01-install.prompt.md`.
- **Every standard-content change is recorded in the changelog.** `.github/workflows/version-bump.yml`
  fails a PR whose `version` sorts below the base branch's current one, not one that leaves the number
  equal: a change stacks its changelog bullets onto the current unreleased version. See the Versioning
  section of `README.md` for what counts as standard content and how a project reports its version.
- **The version advances per release, not per PR.** The base branch's `version` is the current
  *unreleased* line (this repo tags no releases; production is usually behind it). While it has not
  shipped, every standard-content PR stacks onto it and leaves the number alone, so several merged PRs
  share one version. Do not bump to the next number just because the base already carries the current
  one: `2.8.0` on `main` with prod on `2.7.x` means stack onto `2.8.0`, not open `2.9.0`. The number
  advances only when a new release cycle starts, after the current version reaches production.
- **Every script runs under `set -euo pipefail`.** A `grep ... | head | sed` reader that finds
  nothing exits non-zero, and inside `$(...)` that kills the whole script with no message, skipping
  every later check. End such pipelines with `|| true` when a no-match is a legitimate result.
  Arithmetic has the same edge: `((COUNT++))` returns the status of the value it *read*, so the
  first bump from zero returns 1, and when that bump is the last statement of a function the
  function returns 1 and `set -e` kills the caller. Write `COUNT=$((COUNT + 1))`, which is always
  status zero. This hid every check after the first warning in `validate.sh` until 2.7.6.
- **`scripts/validate.sh` has three modes.** Against a target repository it runs every section.
  Against this repository (no `.ai/`, but `standards/` and `config/standard-version.yml` present)
  it runs the reference-integrity section alone, over this repo's own layout, and fails on a path
  that does not resolve. Against the central context repository (`projects.yml` plus
  `projects/<slug>/.ai/`) it runs itself once per project folder and skips Multi-Client Wiring and
  Reference Integrity, which read files only the project's own checkout has. Check it with
  `bash -n scripts/validate.sh`, run `bash scripts/validate.sh .` here, and run it against a
  locally migrated clone and a clone of the central repository for the rest.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
