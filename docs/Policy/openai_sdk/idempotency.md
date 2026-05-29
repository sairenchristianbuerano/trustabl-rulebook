# Policy Rationale: Idempotency

**Policy ID:** `OAI-policy`  
**File:** `openai_sdk/idempotency.yaml`  
**Rules:** OAI-015  
**Severities:** medium  
**Fix types:** code  
**References:** LLM06, LLM10

---

# Policy Rationale: OpenAI Agents SDK Mutating-Tool Idempotency (TypeScript addendum)

This rationale appends the TypeScript dimension to the existing
`openai_sdk_idempotency` policy. The Python rule (OAI-009) already covers
mutating `@function_tool` Python functions; OAI-015 carries the same idea over
to `tool({ name, parameters, execute })` definitions in the TypeScript SDK.

---

## What this policy covers

TypeScript tool definitions whose name implies a side effect — names starting
with `create_`, `send_`, `delete_`, `post_`, `update_`, `refund_`, `charge_`,
`issue_` — whose execute body shows no sign of an idempotency token
(`idempot*`, `request_id`/`requestId`, `txn_id`/`txnId`, `correlation_id`).

---

## Why idempotency is a first-class concern in agentic systems

The model — not a human — decides when to retry. It retries on ambiguous
failures, on lost context, after orchestrator restarts, and whenever the model
infers from context that the tool "probably" did not succeed. The model has no
way to know whether the first attempt actually executed. Without an
idempotency key on the wire, every retry that wins the race produces a
duplicate side effect: a second invoice, a second charge, a second deletion
record, a second support ticket.

In TypeScript SDK templates the failure mode is more, not less, common:
`fetch` and most third-party JS clients do not attach a default idempotency
header, and zod schemas tend to mirror "the public API surface" without
threading internal correlation tokens through.

---

## Rule-by-rule defense

### OAI-015 — TypeScript mutating tool has no idempotency key (Severity: Medium, Confidence: 0.5)

**What we detect:**
A `tool({ name: '<verb>_<noun>', execute: async (...) => { ... } })` whose
`name` begins with a mutation prefix (`create_`, `send_`, `delete_`, `post_`,
`update_`, `refund_`, `charge_`, `issue_`) AND whose execute body contains no
substring matching `idempot`, `request_id`/`requestId`, `txn_id`/`txnId`, or
`correlation_id`/`correlationId`.

**Why it is flaggable:**
Name prefixes are the strongest static signal that a tool mutates remote
state. The Cloudflare MCP template at
https://github.com/secondsky/claude-skills/blob/main/plugins/cloudflare-mcp-server/skills/cloudflare-mcp-server/templates/mcp-oauth-proxy.ts#L191
defines `create_issue` and calls `octokit.rest.issues.create` directly without
any idempotency header; the OpenAI realtime template at
https://github.com/secondsky/claude-skills/blob/main/plugins/openai-agents/skills/openai-agents/templates/realtime-agents/realtime-handoffs.ts#L55
defines `create_ticket` and synthesizes the ticket id with `Math.random` — a
retry produces an entirely new ticket. Neither pattern is recoverable after
the fact.

**Real-world consequence:**
- `create_ticket` retried twice — duplicate ticket, support pager doubles up.
- `delete_account` retried twice — first call succeeds, retry races a recreate
  in a parallel flow and deletes the freshly recreated account
  (https://github.com/secondsky/claude-skills/blob/main/plugins/openai-agents/skills/openai-agents/templates/text-agents/agent-human-approval.ts#L54).
- `create_issue` against GitHub retried twice — two issues filed, the second
  immediately closed by a bot, log noise that obscures the original problem
  (https://github.com/secondsky/claude-skills/blob/main/plugins/cloudflare-mcp-server/skills/cloudflare-mcp-server/templates/mcp-oauth-proxy.ts#L191).

**Confidence 0.5 — provisional:**
Body-text scanning is a heuristic: a TS tool can route through a wrapper that
attaches an idempotency header out of band, and the rule will still fire.
That gap is acceptable because the cure (add `idempotencyKey` to the schema
and document it) is cheap and forward-compatible. **The rule itself does not
fire today** — the engine's TypeScript tool-discovery is not plumbed in — so
0.5 reflects the future false-positive rate once the parser ships.

---

## Mapping to OWASP LLM Top 10:2025

- **LLM06: Excessive Agency** — the agent gains the authority to retry
  mutating actions with no out-of-band guard against duplication.
- **LLM10: Unbounded Consumption** — duplicate side effects on retry burn
  downstream API quota, money (charges/refunds), and on-call time.

---

## What this policy does not cover

- Tools that achieve idempotency by virtue of the downstream API (e.g. a PATCH
  against a versioned resource) — we read names, not call semantics.
- Mutating tools with non-prefixed names (`emailCustomer`, `billAccount`).
- Whether the idempotency token is actually forwarded to the network call —
  we only check that the body mentions one.

---

## Limitation: downstream API support required

An idempotency key in the tool is useless if the API does not honor it.
Before checking the box, verify the API documents the header/field, and that
your wrapper passes it through.
