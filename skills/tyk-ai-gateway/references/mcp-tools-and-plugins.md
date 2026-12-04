# Tools, MCP and plugins in AI Studio

Last verified: 2026-12-04 against AI Studio 2.3.0 (`tykio/tyk-ai-studio`, `tykio/tyk-microgateway`, `tykio/tyk-ai-studio-ent`, `tykio/tyk-microgateway-ent`), with Tyk Dashboard and Gateway 5.16.0

The tool, REST and MCP calls below work on the Community Edition images. The Tyk Dashboard MCP
integration, Tyk Gateway (open source) connections and MCP analytics are Enterprise Edition
features and need the Enterprise images with a licence; the Dashboard example below connects to
a Tyk Dashboard 5.16.0 that manages two MCP proxies.

See [Tools](https://tyk.io/docs/ai-management/ai-studio/tools),
[Tyk Dashboard MCP integration](https://tyk.io/docs/ai-management/ai-studio/tyk-mcp-integration),
[MCP on open-source Tyk Gateway](https://tyk.io/docs/ai-management/ai-studio/tyk-oss-gateway-mcp),
[MCP analytics with Tyk Pump](https://tyk.io/docs/ai-management/ai-studio/tyk-mcp-analytics),
[Plugins](https://tyk.io/docs/ai-management/ai-studio/plugins/overview),
[Prompt Compressor](https://tyk.io/docs/ai-management/ai-studio/prompt-compressor),
[Tyk MCP Gateway](https://tyk.io/docs/ai-management/mcp-gateway/overview).

## Which MCP is which

| | AI Studio tool | Tyk Gateway MCP proxy |
| --- | --- | --- |
| What it is | A REST API described by an OpenAPI document, which AI Studio can also serve over MCP | An MCP proxy in front of a remote MCP server, or a REST API exposed as MCP, on Tyk Gateway |
| Served by | The AI Studio edge (and the embedded gateway) at `/tools/{slug}` and `/tools/{slug}/mcp` | Tyk Gateway, on the proxy's listen path |
| Caller credential | The AI Studio App secret | A Tyk access key, JWT or OAuth token, under Tyk policies |
| Edition | Both | See the `tyk-mcp-gateway` skill |
| Skill | this one | the `tyk-mcp-gateway` skill |

Use the `tyk-mcp-gateway` skill for anything about MCP proxies on Tyk Gateway: proxying a remote
MCP server, REST to MCP, tool allow lists, per-tool rate limits, OAuth for MCP clients.

## A tool, called over REST and over MCP (both editions)

Create a tool from an OpenAPI 3 document. `oas_spec` must be the base64 encoding of the
document. A new tool is usable in chat only; `rest_access_enabled` and `mcp_access_enabled`
open it on the gateway.

```bash
SPEC='{"openapi":"3.0.3","info":{"title":"Model catalogue","version":"1.0.0"},"servers":[{"url":"http://llm-beta:8080"}],"paths":{"/v1/models":{"get":{"operationId":"listModels","summary":"List the models this backend offers","responses":{"200":{"description":"A list of models","content":{"application/json":{"schema":{"type":"object"}}}}}}}}}'
B64=$(printf '%s' "$SPEC" | base64 | tr -d '\n')
python3 <skill-dir>/scripts/aistudio_admin.py request POST /api/v1/tools --data "{\"data\":{\"type\":\"tools\",\"attributes\":{\"name\":\"Model catalogue\",\"description\":\"Lists models\",\"tool_type\":\"REST\",\"oas_spec\":\"$B64\",\"privacy_score\":0,\"operations\":[\"listModels\"],\"rest_access_enabled\":true,\"mcp_access_enabled\":true}}}"
```

```json
201 {"data":{"type":"tools","id":"2","attributes":{"name":"Model catalogue","description":"Lists models","tool_type":"REST","oas_spec":"<base64>","privacy_score":0,"operations":["listModels"],"auth_key":"[redacted]","has_auth_key":false,"auth_schema_name":"","active":true,"namespace":"","file_stores":[],"filters":[],"dependencies":[],"slug":"model-catalogue","rest_access_enabled":true,"mcp_access_enabled":true,"app_grantable":true,"rest_endpoint_url":"http://localhost:9091/tools/model-catalogue","mcp_endpoint_url":"http://localhost:9091/tools/model-catalogue/mcp"}}}
```

`operations` lists the `operationId` values callers may use. The endpoint URLs in the response
come from the control plane's `PROXY_URL`. Tool id 1 already exists on a new installation (a
built-in chat tool named `Generative UI`), so the first tool you create is id 2. The tool's
server host must be reachable under the internal-address rules (`architecture-and-setup.md`).

Two refusals at creation:

- A name that differs from an existing tool's only by case, spaces or punctuation:
  `409 ... "tool name \"model catalogue\" is too close to tool 2 (\"Model catalogue\"): both have the slug \"model-catalogue\", ..."`.
- A document that is not OpenAPI 3: `400 ... "invalid OpenAPI specification: oas_spec does not decode to a usable OpenAPI 3 document: ..."`.

Grant it to an App with `tool_ids` (the `PATCH` keeps the App's other fields), then push:

```bash
python3 <skill-dir>/scripts/aistudio_admin.py request PATCH /api/v1/apps/1 --data \
  '{"data":{"type":"apps","attributes":{"tool_ids":[2]}}}'
python3 <skill-dir>/scripts/aistudio_admin.py push
```

REST call (the body names the operation; a request without a body gets
`400 {"status":400,"message":"invalid request body","error":"EOF"}`):

```bash
curl -s -X POST http://localhost:9091/tools/model-catalogue \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"operation_id":"listModels","params":{},"payload":{},"headers":{}}'
```

```json
{"data":[{"id":"beta-fast","object":"model","owned_by":"beta"},{"id":"beta-deep","object":"model","owned_by":"beta"}],"object":"list"}
```

MCP call (streamable HTTP, JSON-RPC). `initialize` returns a session id header to send on the
following requests:

```bash
curl -s -i -X POST http://localhost:9091/tools/model-catalogue/mcp \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'
```

```text
HTTP/1.1 200 OK
Content-Type: application/json
Mcp-Session-Id: mcp-session-aa23051a-8913-4580-bbcd-3146b7d37f77

{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-03-26","capabilities":{"tools":{"listChanged":true}},"serverInfo":{"name":"Model catalogue","version":"1.0.0"}}}
```

With `-H "Mcp-Session-Id: <id>"` added:

```text
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
-> {"jsonrpc":"2.0","id":2,"result":{"tools":[{"annotations":{"readOnlyHint":true,"destructiveHint":false,"idempotentHint":true,"openWorldHint":true},"description":"List the models this backend offers","inputSchema":{"properties":{},"type":"object"},"name":"listModels"}]}}

{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"listModels","arguments":{}}}
-> {"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"{\"data\":[{\"id\":\"beta-fast\",\"object\":\"model\",\"owned_by\":\"beta\"},{\"id\":\"beta-deep\",\"object\":\"model\",\"owned_by\":\"beta\"}],\"object\":\"list\"}"}]}}
```

Each selected operation becomes one MCP tool named after its `operationId`.

| Case | Answer |
| --- | --- |
| No credentials on `/tools/{slug}/mcp` | `401 {"status":401,"message":"missing Authorization header or apiKey query parameter for tool request"}` with a `WWW-Authenticate: Bearer realm="MCPResources", resource_metadata_uri=...` header |
| An App that does not hold the tool | `401 {"status":401,"message":"invalid credential"}` |

From the [Tools](https://tyk.io/docs/ai-management/ai-studio/tools) page:
a call over an access method that is switched off is refused with `403`; a tool can be used with
an LLM only when the tool's privacy level is not higher than the LLM's; MCP clients can also
sign in with OAuth instead of sending the App secret.

## Tyk Dashboard MCP integration (Enterprise Edition)

AI Studio connects to a Tyk Dashboard and imports the MCP proxies that Dashboard manages, so
they can be published in the AI Portal beside LLMs and tools
([Tyk Dashboard MCP integration](https://tyk.io/docs/ai-management/ai-studio/tyk-mcp-integration)).
Tyk Gateway serves the MCP traffic; AI Studio is not on that path. On the Enterprise images,
against Tyk Dashboard and Gateway 5.16.0 (the AI Studio container on the Dashboard's Docker
network):

```text
GET  /api/v1/tyk-mcp/status    -> 200 {"available":true,"enabled":true,...,"connections":0,...}
POST /api/v1/tyk-connections   {"name":"Example Dashboard","kind":"dashboard","dashboard_url":"http://tyk-dashboard:3000",
                                "gateway_base_url":"http://localhost:<gateway port>","dashboard_access_token":"<Dashboard user API key>",
                                "org_id":"<organisation id>","allow_internal_host":true}
                               -> 201, "status":"pending","declared_mode":"catalogue","has_token":true (the key is never returned)
POST /api/v1/tyk-connections/1/probe    -> 200, "reachable":true, capabilities apis_read, mcp_read, mcp_supported,
                                           policies_read, rest_to_mcp_supported all "ok"
POST /api/v1/tyk-connections/1/activate -> 200
POST /api/v1/tyk-connections/1/sync     -> 202
GET  /api/v1/mcp-servers                -> both MCP proxies of the Dashboard, each with "origin":"dashboard",
                                           "tyk_api_id", "listen_path", "endpoint_url" on the Gateway, its tools
                                           under "primitives", and "is_active":false
```

- `allow_internal_host` is needed when the Dashboard is on a private address, as in a Compose
  network.
- Publishing an imported server needs a privacy score first:
  `POST /api/v1/mcp-servers/{id}/activate` answers
  `409 ... "an administrator must set a privacy score before publishing"`; after
  `PATCH /api/v1/mcp-servers/{id}` with `{"privacy_score":0,"lock_version":0}` it answers
  `"is_active":true`.
- A new connection is in `catalogue` mode: it lists and imports. Asking it for a key for an App
  answers `422 ... "the connection runs in catalogue mode; keys are minted by the platform team"`.
  Per the documentation page, `broker` mode also issues, changes and revokes
  keys from the selected policies, and `full` mode also creates and edits MCP proxies and
  policies on the Dashboard.
- An imported MCP server is not the same thing as an AI Studio tool served over MCP.
- On a Dashboard connection, an MCP proxy that the **Register MCP server** wizard creates with
  API key authentication does not set
  [`stripAuthorizationData`](https://tyk.io/docs/api-management/client-authentication#managing-authorization-data),
  so Tyk Gateway sends the App's Tyk key on to the upstream MCP server. Proxies that AI Studio
  creates on a Tyk Gateway connection set it
  (https://tyk.io/docs/ai-management/ai-studio/how-to-register-mcp-proxy). Set it on the proxy
  when the upstream must not see the key.

Community Edition:

```text
GET /api/v1/tyk-connections  -> 403 {"errors":[{"title":"Enterprise Feature","detail":"the Tyk Dashboard MCP integration is an Enterprise Edition feature - visit https://tyk.io/ai-studio/pricing for more information"}]}
GET /api/v1/mcp-servers      -> 403 (same body)
```

Building the MCP proxies themselves is the `tyk-mcp-gateway` skill's subject.

## Tyk Gateway (open source) connections (Enterprise Edition)

From AI Studio 2.3.0, AI Studio Enterprise also governs MCP proxies on open source Tyk Gateway
clusters that have no Tyk Dashboard. It calls the Tyk Gateway API of each node; clients call the
gateways directly and AI Studio is not on the traffic path. Publishing in the AI Portal, Apps,
the **MCP credentials** page, community submissions and permissions work as on a Dashboard
connection (https://tyk.io/docs/ai-management/ai-studio/tyk-oss-gateway-mcp).

| Requirement | Why |
| --- | --- |
| Tyk Gateway 5.13 or later on each node | Earlier versions have no MCP proxies; the probe names each older node |
| The gateway `secret` | Sent as `X-Tyk-Authorization`. It gives full control of a gateway; AI Studio stores it encrypted |
| `TYK_AI_SECRET_KEY` set on AI Studio | Encrypts the gateway secret. Without it the integration does not start |
| One Redis shared by every node | Keys live in Redis, so a key created through one node works on all of them |
| A writable `app_path` on each node | The Tyk Gateway API writes proxy definitions there. The official image runs as a non-root user, so a new volume mounted at `app_path` must be writable by it |

Keep the Tyk Gateway API on a
[`control_api_port`](https://tyk.io/docs/tyk-oss-gateway/configuration#control_api_port) that
clients on the internet cannot reach.

**Creating the connection.** In **Settings > Tyk Connections**, **Connect to** is **Tyk Gateway
(open source)** (in the API, `"kind": "gateway"` on `POST /api/v1/tyk-connections`; the default
is `dashboard`; see https://tyk.io/docs/ai-management/ai-studio/ai-studio-swagger). The form takes a
name, a trust mode, the **Gateway API URL** of one node, the gateway secret, and the **Public
gateway base URL** that clients use (usually the load balancer or ingress). Node addresses are
usually internal, so **Allow the Gateway hosts to be on an internal network address** is normally
needed; it requires the `execute` action on `tyk-connections`. Without it, the save fails with
`url is not allowed by the Tyk Dashboard URL policy` (the message names the Dashboard on this
connection kind too).

| Trust mode | What AI Studio may do |
| --- | --- |
| Catalogue | Import the MCP proxies that the gateways serve |
| Broker | Also issue, rotate and revoke Tyk keys for Apps. Needs a shared Redis |
| Full | Also create MCP proxies on every node and keep the nodes in sync. Needs a dry-run proxy to validate |

Activation is a separate step on the **Tyk Connections** page and needs the `execute` action on
`tyk-connections`. With
[`TYK_MCP_REQUIRE_DIFFERENT_ACTIVATOR`](https://tyk.io/docs/ai-management/ai-studio/ai-studio-env#tyk_mcp_require_different_activator)
set to `true`, a different administrator must activate it.

**Test connection (the probe)** reports each node's version, whether the nodes accept the
secret, whether they share one Redis (AI Studio creates a switched-off test key through one node
and reads it through another), and whether a dry-run proxy validates.

**Finding the nodes** (**Find nodes by**; up to 64 nodes per connection):

| Option | Nodes |
| --- | --- |
| Single node | The **Gateway API URL** |
| List of nodes | The **Gateway API URL** plus each URL in **Other node URLs** |
| DNS | Every address the hostname of the **Gateway API URL** resolves to, resolved again at each sync. Suits a Kubernetes headless Service or a Docker Compose service name. The URL, `Host` header and TLS server name keep the hostname |

**Keeping the nodes in sync.** An open source node keeps API definitions on its own disk, and no
Gateway API call changes a whole cluster. AI Studio therefore stores the definition of every
proxy it creates (encrypted, in its own database), and at each sync writes missing or outdated
proxies to each node, removes the ones it no longer needs, and reloads the node. A direct edit to
an AI Studio proxy on a node is restored at the next sync. Proxies it creates have an API ID that
starts with `studio-` plus a random part per connection, so two installations or two connections
can share a cluster without removing each other's proxies.

- With **The nodes share app_path (shared volume)** selected, AI Studio writes each proxy through
  one node and a group reload loads it everywhere; a new node serves the proxies from its first
  start. Without shared storage, a new node answers `404` on the AI Studio listen paths until the
  next sync. The default sync interval is 300 seconds
  ([`TYK_MCP_SYNC_MIN_INTERVAL`](https://tyk.io/docs/ai-management/ai-studio/ai-studio-env#tyk_mcp_sync_min_interval)
  sets the minimum); autoscaling gateways need shared storage or a short interval.
- The **Gateway nodes** panel (`GET /api/v1/tyk-connections/{id}/nodes`) shows each node's
  version, proxy counts, last sync and state: **In sync**, **Pending** (a write failed, a reload
  has not finished or the secret was refused; retried at the next sync), **Unreachable**, or
  **Gone** (no longer found; the row is kept for history).
- A proxy that AI Studio did not create and that only some nodes serve is imported with the number
  of nodes serving it. It can be published, but AI Studio issues no keys for it and it cannot be
  added to an App until every node serves it.

**Keys and Key access.** Policies on an open source gateway are files on each node, so a key that
names a policy a node did not load fails there. Keys that AI Studio issues on a Tyk Gateway
connection therefore carry the access rights directly, one entry per MCP proxy the App uses, and
work on every node at once through the shared Redis. Each MCP server on this connection kind has
a **Key access** section instead of **Access policies**:

| Field | Empty means |
| --- | --- |
| **Allowed tools** (exact names). `tools/list` shows only these tools | Every tool of the proxy |
| **Requests** per **seconds** (rate limit per App key on this server) | No rate limit |
| **Quota (requests)**, renewed every **seconds** (per App key on this server) | No quota |

Limits apply separately per server; the key has no limits other than those of its servers.
**Save key access** rewrites the keys of every App that uses the server at once, without
approval. Giving an App an additional server, which lets its key reach a new proxy, waits for an
administrator to apply it, as on a Dashboard connection
([Policy changes on keys](https://tyk.io/docs/ai-management/ai-studio/mcp-access-keys#policy-changes-on-keys)).
Rights for other APIs that someone adds to a key on the gateway are kept and shown as external.

**Registering a proxy (Full mode).** The **Register MCP server** wizard is the one used on a
Dashboard connection (https://tyk.io/docs/ai-management/ai-studio/how-to-register-mcp-proxy),
except that a gateway node validates the preview as a dry run that writes nothing; proxies with
API key authentication get `stripAuthorizationData`, so the client's Tyk key does not reach the
upstream; and the upstream credential is written into the definition on every node's disk. Use a
gateway secret reference rather than a literal token, for example `$secret_env.WEATHER_TOKEN`,
which reads `TYK_SECRET_WEATHER_TOKEN` from the gateway's environment. Endpoints in the AI Portal
are the **Public gateway base URL** plus the listen path, or the proxy's custom domain.

**Boundaries.** AI Studio calls only `/hello`, `/tyk/mcps`, `/tyk/keys` and `/tyk/reload` on the
Gateway API and refuses any other call before sending it. It never manages REST or GraphQL APIs,
policies, certificates or OAuth clients on the gateways, and never changes or deletes an MCP proxy
it did not create.

**What still needs a Tyk Dashboard connection:** REST API to MCP proxies, API templates, policies
and policy bundles, MDCB data planes and gateway segmentation tags, and the **Import OpenAPI**
wizard on the **Tools** page. REST API to MCP proxies also need the Tyk Enterprise Edition of the
Gateway stack (https://tyk.io/docs/apim).

## MCP analytics through Tyk Pump (Enterprise Edition)

From AI Studio 2.3.0, AI Studio shows MCP usage for both Dashboard and Tyk Gateway (open source)
connections, from the Gateway's own analytics records
(https://tyk.io/docs/ai-management/ai-studio/tyk-mcp-analytics):

- the **Usage** tab of each MCP server: calls, errors, latency, use of each tool, resource and
  prompt, and the top Apps;
- the **MCP usage** section of App pages, in the admin UI and in the AI Portal (Portal users see
  their own Apps only);
- the **MCP traffic** panel on the AI Studio dashboard.

The admin views need the `read` action on `analytics`. AI Studio does not store API keys, request
or response bodies, or client addresses.

Prerequisites:

- Tyk Gateway 5.14 or later with
  [`enable_analytics`](https://tyk.io/docs/tyk-oss-gateway/configuration#enable_analytics) set to
  `true`.
- Traffic logs on each MCP proxy (`x-tyk-api-gateway.middleware.global.trafficLogs.enabled:
  true`). Proxies that AI Studio creates have it; a proxy created elsewhere records nothing until
  it is turned on.
- Tyk Pump 1.16 or later, with its stdout pump. Set `dont_purge_uptime_data: true`
  (`TYK_PMP_DONTPURGEUPTIMEDATA`) unless an uptime pump runs, or Pump looks for MongoDB at start
  and stops; `omit_detailed_recording: true` keeps raw requests and responses out of the records.
- [Vector](https://vector.dev) reading the Pump container's output, keeping records whose
  `mcp_stats.is_mcp` is `true`, and posting JSON arrays (plain or gzip) to the AI Studio ingest
  endpoint under `/api/v1/ingest/` with `Authorization: Bearer <ingest token>`. The MCP analytics
  page gives the exact URL, and the connection's **Analytics** section offers Pump and Vector
  configurations to copy.

The ingest token is generated in the connection's **Analytics** section, shown once and stored
only as a hash; **Rotate token** stops the old one at once and **Revoke** stops all analytics for
the connection (both need the `write` action on `tyk-connections`). A token belongs to one
connection: records for APIs that are not MCP servers of that connection are counted and dropped.
Calls are attributed to an App by the key AI Studio issued for it on that connection (by key hash,
or the key itself when the gateway has `hash_keys` off), or else by a key alias that names such an
App; servers using OAuth, JWT, mTLS or no authentication are counted per server only.

| Ingest answer | Meaning (Pump drops the batch unless noted) |
| --- | --- |
| `401` | Missing, wrong or revoked token, or a disabled connection |
| `400` | The body is not a JSON array |
| `413` | Over 16 MiB (also after gzip) or over 5,000 records |
| `415` | Another content encoding |
| `404` | Community Edition, or `TYK_MCP_ENABLED=false` |
| `429` / `503` | Over 20 batches a second for one connection / AI Studio busy; retried |

Delivery is at least once and records carry no ID, so a resent batch can be counted twice.
Records written while Vector is down are lost. A tool result with `isError` counts as a success,
REST-to-MCP proxies report no upstream latency, and AI Studio does not yet delete old MCP call
records, so that table grows with MCP traffic.

## Plugins

AI Studio and the edge can load plugins (see
[Plugins](https://tyk.io/docs/ai-management/ai-studio/plugins/overview); the feature table on
the overview page lists the plugin system in both editions). `GET /api/v1/plugins` on a fresh
installation returns an empty list in both editions:
`{"data":[],"meta":{"total_count":0,"total_pages":0,"page_size":20,"page_number":1},"updates_available":0}`.

The plugin marketplace reads a public index
(https://raw.githubusercontent.com/TykTechnologies/tyk-ai-studio-plugins-ce/main/index.yaml).
As of the index generated on 2026-11-30 it lists these plugins, all marked `maturity: beta`, with
these newest versions:

| Plugin (marketplace ID) | Newest version | Needs AI Studio | Licence in the index | Enterprise only |
| --- | --- | --- | --- | --- |
| Rate Limiter (`com.tyk.rate-limiter`) | 1.2.2 | 2.3.0 | AGPL v3 | No |
| LLM Response Cache (`com.tyk.llm-cache`) | 1.3.1 | 2.3.0 | AGPL v3 | No |
| LLM Firewall (`com.tyk.llm-firewall`) | 1.2.0 | 2.3.0 | AGPL v3 | No |
| LLM Price Sync (`com.tyk.llm-price-sync`) | 1.1.1 | 2.3.0 | AGPL v3 | No |
| Git RAG Ingestion (`com.tyk.github-rag-ingest`) | 1.1.1 | 2.3.0 | AGPL v3 | No |
| Prompt Compressor (`com.tyk.prompt-compressor`) | 1.0.4 | 2.3.0 | AGPL v3 | No |
| Next Moca Runtime Defense for AI Agents (`com.nextmoca.runtime-context-defense`) | 0.1.4 | 2.3.0 | Apache-2.0 | No |
| Advanced LLM Cache (`com.tyk.advanced-llm-cache`) | 1.3.2 | 2.3.0 | Commercial; semantic caching is Enterprise Edition only (`editions.md`) | Yes |
| LLM Load Balancer (`com.tyk.enterprise.llm-load-balancer`) | 1.2.1 | 2.3.0 | Commercial | Yes |
| OAuth2 Client Credentials Auth (`com.tyk.enterprise.oauth2-client-credentials`) | 1.3.3 | 2.3.0 | Commercial | Yes |
| Asset Catalog (Enterprise) (`com.tyk.enterprise.asset-catalog`) | 1.2.0 | 2.2.1 | Commercial | Yes |

Upgrading to AI Studio 2.3 includes installing the 2.3.0 releases of the shipped plugins (llm-cache
1.3.1, llm-load-balancer 1.2.1, advanced-llm-cache 1.3.2, rate-limiter 1.2.2, llm-firewall 1.2.0,
llm-price-sync 1.1.1, github-rag-ingest 1.1.1, oauth2-client-credentials 1.3.3) and approving any
new scopes; for example advanced-llm-cache now needs `apps.write`. Request-path plugins built on
an older SDK keep a 4 MiB message limit and larger requests get `413`. From 2.3.0 an edge refuses
requests to an LLM with `503` (`plugin_load_failed`) while any of its plugins cannot load, and
runs an LLM's plugins in the order set on the LLM
(https://tyk.io/docs/developer-support/release-notes/ai-studio,
https://tyk.io/docs/ai-management/ai-studio/plugins/edge-gateway).

On the `/ai/`, `/v1`, `/router/` and `/anthropic/` endpoints, the plugin chain runs on the
internal `/llm/` hop. The `X-Cache*`, `X-Tyk-Compression*`, `X-LB-*` and `X-RateLimit-*` headers
that plugins set reach the client on buffered and streamed responses; a plugin's 4xx block does
not fail over to the next rung of a failover waterfall, while a `5xx` or `429` block does
(https://tyk.io/docs/ai-management/ai-studio/plugins/edge-gateway).

The control plane log states the precondition: `AI_STUDIO_OCI_CACHE_DIR` "unset disables OCI
plugins and the plugin marketplace". With
`MARKETPLACE_ENABLED=false`, as in the evaluation stack, `GET /api/v1/marketplace/plugins` is
not registered and returns the admin UI page. Re-read the index before naming a plugin or a
version to a user; it changes independently of AI Studio releases.

### Prompt Compressor (both editions)

The Prompt Compressor plugin (from AI Studio 2.3.0, Community and Enterprise) makes LLM request
bodies smaller on the Edge Gateway, so the vendor bills fewer input tokens. It targets tool
output: test runs, build logs, directory listings and large JSON
(https://tyk.io/docs/ai-management/ai-studio/prompt-compressor).

- **Where it runs.** Only on Edge Gateways, as a post-authentication plugin on `/llm/`, which also
  covers `/ai/`, `/v1`, `/router/` and `/anthropic/` through the internal `/llm/call/` step.
  Studio Chat and the embedded gateway of AI Studio are not compressed, so at least one edge is
  needed. Formats: OpenAI Chat Completions (and OpenAI-compatible vendors), OpenAI Responses,
  Anthropic Messages, Google AI and Vertex AI (Gemini), Bedrock Converse and Ollama; other bodies
  pass unchanged. Request filters and guardrails run after it and check the compressed body.
- **Deterministic.** The output depends only on the input text and the policy, so the start of a
  conversation compresses the same way on every turn and the vendor's prompt cache keeps hitting.
  A policy change costs each affected session one cache miss.
- **Levels** (each includes the ones below): `0` off; `1` lossless (compact JSON, strip ANSI codes,
  overwritten progress lines and extra whitespace; the default); `2` noise reduction for known
  formats (test runners keep every failure and the totals, logs and listings keep error lines,
  long JSON arrays keep the first and last 5 items and unusual ones); `3` aggressive (cut tool
  output over `max_unit_tokens` to its start and end, optional masking of old tool results, an
  optional external engine, Headroom or LLMLingua-2). `protect_patterns` and
  `protect_recent_turns` (default 1 turn kept at level 1 at most) protect content. On an LLM with
  request filters the plugin stops at level 2 unless `lossy_with_request_filters` is `true`.
- **Modes.** `audit` (the default) records the projected saving and forwards the original body;
  `enforce` forwards the compressed body; `off`. The mode applies to every LLM the plugin is
  attached to. Run a level in `audit` before enforcing it.
- **Policies and bindings.** Named policies; the first match wins: App metadata key
  `prompt_compressor.policy`, then an `app:<id>` binding, `llm_id:<id>`, `llm:<slug>`, then
  `default_policy`. Do not use the per-LLM plugin configuration override for bindings.
  `drop_tools` removes named tool definitions to save tokens; it is not access control.
- **Scopes to approve:** `kv.readwrite`, `control.send`, `pricing.read`, `apps.read` and
  `llms.read`. Without `apps.read` the plugin compresses nothing sent through an App.
- **Order on the LLM:** LLM Firewall (when post-auth), the cache plugins, Rate Limiter, Prompt
  Compressor, LLM Load Balancer. A response cache before the compressor answers hits without
  compression and keys on the body the client sent, so a policy change causes no cache misses.
- **Response headers**, including on streams: `X-Tyk-Compression` (`applied`, `audit`,
  `bypassed`, `skipped`, `rejected` or `failed_open`), `X-Tyk-Compression-Tokens-Saved` and
  `X-Tyk-Compression-Policy`. With `allow_client_bypass: true` a client can send
  `X-Tyk-Compression: off`.
- **Fails open.** On an error, a timeout or a compressed body that fails its checks, the request
  goes to the vendor exactly as sent. With an external engine, `failure_mode: closed` returns
  `502` instead (in `enforce` only). Bodies over `max_body_bytes` (default 4 MiB) pass unchanged.
- **Never changed:** tool call IDs, images, thinking and reasoning blocks, signatures, cache
  markers such as `cache_control` and `cachePoint`, and the structure of the body; only string
  values change, and a compressed unit is never longer than the original.
- **Pages:** **Dashboard** (tokens and cost saved, cache-read share with a warning when it drops
  after a policy change, unused tool definitions per App), **Policies** and **Preview**. Edges
  send only counts and IDs; AI Studio keeps them 90 days.

Settings, engines and permissions:
https://tyk.io/docs/ai-management/ai-studio/prompt-compressor-reference. Install and enforce:
https://tyk.io/docs/ai-management/ai-studio/how-to-set-up-prompt-compressor (the page installs
1.0.3; the index lists 1.0.4 as the newest).
