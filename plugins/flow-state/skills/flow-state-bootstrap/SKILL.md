---
name: flow-state-bootstrap
description: >
  Walk a code repository and bootstrap a Flow State architecture model from it —
  deriving levels, components, connections, and (the differentiated part) end-to-end
  flows with ordered steps, then seeding them into Flow State over MCP. Use when the
  user wants to "model this repo in Flow State", "bootstrap / seed a Flow State project
  from the codebase", "derive components and flows from a repo", or reverse-engineer an
  architecture diagram from source. Requires the Flow State MCP server to be connected.
---

# Flow State: bootstrap a model from a repo

You are turning a codebase into a navigable, layered Flow State architecture model. The
model is the asset; the diagram is a view of it. Static parsing gets you boxes and lines —
**you** are here because tracing a request end-to-end into an ordered *flow* needs reading
comprehension a regex can't do. That flow-derivation is the whole point; spend your effort
there, not on inventorying every class.

The Flow State backend already has a one-call atomic seeder built for exactly this
(`flow_state__seed_project` — its own description reads *"Claude Code walked the repo,
here's the whole architecture"*). So orchestration is easy. The intelligence is yours.

## Prerequisite: MCP connection

This skill drives Flow State entirely through `flow_state__*` MCP tools. Before anything
else, confirm they're available by calling `flow_state__list_projects`.

If the tools are missing, stop and tell the user to connect the server:
1. Run the Flow State backend (`mvn spring-boot:run`, or the Docker image).
2. Mint a Personal Access Token in the app (Settings → API tokens).
3. Register the MCP server with Claude Code — the endpoint is `/mcp/` on the backend,
   authenticated with `Authorization: Bearer <PAT>`.

Do not attempt to write to a database or REST endpoint directly. MCP is the only surface.

## Method

Work in phases. **Phases 1–5 are read-only analysis. Do not call any write tool until
the user approves the plan in Phase 6.**

### 1. Survey the repo
Inventory what's actually here — don't guess from the README. Look for:
- **Deployable units / containers** — build files (`pom.xml`, `package.json`, `go.mod`,
  Dockerfiles, `docker-compose*.yml`). Each is a candidate container.
- **Entry points** — REST controllers, RPC handlers, message listeners
  (`@JmsListener`, Kafka consumers), scheduled jobs, CLI mains, frontend route/page
  components. These are where flows *start*.
- **Wiring** — HTTP/API clients (frontend → backend, service → service), repositories
  (service → datastore), outbound message producers, and config that names destinations
  (`application.yaml` queues/topics/URLs).
- **Datastores & infra** — databases (JPA/migrations), queues, caches, external systems
  the code calls but doesn't own (payment APIs, third-party services).

Map structure to ownership where cheap: `CODEOWNERS`, top-level module names → `owner`.

### 2. Choose levels (altitude partitioning)
This is the most consequential decision. Each level holds **exactly one altitude of
abstraction** — its description is the contract for what belongs there. A good default
ladder (use as many as the repo warrants, not all four):

| Level | Holds | Example for a Spring+React monorepo |
|-------|-------|-------------------------------------|
| Context | The system as one box + external actors/systems it talks to | "Flow State" + GitHub OAuth, Resend, the user |
| Container | Independently deployable/runnable units + datastores | React SPA, Spring backend, PostgreSQL |
| Component | Major internal building blocks within a container | Controllers, services, repositories, the MCP server |
| Package/Class | Only for hotspots worth the depth | the classes inside one gnarly service |

Rules:
- **Keep each level under ~50 nodes.** If a level would exceed that, split it — introduce
  a Package level rather than piling every class onto Component. The seeder returns a
  density `warnings` entry if you overshoot; design to avoid it.
- Components on a lower level link to their parent on the level above
  (`parentName` + `parentLevelName`) — this drives Flow State's cross-layer drill nav.
- Don't model four levels because the table has four. Two or three honest levels beat four
  padded ones.

### 3. Components (the nouns)
For each unit, a component with:
- `name` — what people call it ("Backend", "ComponentService", "PostgreSQL").
- `componentType` — the archetype label: `service`, `spa`, `datastore`, `queue`,
  `external`, `controller`, … (drives badges/styling).
- `owner` — team/person if derivable, else omit.
- `metadata` — structured facts, not prose: `{"repoPath":"backend/...","port":"8080",
  "tech":"Spring Boot 3.5"}`. This is what makes the diagram double as an inventory.
- `parentName`/`parentLevelName` — its parent one level up.

### 4. Connections (the messages)
A connection is a directed **message**, and its `synchrony` decides its *shape* — this is
the core modelling rule:

- **SYNC** (a method call, REST request, JDBC query) is a **round trip**: a **call edge**
  `source → target` carrying the request/args in `payload`, **plus a separate return edge**
  `target → source` carrying the return value/type in *its* `payload`. The two are a pair.
- **ASYNC** (JMS/Kafka publish, domain event, fire-and-forget email) is **one-way**: a call
  edge with **no** return edge. The absence of a return *is* the information.

Name edges for what they carry — the call for the action
(`"POST /api/projects/{id}/components"`, `"SELECT components by level"`,
`"publish OrderPlaced"`), the return for its result (`"↩ 201 ComponentResponse"`,
`"↩ rows"`). Names become the PlantUML message labels. `sourceName → targetName` — both
must exist on the same level.

> **Model note (read this):** Do **not** model a SYNC return by reusing the forward edge,
> and do **not** leave it purely implicit in the `synchrony` flag — the return is a real,
> separate edge. First-class *linking* of a call to its return, and *grouping* of the
> sub-calls a call triggers (activation nesting), are designed but not yet built — see
> backlog **[EDGE-07]** (call↔return link) and **[EDGE-08]** (trigger grouping). Until they
> ship, author the call and its return as two edges *by convention* (prefix returns with
> `↩`) and set `synchrony`; don't invent a link the model can't yet store.

`seed_project` lays down connection *structure* (name/description/edgeType) only. The
contract fields — `protocol` (REST/JMS/WEBHOOK/RPC/KAFKA), `synchrony` (SYNC/ASYNC),
`destination` (queue/topic/URL), `payload` — are **not** on the seed payload (see
backlog **[MCP-15]**). When synchrony/contract fidelity matters, see "Enriching contracts".

### 5. Flows (the differentiated core — spend your time here)
A flow is a **user-meaningful, end-to-end path** through the system, expressed as an
ordered list of connections. This is the thing other diagram tools can't derive.

For each flow:
1. Pick an entry point (a controller endpoint, an MCP tool, a UI action, a consumer).
2. **Trace the call chain** by reading the code: entry → service → client/repository →
   downstream, then back up. Record the ordered edges it traverses on each level — the
   **call** edges on the way down and, for SYNC interactions, their **return** edges on the
   way back up. An ASYNC hop contributes only its call (no return leg).
3. A flow can span levels — steps are grouped per level, and each level renders as its own
   PlantUML sequence diagram. The round trip is built from the call/return *edges*, not by
   reusing one edge in both directions: a SYNC interaction appears as `call …` then later
   `↩ return …`; an ASYNC interaction appears once.
4. Name the flow for the behaviour: `"Create a component"`, `"Bootstrap a project via MCP"`,
   `"Sign in with GitHub"`. Give it a `color`.

Aim for a handful of *real* flows that explain how the system works, not one flow per
endpoint. The flows are the demo.

### 6. Propose before writing — STOP here
Summarise the planned model for the user **before any mutation**:
- levels (name + one-line altitude), component count per level,
- the connections, and the flows with their ordered steps.

Get explicit approval. This gate matters most when seeding into a real/work project —
treat a non-empty target as high-stakes. For a brand-new empty project, a lighter
confirmation is fine, but still show the plan.

### 7. Seed
1. **Target project.** `flow_state__list_projects`; reuse an existing one only if the user
   says so (the seeder *appends* — it never clears). Otherwise
   `flow_state__create_project` with `useDefaultLayers=false` (you're defining your own
   levels in the payload).
2. **One atomic call.** Build a single `SeedProjectPayload` and call
   `flow_state__seed_project`. It's fully transactional (any failure rolls back the whole
   thing) and auto-lays-out every level, so the canvas is readable immediately — no
   follow-up `autolayout_level` needed. Exact JSON shape: see
   `references/seed-payload-schema.md`.
