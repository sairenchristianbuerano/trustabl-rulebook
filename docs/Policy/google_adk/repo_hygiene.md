# Policy Rationale: Repo Hygiene

**Policy ID:** `ADK-policy`  
**File:** `google_adk/repo_hygiene.yaml`  
**Rules:** ADK-201  
**Severities:** low  
**Fix types:** config  
**References:** LLM06, LLM09

---

## What this policy covers

Repo-level hygiene for Google ADK projects. Fires once per scan when the
repo's code uses the `google-adk` SDK (`repo_has_sdk_in_code: [google_adk]`)
but no `CLAUDE.md` component is present in the repo manifest.

## Why repo hygiene is a distinct risk

Agent SDK projects encode hard-to-rederive invariants — which ADK agent
class is correct for which sub-task, how `FunctionTool` wraps Python
callables, which guardrails are mandatory, where the sandbox sits. A repo
that ships zero in-tree guidance forces every editing agent (Claude Code,
Cursor agents, automated codemods) to reinvent these choices from the SDK
docs, which they will get wrong in subtle ways — picking `LlmAgent` where
the project standardized on `SequentialAgent`, omitting a guardrail that
the team treats as required, or skipping the project's test runner.

Repo-scope rules differ from tool/agent-scope rules in that they fire
once per scan against the `RepoProfile` + `RepoInventory`, not per
discovered entity. The signal is "the project as a whole is missing
something," not "this specific tool has a bug."

## Real-world consequence

Observed in real repos surfaced by the miner:

- `google/adk-python` — the upstream ADK reference repo itself.
- `google/adk-samples` — sample apps for ADK adoption.
- `GoogleCloudPlatform/agent-starter-pack` — the GCP-recommended starter.

None of these ship a CLAUDE.md, so any agent invited to edit them has to
guess the per-repo conventions from the surrounding source. For starter
templates that downstream projects fork, this gap compounds — every fork
inherits the silent contract.

## Authoring choices

- `severity: low` — this is a hygiene gap, not an exploit vector. Treat
  as a nudge, not a blocker.
- `confidence: 0.9` — the predicate is deterministic; the only ambiguity
  is whether the project actually intends to be edited by Claude Code.
- `applies_to: [google_adk]` — scope-repo token, paired with the SDK
  enum `google_adk` inside `repo_has_sdk_in_code` (different namespace,
  same string by coincidence).
- `match: all + not + repo_component_present` — conjoin "uses SDK in
  code" with the negation of "CLAUDE.md component present" so the rule
  stays silent on repos that don't actually exercise ADK.

## OWASP mapping

- **LLM06 Excessive Agency** — without a CLAUDE.md, an editing agent
  operates without the project's intended guardrails on which classes
  and tools it may use.
- **LLM09 Misinformation** — generated code drifts from project
  conventions because nothing pins them down in-tree.

## Remediation

Add a CLAUDE.md at the repo root that names the SDK explicitly, lists
the agent classes the project uses (and rejects), states how tools must
be wrapped, names any required guardrails or sandboxes, and gives the
exact build / test / lint commands. A one-page doc is enough — what
matters is that it exists and is discoverable.
