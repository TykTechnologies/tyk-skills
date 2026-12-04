# Calling models through the gateway

Last verified: 2026-12-04 against AI Studio 2.3.0 (`tykio/tyk-ai-studio`, `tykio/tyk-microgateway`, `tykio/tyk-ai-studio-ent`, `tykio/tyk-microgateway-ent`)

The requests and responses below apply to the Community and Enterprise Edition images, with the
stand-in backends in `assets/eval-stack/`. The edge listens on `http://localhost:9091` in that
stack. `$KEY` is an App secret (see `admin-api.md`).

See [Edge Gateway and endpoints](https://tyk.io/docs/ai-management/ai-studio/proxy),
[LLM management](https://tyk.io/docs/ai-management/ai-studio/llm-management),
[decision models](https://tyk.io/docs/ai-management/ai-studio/decision-models),
[native API operations](https://tyk.io/docs/ai-management/ai-studio/native-api-operations).

## Endpoints

| Endpoint | The LLM is chosen by | Format | What the gateway does to the request |
| --- | --- | --- | --- |
| `POST /v1/chat/completions` (unified endpoint, "Main Ingress") | `model`: `{llm-slug}/{model}` or `{router-slug}/{model}` | Chat completions | Rebuilds it (see "The bridge rewrites the request") |
| `GET /v1/models` | the calling App's grants | List | Nothing is sent upstream |
| `POST /v1/completions` | `model`: `{llm-slug}/{model}` | Legacy completions | Answers `200` with the text in `choices[0].text`; its `usage` block comes back as zeros |
| `POST /v1/decisions` | `model`: `{llm-slug}/{model}` | OpenAI Decisions | Translates it for System One providers ("Decision models" below) |
| `POST /ai/{llm-slug}/v1/chat/completions` | the URL | Chat completions, plain model name | Rebuilds it |
| `POST /ai/{llm-slug}/v1/decisions` | the URL | OpenAI Decisions, plain model name | As `/v1/decisions` |
| `POST /llm/call/{llm-slug}/<vendor path>` | the URL | The vendor's own API | Forwards the body and the caller's headers; swaps in the provider key. Also serves the native SDK operations ("Native SDK operations" below) |
| `POST /llm/rest/{llm-slug}/...` | the URL | The vendor's own API | Behaves like `/llm/call` |
| `POST /anthropic/{llm-slug}/v1/messages` | the URL | Anthropic Messages | Bedrock LLMs only |

The LLM slug is made from the LLM's name: `Stub Alpha` answers to `stub-alpha`. Routers are in
`routing-failover-budgets.md`.

Data sources are a further entry point, `/datasource/`, under the same App grant check
(see [Edge Gateway and endpoints](https://tyk.io/docs/ai-management/ai-studio/proxy)). This
skill does not cover data sources.

The same endpoints answer on the control plane's embedded gateway (port `9090`). Give
applications the edge address.

## Authentication

Send the App secret as a bearer token: `Authorization: Bearer $KEY`.

| Case | Answer |
| --- | --- |
| No credentials | `401 {"status":401,"message":"missing credentials for route"}` |
| A key the control plane does not know, or a deactivated one | `401 {"status":401,"message":"Invalid or expired bearer token"}` |
| The App secret in an `x-api-key` header on a `vendor: openai` LLM | `401 {"status":401,"message":"missing credentials for route"}` |
| The App has been deactivated | `403 {"status":403,"message":"app is inactive"}` |

## The unified endpoint

```bash
curl -s -i http://localhost:9091/v1/chat/completions \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model":"stub-alpha/alpha-fast","messages":[{"role":"user","content":"hello"}]}'
```

```text
HTTP/1.1 200 OK
Content-Type: application/json
X-Tyk-Ai-Request-Id: tyai_01a1f3fd8a5a756497b60f0e023dcce8
X-Tyk-Served-LLM: stub-alpha
X-Tyk-Served-Model: alpha-fast

{"id":"e938c56a-...","object":"chat.completion","created":1795094842,"model":"alpha-fast","choices":[{"index":0,"message":{"role":"assistant","content":"SERVED-BY=alpha model=alpha-fast echo: hello"},"finish_reason":"stop"}],"usage":{"prompt_tokens":1,"completion_tokens":4,"total_tokens":5}}
```

`X-Tyk-Served-LLM` and `X-Tyk-Served-Model` name what answered. After a failover the response
also carries `X-Tyk-Failover: true`. `X-Tyk-AI-Request-ID` is the request's id; the same value
is the `request_id` of its proxy log row and compliance events.

Model discovery lists what the calling App is granted, with the prefix:

```json
GET /v1/models
{"object":"list","data":[{"id":"stub-alpha/alpha-deep","object":"model","owned_by":"openai","capabilities":["chat","embeddings"]},{"id":"stub-alpha/alpha-fast","object":"model","owned_by":"openai","capabilities":["chat","embeddings"]}]}
```

`capabilities` is set per model on 2.3.0: an ordinary model of a `vendor: openai`,
`google_ai` or `vertex` LLM lists `["chat","embeddings"]`, a `vendor: anthropic` model
`["chat"]`, and a model of a `vendor: systemone` LLM `["decisions"]` only. A model lists
`decisions` only when it can answer `/v1/decisions`
([decision models](https://tyk.io/docs/ai-management/ai-studio/decision-models)). Granted
routers appear too (`routing-failover-budgets.md`).

Streaming: add `"stream": true`. The answer is `Content-Type: text/event-stream` with
`chat.completion.chunk` events, a final chunk that carries `usage`, then `data: [DONE]`.

## Errors a caller sees

| Case | Answer |
| --- | --- |
| Model without a slug prefix on `/v1` | `400 {"error":{"code":"invalid_request_error","message":"model 'alpha-fast' must be in '<vendor>/<model>' format (e.g. 'openai/gpt-4o'); the vendor prefix is the LLM route slug configured on this gateway","type":"invalid_request_error"}}` |
| An LLM the App is not granted, an unknown slug, an inactive LLM, or an LLM that was never pushed to this edge | `403 {"status":403,"message":"vendor 'stub-beta' not found or not supported by your access rights"}` |
| A model outside the LLM's `allowed_models` | `403 {"error":{"code":"permission_error","message":"Model 'other-model' is not allowed","type":"permission_error"}}` |
| The LLM's host is on a private address and not allowed | `502 {"error":{"code":"api_error","message":"upstream endpoint not permitted: upstream host \"192.168.237.3\" is an internal address — blocked by LLM_UPSTREAM_BLOCK_INTERNAL","type":"api_error"}}` (`architecture-and-setup.md`) |
| `POST /v1/embeddings`, `GET /ai/{slug}/v1/models` | `404 404 page not found` |
| `/anthropic/{slug}/v1/messages` on a non-Bedrock LLM | `400 {"error":{"message":"the Anthropic Messages bridge only supports Bedrock LLMs, not \"openai\"","type":"invalid_request_error"},"type":"error"}` |
| A `vendor: vertex` LLM saved with no credential, on a gateway without `AI_STUDIO_VERTEX_ADC=true` | `502 {"error":{"code":"api_error","message":"LLM credential not usable: vertex: no credential configured for LLM \"stub-vertex\": set its API key to a Google credential JSON (a service account key or a Workload Identity Federation config), or have the operator enable host Application Default Credentials with AI_STUDIO_VERTEX_ADC=true","type":"api_error"}}` |
| A chat request to a decision-only (`vendor: systemone`) LLM | `400 {"error":{"code":"invalid_request_error","message":"LLM route 'stub-decide' (vendor systemone) serves decision models only; send OpenAI Decisions requests to /v1/decisions","param":"model","type":"invalid_request_error"}}` |

Budget, guardrail and router refusals are in `routing-failover-budgets.md` and
`guardrails-audit-analytics.md`. A budget is checked against the spend recorded so far, so
requests that run at the same time, or spend that reaches AI Studio a few seconds later from
other gateways, can take an App slightly over its budget before the refusals start
([budgets](https://tyk.io/docs/ai-management/ai-studio/budgeting)).

## Client SDKs

A client that speaks the chat completions API works by changing the base URL and the key. With
the `openai` Python package, version 3.63.0:

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:9091/v1", api_key=KEY)
print(sorted(m.id for m in client.models.list().data))
# ['stub-alpha/alpha-deep', 'stub-alpha/alpha-fast']
r = client.chat.completions.create(model="stub-alpha/alpha-fast",
                                   messages=[{"role": "user", "content": "hello from the SDK"}])
print(r.choices[0].message.content)
# SERVED-BY=alpha model=alpha-fast echo: hello from the SDK
stream = client.chat.completions.create(model="stub-alpha/alpha-fast", stream=True,
                                        messages=[{"role": "user", "content": "stream please"}])
print("".join(c.choices[0].delta.content or "" for c in stream if c.choices))
# SERVED-BY=alpha model=alpha-fast echo: stream please
```

There is no model listing on the per-LLM endpoint (`/ai/{slug}/v1/models` answers `404`), so
clients pointed at `/ai/{slug}/v1` must be told the model names.

## The bridge rewrites the request

`/v1` and `/ai/` are a translation layer, not a pass-through. On AI Studio 2.3.0 a
`vendor: openai` upstream receives this for a plain non-streaming call:

```json
{"model":"alpha-fast","messages":[{"role":"user","content":"hello"}],"stream":true,"stream_options":{"include_usage":true},"temperature":0}
```

So, on these two endpoints, for `vendor: openai` LLMs:

- The upstream is always called with `stream: true` and a chunked request body, also when the
  caller did not ask for streaming. The gateway assembles the answer for a non-streaming caller.
  An upstream (or a stand-in) that cannot stream, or cannot read a chunked body, does not work
  here.
- `temperature` is sent as `0` when the caller leaves it out.
- `max_tokens` is forwarded as `max_completion_tokens`; `max_completion_tokens` as sent.
- Forwarded as sent: `temperature`, `n`, `seed`, `presence_penalty`, `frequency_penalty`,
  `metadata`, `tools`, `tool_choice`, `response_format` of type `json_object`, and `stop` as a
  string (it arrives as a one-item list) or a list.
- Also forwarded as sent from 2.3.0: `top_p`, `user`, `store`, `service_tier`,
  `parallel_tool_calls`, `logprobs`, `top_logprobs`, `prompt_cache_key` and
  `safety_identifier`. The release notes list this as a breaking change: `store: true` stores
  the completion at OpenAI, and `service_tier: flex` or `priority` is served and billed at that
  tier ([release notes](https://tyk.io/docs/developer-support/release-notes/ai-studio),
  [OpenAI-compatible endpoint](https://tyk.io/docs/ai-management/ai-studio/proxy)).
- `reasoning_effort` is forwarded as sent on 2.3.0.
- A request that carries a non-empty `metadata` object loses those 2.3.0 additions on 2.3.0:
  the upstream gets `metadata` and the parameters of the previous bullet but not `top_p`,
  `user`, `store`, `service_tier`, `reasoning_effort` or the others. Leave `metadata` out when
  they matter, or use `/llm/call`.
- Not forwarded: `logit_bias`, `response_format` of type `json_schema`, `verbosity`,
  `modalities`, `prediction`, and fields the API does not define.
- Anthropic, Google AI, Gemini Platform (Vertex) and Bedrock LLMs get only `stop` and `top_p`,
  in their own format; the OpenAI-only parameters are not sent to them (same pages).
- Content parts arrive intact: a user message with a `text` part and an `image_url` part
  reaches the upstream with both parts.
- Tool-calling loops work: a conversation with an assistant `tool_calls` message and a
  `"role":"tool"` result reaches the upstream intact, streaming or not, on `/v1` and `/ai/`.
- The provider key replaces the caller's `Authorization` header, and the caller's other headers
  are not forwarded.

### `tool_choice`

For `vendor: openai` and other chat-completions LLMs, `tool_choice` is forwarded as sent and the
upstream judges it (an unknown string reaches the upstream unchanged). From 2.3.0 the gateway
translates `tool_choice` for Anthropic, Google AI, Gemini Platform (Vertex) and Bedrock, and
accepts `"auto"`, `"none"`, `"required"` and `{"type":"function","function":{"name":"..."}}`. On
Bedrock, `"none"` removes the tools from the request, unless the conversation already holds tool
calls. Anything else is refused with `400` before any vendor call
([OpenAI-compatible endpoint](https://tyk.io/docs/ai-management/ai-studio/proxy)). On a
`vendor: anthropic` LLM:

| `tool_choice` sent | Answer |
| --- | --- |
| `"bogus"` | `400 {"error":{"code":"invalid_request_error","message":"unsupported tool_choice: \"bogus\" (use \"auto\", \"none\", \"required\" or a function) for anthropic models through this endpoint","type":"invalid_request_error"}}` |
| `{"type":"allowed_tools",...}` (or `custom`) | `400 ... "unsupported tool_choice: only {\"type\":\"function\",\"function\":{\"name\":...}} names a tool for anthropic models through this endpoint"` |
| A function that is not in `tools` | `400 ... "tool_choice names the function \"other\", which is not in tools"` |
| `"required"` with no `tools` | `400 ... "tool_choice \"required\" needs at least one tool in tools"` |

## The pass-through endpoint

`/llm/call/{llm-slug}/...` forwards the caller's JSON body unchanged, with the caller's own
headers plus `X-Forwarded-For`, and returns the upstream's body and headers as they are (no
`X-Tyk-Served-*` headers). Sent with `top_p`, `user`, `logit_bias`, `reasoning_effort` and a
made-up `custom_vendor_field`, the upstream receives every field; content parts arrive
intact. Use it for vendor fields the bridge drops, and for embeddings (`/v1/embeddings` does not
exist):

```bash
curl -s http://localhost:9091/llm/call/stub-alpha/v1/embeddings \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model":"alpha-fast","input":"hello world"}'
```

```json
{"object": "list", "data": [{"object": "embedding", "index": 0, "embedding": [0.1, 0.2, 0.3, 0.4]}], "model": "alpha-fast", "usage": {"prompt_tokens": 2, "total_tokens": 2}}
```

LLM failover does not apply on `/llm/call` (`routing-failover-budgets.md`). Guardrails and
budgets do (`guardrails-audit-analytics.md`).

## Which vendors

Any service that speaks the chat completions API is configured as `vendor: openai` with its own
`api_endpoint`; the stand-in backends are set up this way. `GET /api/v1/vendors/llm-drivers`
on the control plane lists the chat drivers of the running version; on 2.3.0 it answers
`{"data":["anthropic","openai","ollama","vertex","google_ai","bedrock"]}`. The decision-model
vendor `systemone` is accepted on `POST /api/v1/llms` but is not in that list.

### Gemini Platform (Vertex)

The `vertex` vendor is shown as "Gemini Platform (Vertex)" from 2.3.0. On 2.3.0 it is served
on `/v1` and `/ai/` as well as on `/llm/` (the OpenAI-compatible endpoint page names `/ai/`), and
the vendor-native endpoint also accepts Gemini API
paths such as `/v1beta/models/{model}:generateContent`, which the gateway rewrites to the Vertex
path of the LLM's project and location
([Edge Gateway and endpoints](https://tyk.io/docs/ai-management/ai-studio/proxy)).

- **Endpoint:** `project:location` (for example `my-project:us-central1`; the location is a
  region, `us`, `eu` or `global`), or an `http(s)` URL; a URL ending in
  `/projects/{project}/locations/{location}` supplies both. An empty endpoint is refused at save
  with `400` "vertex API endpoint must be project:location ...".
- **Credential:** the LLM's API key holds a Google credential JSON (a service account key or a
  Workload Identity Federation configuration); an access token starting with `ya29.` also works
  but expires within an hour. A Gemini API key (`AIza...`) is refused at save with `400`
  "vertex: invalid credential: the API key must be a Google credential JSON ...".
- **No credential:** the LLM saves, but `/llm/`, `/ai/` and `/v1` answer
  `502 ... LLM credential not usable` unless `AI_STUDIO_VERTEX_ADC=true` is set on AI Studio and
  on each Edge Gateway that serves the LLM; the LLM then uses the host's Google credentials. A
  Workload Identity Federation credential also needs that setting.

See [Vendor access details](https://tyk.io/docs/ai-management/ai-studio/how-to-configure-llm-provider#vendor-access-details).

How the gateway builds the upstream URL: it sends the request to the LLM's `api_endpoint` plus
the request path and drops the part they share, so `http://llm-alpha:8080/v1` plus
`/v1/chat/completions` reaches the backend as `POST /v1/chat/completions`.

## Decision models

From 2.3.0, in both editions, the gateway governs decision models: models that answer typed
questions about a piece of evidence with a calibrated probability instead of generating text
([decision models](https://tyk.io/docs/ai-management/ai-studio/decision-models)).

- **Question types:** `predicate` (a probability for yes), `choice` (one option from a list you
  supply) and `score` (a level on a scale you supply, at least 2 levels).
- **Providers:** the OpenAI Decisions API (public beta, for example `gpt-6-luna`) on an ordinary
  `vendor: openai` LLM, after adding the model to its allowed models; and the System One vendor
  (`systemone`, "System One (decision models)" in the form) for TypeSafe's hosted `jev-latest`
  (default endpoint `https://api.typesafe.ai`) or a self-hosted System One server.
- **Calling:** clients send the OpenAI Decisions schema to `POST /v1/decisions` with
  `model: {llm-slug}/{model}`, or to `POST /ai/{llm-slug}/v1/decisions` with the plain model
  name. For a System One LLM the gateway translates the request to the System One format
  (`POST /v1/systemone` upstream) and the answers back, in question order. The vendor-native
  paths `/llm/rest/{llm-slug}/v1/decisions` (OpenAI) and `/llm/rest/{llm-slug}/v1/systemone`
  are governed too.

  ```bash
  curl -s http://localhost:9091/v1/decisions -H "Authorization: Bearer $KEY" \
    -H 'Content-Type: application/json' \
    -d '{"model":"jev/jev-latest","input":"I was charged twice for my order last week.","questions":[{"type":"predicate","name":"angry","instructions":"Is the customer angry?"}]}'
  ```

- **Refused with `400`:** `"stream": true` (`"decision models do not stream; omit 'stream'"`),
  image input to a System One LLM, a score question with fewer than 2 levels (more than 10 on
  System One), more than 255 choice options on System One, and any decision call to a Model or
  Semantic Router. A chat request to a System One LLM is refused too (errors table above).
- **Decision-only LLMs:** a System One LLM serves decision models only. It cannot back chat
  rooms, agents, Model Routers or Semantic Routers, and is hidden from the chat, agent, router
  and wizard pickers ([release notes](https://tyk.io/docs/developer-support/release-notes/ai-studio)).
- **Governance:** App credentials, filters and guardrails (Enterprise), plugins, budgets and
  analytics apply. Filters see one system message per question and the evidence as the last
  user message; `input.context.request_kind` is `"decision"` for these calls.
- **Failover:** a decision call fails over only to a fallback that serves decision models and can
  take the request; chat calls skip decision-only fallbacks.
- **Pricing:** providers bill input tokens; set the model's input price and an output price of
  `0`. A decision model with no price is recorded at zero cost and uses no budget.
- **Reporting:** a Decision Models panel on the admin Overview, the
  `aistudio_decision_questions_total` metric (`vendor`, `model`, `outcome`), and
  `GET /api/v1/analytics/decisions`.
- **Edges:** Edge Gateways older than 2.3 cannot serve decision models; upgrade them with AI
  Studio ([release notes](https://tyk.io/docs/developer-support/release-notes/ai-studio)).

## Native SDK operations

From 2.3.0, in both editions, SDK features that are not a single model call work on the
vendor-native endpoint (`/llm/call/{llm-slug}/...`) with the same model allow-lists, filters,
budgets and analytics as other calls
([native API operations](https://tyk.io/docs/ai-management/ai-studio/native-api-operations)):

| Vendor | Operations |
| --- | --- |
| Anthropic | Message Batches, `count_tokens` |
| OpenAI | Responses (including background responses), Conversations, Batches, Files (`purpose=batch` only) |

- **Ownership:** the gateway signs batch, file, response and conversation IDs for the App and
  the LLM. Another App, another LLM or a changed ID gets `404` and nothing is sent to the vendor;
  lists show only the calling App's resources. Each LLM has its own rotatable signing key, so
  rotating the vendor key does not break open IDs. Response IDs issued before 2.3 are not
  accepted as `previous_response_id`.
- **Checks:** every request in a batch or batch file must name an allowed model (`403` with its
  `custom_id`), and the LLM's request filters run on each one; one blocked request refuses the
  whole batch or upload. Batches need a direct LLM grant, not one through failover or a router.
  `/v1/responses` calls must name a `model` (`400 model field is required`).
- **Billing:** batch usage is recorded once, at the batch service tier. LLMs can carry
  `price_multipliers` per service tier, and the admin dashboard
  has a Service Tiers panel. `count_tokens` calls are logged but use no budget.
- **Headers:** `OpenAI-Organization`, `OpenAI-Project`, `anthropic-user-profile-id` and a
  client's `anthropic-workspace-id` are no longer forwarded; pin an Anthropic LLM to a workspace
  with `vendor_workspace_id` instead
  ([LLM provider settings](https://tyk.io/docs/ai-management/ai-studio/how-to-configure-llm-provider#anthropic-workspace)).
- **Filters on other OpenAI paths:** filters and guardrails also read the prompts of
  `/v1/responses`, `/v1/embeddings`, `/v1/completions` and `/v1/moderations`; on an LLM with
  request filters, input they cannot read (token arrays, unknown input items) is refused with
  `400`. Attached files are not screened.
- **Ownership on edges:** only the gateway that created a batch, file or background response
  lists and deletes it (`409` elsewhere).
