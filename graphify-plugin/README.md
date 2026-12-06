# graphify-plugin — start `reverse-engineering` from a Graphify map

Lets `reverse-engineering` (2.1) start from a map built by **Graphify**
(<https://github.com/Graphify-Labs/graphify>), which writes it to `<repo>/graphify-out/graph.json`.

🔴🔴 **A tree takes exactly ONE code-map plugin.** Two of them would hand the Developer two indexes
with two provenance chains at the same anchor. Nothing in compose enforces it — each plugin owns its
own sentinel — so it is a decision, and it belongs to whoever applies the tree. `README.md`
lists what is available and the prerequisite installer refuses a tree that carries two.

## Scope: Kiro (IDE and CLI) and Claude Code

The contribution prose uses `{{HARNESS_DIR}}`, which compose substitutes, so the converter and
rules-file paths it prints are right on either harness.

## What it installs

Three things, all additive:

| what | where it lands |
|---|---|
| two fragments in `reverse-engineering` (Inception): `Step 1b` before the Developer Code Scan, `Step 2b` before the Architect Synthesis | `<harness>/aidlc-common/stages/inception/reverse-engineering.md` |
| the converter `graphify-map.ts` | `<harness>/tools/graphify-map.ts` |
| the rules for treating a map, loaded by every inline and delegated agent | `<harness>/knowledge/aidlc-shared/graphify-code-map-rules.md` |

No new stages, no new agents, no new scopes, no sensors. `stage-graph.json` does not move: the
contribution adds no `produces`/`consumes`.

Works for a single repo (or the workspace root) and for **multi-repo workspaces**: each repo has its
own map, its own converted files, and its own brief.

**Step 1b (before Developer Code Scan):** for each repo Step 1 selected for a scan, look for a
finished map, convert it, read its freshness row, and brief that repo's developer — the map as an
index, `graphify-out/` is not source, and which `graphify-*` files describe this repo. A repo
without a map gets a brief to ignore any `graphify-*` files left in the space knowledge.

**Step 2b (before Architect Synthesis):** name the same files and freshness row in the brief of the
link that writes that repo's artifacts.

## What it deliberately does NOT do

- **It does not install Graphify.** That is the user's move and it is deliberately theirs — the
  tool is theirs to own, upgrade and trust. `uv tool install "graphifyy[pdf,office,mcp]==0.9.54"` is the
  documented route; extras beyond the base are what add PDF, Office and MCP support. The version is
  pinned to the one the converter was measured against (schema notes below); a later version may
  change the output format, so upgrade deliberately and re-run the converter tests after.
- **It does not run `graphify kiro install`.** That command writes `.kiro/skills/` **and
  `.kiro/steering/graphify.md`**, and Kiro loads every file under `.kiro/steering/` always and
  unscoped. In an AI-DLC tree that directory holds exactly one file (`aidlc-active-memory.md`), so
  an extra always-on instruction there would reach all 33 stages outside the channels this
  framework governs. This plugin wires the same intent through the governed channels instead.
  ⭐ Kiro is also the one platform Graphify installs **no** tool hook for — the `PreToolUse`
  interception it ships for Claude Code, Codex, OpenCode and Gemini CLI does not apply here, so
  there is nothing competing with the stage protocol's own first-tool-call discipline.
- **It does not replace `reverse-engineering`.** That stage owns the CodeKB store and the store is
  the only structural surface later stages consume.
- **It does not restate the rules for using a map in the stage.** The fragment says WHERE and WHEN;
  `graphify-code-map-rules.md` says HOW.
- **It does not edit an analysed repo's `.gitignore`.** `graphify-out/` belongs there before the
  workflow starts; changing it during the stage changes the source fingerprint, and under a strict
  policy CodeKB publishing then fails with `CODEKB_SOURCE_CHANGED`.

## 🔴 Measured schema notes — what the converter is built on

Measured from Graphify 0.9.54's own output on a 123-file Java+TypeScript corpus, not from its
prose docs. Three differences change what the slices can say:

| what | measured |
|---|---|
| top-level shape | NetworkX node-link: `{directed, multigraph, graph, nodes, links, hyperedges}` — the edge array is **`links`**, and the prose docs saying "edges" are wrong |
| project metadata | **absent** — `graph` is `{}` and there is no `project` block, so the converter synthesises provenance. 🔴 `built_at_commit` is **top-level**, not inside `graph`; reading it in the wrong place makes every commit-bearing map report as having none |
| per-node summary | **none** — the AST pass is a parse, not a reading |
| grouping | `community` integers from edge density, **unnamed** unless a separate LLM naming pass runs — which algorithm runs depends on the tool env's Python version |
| edge confidence | `confidence` ∈ `EXTRACTED` / `INFERRED` / `AMBIGUOUS` plus `confidence_score` |
| granularity | 746 nodes / 2167 links / 28 communities on the measured corpus — symbol level, not file level |

So the slices are built from **structure** — degree, community, path, relation kind, confidence —
rather than from sentences. The converter does not invent summaries or community names, and the
shared slice says so out loud, because an agent that reads a bare community number as a designed
module has been misled by us, not by the tool.

⭐ **The confidence column is what this tool buys us.** `graphify-code-map-rules.md` requires confirming
a borrowed claim at the source before it reaches an artifact. With confidence tags that duty can be
spent where it is needed: an `EXTRACTED` edge already *is* a source citation, while `INFERRED` and
`AMBIGUOUS` are the tool's own deduction. The developer slice lists the latter two, highest score
first, with `source_file:source_location`.

## Build, test, install

Built with the engine's current plugin tools (`<tools-dir>` = the engine's `core/tools`). No compose
hook is vendored; the builder injects the bundled one.

