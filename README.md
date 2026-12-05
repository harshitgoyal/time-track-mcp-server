# TimeTrack

A real timesheet tool — log billable hours through a browser, or through an
AI assistant, and both see the exact same data. One application, two front
doors onto the same SQLite database:

1. **Website** (served from `./static`) — for people, in a browser
2. **MCP server**, mounted at `/mcp` — for AI assistants, over Streamable HTTP

Both talk to the exact same `database.py` functions — nothing duplicated.

---

## How to execute (local)

Prerequisites: Python 3.12+, [uv](https://docs.astral.sh/uv/) installed.

```bash
# 1. install dependencies (pyproject.toml already declares them)
uv sync

# 2. run the app
uv run uvicorn main:app --reload

# 3. open both front doors
#    website : http://127.0.0.1:8000
#    MCP     : http://127.0.0.1:8000/mcp
```

Note: a browser `GET` on `/mcp` correctly shows **Method Not Allowed (405)** —
the MCP protocol only accepts `POST` JSON-RPC requests. That 405 is the sign
of a healthy endpoint, not an error.

### Local test of the MCP endpoint

```bash
curl -s -X POST http://127.0.0.1:8000/mcp/ \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

A healthy server responds with an SSE body containing
`"serverInfo":{"name":"TimeTrack",...}`.

---

## How it runs on Databricks Apps

The app is deployed as a Databricks App named **mcp-timetrack-server**:

* App URL: `https://mcp-timetrack-server-3559445142549894.aws.databricksapps.com`
* Website: `https://...databricksapps.com/`
* MCP endpoint: `https://...databricksapps.com/mcp/`
* Launch command (from `app.yaml`): `uv run uvicorn main:app --host 0.0.0.0 --port 8000`
* `requirements.txt` pins `uv`; the Apps build installs it, then `uv run` syncs
  the real dependencies from `pyproject.toml` at container start.

### Deploy / redeploy

Run from the project root (compute ACTIVE, no pending deployment):

```bash
# always inspect state first
databricks apps get mcp-timetrack-server --output JSON

# deploy the current directory as the new snapshot
databricks apps deploy mcp-timetrack-server \
  --source-code-path /Workspace/Users/goyyal.harsh@gmail.com/TimeTrackProject/timetrack \
  --output JSON

# confirm and watch startup
databricks apps get mcp-timetrack-server --output JSON
databricks apps logs mcp-timetrack-server --tail-lines 50
```

If `compute_status.state` is `STOPPED`, run
`databricks apps start mcp-timetrack-server --timeout 20m --output JSON`
before deploying. The build log line `Security scan failed: scanner run failed`
has appeared on every deploy, including successful ones — it is a scanner
infrastructure issue, not a deploy blocker.

### Authentication

The app URL requires a **user Databricks OAuth token** (compute/notebook tokens
are rejected with 401). Get one with the Databricks CLI after
`databricks auth login --host https://dbc-6879cb9c-e32d.cloud.databricks.com`:

```bash
# Git Bash / Linux — handles both JSON and plain-text CLI output
TOKEN=$(databricks auth token --host https://dbc-6879cb9c-e32d.cloud.databricks.com | python -c "
import sys, json
raw = sys.stdin.read().strip()
try:
    print(json.loads(raw)['access_token'])
except Exception:
    print(raw)
")
echo "token length: ${#TOKEN}"
```

### Test the deployed MCP server

**1. Browser check** — visiting `/mcp/` and seeing **Method Not Allowed**
means the MCP server is mounted and alive (404 would mean broken).

**2. Full handshake (Git Bash):**

```bash
curl -s -X POST https://mcp-timetrack-server-3559445142549894.aws.databricksapps.com/mcp/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

Expect `"serverInfo":{"name":"TimeTrack","version":"4.2.7"}`.

**3. List the tools:**

```bash
curl -s -X POST https://mcp-timetrack-server-3559445142549894.aws.databricksapps.com/mcp/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

**4. MCP Inspector** — `npx @modelcontextprotocol/inspector`, transport
Streamable HTTP, URL = the `/mcp/` address, header `Authorization: Bearer <token>`,
then Connect to browse tools/resources/prompts interactively.

### Connecting an MCP client (deployed)

Point any MCP client (Claude, Cursor, VS Code) at the `/mcp/` URL with the same
`Authorization: Bearer <token>` header. Locally, no auth is needed:

```json
{
  "mcpServers": {
    "timetrack": { "url": "http://127.0.0.1:8000/mcp" }
  }
}
```

### Troubleshooting

| Symptom | Meaning / fix |
|---|---|
| `/mcp` returns 404 | MCP app not mounted — check `app.mount("/mcp", mcp_app)` exists in `main.py` |
| `/mcp/` returns 405 in a browser | Healthy — MCP only accepts POST |
| `POST /mcp` → 307 redirect | Expected; clients follow it to `/mcp/` |
| 401 `{}` | Token rejected — re-run `databricks auth login`, get a fresh user OAuth token |
| App won't deploy | Run `apps get`; compute must be `ACTIVE` with no `pending_deployment` |

---

## What's inside

| Primitive | Name | What it does |
|---|---|---|
| Tool | `log_time` | Logs a new time entry — appears on the website immediately |
| Tool | `get_timesheet` | One employee's entries, optionally filtered by date range |
| Tool | `get_project_summary` | Total hours per project, broken down by employee (real `GROUP BY`) |
| Tool | `list_projects` | Every project with at least one logged entry |
| Resource | `timesheet://projects` | The current set of known project names |
| Prompt | `generate_weekly_report` | Structures a weekly hours report request |

## Two rules that matter in `main.py` (verified against official FastMCP docs)

1. `mcp.http_app(path="/")` — not `"/mcp"` — since `app.mount("/mcp", mcp_app)`
   already adds that prefix. Setting both doubles it into `/mcp/mcp`.
2. `FastAPI(lifespan=mcp_app.lifespan)` — passed at construction, not set
   afterward — or the MCP session manager silently never initializes.
3. The MCP app must be **mounted** (`app.mount("/mcp", mcp_app)`), not
   route-flattened into the outer FastAPI app — flattening drops the MCP
   app's middleware/session wiring and, with `path="/"`, leaves the MCP
   endpoint unreachable behind the website route. (This exact bug was hit,
   reproduced locally, and fixed by mounting — verified with a live MCP
   initialize + tools/list handshake after redeploy.)

## Files

- `database.py` — SQLite persistence, tested including real aggregation and a
  genuine restart-and-recover proof
- `main.py` — FastAPI app with MCP mounted at `/mcp` (the verified-correct
  mounting pattern)
- `app.yaml` — Databricks Apps launch command
- `requirements.txt` — pins `uv`; real deps come from `pyproject.toml` via `uv run`
- `static/` — the original frontend (3 tabs: entries, summary, log time)
- `timetrack_notebook.ipynb` — full walkthrough, database layer fully executed
  live
