# ua-plugin — start `reverse-engineering` from a map, not a cold scan

An AI-DLC plugin. When a repo the intent scans carries a machine-produced structural map built by a
tool outside AI-DLC — Understand-Anything writes one under `<repo>/.ua/` — this plugin makes
`reverse-engineering` use that repo's map as an **index** for deciding which files to open, and makes
every claim borrowed from it get confirmed in the source file before it reaches a CodeKB artifact.

Works for a single repo (or the workspace root) and for **multi-repo workspaces**: each repo has its
own map, its own converted files, and its own brief. A multi-repo workspace may instead carry **one
workspace map** — Understand-Anything run once at the folder holding the repos, `.ua/` at the root,
paths `<repo>/...` — which the converter splits into the same per-repo files.

Overlay-only and additive: no new stages, no new artifacts.

## What it installs

| Path | What |
|---|---|
| `<harness>/aidlc-common/stages/inception/reverse-engineering.md` | two spliced fragments: `Step 1b` before the Developer Code Scan, `Step 2b` before the Architect Synthesis |
| `<harness>/tools/ua-code-map.ts` | the converter: turns each repo's finished `.ua/` map into per-repo knowledge files, split per agent |
| `<harness>/knowledge/aidlc-shared/ua-code-map-rules.md` | the rules for treating a map, loaded by every inline and delegated agent |

`stage-graph.json` does not change — the plugin adds no `produces`/`consumes`, because
`reverse-engineering` already produces every artifact a map can inform.

**Step 1b (before Developer Code Scan):** for each repo Step 1 selected for a scan, look for a
finished map, convert it, read its freshness row, and brief that repo's developer — the map as an
index, `.ua/` is not source, and which `ua-*` files describe this repo.

**Step 2b (before Architect Synthesis):** name the same files and freshness row in the brief of the
link that writes that repo's artifacts.

## The converter

The converter runs on **Bun**. A native AI-DLC install does not ship or need Bun, so install it
where the workflow runs (`bun --version`). Without it, Step 1b says so and the stage scans as stock.

```bash
bun <harness>/tools/ua-code-map.ts <repo-dir> [<repo-dir> ...] --workspace <workspace> --space <active-space> [--dry-run]
bun <harness>/tools/ua-code-map.ts <map-root> --workspace <workspace> --space <active-space>   # workspace map
bun <harness>/tools/ua-code-map.ts --record-heads <map-root>                                  # right after the analysis
```

It writes provenance and facts only, one set of files per repo. The repo name is in every file name
and every first heading:

| File | Holds |
|---|---|
| `aidlc/spaces/<space>/knowledge/aidlc-shared/ua-code-map.<repo>.md` | provenance, **freshness** (map commit vs the repo's HEAD at conversion), stack, layer names, tour titles, guides the map run left in `.ua/` (by path), pointers |
| `.../aidlc-architect-agent/ua-architecture.<repo>.md` | layer descriptions, node census |
| `.../aidlc-developer-agent/ua-structure.<repo>.md` | hot files, relationship census, `<prefix>:<value>` tag prefixes, import fan-out, the tour |
| `.../aidlc-product-agent/ua-domains.<repo>.md` | domains in full, flows as a list (steps stay in `domain-graph.json`) |

- **Converting one repo never touches another repo's files**, and two trees with the same directory
  name are refused rather than overwritten.
- **Files from 0.2.0 and earlier** (`ua-code-map.md` etc., no repo in the name) are named in the
  output, not deleted. Delete them once the per-repo files exist.
- **An owner-only map stays owner-only:** when the map file has no group/other permission bits, the
  converted files get none either.
- A slice whose agent is not in the workspace roster is skipped and the run exits 1.
- **Workspace map** (a map root that is not a git checkout and whose nodes sit under child repos):
  split by the first path segment; layers and tour steps keep only that repo's nodes; domains follow
  their steps' files (a domain graph whose steps carry no file paths goes to every repo whole, and says
  so). Each repo's structure file adds **edges across repos** by direction, other repo and edge type.
  A non-git root has no commit, so `--record-heads <map-root>` writes `.ua/repo-heads.json` with each
  repo's HEAD; freshness is measured against it, and reads **unknown** without it. A workspace map can
  also be MERGED from per-repo maps by an outside tool (its `meta.json` then has `mergedFrom`, and its
  `repo-heads.json` holds each repo map's own commit); Step 1b converts such a root only.

Measured on two real maps (a ~170-file SQL repo and a ~11k-file Java repo with a 36 MB graph):
0.2 s, eight files, 136 KB in total. The largest is the Java repo's product slice at 55 KB (10
domains in full, 59 flows) — the product agent loads it in every stage it works on.