```bash
bun test tests/                                                          # the converter, on synthetic repos
bun <tools-dir>/aidlc-plugin-validate.ts graphify-plugin                 # VALID, one compose-hook-absent warning
bun <tools-dir>/aidlc-plugin-build.ts   graphify-plugin <harness> <out>  # claude, codex, kiro-ide; Kiro CLI V2 = kiro-v2 (2.11.4+), kiro (earlier)
bun <tools-dir>/aidlc-plugin-test.ts    graphify-plugin --install <project-root> --harness <harness>
```

Install the projection the host's way (`10-authoring-a-plugin.md` §5). On Kiro, drop the
projection's `.kiro` folder into the project and run
`aidlc engine plugin sync --harness-dir .kiro --plugin-root ./.kiro/aidlc-plugins/graphify-plugin`.

`ua-plugin` is an alternative: compose one of the two into a tree.

## Prerequisites (optional) — `prerequisites/`

A plugin cannot carry skills. `prerequisites/` holds the `aidlc-graphify-code-map` skill (how to run
Graphify on each repo and convert the results) and `INSTALL.md`, a procedure for the AI to follow
**after** the plugin is composed: detect the harness, find the plugin's marker in the stage file,
ask, copy the skill without overwriting, report leftovers of the older install and each repo's
`.gitignore` state. Neither the builder nor compose reads `prerequisites/` or `tests/`.

## Measured in a live run (0.2.7, AI-DLC 2.11.4, Kiro CLI 3.5.0, 2026-11-20)

Headless Kiro, the `-kiro.zip` unzipped and synced, an `express` intent on spring-petclinic (107
files) with a map from `graphify update .`. The conductor read `graphify-out/graph.json` by its path,
ran the converter and read the orientation file; the developer's brief named the four files and said
`graphify-out/` is not source; the developer read the rules file and all four files, then read the
source in full. No CodeKB artifact cites `graphify-out/`. The repo is small, so the scan read
everything either way: whether the map narrows a scan on a large repo is not measured.

## Changes

- **0.2.11** (2026-12-05) — `prerequisites/INSTALL.md` only. Step 4 asks git whether `graphify-out/` is ignored (`git check-ignore`), so a repo that lists it only in `.git/info/exclude` counts as ignored; it used to grep `.gitignore`. Step 3 finds the old-install leftovers under `aidlc/spaces/` with `find`: a `*` with no match made zsh print "no matches found". The Claude Code and Codex copies no longer mention Step 1b, which only the Kiro and opencode copies have. No change in stage behaviour. Upgrading: nothing to remove.
- **0.2.10** (2026-11-25) — two rules from a 30-run comparison against stock AI-DLC. Rule 7 of the rules file: a missing node or edge proves nothing; a claim that something does not exist rests on a search of the source, tests and configuration included. The new section "What it leaves out" says what the code pass skips: on one Java repo the map held 13 of 236 XML files (all `pom.xml`), none of 20 Hibernate mapping files and none of 32 `.properties` files. The converter adds a **Coverage** table to each orientation file: test files in the map against tracked ones, and tracked files with no node by extension (binaries not counted). Test added. Upgrading: nothing to remove; the next reverse-engineering run rewrites the orientation files with the new rows.
- **0.2.9** (2026-11-23) — the rules file is renamed `external-code-map.md` → `graphify-code-map-rules.md`, after the tool, like the run-time files (`graphify-code-map.<repo>.md`); the four index plugins now follow one pattern. Unzipping 0.2.9 over an older version leaves the old rules file in the plugin folder, and sync installs both (measured on a kiro-ide tree, 2026-11-23); `prerequisites/INSTALL.md` Step 1b removes it there and composes again (Kiro, opencode). Nothing else changed. `ua-plugin` no longer shares the rules file's name, so the two would compose together; Step 1 of each `INSTALL.md` still stops on a tree that has both.
- **0.2.8** — Two Step 1b defects found in one control run (repo whose `graphify-out/` is ignored
  only through `.git/info/exclude`, Kiro CLI 3.5.0, 2026-11-20). (1) The list command was an `ls`
  with a `*/graphify-out/graph.json` pattern; under zsh a pattern that matches nothing stops the
  whole command ("no matches found"), so a map at the root was not listed, and the 0.2.7 conductor
  skipped it. It is now a `find`, which works under zsh and bash. (2) Whether `graphify-out/` is
  ignored is decided by `git check-ignore`, not by reading `.gitignore`; 0.2.7 told the person to
  add a line git already honoured. The answer goes into the developer's brief. Nothing to do on
  upgrade: unzip the new version and sync.
