# Schema reference

The machine-readable schema is [schemap.schema.json](schemap.schema.json). Every object is strict: unknown fields are errors. Ids match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`.

There are no size limits: any number of nodes, edges, rows or stats, and text of any length. Cards wrap long text and grow to hold everything, so put in what the user needs and nothing is cut off.

## Map

| field       | type                                                                                            | notes                                                                                                                                                                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$schema`   | string                                                                                          | optional path or URL of the JSON schema, such as `https://schemap.marlonmartin.com/schema.json`                                                                                                                                                 |
| `kind`      | `architecture` \| `dataflow` \| `workflow` \| `lifecycle` \| `sequence` \| `graph` \| `mindmap` | required                                                                                                                                                                                                                                        |
| `title`     | string                                                                                          | required                                                                                                                                                                                                                                        |
| `subtitle`  | string                                                                                          |                                                                                                                                                                                                                                                 |
| `density`   | `"compact"`                                                                                     | architecture, dataflow only                                                                                                                                                                                                                     |
| `direction` | `RIGHT` \| `DOWN`                                                                               | architecture, dataflow only                                                                                                                                                                                                                     |
| `source`    | `{ url }`                                                                                       | base URL evidence files link under                                                                                                                                                                                                              |
| `groups`    | Group[]                                                                                         | architecture, dataflow only                                                                                                                                                                                                                     |
| `lanes`     | Lane[]                                                                                          | required for workflow, lifecycle; not allowed elsewhere                                                                                                                                                                                         |
| `phases`    | Phase[]                                                                                         | workflow, lifecycle (`nodes`), sequence (`edges`)                                                                                                                                                                                               |
| `nodes`     | Node[] (≥1)                                                                                     | required                                                                                                                                                                                                                                        |
| `edges`     | Edge[]                                                                                          | required (may be empty)                                                                                                                                                                                                                         |
| `views`     | View[]                                                                                          |                                                                                                                                                                                                                                                 |
| `flows`     | `{ id, label, edges[], outcome? }[]`                                                            | named flows, e.g. one per API operation: each gets its own trigger at its first edge's source, and plays its edges one after another                                                                                                            |
| `outcome`   | Outcome                                                                                         | how the played flow ends: the closing toast                                                                                                                                                                                                     |
| `notes`     | Note[]                                                                                          |                                                                                                                                                                                                                                                 |
| `api`       | `{ spec }`, or `{ <name>: { spec } }`                                                           | an OpenAPI 3.x or Swagger 2.0 file (YAML or JSON), an AsyncAPI 2.x or 3.0 file, an MCP `tools/list` result (JSON), an A2A agent card, a GraphQL schema (SDL or introspection JSON) or a `.proto` file, relative to map.json, or several by name |

## Node

| field         | type                           | notes                                                                                                                                                        |
| ------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`          | id                             | required, unique among nodes                                                                                                                                 |
| `type`        | infra, state or knowledge type | lifecycle: state types; mindmap: knowledge types; graph: knowledge or infra types; other kinds: infra types                                                  |
| `group`       | group id                       | architecture, dataflow                                                                                                                                       |
| `lane`        | lane id                        | required in workflow, lifecycle                                                                                                                              |
| `card`        | Card                           | required                                                                                                                                                     |
| `description` | string                         | inspector only                                                                                                                                               |
| `evidence`    | `{ file, line?, note? }[]`     | inspector only                                                                                                                                               |
| `trigger`     | `true` or `{ label? }`         | a trigger button before the card that plays the flow from here; replaces the automatic ones (architecture, dataflow and workflow get one on each start node) |

Infra types: `client`, `gateway`, `service`, `database`, `cache`, `queue`, `storage`, `external`, `security`.
State types: `start`, `active`, `waiting`, `decision`, `success`, `failure`, `neutral`.

## Card

| field      | type                        | notes                          |
| ---------- | --------------------------- | ------------------------------ |
| `title`    | string                      | required; wraps                |
| `subtitle` | string                      | wraps                          |
| `tag`      | string                      | pill, mainly for compact cards |
| `rows`     | `{ label, value, mono? }[]` | any number; the card grows     |
| `stats`    | `{ value, label }[]`        | any number, three per line     |
| `link`     | `{ label, href (URL) }`     |                                |

Compact cards show rows, stats and link too, under the title.

## Edge

| field        | type                            | notes                                                                                                                                                                                                                                                                                                   |
| ------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`         | id                              | required, unique among edges                                                                                                                                                                                                                                                                            |
| `from`, `to` | node id                         | required                                                                                                                                                                                                                                                                                                |
| `label`      | string                          |                                                                                                                                                                                                                                                                                                         |
| `kind`       | `sync` \| `async` \| `return`   | default `sync`                                                                                                                                                                                                                                                                                          |
| `tone`       | `main` \| `security` \| `error` |                                                                                                                                                                                                                                                                                                         |
| `operation`  | string                          | an `operationId` in the map's spec, or `METHOD /path`; GraphQL: a root field, `Query.product`; gRPC: `OrderService/PlaceOrder`; AsyncAPI: an operation id or `SEND <channel>`; MCP: a tool name; A2A: a skill id; `<name>#…` with several specs; the label defaults to `METHOD /path` (`query product`) |
| `poll`       | `{ every, until?, attempts? }`  | the call repeats: `every` `"2s"`; `until` `{ status }` or `{ field, equals }`; `attempts` 2 to 6 requests in playback (default 3)                                                                                                                                                                       |

## Group, Lane, Phase, View, Outcome, Note

