# Agent Call Tracing

Last verified: 2026-12-04 against AI Studio 2.3.0

Agent Call Tracing turns the agent traffic that already passes through the gateway into readable
records of what each agent did. The agent needs no SDK and no code change. It is Enterprise
Edition only, available from AI Studio 2.3.0, and off by default.

See [Agent Call Tracing](https://tyk.io/docs/ai-management/ai-studio/agent-tracing),
[Turn on Agent Call Tracing](https://tyk.io/docs/ai-management/ai-studio/how-to-turn-on-agent-tracing),
[Read agent sessions](https://tyk.io/docs/ai-management/ai-studio/how-to-read-agent-sessions),
[Export agent traces](https://tyk.io/docs/ai-management/ai-studio/how-to-export-agent-traces),
[Request headers reference](https://tyk.io/docs/ai-management/ai-studio/agent-tracing-headers-reference),
[AI Studio environment variables](https://tyk.io/docs/ai-management/ai-studio/ai-studio-env).

## What a trace is made of

| Level | What it holds |
| --- | --- |
| Session | One conversation or one job of an agent |
| Turn | One user message or trigger and every call it causes. It starts with a model call that carries no tool results and ends when the model answers without asking for tools |
| Span | One call: an LLM call, a tool call, an MCP call or a data source query |

Each span records timing, App, user, model or tool, tokens, cost, and the result of every
gateway decision on that call (filter or budget block, failover attempt, routing choice,
guardrail outcome). Content (prompts, responses, tool arguments, tool results) is recorded only
when a content mode allows it (below).

Turn status is `ok`, `error` (the last call failed), `abandoned` (the model asked for tools and no
result came back before the turn idle timeout, 5 minutes by default) or `in_progress`.

## What is traced, and what is not

- LLM calls through `/llm/rest`, `/llm/stream`, `/ai/`, native API calls and Bedrock. On `/ai/`
  each provider attempt is its own span.
- Tools, MCP servers and data sources that AI Studio serves; each span links to the LLM call
  that asked for it.
- Edge Gateway plugin endpoints (`/plugins/`): one span per call, body not parsed.
- Tools the agent runs itself (a shell, file edits, a local MCP server): **inferred spans**. The
  gateway sees the model ask for the tool, then sees the result in the next request, and records
  a span between the two. Its duration is an upper bound.

Studio Chat, agent plugins and any call that does not pass through the gateway are not traced.

See https://tyk.io/docs/ai-management/ai-studio/agent-tracing

## Turn it on

On the AI Studio control plane:

```bash
AGENT_TRACING_ENABLED=true
AGENT_TRACING_KEY=<a long random value, 16 bytes or more>
# Optional: let Apps capture content (see "Content capture"); without this the ceiling is metadata
AGENT_TRACING_CONTENT_CEILING=redacted
AGENT_TRACING_CONTENT_DEFAULT_MODE=redacted
```

Restart AI Studio. Without `AGENT_TRACING_KEY` it uses `TYK_AI_SECRET_KEY`; with neither,
tracing does not start. To rotate the key, put the new value in `AGENT_TRACING_KEY`, move the old
one to `AGENT_TRACING_KEY_PREVIOUS` (one previous key only) and keep it until content retention
has passed.

On each Edge Gateway, set `AGENT_TRACING_ENABLED=true`. An edge captures only when it is an
Enterprise build with a valid licence, is connected to AI Studio, has its analytics pulse, and
tracing runs on AI Studio; otherwise it logs a warning and captures nothing. The edge gets the
content settings and the fingerprint key from AI Studio in the configuration sync and sends its
events in the analytics pulse.

An edge sends captured content only over a verified TLS connection to AI Studio. With
`EDGE_TLS_ENABLED=false` or `EDGE_SKIP_TLS_VERIFY=true` it sends metadata only, logs a warning at
start, and marks its spans `tyk.content.withheld=edge_link_unverified_tls`.

Community Edition ignores `AGENT_TRACING_ENABLED` (it logs a warning) and records nothing. The
agent tracing API lists `402 Payment Required` for it
(https://raw.githubusercontent.com/TykTechnologies/tyk-docs/refs/heads/production/swagger/5.16/ai-studio-swagger.yml).

See https://tyk.io/docs/ai-management/ai-studio/how-to-turn-on-agent-tracing

## Confirm it works

1. `GET /auth/features` shows `"feature_agent_tracing":true` (see `editions.md`).
2. `GET /api/v1/agent-tracing/config` returns the effective content and retention settings,
   including `content_ceiling` and `content_default_mode`. It never returns keys.
3. In the admin console, open **Agent sessions**. If tracing is not running the page says
   "Agent Call Tracing is not running". **Capture settings** on that page shows the ceiling and
   default mode.
4. Send a call that declares a session:

   ```bash
   curl -s http://localhost:9091/llm/rest/my-llm/v1/chat/completions \
     -H "Authorization: Bearer $KEY" \
     -H "X-Tyk-Session-Id: ticket-48213" \
     -H "X-Tyk-Agent-Path: /triage/researcher" \
     -H "Content-Type: application/json" \
     -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Summarise ticket 48213"}]}'
   ```

   AI Studio waits 30 seconds for late events before it assembles a session. Then
   `GET /api/v1/agent-tracing/sessions?session_id=ticket-48213` returns
   `{"data":[...session...],"next_cursor":...}` (default window: the last 24 hours), and the
   session appears in **Agent sessions**.

## Content capture

| Mode | What AI Studio stores |
| --- | --- |
| `off` | No content; error messages only, redacted and limited to 2 KB |
| `metadata` | Structure only: message roles and sizes, tool argument key names with value type and size, tool result type and size |
| `hashed` | Not available in 2.3.0; stored as `metadata` |
| `redacted` | Content with secrets removed and the personal data detectors applied (`[REDACTED:EMAIL]`) |
| `full` | Content with secrets removed; no personal data detection |

Every mode that keeps content strips secrets (field names such as `authorization`, `api_key`,
`password`, `cookie`, `client_secret`, `private_key` and token fields, in nested JSON, `key=value`
pairs and base64 values). Stored content is encrypted at rest (AES-256-GCM with a key derived from
the tracing key). Binary content is stored as a reference unless
`AGENT_TRACING_PAYLOAD_STORE_BINARY=true`. Limits: 256 KiB per part, 1 MiB per span by default.

The mode of each call is chosen in layers; each layer can only lower the result of the one above:

1. **Base mode**: the App's **Content mode**, or `AGENT_TRACING_CONTENT_DEFAULT_MODE` (default
   `off`) when the App inherits. Capped by the global ceiling `AGENT_TRACING_CONTENT_CEILING`.
2. **Request header** `X-Tyk-Trace-Capture`: can always lower the mode; can raise it only up to
   the request ceiling `AGENT_TRACING_CONTENT_MAX_REQUEST_OVERRIDE` (default `metadata`) or the
   App's lower **Highest mode a request may ask for**, never above the global ceiling.
3. **Resource maximum**: the **Maximum content mode** of the LLM, tool or data source.
4. **Store cap**: `AGENT_TRACING_STORE_CONTENT_MODE_CAP` (default `full`).

**The ceiling trap.** When `AGENT_TRACING_CONTENT_CEILING` is unset, the ceiling is the higher of
the default mode and the request ceiling: `metadata` with default settings. An App set to
`redacted` or `full` then captures metadata only. Set the ceiling explicitly whenever any App
should capture content. The 2.3.0 upgrade notes say the same.

If AI Studio cannot find the App of a call, or cannot read its settings, it captures no content,
and no header changes that.

Per App (**Tracing** section, or the App's `tracing` object in the API): **Tracing** on or off,
**Content mode**, **Highest mode a request may ask for**, **Session idle timeout** (1 minute to
168 hours), **Keep captured content (days)** (0 to 365). Changing them needs `traces:write`. Per
LLM, tool and data source: **Maximum content mode**; per LLM also **Don't send trace context to
this provider** (stops `traceparent`, `tracestate` and baggage going to that vendor; this one also
works on Community Edition).

See https://tyk.io/docs/ai-management/ai-studio/agent-tracing#content-capture

## Sessions, headers and grouping

A session is **declared** when the client sends a session id; all calls with the same id in the
same App join it. Otherwise it is **inferred**: calls are grouped by App credential (or user),
one rolling session per credential, closed after the session idle timeout (`30m` by default).
Agents that share an App credential at the same time share that inferred session, so declare
sessions when agents share an App. An inferred session continues in a new one at its next turn
after 4 hours or 5,000 spans; declared sessions and turns are never split.

Tyk headers (all optional):

| Header | Sets |
| --- | --- |
| `traceparent`, `tracestate` | W3C trace context; the trace is one turn |
| `X-Tyk-Session-Id` | The session (printable ASCII, 200 characters) |
| `X-Tyk-Session-Name` | Display name |
| `X-Tyk-Agent-Name`, `X-Tyk-Agent-Id` | The agent |
| `X-Tyk-Agent-Path` | Position in a hierarchy, such as `/planner/researcher` |
| `X-Tyk-User-Id` | The end user the agent acts for |
| `X-Tyk-Trace-Id`, `X-Tyk-Span-Id`, `X-Tyk-Parent-Span-Id` | Trace context when the client cannot send `traceparent` |
| `X-Tyk-Trace-Capture` | Requested content mode, up to the request ceiling |

The gateway strips the `X-Tyk-*` tracing headers before the upstream unless
`AGENT_TRACING_FORWARD_TYK_HEADERS=true`. Do not put personal data in a session id.

The gateway also reads, unchanged, the headers of other gateways and agent tools:

| Source | Headers |
| --- | --- |
| Helicone | `Helicone-Session-Id`, `Helicone-Session-Name`, `Helicone-Session-Path` |
| Portkey | `X-Portkey-Trace-Id`, `X-Portkey-Span-Id`, `X-Portkey-Parent-Span-Id` |
| OpenRouter and OpenCode | `X-Session-Id` |
| Bifrost | `X-Bf-Session-Id` |
| Agent Router | `Agent-Session-Id` |
| Amazon Bedrock AgentCore | `X-Amzn-Bedrock-Agentcore-Runtime-Session-Id` |
| Cloudflare AI Gateway | `Cf-Aig-Otel-Trace-Id`, `Cf-Aig-Otel-Parent-Span-Id` |

It also reads the W3C baggage keys `session.id`, `gen_ai.conversation.id`, `user.id`,
`gen_ai.agent.name` and `tyk.agent.parent`; the body fields `conversation`,
`metadata.session_id` and `user`; and the session headers of Claude Code 2.1.0+, Codex CLI
0.160.0+ and OpenCode 1.18.0+. `AGENT_TRACING_COMPAT_HEADERS` and
`AGENT_TRACING_HARNESS_SESSION_HEADERS` choose which sources are read (set them on edges too).
For the session, `X-Tyk-Session-Id` wins, then compatible headers, baggage, body fields and coding
agent headers. `AGENT_TRACING_BAGGAGE_ALLOWLIST` (default `session.id`, all editions, also with
tracing off) limits which baggage keys go upstream.

See https://tyk.io/docs/ai-management/ai-studio/agent-tracing-headers-reference

## Link confidence

Each link between calls records how it was matched:

| Confidence | Meaning |
| --- | --- |
| `declared` | The client declared it (`traceparent`, or `_meta.traceparent` on an MCP call) |
| `exact` | An id matched: a `tool_call_id` in the next request, a `previous_response_id`, or a gateway retry or failover |
| `strong` | A tool call matched by name and arguments, one candidate only |
| `weak` | Matched by name only, several candidates, or across a key rotation |

A link below `AGENT_TRACING_MIN_LINK_CONFIDENCE` (default `weak`) stays a candidate, not a
parent. A session's **Correlation** field shows its weakest link, and the session list can filter
on **Contains weak links**.

## Who can read what

| Permission | Allows |
| --- | --- |
| `traces:read` | Session list, transcripts and timelines without content; search names and metadata |
| `trace-content:read` | Captured content, content search, exports with content, real end user and external session ids |
| `traces:execute` | Export sessions |
| `traces:delete` | Purge sessions and erase an end user's data |
| `traces:write` | Change the tracing settings of Apps, LLMs, tools and data sources |

The built-in Viewer, Editor and Auditor roles have `traces:read` and not `trace-content:read`.
Without `trace-content:read`, end user ids and external session ids show as stable 32-hex
pseudonyms. Every content read, export and purge is written to the audit trail first; if the
audit trail is off (`AUDIT_ENABLED=false`) or cannot take the record, AI Studio refuses it with
`503` and transcripts show metadata only. See
https://tyk.io/docs/ai-management/ai-studio/rbac

## Reading and exporting

**Agent sessions** in the admin console lists sessions with filters (time range, App, user,
status, errors, gateway events, session source, weak links, agent, model, tool, end user, cost,
duration). A session opens as a **Transcript** (tool calls inline, gateway decisions as chips) or
a **Timeline** (one row per span and provider attempt). Sessions over 5,000 spans load a window of
whole turns.

Export per session: **JSON (metadata)**, **JSON with content** (needs `trace-content:read`), or a
**Markdown transcript** (up to 512 KiB). The JSON type is
`application/vnd.tyk.agent-trace+json; v=1`; the `X-Tyk-Export-Content` response header says
`included` or `not-included`; exports over 64 MiB are refused. See
https://tyk.io/docs/ai-management/ai-studio/how-to-read-agent-sessions

**OpenTelemetry export.** Point `AGENT_TRACING_EXPORTERS_FILE` at a YAML `exporters:` list and
restart. AI Studio sends each finished turn once, with OpenTelemetry GenAI semantic conventions
(`genai-1.41`) and `tyk.`-prefixed attributes, **metadata only** (no prompts, responses, tool
arguments or tool results). Presets: `langfuse` and `datadog_llmobs`; `generic` for any OTLP
backend such as Tempo. An exporter that would send credentials over `http://` or with
`tls.insecure` is refused unless `allow_insecure_credentials: true`. The end user goes out as
`user.id`, hashed by default (`AGENT_TRACING_EXPORT_USER_ID_MODE`: `hashed`, `raw` or `off`).

```yaml
exporters:
  - name: langfuse
    preset: langfuse
    endpoint: https://cloud.langfuse.com
    auth:
      basic_user: env:LANGFUSE_PUBLIC_KEY
      basic_pass: env:LANGFUSE_SECRET_KEY
```

See https://tyk.io/docs/ai-management/ai-studio/how-to-export-agent-traces

## Retention, sampling and erasure

| Setting | Default |
| --- | --- |
| `AGENT_TRACING_METADATA_RETENTION_DAYS` (sessions, turns, spans) | `30` |
| `AGENT_TRACING_PAYLOAD_RETENTION_DAYS` (captured content; never longer than metadata) | `7` |
| `AGENT_TRACING_STORE_SAMPLE_RATE` (share of sessions stored; others keep a summary) | `1.0` |

- Purge one session: `DELETE /api/v1/agent-tracing/sessions/{id}`.
- Erase an end user: `POST /api/v1/agent-tracing/purge` with `{"end_user":"<id>"}`; deletes every
  session the client declared for that end user.

Both need `traces:delete`; the admin console has no purge action. A purge does not delete spans
already exported over OTLP, so send erasure requests to those backends too.

For guardrails on the same agent traffic, read `guardrails-for-agents.md`. For analytics, proxy
logs and Prometheus metrics, read `guardrails-audit-analytics.md`.
