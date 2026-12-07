---

name: schemap
description: Map any system as an interactive diagram (architecture, data flow, workflow, lifecycle, sequence, knowledge graph or mind map) delivered as one offline HTML file plus a static SVG ready to embed in markdown. Use when the user asks to map, diagram, visualize or explain a codebase, its services, infrastructure, dependencies, data pipeline, process, runbook, release flow, state machine, request sequence, knowledge base, concept map or topic outline, to put such a map in a README, doc or PR, or to update an existing map.
license: MIT
metadata:
version: "1.1.0"
---

# schemap

You write the map, `map.json`. `schemap` validates it, lays it out (you never give coordinates) and delivers:

- `map.html`: one self-contained interactive viewer (select, trace, route, search, guided views, flow playback, export). Works offline, no server.
- `map.svg`: the same map as a static image that renders anywhere markdown shows images (GitHub, GitLab, VS Code, Obsidian, docs sites), light by default, dark when the map's `theme.mode` says so.

The viewer is read-only: every change goes through you editing the JSON.

## The CLI

The CLI ships inside this skill as one file, `bin/schemap.mjs`, next to this `SKILL.md`. It needs only Node.js 22.12 or later: no install, no network. Replace `<skill-dir>` with the absolute path of the directory this `SKILL.md` is in:

```bash
node "<skill-dir>/bin/schemap.mjs" validate <map.json> --json
node "<skill-dir>/bin/schemap.mjs" deliver  <map.json> [--md-dir <dir>] [--embed md|iframe|none] [--open]
node "<skill-dir>/bin/schemap.mjs" serve    <map.json>   # optional live preview
```

If the environment variable `SCHEMAP_BIN` is set, it is the path of another schemap build: run `node "$SCHEMAP_BIN" <command> …` instead (quoted, exactly like that).

Each shell call starts fresh: write every command out in full, don't rely on variables you set earlier.

Exit codes: **0** ok (warnings allowed) · **1** the map has errors · **2** usage, file or internal error. `validate --json` always prints one JSON object `{ "ok", "diagnostics" }` on stdout. **A failure with no JSON on stdout means the CLI never ran** (`node` missing or older than 22.12, or a wrong path): report that and don't touch the map.

## Where files go

Unless the user names a location, each map lives in `.schemap/<slug>/` under the working directory: `map.json`, plus `map.html` and `map.svg`, which `deliver` writes next to it. An edit request for an existing map reuses its folder and edits `map.json` in place. Never start over for an edit.

## Steps