- **0.2.7** — Step 1b checks `<repo>/graphify-out/graph.json` by its exact path. In 0.2.6 the
  conductor on Kiro CLI 3.5.0 replaced the listed `ls` with a file-name search; it found the map, but
  the same substitution can miss a file git ignores. The documents slice is
  described as measured: `graphify update` already makes `document` nodes from Markdown headings.
  Nothing to do on upgrade: unzip the new version and sync.

## Upgrading from 0.1.0

- 0.1.0 carried the pinned compose hook and `bundle:`, and could only be composed by running that
  hook directly. 0.2.0 uses `plugin:` only and no vendored hook, so `aidlc engine plugin sync`
  installs it.
- 0.1.0 needed an external installer for the rules file, a `GRAPHIFY_GUIDE.md` at the tree root and
  a `## External Code Map` section in `project.md`. 0.2.0 ships the rules file itself, and the skill
  is the whole procedure. `INSTALL.md` Step 4 lists what the old installer left; delete it once the
  plugin is composed.
- The skill no longer carries its own `scripts/graphify-map.ts`; it runs the plugin's converter.
- Converter output moved to per-repo names, and the stage gained `Step 2b`. Re-run the converter for
  each repo, then delete the old fixed-name files it lists.
- 🔴 **Delete `<harness>/tools/graphify-map.ts` before the first sync.** 0.1.0's compose left no
  ownership record, so sync treats that copy as someone else's file, refuses to overwrite it, and
  rolls the whole sync back (`collides with an existing file this plugin has no record of
  installing`, exit 1). With it deleted, sync installs 0.2.0 and replaces 0.1.0's fragment in place
  (measured on 2.11.1: one fragment, drops 0).

## Using the converter

```bash
bun <harness>/tools/graphify-map.ts <repo-dir> [<repo-dir> ...] --workspace . --space <active-space> [--dry-run]
```

Idempotent — run it again after every re-analysis; it prints each file with its byte size and
whether it changed. It writes one set of files per repo, and the repo name is in every file name and
every first heading:

| file | read by |
|---|---|
| `aidlc-shared/graphify-code-map.<repo>.md` | every agent — provenance, **freshness** (map commit vs the repo's HEAD at conversion), stack, areas, pointers |
| `<architect>/graphify-architecture.<repo>.md` | the architect — community structure, cross-community seams |
| `<developer>/graphify-structure.<repo>.md` | the developer — hub nodes, relations, hot files, edges to confirm |
| `<product>/graphify-documents.<repo>.md` | the product agent — **only when the map has non-code nodes** |

- **Converting one repo never touches another repo's files**, and two trees with the same directory
  name are refused rather than overwritten.
- **Files from 0.1.0** (`graphify-code-map.md` etc., no repo in the name) are named in the output,
  not deleted. Delete them once the per-repo files exist.

The last one is conditional on evidence, not configuration: it is written when the map has any node
whose `file_type` is not `code`. The AST pass (`graphify update`) already makes `document` nodes from
Markdown headings without an LLM (measured on Graphify 0.9.54, 2026-11-20: spring-petclinic gave 396
`code` and 18 `document` nodes, all from `README.md`), and paper, image and concept nodes appear once
the semantic pass has run over prose. Only a map with no Markdown and no semantic pass has no such
slice.

⚠️ If the script reports **`no such agent in this workspace`** it exits non-zero and skips that
slice — that distribution's persona roster differs. Read `<harness>/agents/` for the real names.

## Freshness without git

Graphify omits `built_at_commit` entirely outside a git repository rather than writing a null (the
key is set only when a commit was resolved), and its incremental cache keys on **SHA256 of file
contents**. So a non-git source tree is a supported setup here, not a degraded one, and the
converter's provenance row says which of the two situations produced a missing commit. What a
non-git tree loses is only the opt-in `graphify hook install` auto-rebuild and the `graph.json`
union merge driver — both git features, neither required to build or query a map.