## What it deliberately does NOT do

- **It does not replace `reverse-engineering`.** That stage owns the CodeKB store, and the store is
  the only structural surface later stages consume. The store's freshness fingerprint is minted by
  the tool; a hand-written one fails verification.
- **It does not install Understand-Anything** and does not require it. Every step is conditional on
  a finished map; with no map the stage scans as stock.
- **It does not edit an analysed repo's ignore rules.** Git must ignore `.ua/` before the workflow
  starts — through the repo's `.gitignore` or, without a commit, its `.git/info/exclude`
  (`git check-ignore -q .ua/` succeeds either way; AI-DLC's source scan uses git's ignore rules).
  Changing `.gitignore` during the stage changes the source fingerprint, and under a strict policy
  CodeKB publishing then fails with `CODEKB_SOURCE_CHANGED`.
- **It does not restate how to treat a map in the stage.** The fragments say WHERE and WHEN;
  `ua-code-map-rules.md` says HOW.

## Prerequisites (optional) — `prerequisites/`

A plugin cannot carry skills. `prerequisites/` holds the `aidlc-ua-code-map` skill (called `aidlc-external-code-map` before 0.5.0) (how to run
Understand-Anything on each repo and convert the results) and `INSTALL.md`, a procedure for the AI
to follow **after** the plugin is composed: detect the harness, find the plugin's marker in the
stage file, ask, copy the skill without overwriting, and report whether git ignores each repo's `.ua/`.
Neither the builder nor compose reads `prerequisites/` or `tests/` (checked: no file from either
lands in the claude, kiro-ide or codex projection).

## Build, test, install

Built with the engine's current plugin tools (`<tools-dir>` = the engine's `core/tools`). No compose
hook is vendored; the builder injects the bundled one.

```bash
bun <tools-dir>/aidlc-plugin-validate.ts ua-plugin                 # VALID, one compose-hook-absent warning
bun <tools-dir>/aidlc-plugin-build.ts   ua-plugin <harness> <out>  # claude, codex, kiro-ide; Kiro CLI V2 = kiro-v2 (2.11.4+), kiro (earlier)
bun <tools-dir>/aidlc-plugin-test.ts    ua-plugin --install <project-root> --harness <harness>
bun test tests/                                                    # the converter, on synthetic repos
```

Install the projection the host's way (`10-authoring-a-plugin.md` §5). On Kiro, drop the
projection's `.kiro` folder into the project and run
`aidlc engine plugin sync --harness-dir .kiro --plugin-root ./.kiro/aidlc-plugins/ua-plugin`.

Results on 2026-10-21, against AI-DLC `origin/main` (`f8b25cd`) and the v2.11.1 release: validate
`VALID`; test `CLEAN` on Claude Code and Kiro IDE (drops 0, graph compiled, idempotent second
compose); the fragments bind to `Step 2: Developer Code Scan` and `Step 3: Architect Synthesis`.

`graphify-plugin` is an alternative: compose one of the two into a tree.

## Upgrading from 0.3.0

- 0.5.9 (2026-12-05): `prerequisites/INSTALL.md` loses Step 1b. The shared install step now deletes every file in this folder that the zip's `FILES.txt` does not list before sync, on all five harnesses, so the old rules file is gone before this document runs. Upgrading: nothing to remove.
- 0.5.8 (2026-12-05): `prerequisites/INSTALL.md` only. Kiro, Kiro CLI V2 and opencode copies alone mention the old rules file (only they have the step that deletes it); the old skill name is offered for removal only after the new skill is installed or found; the Step 4 leftover checks use `find` instead of shell globs, which zsh reports as an error when nothing matches. No change in stage behaviour. Upgrading: nothing to remove.
- 0.5.7 (2026-11-25): two rules from a 30-run comparison against stock AI-DLC, where an index's gap became a false "nothing calls it" in the requirements and design. Rule 7 of the rules file: a missing node or caller proves nothing; a claim that something does not exist rests on a search of the source, tests and configuration included. The new section "What it leaves out" says what Understand-Anything may drop. The converter adds a **Coverage** table to each orientation file: function nodes with the shortest span and how many span 3 lines or fewer (🔴 when none does), file nodes with no function node, test files in the map against tracked ones, and tracked files with no node by extension (binaries not counted). Measured on two full maps of one Java repo: the first map is flagged (shortest function 10 lines), the rebuilt one is not (4,925 of 3 lines or fewer). Tests added. Upgrading: nothing to remove; the next reverse-engineering run rewrites the orientation files with the new rows.
- 0.5.6 (2026-11-23): the rules file is renamed `external-code-map.md` → `ua-code-map-rules.md`, after the tool, like the run-time files (`ua-code-map.<repo>.md`); the four index plugins now follow one pattern. Unzipping 0.5.6 over an older version leaves the old rules file in the plugin folder, and sync installs both (measured on a kiro-ide tree, 2026-11-23); `prerequisites/INSTALL.md` Step 1b removes it there and composes again (Kiro, opencode). Nothing else changed. `graphify-plugin` no longer shares the rules file's name, so the two would compose together; Step 1 of each `INSTALL.md` still stops on a tree that has both.
- 0.4.0 adds the workspace map (above) and `--record-heads`. Per-repo maps convert exactly as before.
- 0.4.3 accepts `.git/info/exclude` as well as `.gitignore` for ignoring `.ua/`, and the skill
  converts only the root when the workspace map was merged from per-repo maps (`mergedFrom`).
  The fragment text changed, so sync replaces it in
  place; the converter is unchanged.
