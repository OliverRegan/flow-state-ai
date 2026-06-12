# flow-state (plugin)

Claude Code plugin for [Flow State](https://github.com/OliverRegan/flow-state) — a layered
architecture-diagram tool. It bundles:

- **`flow-state-bootstrap` skill** — walks a code repository and derives a layered model
  (levels → components → connections → **ordered end-to-end flows**), then seeds it into Flow
  State over MCP. The flow derivation is the differentiated part: tracing a request
  end-to-end into ordered steps needs reading comprehension a regex can't do.
- **Flow State MCP server connection** — pre-wired `.mcp.json` so the `flow_state__*` tools
  are available as soon as the plugin is installed (and your backend is reachable).

## Install

```
/plugin marketplace add OliverRegan/flow-state-ai
/plugin install flow-state@flow-state-ai
```

## Configure the MCP connection

The bundled MCP server reads two environment variables (no secrets are stored in this repo):

| Variable | Default | Meaning |
|----------|---------|---------|
| `FLOW_STATE_MCP_URL` | `http://localhost:8080/mcp/sse` | SSE endpoint of your Flow State backend |
| `FLOW_STATE_MCP_TOKEN` | _(required)_ | A Flow State personal access token (`fs_pat_…`) |

Set them before launching Claude Code, e.g.:

```bash
export FLOW_STATE_MCP_TOKEN="fs_pat_xxxxxxxx"
# export FLOW_STATE_MCP_URL="https://flow-state.example.com/mcp/sse"   # if not local
```

Generate a token from the Flow State app, and run the backend
(`mvn spring-boot:run` or the published Docker image `ollieregan1/flow-state:latest`).

## Use

Once the backend is reachable and the token is set, ask Claude to "model this repo in Flow
State" (or invoke the skill directly). It will survey the repo, propose levels / components /
connections / flows, and — on your approval — seed them with a single atomic `seed_project`
call, then render a flow to prove the steps trace correctly.