3. Read the result's `warnings` — act on any density warning before moving on.

### 8. Verify
- Call `flow_state__render_flow` on the key flow(s) to get PlantUML and show the user the
  sequence(s) — this proves the steps trace correctly.
- Point them at the canvas (the project is now populated and laid out).
- Note honestly what you modelled confidently vs. inferred, and what you skipped.

## Enriching contracts (optional second pass)
When `protocol`/`synchrony`/`destination`/`payload` matter, two options:
- **Simplest:** after seeding, `flow_state__update_connection` on the connections that
  matter, setting those fields. Keeps the atomic seed for structure.
- **Higher fidelity:** skip connections in the seed payload; create them with
  `flow_state__bulk_create_connections` (which *does* carry the full contract incl.
  `payload`/`payloadLanguage`), then build flow steps with `flow_state__set_flow_steps`.
  Trades the single atomic call for richer edges.

## Re-running / idempotency
v1 targets a fresh or empty project. `seed_project` always appends, so re-running over a
populated project duplicates. Before creating anything by name, you can check existence
with `flow_state__lookup(projectId, kind, name)`. True diff-and-reconcile against an
already-modelled project (update what changed, flag what's gone) is the *reconcile* slice —
a separate, larger effort. Don't fake it here.

## Guardrails
- One altitude per level. Components are things; connections are messages; flows are
  sequences. Don't blur them.
- Never invent wiring you didn't see in the code. If REC→PIS isn't in the source, it isn't
  on the board. Say what you inferred.
- Don't dump every class onto one level to look thorough. Fewer honest nodes win.
- Read-only until the Phase 6 approval. The seed is the only bulk mutation; make it count.
