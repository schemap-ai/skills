# Authoring contract

How to model a system as a schemap map. Field rules are in [schema.md](schema.md).

## Principles

- **One question per map.** "How does a checkout reach the database?" makes a better map than "everything". Several focused maps beat one crowded map.
- **Facts only.** Every node and edge is something you read in code or config, or something the user told you. Unavoidable glue (a client, the internet) is fine; invented components are not.
- **Ids are stable.** Lower-case, short, meaningful (`orders-db`, not `node7`). Rename with `card.title`.
- **Cards say what a thing is.** Titles are names (`shop-api`), subtitles say what it is (`REST API`, `PostgreSQL 16`). Detail goes in `rows`, `description` or evidence notes. Long text wraps; nothing is cut off.

## Kinds

| kind           | nodes                                  | edges                       | layout                                                                   |
| -------------- | -------------------------------------- | --------------------------- | ------------------------------------------------------------------------ |
| `architecture` | components (infra types)               | calls, dependencies         | layered (ELK), `groups` as boxes, `direction` DOWN by default            |
| `dataflow`     | stages (infra types)                   | data moving                 | layered, `direction` RIGHT by default                                    |
| `workflow`     | steps (infra types), each in a `lane`  | order of steps              | lanes as rows, columns follow the flow, `phases` head columns            |
| `lifecycle`    | states (state types), each in a `lane` | transitions                 | same as workflow                                                         |
| `sequence`     | participants (infra types)             | messages, **in time order** | participants across the top, one row per message, `phases` band messages |
| `graph`        | things (knowledge or infra types)      | named relations             | organic network (ELK stress), straight edges, connected cards sit close  |
| `mindmap`      | topics (knowledge types)               | parent to child             | central topic in the middle, branches to the right and left, curved      |

Workflow, lifecycle, sequence, graph and mindmap use compact cards (narrower, with a coloured accent). Architecture and dataflow use full cards, or compact ones with `"density": "compact"` for wide or summary maps. Both kinds show every row, stat and link the node has.

## Node types

Infra types, used by architecture, dataflow, workflow, sequence and graph. The type sets the colour and icon:

| type       | for                                                  |
| ---------- | ---------------------------------------------------- |
| `client`   | browsers, mobile apps, CLIs, people starting a step  |
| `gateway`  | load balancers, CDNs, API gateways, ingress, routers |
| `service`  | your own services, workers, functions, jobs          |
| `database` | relational and document stores                       |
| `cache`    | Redis, Memcached, in-memory caches                   |
| `queue`    | queues, topics, streams, event buses                 |
| `storage`  | object storage, file systems, data lakes             |
| `external` | third-party APIs and SaaS                            |
| `security` | auth, identity, secrets, WAF, approval gates         |

Lifecycle state types: `start` (initial state), `active`, `waiting`, `decision`, `success`, `failure`, `neutral`.

Knowledge types, used by graph and mindmap:

| type       | for                                                  |
| ---------- | ---------------------------------------------------- |
| `topic`    | a subject area, the centre of a mind map             |
| `concept`  | an idea, term or entity in the domain                |
| `idea`     | a proposal or brainstormed option                    |
| `document` | a page, runbook, ADR, spec or file                   |
| `person`   | one person, named by role unless the user names them |
| `team`     | a team or group of people                            |
| `tool`     | a product, service or piece of software              |
| `question` | an open question                                     |
| `event`    | something that happened or will happen               |

Graph and mindmap rules:

- **graph:** label every edge with the relation, read from `from` to `to` (`refunds` → `ledger`: `posts to`). No `groups`, `lanes`, `phases`, `direction` or `density`.
- **mindmap:** exactly one node has no parent edge: the central topic, usually type `topic`. Every edge goes from parent to child, and every other node has exactly one parent. Edge labels are optional. Order branches as you want them read: the first branches go on the right, the rest on the left. For cross-links between branches, use a `graph` instead.

## Cards

- `title` (required) and `subtitle`.
- `rows` (`label`/`value`, `mono` for code-like values), as many as the node needs: a table's columns, a service's settings.
- `stats`: numbers such as `120` / `req/s`, three per line, as many as needed.
- `link`: one URL shown on the card.
- `tag`: a pill for a short qualifier (`human gate`, `after 5 tries`).
- `description`: a sentence or two shown in the inspector, never on the card.
- `evidence`: `{ file, line?, note? }` entries shown in the inspector. Set top-level `source.url` (e.g. `https://github.com/acme/shop/blob/main`) to make them links.

## Edges