- 0.5.5 (2026-11-23): the converter escapes backslashes before table pipes in a flow summary, so a summary holding `\|` can no longer break its row in `ua-domains.<repo>.md` (found by GitHub CodeQL, `js/incomplete-sanitization`); test added.
- 0.5.4 (2026-11-20): Step 1b and `external-code-map.md` list finished maps with `find . -maxdepth 3 -path '*/.ua/knowledge-graph.json'` instead of `ls .ua/… */.ua/…`. In zsh (the macOS default) that `ls` printed nothing when no repo folder held a map, so a map at the root was missed. The skill's install check runs one `ls` per pattern for the same reason. Sync replaces the fragment in place; the converter is unchanged.
- 0.5.3 (2026-11-20): Step 1b decides whether git ignores `.ua/` with `git check-ignore`, and says the answer in the developer's brief. In a live Kiro run, 0.5.2's developer read only `.gitignore` and reported `.ua/` as not ignored while `.git/info/exclude` ignored it. The fragment text changed, so sync replaces it in place; the converter is unchanged.
- 0.5.2 (2026-11-16): the converter refuses a `--space` that is not a plain name (no `/`, not `.` or `..`) and refuses to write outside `aidlc/spaces/<space>/knowledge/`, including through a symbolic link at any level of that path or at the output file (dangling or not), and `--record-heads` refuses a link at `.ua/repo-heads.json`; found in the security review's threat model. Five tests cover it.
- 0.5.1 (2026-11-16): the skill's description gives its example requests in English only (the person may still ask in any language); SPDX licence headers on the converter and its tests. Nothing else changed.
- 0.5.0 (2026-11-15): the optional skill is renamed `aidlc-ua-code-map`, after the tool, like graphify's `aidlc-graphify-code-map`; the procedure offers to remove the old folder. Install documents rendered per harness, install record and REMOVE.md, Codex skills in the project's `.agents/skills/`.
- 0.4.4 (2026-11-15): INSTALL.md follows AI-DLC 2.11.4: on Codex, trust the plugin's own hook when Codex asks; doctor's old `tables.md` warning is gone from 2.11.3; ask about an intent in progress even when the files show none. Built and measured on 2.11.4; the Kiro CLI V2 zip is a real V2 build again.

## Upgrading from 0.2.0 or 0.1.0

- 0.1.0 carried the pinned compose hook and `bundle:`. 0.3.0 uses `plugin:` only and no vendored
  hook, and ships the rules file itself (0.1.0 needed an external installer for it).
- Converter output moved to per-repo names. Re-run the converter for each repo, then delete the old
  fixed-name files it lists.
- 🔴 **From 0.1.0, delete `<harness>/tools/ua-code-map.ts` before the first sync.** 0.1.0's compose
  left no ownership record, so sync treats that copy as someone else's file, refuses to overwrite
  it, and rolls the whole sync back (`collides with an existing file this plugin has no record of
  installing`, exit 1). With it deleted, sync installs the new version and replaces 0.1.0's fragment
  in place.
- **From 0.2.0 or 0.3.0** (installed by sync): an unchanged installed tool is replaced. A copy edited
  after install stops the sync (`owned path changed since composition`, exit 1); move it out of the
  way and sync again.
- 0.1.0's external installer also left a `## External Code Map` section in `project.md`,
  `UNDERSTANDING_GUIDE.md` at the tree root and an older rules file under
  `aidlc/spaces/<space>/knowledge/aidlc-shared/`. `prerequisites/INSTALL.md` Step 4 lists what is
  left; delete it once the plugin is composed, or agents read two versions of the rules.

Measured on AI-DLC v2.11.1 (2026-10-26): 0.1.0 → 0.4.0 and 0.2.0 → 0.4.0, with the bundled `aidlc`
binary's `engine plugin sync`.