- Group: `{ id, label, parent?: group id, tone?: "security" }`
- Lane: `{ id, label, tone?: "exception" }`
- Phase: `{ id, label, nodes?: node id[], edges?: edge id[] }`
- View: `{ id, label, caption?, nodes: node id[] (≥1), outcome?: Outcome }`; a view's outcome is used over the map's while it is open
- Outcome: `{ status?: "success" | "warning" | "error", label? }`. The toast shown when flow playback reaches the end: green, amber or red with the label. Without `status` it is red when the last edge to arrive has the `error` tone, otherwise green; without `label` it reads "Flow complete", "Finished with warnings" or "Flow ended in an error".
- Note: `{ title, items: string [] (≥1) }`

## Theme

Optional. Set it only when the user asks for their own colours or brand; without it the map uses the schemap palette in light mode.

```json
"theme": {
  "mode": "dark",
  "colors": { "accent": "#e11d48", "teal": "#14b8a6" },
  "light": { "background": "#fffaf5" },
  "dark": { "background": "#0c0a09", "surface": "#1c1917" }
}
```

- `mode`: `light` \| `dark`. Open the viewer and draw the SVG in this mode (default `light`). The reader can still switch in the viewer.
- `colors`: for both modes. `light` and `dark`: for one mode, over `colors`. Any key left out keeps the default.
- Keys: `background`, `surface` (cards), `border`, `text`, `muted`, `edge`, `accent` (main path, focus), `security`, `error`, `group` (group and lane fill), `dot` (viewer grid), and the hues `blue`, `violet`, `teal`, `amber`, `red`, `orange`, `lime`, `slate`, `rose`, `green` (each node type's colour, see below).
- Values: CSS colours: `#4f46e5`, `rgb(79 70 229)`, `oklch(62% 0.2 275)`, or a name.
- Hue per type: client, start blue · gateway, decision violet · service, active teal · database, waiting amber · cache, failure red · queue orange · storage lime · external, neutral slate · security rose · success green.
- Setting only `background` and `surface` for one mode can leave text unreadable: set `text` and `muted` with them.

## Diagnostic codes

| code                                                                                                                                | severity | meaning                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `json/syntax`                                                                                                                       | error    | the file is not valid JSON (evidence has line and column)                                                                                          |
| `schema/unknown-field`                                                                                                              | error    | a field schemap does not have (often styling or coordinates)                                                                                       |
| `schema/missing-field`, `schema/invalid-type`, `schema/invalid-value`, `schema/too-short`                                           | error    | shape problems                                                                                                                                     |
| `refs/duplicate-id`                                                                                                                 | error    | an id used twice in one list                                                                                                                       |
| `refs/unknown-node`, `refs/unknown-edge`, `refs/unknown-group`, `refs/unknown-lane`                                                 | error    | a reference to an id that does not exist                                                                                                           |
| `flow/disconnected`                                                                                                                 | warning  | a flow edge leaves a node no earlier edge of the flow reaches: list the edges in the order the request travels                                     |
| `refs/group-cycle`                                                                                                                  | error    | a group is its own ancestor                                                                                                                        |
| `kind/node-type`                                                                                                                    | error    | a type the kind does not use                                                                                                                       |
| `kind/lanes-required`, `kind/lane-required`                                                                                         | error    | workflow and lifecycle need lanes, and every node a lane                                                                                           |
| `kind/lanes-unused`, `kind/lane-unused`, `kind/groups-unused`, `kind/group-unused`, `kind/layout-option-unused`, `kind/phase-shape` | error    | a field the kind does not use                                                                                                                      |
| `mindmap/one-root`, `mindmap/one-parent`, `mindmap/unreachable`                                                                     | error    | a mind map is not one tree: one central topic, one parent per node                                                                                 |
| `lifecycle/no-start`                                                                                                                | warning  | no initial state                                                                                                                                   |
| `sequence/return-first`                                                                                                             | warning  | the first message is a reply                                                                                                                       |
| `semantics/orphan-node`                                                                                                             | warning  | a node with no edges                                                                                                                               |
| `semantics/self-edge`                                                                                                               | warning  | an edge to itself (allowed in sequence and lifecycle)                                                                                              |
| `edge/poll-until`                                                                                                                   | error    | a poll's `until` waits for a value without naming the `field`, or names nothing                                                                    |
| `api/no-spec`                                                                                                                       | error    | an edge names an `operation` but the map has no `api.spec`                                                                                         |
| `api/unknown-spec`                                                                                                                  | error    | an `operation` prefix (`shop#…`) names no spec in the map's `api`                                                                                  |
| `api/ambiguous-operation`                                                                                                           | error    | an operation without a prefix is in several specs: prefix it                                                                                       |
| `api/ref-unresolved`                                                                                                                | warning  | `$ref`s the linked operations use were not followed: remote, missing, or outside the map's folder                                                  |
| `api/spec-unreadable`, `api/not-openapi`                                                                                            | error    | the spec file is missing, does not parse, or is not OpenAPI 3, Swagger 2.0, AsyncAPI, GraphQL, .proto, MCP tools or an A2A agent card              |
| `api/graphql-invalid`                                                                                                               | error    | the GraphQL schema does not build (the parser's message says where)                                                                                |
| `api/unknown-operation`                                                                                                             | error    | no operation with that `operationId`, route, GraphQL field, gRPC method, AsyncAPI operation, MCP tool or A2A skill (evidence lists the known ones) |
| `api/poll-status-unknown`                                                                                                           | warning  | a polled edge stops on a status its operation does not document                                                                                    |
| `api/large`                                                                                                                         | warning  | the linked operations add over 200 KB to map.html                                                                                                  |
| `trace/unreadable`, `trace/empty`, `trace/no-hops`                                                                                  | error    | `--trace`: not OTLP JSON, no spans, or no span crosses an edge of the map                                                                          |
| `trace/unmatched-spans`                                                                                                             | warning  | `--trace`: spans between services that match no node or edge (listed in the replay)                                                                |