- `from` → `to` is the direction of the call, the data or the transition.
- `kind`: `sync` (default, solid), `async` (dashed: queues, events, fire-and-forget), `return` (dotted: replies, webhooks back, rollbacks).
- `tone`: `main` marks the happy path (use it on one path, not everywhere), `security` for auth and trust crossings, `error` for failure paths.
- `label`: a few words (`order.placed`, `charge`, `on 5xx`). Skip labels that only repeat the target's name.
- `poll`: the call repeats until something stops it, such as a job status check or a long-running operation. `every` is the interval (`"500ms"`, `"2s"`, `"1m"`). `until` is what stops it: a response `status` (`"200"`), or a body `field` reaching a value (`{ "field": "job.state", "equals": "done" }`). The label gains `· every 2s`. In flow playback the edge sends `attempts` requests (default 3, from 2 to 6), and the last one gets the stopping response: with a status, the earlier ones play the operation's other success (`202`); with a field, the last one shows the field at its value. Use it only when the code really polls, not for one call that waits.

## API links

When the system has an OpenAPI spec (3.0, 3.1 or Swagger 2.0), a GraphQL schema or `.proto` files, link the calls to it instead of describing them by hand:

- Set `"api": { "spec": "openapi.yaml" }` on the map (relative to map.json; YAML or JSON).
- Give each edge that is an API call its `"operation"`: an `operationId` (OpenAPI), a root field (GraphQL), a method (gRPC), an operation (AsyncAPI), a tool (MCP) or a skill (A2A). Leave `label` out: it becomes `METHOD /path` (`mutation placeOrder` for GraphQL, `rpc OrderService/PlaceOrder` for gRPC, `send /rooms/{roomId}` for AsyncAPI, `tool read_file` for MCP, `skill create-plan` for A2A). An operation without an operationId is named by its route: `"GET /users/{id}"`.
- When each service has its own spec, name them: `"api": { "users": { "spec": "users.yaml" }, "inventory": { "spec": "inventory.json" } }`, and prefix each operation with its spec: `"users#getUser"`. An operation without a prefix is looked up in every spec, and must be in only one.
- **GraphQL**: a spec can be a GraphQL schema, SDL in `.graphql`, `.gql` or `.graphqls`, or an introspection result in JSON. Each edge names the root field it calls, `"Mutation.placeOrder"`, or just `"placeOrder"` when only one root type has that field. Its label becomes `mutation placeOrder`. The call shows the field's arguments, a generated operation document with every argument as a variable, example variables and the `{ data }` it returns. GraphQL and OpenAPI specs mix freely in one map, by name.
- **gRPC**: a spec can be a `.proto` file, usually one per service. Its imports are read from beside it or from the folders above it (`import "common/v1/money.proto"`), and Google's well-known types are built in. Each edge names the method it calls: `"OrderService/PlaceOrder"`, the full `"orders.v1.OrderService/PlaceOrder"`, or just `"PlaceOrder"` when only one service has it. Its label becomes `rpc OrderService/PlaceOrder`. The call shows the request message's fields with their types and comments, example request and response messages in the JSON form grpcurl takes, and whether either side streams.
- **AsyncAPI** (WebSocket, SSE and other channels): a spec can be an AsyncAPI 3.0 or 2.x file. Each edge names the operation it stands for: its id (`"sendMessage"`), or `"SEND /rooms/{roomId}"` / `"RECEIVE /rooms/{roomId}"` by channel address or key, or just the channel when one operation uses it. `SEND` and `RECEIVE` are from the application's side, as AsyncAPI 3.0 says it; in a 2.x file `subscribe` reads as `SEND` and `publish` as `RECEIVE`. Its label becomes `send /rooms/{roomId}`. The call shows the channel's transport (WebSocket from `ws`/`wss` servers or bindings, SSE from an `sse` server or a `text/event-stream` message, else the server's protocol), the channel parameters, every message it carries with an example payload, and the reply when the operation has one. Point the edge the way the message travels.
- **MCP tools**: a spec can be an MCP server's tool list: the result of `tools/list` saved as JSON (`{ "tools": [...] }`, the JSON-RPC response around it, or the array). Keep the `serverInfo` from `initialize` beside `tools` to name the server. Each edge names a tool: `"read_file"`, or `"files#read_file"` with several specs. Its label becomes `tool read_file`. The call shows the tool's title and description, its arguments from the input schema, the `tools/call` request, a result with `structuredContent` from the output schema, and its annotations (read only, destructive, idempotent, open world) as pills. Point the edge from the agent or client to the server.
- **A2A agents**: a spec can be an A2A agent card, the `agent.json` an agent serves at `/.well-known/agent-card.json`. Each edge names a skill by its id (`"create-plan"`, or `"planner#create-plan"` with several specs), or by its name. Its label becomes `skill create-plan`. The call shows the skill's description, its input and output modes, its tags and the agent's capabilities (streaming, push notifications) as pills, a `message/send` with the skill's first example, and the task it ends in: `completed` with an artifact, `input-required` or `failed`. Point the edge from the calling agent to the one with the skill.
- Production specs work as they are: multi-file specs whose `$ref`s point to other YAML or JSON files beside them, server URLs with variables, and specs with thousands of operations (only the linked ones go into map.html). Remote `$ref`s (http) are not fetched, and `$ref`s to files outside the folder the map and its specs share are not read.
- Link only the calls the map is about. `validate` checks every operation against its spec and lists the known ones when one is wrong.
- In the viewer, a linked label opens the call: method, path, parameters, request body and responses, with the spec's examples. Playing the flow shows each call's request and response, and an `error` edge plays the call's documented failure. Better examples in the spec make a better map.

## Triggers

When the map shows several operations that share cards, such as creating, getting, updating and deleting a user, give each its own flow. Each flow gets its own trigger, and the triggers that start at the same card stack up beside it:

```json
"flows": [
  { "id": "create", "label": "Create user", "edges": ["post", "write", "publish"], "outcome": { "status": "success", "label": "User created" } },
  { "id": "delete", "label": "Delete user", "edges": ["del", "write", "evict", "publish"] }
]
```

A flow plays only its edges, one after another in the order listed, and ends with its own `outcome`. List the edges in the order the request travels (`validate` warns otherwise). Labels are what the user does: "Create user", not "POST /users".

Without flows, architecture, dataflow and workflow maps get a round trigger button before every node where the flow starts: clicking it plays the flow from there. Set `"trigger": { "label": "Checkout" }` on a node to name it, or to put triggers on the nodes that start a meaningful flow when the automatic ones would be wrong (a node in a cycle, a mid-flow entry point, or a graph, lifecycle, sequence or mindmap map). Once any node has a `trigger`, only those nodes get one. Labels are short: what the flow does, not the node's name.

## Structure

- `groups` (architecture, dataflow): boxes around related nodes: tiers, VPCs, bounded contexts. Nest with `parent`. `"tone": "security"` marks a trust boundary.
- `lanes` (workflow, lifecycle): one per owner or path. `"tone": "exception"` for failure and recovery lanes. Every node needs a `lane`.
- `phases`: workflow and lifecycle `{ nodes }` head the columns those nodes occupy, in order; sequence `{ edges }` band consecutive messages (`Read cart`, `Pay`).
- `views`: guided tabs that focus part of the map: `{ id, label, caption?, nodes }`. Good views answer one question each ("Checkout path", "State", "Auth").
- `outcome`: how the played flow ends, on the map or a view: `{ status?: "success" | "warning" | "error", label? }`, as in `{ "status": "error", "label": "Payment declined" }`. Set it on every map and view that has a flow to play, and name the result in the system's own words: what happened, to what, and any detail a reader would check. Good labels: `"Order placed, payment confirmed by webhook"`, `"Signed in, profile loaded"`, `"Alerts fired: rolled back to the last release"` (warning), `"Payment failed, customer asked to retry"` (error). Never a bare "Done", "Success" or "Flow complete".
- `notes`: takeaways listed in the inspector: `{ title, items }`.

## Repository maps

When mapping a real codebase:

1. Find entry points and deployables: `package.json`/workspaces, `Dockerfile`s, compose/k8s/terraform files, CI deploy jobs, `main`/`server` files.
2. Find what each one talks to: database clients and ORMs, queue producers and consumers, HTTP clients and SDKs, env var names (not values).
3. Make a node per deployable or store; an edge per call path you can point to. Add `evidence` (file and line) to each node you can.
4. Group by tier or deployment boundary; mark the main request path with `tone: "main"`.
5. Add 1–3 `views` for the questions a newcomer would ask.
6. Never copy secrets, hostnames or IPs from config: name things by role (`Orders DB`), not by connection string.

## Size

There is no limit. Include every node, row and detail the question needs: a table with 40 columns gets 40 rows, a system with 200 services gets 200 nodes. Cards wrap and grow; the viewer pans and zooms. Split into several maps only when the user asks for separate questions, not to save space.