1. **Pick the kind.**
   - `architecture`: edges are _calls and dependencies_ between components (services, stores, infrastructure).
   - `dataflow`: edges are _data moving between stages_ (pipelines, ETL, CDC, event streams, lineage).
   - `workflow`: _steps_ done by different owners, in order (release process, incident runbook, an agent's tool loop). Owners are `lanes`.
   - `lifecycle`: the _states of one thing_ and the transitions between them (a job, an order, a deployment).
   - `sequence`: _messages over time_ between a few participants for one scenario (a request with a cache miss).
   - `graph`: _named relations_ between things of any shape (a knowledge base, a domain model, who owns what, how concepts connect). Edges carry a label such as `part of` or `owned by`; cycles and cross-links are fine.
   - `mindmap`: _one central topic_ broken into branches and sub-branches (an outline, a brainstorm, an onboarding guide). It is a tree: every node except the centre has exactly one parent edge.
   - Unsure between architecture and dataflow: use `architecture`. Unsure between graph and mindmap: use `mindmap` if everything hangs off one topic, otherwise `graph`.
2. **Gather facts.** For a real codebase, follow [Repository maps](references/authoring-contract.md#repository-maps): every node and edge should be backed by code or config you read. For a described system, use only what the user said plus unavoidable glue; don't invent components.
3. **Write the complete `map.json` once**, following [the authoring contract](references/authoring-contract.md). Fields: [schema reference](references/schema.md). There are no size limits: include everything the question needs. Leave `theme` out unless the user asks for their own colours. Shapes: [examples](examples/). They teach shape, not facts. Set `"$schema"` to the path of `references/schemap.schema.json` relative to your file, or omit it.
4. **Validate** with `validate <path> --json`.
5. **Repair only what the diagnostics name.** Each has a `code`, a `subject` (JSON pointer into your file), a `message`, `evidence` and `allowedFixes`. Apply one of the `allowedFixes` at `subject`; don't restructure unrelated parts. Re-run step 4.
   - **Stop rule:** if two consecutive rounds don't reduce the number of errors, stop, keep the last file, and report the remaining diagnostics verbatim instead of guessing.
   - Warnings don't block delivery. Fix the cheap ones; mention the ones you leave.
6. **Deliver** with `deliver <path> --open`. A warning that no browser could be opened is not a failure (headless or remote machine): the files are written, so give their paths. Exit 1: back to step 5. Exit 2: an environment problem; report it, don't edit the map to "fix" it.
7. **Embed when asked** (README, docs page, PR description, any markdown): run `deliver` with `--md-dir <directory of that markdown file>` so the printed snippet's paths are relative to it, then paste the snippet it prints:
   - default `--embed md`: `[![Title](./map.svg)](./map.html)`. The image shows everywhere; clicking it opens the interactive map. On GitHub, clicking an `.html` file shows its source, not the map: say so if the user expects interactivity on GitHub.
   - `--embed iframe`: for docs sites that allow iframes (MDX, VitePress, Docusaurus, Astro); the map stays interactive inside the page.
   - Commit `map.json`, `map.html` and `map.svg` together when the markdown is committed: the snippet points at them.
8. **Check evidence** (repository maps): every `evidence[].file` must exist. From the repo root, with your map's path in place of `<map.json>`. It prints each missing file and exits 1 if any; it works with or without git and before the first commit:

   ```bash
   node -e 'const fs = require("fs"), d = require(require("path").resolve(process.argv[1])); const miss = [...new Set(d.nodes.flatMap((n) => (n.evidence ?? []).map((e) => e.file)))].filter((f) => !fs.existsSync(f)); miss.forEach((f) => console.log("missing:", f)); process.exit(miss.length ? 1 : 0)' <map.json>
   ```
9. **Report** the absolute paths of `map.html` and `map.svg`, the receipt line `deliver` prints (`delivered <path> · sha256 <hash> · <size> bytes`), the embed snippet if you pasted one, and any warnings you left. Offer `serve` for iterating. Don't claim you looked at the rendering unless you did.

## Editing an existing map

Read `.schemap/<slug>/map.json`, change only what was asked, then steps 4–9 on the same path. **Keep ids stable:** to rename something, change its `card.title`, not its `id`. If an id truly must change, update every edge (`from`/`to`), view (`nodes`), phase and group reference to it in the same edit.

## Live preview

`serve` runs until stopped and reloads the page on every save, keeping the last good version on screen when a save is invalid. Given an OpenTelemetry trace (OTLP JSON), `deliver --trace <file>` replays that request as the map's flow; name nodes after the trace's services so its spans land on them, and report the `trace/unmatched-spans` warning if any. For a map with API specs, `serve --api-base <url>` (or `<spec>=<url>` per spec) adds **Try it** to its linked API calls; only suggest it with a local or staging URL the user gives you, and never `--api-base spec` (the spec's own, often production, server) unless the user asks for it, since the requests are real. When the code polls an endpoint until a job finishes, give that edge `"poll": { "every": "2s", "until": { "field": "state", "equals": "done" } }` instead of drawing the call several times. When a map shows several operations that share cards (create, get, update and delete a user), give each a named flow in `flows` so it gets its own trigger: see Triggers in the authoring contract. When a system has one spec per service, link them all by name (`"api": { "users": { "spec": … } }`, operations `users#getUser`): see API links in the authoring contract. A GraphQL schema (`.graphql` SDL or introspection JSON) links the same way, with edges naming root fields (`Mutation.placeOrder`), and so does a `.proto`, with edges naming methods (`OrderService/PlaceOrder`), and an AsyncAPI file for WebSocket and SSE channels, with edges naming operations (`sendMessage`, or `SEND /rooms/{roomId}`), and an MCP server's saved `tools/list` result, with edges naming tools (`read_file`), and an A2A agent card, with edges naming skills (`create-plan`). Start it in the background (it would block your shell) and give the user the printed `http://127.0.0.1:…` URL. It doesn't write files: still run `deliver` when the user wants them.

## Don'ts

- No coordinates, sizes, colours or styling fields: the schema is strict and rejects them. Layout and colour come from `kind`, `direction`, `groups`, `lanes`, `phases`, node `type` and edge `tone`.
- **Never copy secrets** into the map: no credentials, tokens, keys, connection strings with passwords, or internal hostnames/IPs from `.env` files or config. The files are made to be shared.
- Don't pad the map. No node or edge count is a target; past ~40 nodes, split it (see [Size](references/authoring-contract.md#size)).
- Don't edit the delivered HTML or SVG. They are output; the JSON is the source of truth.
