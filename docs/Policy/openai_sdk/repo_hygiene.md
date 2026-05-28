# Policy Rationale: Repo Hygiene

**Policy ID:** `OAI-policy`  
**File:** `openai_sdk/repo_hygiene.yaml`  
**Rules:** OAI-202  
**Severities:** low  
**Fix types:** config  
**References:** LLM06, LLM09

---

## What this policy covers

Repo-level hygiene for OpenAI Agents SDK projects. Fires once per scan
when the repo's code uses the `openai-agents` SDK
(`repo_has_sdk_in_code: [openai_agents]`) but no `CLAUDE.md` component
is present in the repo manifest.

## Why repo hygiene is a distinct risk

OpenAI Agents projects pick between `Agent` and `SandboxAgent`, wire up
handoffs, and decide which guardrails are mandatory — these choices are
load-bearing for safety but invisible to anyone editing the code. A
repo with no in-tree guidance forces every editing agent to reinvent
these conventions from the SDK docs, which they will get wrong:
dropping a required `input_guardrails`, swapping `SandboxAgent` for
`Agent` to "simplify" a test, or re-introducing default tracing on a
project that explicitly opts out.

Repo-scope rules fire once per scan against `RepoProfile` +
`RepoInventory`, not per discovered tool or agent. The signal is "this
project as a whole is missing something" rather than "this specific
entity has a bug."

## Real-world consequence

Observed in real repos surfaced by the miner:

- `NVIDIA/GenerativeAIExamples` — NVIDIA's GenAI examples, fork-target
  for many downstream prototypes.
- `mikeperry-tor/HostileShop` — red-team adversarial agent harness, the
  exact kind of repo where unguarded edits are dangerous.
- `Azure/azure-functions-durable-python` — Azure SDK component that
  agentic editors will routinely touch.

None ship a CLAUDE.md, so an editing agent has to guess the per-repo
conventions. For SDK examples that downstream teams fork verbatim, the
gap propagates.

## Authoring choices

- `severity: low` — hygiene gap, not an exploit vector. Treat as a
  nudge, not a blocker.
- `confidence: 0.9` — predicate is deterministic; only ambiguity is
  whether the project actually expects Claude Code edits.
- `applies_to: [openai_agents]` — scope-repo token; paired with the
  SDK enum `openai_agents` inside `repo_has_sdk_in_code` (different
  namespace, same string by coincidence).
- `match: all + not + repo_component_present` — conjoin "uses SDK in
  code" with negation of "CLAUDE.md component present" so the rule
  stays silent on repos that don't actually exercise the SDK.

## OWASP mapping

- **LLM06 Excessive Agency** — without a CLAUDE.md, editing agents
  operate without the project's intended guardrails on Agent class,
  tools, and handoffs.
- **LLM09 Misinformation** — generated code drifts from project
  conventions because nothing pins them down in-tree.

## Remediation

Add a CLAUDE.md at the repo root that names the SDK, declares whether
the project uses `Agent` or `SandboxAgent`, lists required guardrails
and tool_choice conventions, states the tracing policy, and gives the
exact build / test / lint commands. A one-pager is enough — what
matters is that it exists and is discoverable.
