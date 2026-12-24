# AGENTS.md

This file provides guidance to AI coding agents working in this repository.

## What this repo is

`skills` is a personal harness — a collection of **skills** (capability-shaped prompts) that local AI agents can use. It is not an application. There is no build step and no package manager. The only checks are the ones under "Checks" below; don't invent other commands.

Currently, installation is manual: clone the repo, then run the setup script to link the skills into the expected locations. In the future, this may be automated or integrated with npm or a package manager.

```sh
./setup.sh
```

It is idempotent. Run it after adding, removing, or renaming a skill.

## Skill shape

Every skill you add lives at `skills/<name>/` and must contain a `SKILL.md` file and `agents/openai.yaml` (twg* skills are CLI-installed and don't follow this shape). SKILL.md uses YAML frontmatter:

```yaml
---
name: <kebab-case-name> # must match the directory name
description: <one-line summary> # used by agents to decide when to load it
runs_on: [web, local] # where it works: `local` (needs a shell/CLI) or `web` (claude.ai chat) — required
disable-model-invocation: true # optional Claude-specific auto-trigger control

# Provenance — present only on vendored (third-party) skills; see "Third-party skills".
source: <clone-able upstream repo URL>            # presence of `source:` marks a skill as vendored
source_path: <path to the skill within that repo> # optional; omit if repo root
upstream_ref: <commit/tag last reconciled against>
last_reviewed: <YYYY-MM-DD>
---
```

`agents/openai.yaml` contains Codex-facing display metadata. Use `policy.allow_implicit_invocation: false` there for skills that should only run when explicitly invoked.

Skills whose `runs_on` includes `web` are published to claude.ai, so their real files live in `plugins/lio/skills/<name>/` and `skills/<name>` is a symlink to that folder (see "claude.ai plugin marketplace"). Everything else in this file that says `skills/<name>/` holds for them through the symlink.

Supporting files live alongside `SKILL.md` in the same directory (e.g. `marshal/triage-labels.md`, `rubber-duck/ADR-FORMAT.md`). The skill body references them by relative path; agents only read them when the skill instructs them to.

Skills cross-reference each other by name (e.g. `marshal` mentions `to-issues` and `diagnose`). Renaming or removing a skill silently breaks those references — use `rg` before doing so.

## Distribution model (what setup.sh does)

Five destinations, two patterns:

1. **`~/.agents/skills`** — a single parent symlink pointing at this repo's `skills/`. Tools that follow the AGENTS.md convention pick up everything under `skills/` automatically.
2. **`~/.claude/skills/<name>`** — one symlink per skill. Claude Code discovers user-level skills by enumerating this directory, so each skill needs its own entry.
3. **`~/.config/opencode/skills/<name>`** — one symlink per skill, same shape. OpenCode enumerates this directory.
4. **`~/.codex/skills/<name>`** — one symlink per skill, same shape. Codex enumerates this directory.
5. **`~/.gemini/config/skills/<name>`** — one symlink per skill, same shape. Antigravity (app, CLI, and IDE) reads this global directory.

`setup.sh` also reproduces `but agent setup` (see the gitbutler special case below): `scripts/refresh-gitbutler-skill.sh` generates `gitbutler-steering.md` and injects it into `~/.codex/AGENTS.md` and `~/.config/opencode/AGENTS.md`; `setup.sh` symlinks it to `~/.claude/rules/gitbutler.md`.

**TWG (Atlassian) skills** (`skills/twg*`) are gitignored, not committed. If the `twg` CLI is on PATH, `setup.sh` runs `twg skills install --yes`: twg keeps the real copies in `~/.config/twg/skills` and symlinks them into `~/.agents/skills` (i.e. this repo's `skills/`) and some per-agent dirs, and the per-skill linking then fans them out to every agent. `setup.sh` only runs twg once `~/.agents/skills` is its symlink (otherwise twg would create a real directory there and cut off the custom skills), leaves any link that already resolves to the right directory, and prunes dangling `twg*` links. Update them with `twg upgrade` + `./setup.sh`, not by hand.

`setup.sh` reports new symlinks, replaced symlinks (target moved), skipped real directories (won't clobber), and dangling symlinks (point at non-existent paths — usually leftovers from a renamed/removed skill; remove manually — except dangling `twg*` links, which it prunes).

## claude.ai plugin marketplace

The repo is also a Claude plugin marketplace, so claude.ai (chat, Cowork, mobile) can install the web skills straight from GitHub:

- `.claude-plugin/marketplace.json` — marketplace `luther-io`, one plugin entry, `lio`.
- `plugins/lio/.claude-plugin/plugin.json` — the plugin manifest. Its skills show up as `lio:<skill>`.
- `plugins/lio/skills/<name>/` — the real files of every skill whose `runs_on` includes `web`. `skills/<name>` is a relative symlink (`../plugins/lio/skills/<name>`), so `setup.sh` and local agents see no difference.

Rules (the structure check enforces them):

- A skill is in the plugin if and only if its `runs_on` includes `web`. To publish a skill: `git mv skills/<name> plugins/lio/skills/<name>`, then `ln -s ../plugins/lio/skills/<name> skills/<name>`, and add `web` to `runs_on`. To unpublish, reverse it.
- No `version` in `plugin.json` or the marketplace entry: a version pins users to it, and without one every commit on `main` is a new release.
- No `plugins/lio/bin/`: claude.ai refuses a plugin that has a top-level `bin/`.
- The plugin sits in its own folder with real files because claude.ai rejected a plugin at the repo root (luther-io/skills#13); symlinks inside the plugin are untested there.

Claude Code on a given machine takes the web skills one of two ways — never both, or each shows up twice:

- **Symlinks (default):** `./setup.sh` links them into `~/.claude/skills`; edits apply instantly, other machines need a `git pull`. Turn the claude.ai-synced copy off with `claude plugin disable lio@synced`.
- **Marketplace:** `./setup.sh --switch-to-marketplace` adds the marketplace, installs `lio@luther-io`, and removes the `~/.claude/skills` links for the web skills (they become `lio:<skill>`). With auto-update on (`/plugin` → Marketplaces → luther-io), a merge to `main` arrives at the next session start. Later plain `./setup.sh` runs detect the enabled plugin and keep those links out. `--switch-to-marketplace=<path to this clone>` loads the plugin in place, so edits apply without a push. To go back: `claude plugin uninstall lio@luther-io`, then `./setup.sh`.

Either way, local-only skills and the generated `gitbutler` / `twg*` skills are not in the plugin and are always symlinked; OpenCode, Codex and `~/.agents/skills` are unaffected.

One more exception for Claude Code only: `setup.sh` does not link a skill into `~/.claude/skills` when an enabled user-scope Claude Code plugin already ships a skill of the same name (e.g. the `npx skills` Cloudflare bundle next to `cloudflare@cloudflare`), and removes such a link if an earlier run made it. This needs `jq`; without it, or if `claude plugin list --json` fails, `setup.sh` says so and links everything.

## Adding a new skill

1. Create `skills/<name>/SKILL.md` with the frontmatter above (for a `web` skill, create it in `plugins/lio/skills/<name>/` and symlink `skills/<name>` to it).
2. Create `skills/<name>/agents/openai.yaml` with `display_name`, `short_description`, and a `default_prompt` that mentions `$<name>`.
3. Add any supporting files in the same directory.
4. Run the checks below. Both see new files before you commit them.
5. Run `./setup.sh` — it will print `linked   ~/.claude/skills/<name>`.

## Checks

CI (`.github/workflows/checks.yml`) runs these on every push to `main` and every PR. Run the same ones locally first, so nothing gets flagged after it's pushed:

- **`scripts/scan-skills.sh`**: SkillSpector static scan of every skill git tracks or would commit. **Required before committing any change under `skills/`.** It fails when a skill's risk score is above 50 ("DO NOT INSTALL"). Lower-scoring findings don't fail it, but don't add new ones without a reason. Run with `-v` to list them all.
- **`uv run --script .github/scripts/check_skill_structure.py`**: frontmatter, `name` matching the directory, `runs_on`, `agents/openai.yaml`, vendored provenance fields, relative markdown links that point at real files in the repo, and the `lio` plugin holding exactly the `web` skills.
- **`claude plugin validate .`**: the marketplace and plugin manifests load. Not `--strict`: that fails on the missing `version`, which is left out on purpose.
- **ShellCheck** on tracked `*.sh` files: CI only, unless `shellcheck` is installed locally.

The SkillSpector version is pinned once, in `scripts/scan-skills.sh`; CI follows it. To bump it, change the pin there, then update the local install with `uv tool install --force git+https://github.com/NVIDIA/SkillSpector.git@v<version>`. The script warns when the local version doesn't match the pin.

## Third-party (vendored) skills

Skills may be forks of public skill sets vendored into `skills/` and then adapted (currently three, all from mattpocock/skills: `diagnose`, `improve-codebase-architecture`, `rubber-duck`). When vendored, they are **ours now** — we never auto-update them.

When a vendored skill diverges so far that upstream is no longer a useful source of updates (e.g. `to-issues`), de-vendor it: remove the provenance fields from its frontmatter and credit the origin in a line at the end of the skill body instead.

**Why no auto-update:** a skill is instructions an agent *executes* while holding real tools (shell, file edits, MCP), so a vendored skill is third-party *code you run*. Auto-pulling upstream would be an unattended supply-chain channel — upstream changes the prompt, the next agent run obeys it. So upstream is a place we shop on need, not a feed we sync from. (Full rationale in the README "Security" section. Do not "helpfully" automate this away.)

A vendored skill records its origin in the flat top-level frontmatter fields above. The presence of `source:` is what marks a skill as vendored; `rg '^source:' skills/*/SKILL.md` audits them. Bespoke skills have no `source:`.

**Special case — `gitbutler`:** not vendored — generated. `scripts/refresh-gitbutler-skill.sh` runs `but skill install --path skills/gitbutler` whenever the `version:` stamp in `SKILL.md` differs from `but --version`, so the skill always matches the installed CLI. Only `skills/gitbutler/agents/` is tracked; the rest is gitignored. Never edit the generated files. The script runs from `setup.sh`, a Claude Code `SessionStart` hook (`~/.claude/settings.json`), and an OpenCode plugin (`~/.config/opencode/plugins/gitbutler-skill-refresh.js`). This doesn't contradict the no-auto-update rule: the content comes from the `but` binary agents already execute, not from a remote feed. The steering text works the same way: `gitbutler-steering.md` (gitignored) = `but agent setup --print` (the defaults, versioned with the CLI) + `gitbutler-steering.extra.md` (tracked; the wizard's opt-in sections, which `--print` omits). To change which opt-ins you use, edit `gitbutler-steering.extra.md` — the next run picks it up.

### Updating a vendored skill

On need only — when the skill misbehaves, or you want a capability upstream gained. Not on a schedule (staleness here is a correctness annoyance; the update itself is the risky moment).

1. `./update-thirdparty-skills.sh <name>` — read-only: clones upstream, shows the `upstream_ref..HEAD` diff and how far the fork has diverged, and runs `skillspector scan --no-llm` on the upstream candidate. It never writes into `skills/`.
2. Read the diff yourself for injection-style changes a scanner won't flag (new shell, exfil / new URLs, "ignore previous instructions" / permission-broadening, obfuscation, trigger or `description:` changes).
3. Hand-merge the bits you want into `skills/<name>/`.
4. Bump `upstream_ref:` (to the HEAD sha the script printed) and `last_reviewed:`.
5. Run `./setup.sh`.
