# flow-state-ai

A **private** Claude Code plugin marketplace for [Flow State](https://github.com/OliverRegan/flow-state),
the layered architecture-diagram tool. This repo holds the skills and MCP wiring that make
Claude productive with Flow State, kept separate from the app's source code.

## What's here

```
.claude-plugin/
  marketplace.json          # marketplace manifest (lists the plugins below)
plugins/
  flow-state/               # the Flow State plugin
    .claude-plugin/
      plugin.json
    skills/
      flow-state-bootstrap/ # derive a layered model + ordered flows from a repo
    .mcp.json               # Flow State MCP server connection (token via env var)
    README.md
```

## Install

In Claude Code:

```
/plugin marketplace add OliverRegan/flow-state-ai
/plugin install flow-state@flow-state-ai
```

Then set `FLOW_STATE_MCP_TOKEN` (and optionally `FLOW_STATE_MCP_URL`) — see
[`plugins/flow-state/README.md`](plugins/flow-state/README.md) for details.

## What you get

- The **`flow-state-bootstrap`** skill: survey a codebase, derive levels → components →
  connections → **ordered end-to-end flows**, propose, then seed into Flow State over MCP.
- The **Flow State MCP server** pre-wired, so `flow_state__*` tools light up on install.

## Notes

- This is a **private** repo — all rights reserved, not for distribution.
- It contains **no application source and no secrets**. The MCP connection is configured
  entirely through environment variables (`FLOW_STATE_MCP_URL`, `FLOW_STATE_MCP_TOKEN`).
- Installing a marketplace from a private GitHub repo works as long as your local git/`gh`
  auth can read the repo.
