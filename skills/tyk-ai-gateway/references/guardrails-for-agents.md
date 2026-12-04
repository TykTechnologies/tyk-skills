# Guardrails for agent traffic, tuning and alerts

Last verified: 2026-12-04 against AI Studio 2.3.0

Everything here is Enterprise Edition, from AI Studio 2.3.0. On Community Edition a guardrail
lets all content through and logs a warning, and App capabilities, exceptions and prompt templates
have no effect (the API refuses to create a filter at all: `guardrails-audit-analytics.md`).

For filters, the five seeded guardrails, attaching them, block messages, reason codes and
compliance events, read `guardrails-audit-analytics.md` first. For seeing what an agent did, read
`agent-tracing.md`.

See [Guardrails](https://tyk.io/docs/ai-management/ai-studio/guardrails),
[Guardrails for agent traffic](https://tyk.io/docs/ai-management/ai-studio/guardrails-agent-traffic),
[Guardrails reference](https://tyk.io/docs/ai-management/ai-studio/guardrails-reference),
[Create a guardrail](https://tyk.io/docs/ai-management/ai-studio/how-to-create-guardrail),
[Tune guardrails](https://tyk.io/docs/ai-management/ai-studio/how-to-tune-guardrails),
[Wolf Defender guardrail](https://tyk.io/docs/ai-management/ai-studio/guardrails-wolf-defender),
[Webhooks](https://tyk.io/docs/ai-management/ai-studio/webhooks).

## Three more places a request guardrail looks

Agents read web pages, files and API responses; any of these can carry hidden instructions
(indirect prompt injection). Besides the messages, a request guardrail can examine:

| Channel | Field (form label) | Default | Actions |
| --- | --- | --- | --- |
| Tool results: tool output the client sends back to the model | `tool_results.scan` (**Scan tool results**), `tool_results.on_detect` | Scan on. Action = the filter's action, except that a **Block** filter **quarantines** a tool result | Set `block` to block the whole request instead |
| Tool calls: the arguments of a tool the model asks to run | `tool_calls.scan` (**Scan tool calls**), `tool_calls.on_detect`, `tool_calls.include_system` | Off. Action = the filter's action if `block` or `log`, otherwise `log` | `block` or `log`; a tool call is never rewritten |
| Tool definitions: name, description and schema of each tool offered | `tool_definitions.scan` (**Scan tool definitions**), `tool_definitions.on_detect` | Off. `remove` for a Block or Quarantine filter, otherwise `log` | `remove`, `block` or `log` |

- **Formats.** OpenAI chat completions and the Responses API, Anthropic (including server tools
  and MCP tools), Google and Vertex AI, Bedrock, Ollama, and each item of a native batch.
- **Tool results** are examined whole; JSON is also decoded (escapes such as `\n` and `\u` read
  as the model reads them), and base64 text documents are decoded. When tool-result scanning is
  on, every tool result in the history is examined, whatever **Messages to inspect** says.
- **Tool calls.** In a response, a block stops the response and the client never runs the call;
  a streamed tool call is held until the provider classifies it. In a request, the client already
  ran it, so the request (and every later request of that conversation) is blocked. In a chat
  room, a blocked call never runs. Only the HTTP classifier gets the call's context (the latest
  user text, plus the system prompt with `include_system`).
- **Tool definitions.** `remove` deletes the flagged tool and the request continues; if no tool
  is left, or the request forces the removed tool, the request is blocked. Tools AI Studio serves
  over MCP are screened when the server is built, so a removed operation is not listed.

Not inspected: binary documents (PDF, Word) and images; files a request refers to by id and
conversation state the vendor stores; results of tools the vendor runs inside one call (they are
examined when the client sends them back on a later turn); in a chat room, data source context
added to the prompt.

External providers receive tool output, which can hold file contents, database rows and
credentials. If a provider must not see it, turn off **Scan tool results** and do not select
**Every message, including assistant turns**.

See https://tyk.io/docs/ai-management/ai-studio/guardrails-agent-traffic

## Quarantine

A Block on a tool result would stop the agent for good, because every later request resends the
same tool result. **Quarantine** replaces only the flagged tool result (or message) with a
placeholder and lets the request continue. The tool call id, tool name and all other fields stay.
If the content cannot be replaced in place, the request is blocked.

- Default placeholder: `[content removed by policy: {{detector}} detected in {{source}}]`.
  Variables: `{{detector}}`, `{{category}}`, `{{source}}` (for example
  `tool result from read_file`), `{{tool_name}}`. It cannot be empty.
- The quarantined result stays in the client's history and is quarantined again on each turn.
- Quarantine is not available on response filters; the form turns it into Block.

## Upgrading to 2.3 changes existing guardrails

- Existing request guardrails start scanning tool results, and for tool results `block` becomes
  `quarantine`. To keep a guardrail as it was, clear **Scan tool results**
  (`"tool_results":{"scan":false}`).
- Remote providers start receiving tool output. Lakera Guard and Bedrock Guardrails get one call
  per message and per tool result, so they can cost more.
- The seeded filter **Prompt injection in tool results (quarantine)** is added on the next start,
  unattached.
- On a 2-CPU host, set `GUARDRAIL_LOCAL_SCAN_SLOTS=1`, or run gateways that scan agent traffic on
  4 or more CPUs.
- Upgrade edges with AI Studio: an edge older than 2.3.0 blocks all traffic a guardrail examines,
  even with fail open, and does not scan tool results.

See https://tyk.io/docs/developer-support/release-notes/ai-studio and
https://tyk.io/docs/ai-management/ai-studio/guardrails#edge-gateways

## Example: an injection guardrail for agent traffic

```bash
python3 <skill-dir>/scripts/aistudio_admin.py request POST /api/v1/filters --data '{"data":{"type":"filters","attributes":{
  "name":"Agent injection (block)","description":"Tool results quarantined, tool calls and definitions checked",
  "kind":"guardrail","response_filter":false,
  "config":{"provider":"builtin","detectors":[{"name":"injection"}],"on_detect":"block","fail_mode":"closed",
            "tool_results":{"scan":true},
            "tool_calls":{"scan":true,"on_detect":"block"},
            "tool_definitions":{"scan":true,"on_detect":"remove"}}}}}'
```

The built-in `injection` category is a set of heuristics (well-known phrases and encoding
tricks), a baseline only; on tool results several of its patterns are deliberately narrower. For
real prompt-injection detection add a classifier provider (below).

**Test before attaching.** The filter form's **Test** panel takes a **Request body format** (for
example OpenAI chat completions or Anthropic messages) so the sample is read as a full vendor
request body; **Insert a tool-result sample** adds an injected tool result. The result shows the
source of each event and the body that would go on to the vendor. See
https://tyk.io/docs/ai-management/ai-studio/how-to-create-guardrail#test-a-guardrail

## Actions, and what a response guardrail cannot do

| Action | On a request | On a response |
| --- | --- | --- |
| Block | Rejected with the block message (`400`) | The response is stopped |
| Redact | Matched text replaced before the vendor | **Recorded only; the content goes through unchanged** |
| Quarantine | Flagged message or tool result replaced | Not available |
| Log only | Let through | Let through |
| Log and raise event | Let through, alert raised | Let through, alert raised |

A response guardrail blocks; it does not mask. To stop content in an answer, use Block. A
guardrail protects what reaches the vendor, not what AI Studio stores: the proxy log keeps a
blocked request as the caller sent it. See
https://tyk.io/docs/ai-management/ai-studio/guardrails#actions

## Cost and size controls

- **Verdict cache.** Each node caches each provider verdict on a segment (one message or tool
  result), keyed by filter version, provider version, segment kind, text and App, so the history
  an agent resends is classified once. Only successful verdicts; not responses, not Test panel
  runs. Clear **Reuse verdicts for text already scanned** (`cache: false`) for a provider whose
  verdict depends on more than the text.
- **Budgets per request** (external providers): `budget.max_scan_chars` (262144),
  `budget.max_pieces` (256), `budget.time_ms` (4 x `timeout_ms`), `budget.single_call_chars`
  (32768).
- **Unscanned is never clean.** Text outside a budget, or rejected by the provider with `400`,
  `413` or `422`, is marked unscanned and gets the filter's action: Block and Redact block (or
  quarantine a tool result), Quarantine replaces it, Log only records it.
- **Fail mode is narrower from 2.3.0.** It decides a provider failure only for an ordinary
  request (at most `single_call_chars` characters; for Lakera or Bedrock, at most four messages
  and four tool results). On a larger request a failure leaves text unscanned, so a fail-open
  filter can block during a provider outage.

The built-in library is not subject to these budgets (it scans each segment up to
`GUARDRAIL_LOCAL_MAX_SCAN_BYTES`). See
https://tyk.io/docs/ai-management/ai-studio/guardrails#budgets-and-the-verdict-cache

## Providers

All providers examine tool results.

| Provider | Detects | Can redact |
| --- | --- | --- |
| Built-in pattern library (no network call) | Credentials, personal data, injection heuristics, response leakage | Yes |
| HTTP classifier (your service; can listen on a Unix socket allowed by `GUARDRAIL_UNIX_SOCKET_ALLOWLIST`) | The detectors your service defines | Yes |
| Microsoft Presidio | Presidio entities such as `PERSON`, `EMAIL_ADDRESS`, `CREDIT_CARD` | Yes |
| Lakera Guard | Prompt attacks, PII, moderated content, unknown links, custom | PII findings only |
| Azure AI Content Safety | Prompt attacks (Prompt Shields) and Hate, Sexual, SelfHarm, Violence | No |
| Azure AI Language PII | Azure PII categories such as `Person`, `PhoneNumber` | Yes |
| Amazon Bedrock Guardrails | The policies of your Bedrock guardrail, for any LLM | Sensitive information only |

- The built-in `pii` category has no detector for personal names (its pattern ids cover email,
  phone, national ids, payment cards, IBAN, IP and MAC addresses, dates of birth, passports,
  driving licences, medical records, street addresses and EU VAT numbers). To catch names, use
  Presidio (`PERSON`) or Azure AI Language PII (`Person`).
- Prompt Shields gets user text as the user prompt and tool results, calls and definitions as
  documents (indirect attacks).
- **Wolf Defender** is a ready-made prompt-injection classifier run as an HTTP classifier, in two
  MIT-licensed images: `tykio/ai-studio-guardrail-wolf` (CPU, next to the gateway over a Unix
  socket with no network; suited to log-only rollouts and short content) and
  `tykio/ai-studio-guardrail-wolf-gpu` (NVIDIA GPU over HTTPS; fast enough to enforce inline). It
  scores `tool_result`, `tool_call`, `user_message` and `tool_definition`, each at the levels
  `<stage>.review`, `<stage>.block` and `<stage>.critical`. Pin the images by digest. See
  https://tyk.io/docs/ai-management/ai-studio/guardrails-wolf-defender

See https://tyk.io/docs/ai-management/ai-studio/guardrails-reference#providers

## Tuning false positives without switching to Log

### Shadow mode

`shadow: true` (**Shadow (don't wait)**) lets the request continue at once and classifies in the
background, adding no latency. Allowed only when every action of the filter (tool channels
included) is **Log only** or **Log and raise event**; anything else is refused with `400`. A
shadow filter never changes traffic and raises no outcome events. Its compliance events carry
`"shadow": true`. When the shadow queue is full the evaluation is dropped and recorded as
`guardrail.unscanned` with reason `shadow_dropped`. The Test panel runs a shadow filter inline.

### Second opinion from an LLM judge

| Field | Default |
| --- | --- |
| `judge.mode` | Off; `record` (**Record only**) or `soften` (**Soften blocks**) |
| `judge.llm_id` | An active LLM that serves chat |
| `judge.model` | The judge LLM's default model; use a small, fast model |
| `judge.timeout_ms` | `3000` (maximum 30000) |

- Start with **Record only**: the filter's verdict stands, the judge answers in the background,
  each opinion is a `guardrail.judge` event, and **Compliance > Filter Events** shows "judge said
  benign on N of M flags".
- **Soften blocks** is offered once the judge has recorded at least 20 opinions in 30 days. The
  request then waits for the judge; a benign opinion changes the block to the softest action the
  App's capability allows (below).
- The judge sees only prompt-injection findings, never credentials, personal data, moderation,
  denied topics or blocklists. It also sees findings an HTTP classifier reports as `other`, so use
  it only on a filter whose classifier detects injection. A suspicious or missing opinion, or one
  that did not see all the flagged text, keeps the filter's verdict. Chat room requests are not
  judged.
- The judge call goes straight to the judge LLM, not through the gateway, and is charged to the
  judge LLM's budget with interaction type `guardrail_judge`, never to the App.
- The judge LLM's privacy score must be at least that of every LLM the filter is on; otherwise
  the filter is rejected with `400`.
- Answers are limited to 64 output tokens, or 2048 for reasoning models (OpenAI `o1`, `o3`, `o4`
  and GPT-5 families; Gemini 2.5 and 3), which cost more and take longer; raise `judge.timeout_ms`
  if they time out.

### Trusted prompt templates

For an App that wraps untrusted text (a pull request, an issue) in its own instructions. A full
administrator approves the App's fixed text; request guardrails then score only the parts that
change.

- A template belongs to one App: constant parts (byte-exact, at least 32 bytes, no invisible
  characters; 16 bytes at an anchored end, `PROMPT_TEMPLATE_MIN_ANCHORED_CONST_BYTES` 8 to 32)
  and named slots, plus a placement (role `system` or `user`; message `first`, `last` or `any`;
  anchor). Slots are always scored. Tool results, tool calls and tool definitions never match a
  template.
- Anyone who can edit the App proposes; only a full administrator approves. The review shows
  invisible and non-ASCII characters as markers. At most 10 approved templates per App; a change
  makes a new version needing approval; a template that matches nothing for 30 days returns to
  proposed.
- **Backstop** (`template_backstop`): the full message is also scored. `log` (default) records
  findings only the full message shows; `enforce` applies the filter's action; `off` scores slots
  only. When a message is mostly template text the backstop is always enforced, for findings of
  at least `template_backstop_min_score` (0.9). Use `enforce` when slots hold text from untrusted
  authors.
- `X-Tyk-Prompt-Template: <name>` makes the gateway try that template first; it never exempts
  anything by itself.
- Template text in an unexpected place (inside a slot) records `guardrail.template_mimicry`.

### Guardrail exceptions and App guardrail capability

An exception changes the consequence of a verdict for one App, one filter, one detector (or all)
and one channel (`text_user`, `text_system`, `tool_result`, `tool_call`, `tool_definition`; the
tool channels can name one tool). Detection does not change and every hit is recorded. Create one
from **Compliance > Filter Events > Not a threat? Soften for this app**.

How far an exception can soften is bounded by the App's **guardrail capability**, which a full
administrator attests on the App (**Guardrails > Capability**). AI Studio suggests one from the
App's tools, MCP servers and data sources.

| Capability (`guardrail_capability`) | User and system text | Tool results | Tool calls and definitions |
| --- | --- | --- | --- |
| `read_only`: the App only reads model output | Log only | Log only | Log only |
| `read_tools`: the App's tools only read data | Log only | Quarantine | Log only |
| `acting` (tools can post, write, delete or send), or `""` (not attested, treated as acting) | Quarantine | No exception | No exception |

**Log and raise event** is allowed wherever **Log only** is.

- On the App object, `guardrail_capability` is the attested value; `""` means not attested and
  is treated as `acting`. Set it with `PUT /api/v1/apps/{id}/guardrail-capability`
  (`{"value":"read_only"}`, `read_tools`, `acting`, or `""` to clear); full administrators only.
  `GET` on the same path returns the attested and suggested values with the reasons.
- When someone who is not a full administrator changes an attested App's tools, data sources, MCP
  servers or plugin resources, the attestation is cleared and administrators are notified. A
  change to a bound tool's OpenAPI spec or an MCP server's annotations does not clear it: attest
  again.
- If the capability later no longer allows an exception, the filter's action applies and
  `guardrail.exception_ignored` is recorded.
- An exception from a full administrator applies at once; from another App editor it waits for
  approval. At most 20 approved exceptions per App. One with no hit for its expiry period (30 days
  by default) returns to proposed. With **Show this filter's blocks to app owners**, App owners
  see their recent blocks in the AI Portal and can **Report false positive** (propose, not
  approve).
- Never softened: unscanned text, the text of a model response (a tool call in a response can
  be), requests without an App (chat rooms). The most specific exception wins; a second detector
  without an exception still applies the filter's action.

See https://tyk.io/docs/ai-management/ai-studio/how-to-tune-guardrails

## Alerts, outcome events and webhooks

**Log and raise event** (action `alert`) lets traffic through like Log only and raises an event on
`guardrail.alert.<name>`. It is offered on the filter, on each tool channel, on exceptions and in
shadow mode. The name is 2 to 64 characters (lowercase letters, digits, `-`, `_`), unique across
all guardrails and exceptions. The alert is raised after the compliance event is stored and
carries no flagged text unless the filter opts in (masked excerpts).

**Outcome events** need no configuration: `guardrail.outcome.blocked`,
`guardrail.outcome.quarantined` and `guardrail.outcome.judge_softened` (subscribe to all with
`guardrail.outcome.*`). They carry the filter, App, detector, action, reason code and request id,
and a judge softening adds the judge's verdict; never the flagged text. Only AI Studio raises
`guardrail.alert.*` and `guardrail.outcome.*`; plugins cannot publish them.

Both carry `link` (`/admin/compliance?event=<id>`) and `url`, the full link built from
`SITE_URL`; without `SITE_URL` there is no `url`. The `slack` preset adds an **Open in AI Studio**
link. See https://tyk.io/docs/ai-management/ai-studio/webhooks-reference#guardrail-events

**Webhook targets** (Enterprise; Community answers `403`, see `editions.md`), under
**Governance > Webhooks**:

- A target has a URL, topic filters (exact names or globs such as `guardrail.outcome.*`) and a
  payload template: `standard` (default), `slack`, `minimal`, or `custom` (a Go `text/template`
  that must render valid JSON).
- A new target is `pending` and receives nothing until an administrator approves it. With
  `WEBHOOKS_REQUIRE_DIFFERENT_APPROVER=true` a second administrator must approve. Changing the
  URL or custom headers sends it back to `pending`.
- Internal destinations (loopback, RFC 1918, link-local, cloud metadata, `localhost`, `.local`,
  `.internal`) are refused unless `WEBHOOKS_ALLOW_INTERNAL_TARGETS` allows them;
  `WEBHOOKS_ALLOWED_HOSTS` and `WEBHOOKS_DENIED_HOSTS` narrow it further. Redirects are not
  followed. The secret part of chat webhook URLs is shown as `***`.
- Each delivery is a signed `POST`: `X-Webhook-Signature: v1=<hex>`, an HMAC-SHA256 of
  `timestamp + "." + body` with the target's signing secret (shown once). Failed deliveries are
  retried with backoff (`WEBHOOKS_MAX_ATTEMPTS`, default `10`), then dead-lettered and replayable
  from the delivery log.
- Webhooks need `TYK_AI_SECRET_KEY`. **Send test event** posts a `webhooks.test` event.

See https://tyk.io/docs/ai-management/ai-studio/webhooks,
https://tyk.io/docs/ai-management/ai-studio/how-to-create-webhook-target and
https://tyk.io/docs/ai-management/ai-studio/how-to-verify-webhook-delivery

## Edges

Guardrails, approved exceptions and trusted prompt templates reach edges in the configuration
snapshot; push after a change. An edge runs the same filter chain as AI Studio and sends its
compliance events with its analytics data. Alerts and outcome events for edge traffic are raised
when the analytics pulse arrives at AI Studio.

## Guardrail metrics

Besides `aistudio_policy_blocks_total` (every block): `aistudio_guardrail_latency_seconds`,
`aistudio_guardrail_errors_total`, `aistudio_guardrail_segments_total` (`result` = `scanned`,
`cached` or `unscanned`), `aistudio_guardrail_cache_total`,
`aistudio_guardrail_shadow_dropped_total`, `aistudio_guardrail_calls_abandoned_total`,
`aistudio_guardrail_templates_total` and `aistudio_guardrail_template_exempt_share`. Label
`segment_kind` is `text`, `tool_result`, `tool_call`, `tool_definition` or `mixed`. See
https://tyk.io/docs/ai-management/ai-studio/guardrails-reference#compliance-events-and-metrics
