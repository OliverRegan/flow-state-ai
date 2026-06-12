# `flow_state__seed_project` payload schema

One atomic call: `flow_state__seed_project(projectId, payload)`. The project must already
exist. Everything in `payload` cross-references **by name** (case-insensitive); the server
resolves names → ids as it builds the graph, in this order: levels → components →
re-parent components → connections → flows → flow steps → auto-layout every touched level.

Any failure rolls the **entire** call back. Levels are appended after any existing ones on
the project.

## Shape

```jsonc
{
  "levels": [
    { "name": "Container", "description": "Independently deployable units and datastores" }
  ],
  "components": [
    {
      "name": "Backend",
      "description": "Spring Boot API + MCP server",
      "levelName": "Container",          // must match a level in this payload
      "parentName": "Flow State",        // optional: parent component's name…
      "parentLevelName": "Context",      // …and the level that parent is on
      "owner": "platform",               // optional
      "componentType": "service",        // optional archetype label → badge/styling
      "positionX": null,                 // optional — omit; auto-layout places nodes
      "positionY": null
    }
  ],
  "connections": [
    {
      "name": "POST /api/projects/{id}/components",  // becomes the sequence-diagram label
      "description": "Create a component in a level",
      "levelName": "Container",          // source & target must be on this level
      "sourceName": "Frontend",
      "targetName": "Backend",
      "edgeType": "default"              // default | straight | smoothstep | step | bezier
    }
  ],
  "flows": [
    {
      "name": "Create a component",
      "description": "User adds a node to a level",
      "color": "#14b8a6",
      "steps": [
        { "levelName": "Container", "connectionName": "POST /api/projects/{id}/components" },
        { "levelName": "Container", "connectionName": "SELECT level by id" }
        // steps are ordered; a connectionName may repeat (A→B, B→A, A→B)
      ]
    }
  ]
}
```

## Field reference

- **SeedLevel**: `name` (required), `description`.
- **SeedComponent**: `name` (required), `description`, `levelName` (required, must match a
  payload level), `parentName` + `parentLevelName` (both required together to set a
  cross-layer parent), `owner`, `componentType`, `positionX`, `positionY`.
- **SeedConnection**: `name`, `description`, `levelName` (required), `sourceName`
  (required), `targetName` (required), `edgeType`.
  **Not available here:** `protocol`, `synchrony`, `destination`, `payload`,
  `payloadLanguage`. Set those in a follow-up `update_connection` pass, or create the
  connections with `bulk_create_connections` instead (see SKILL.md "Enriching contracts").
- **SeedFlow**: `name` (required), `description`, `color` (`#rrggbb`), `steps`.
- **SeedFlowStep**: `levelName` (required), `connectionName` (required) — references a
  connection created earlier in the same payload, by name on that level.

## Result

```jsonc
{ "levelsCreated": 1, "componentsCreated": 8, "connectionsCreated": 11,
  "flowsCreated": 3, "warnings": ["Level 'Component' has 63 components — …"] }
```

Always read `warnings`. A density warning (>50 nodes on a level) means redesign the level
split and re-seed into a fresh project, rather than living with an overwhelming canvas.
