# Policy Rationale: Tool Definition

**Policy ID:** `ADK-policy`  
**File:** `google_adk/tool_definition.yaml`  
**Rules:** ADK-008  
**Severities:** low  
**Fix types:** code  
**References:** LLM02, LLM05

---

## What this policy covers

ADK-008 fires when a function wrapped by Google ADK's `FunctionTool` writes
to standard output via `print(...)`. The check is a body-text scan for the
substring `print(` on the tool function's source — it catches both bare
`print()` calls and `pprint(` debug dumps.

## Why printing from inside a FunctionTool is a distinct risk

ADK tools execute in the same process as the agent runner. Anything written
to stdout shares the stream with the runner's own log output, with any JSON
serialization the host wraps around tool turns, and (in container
deployments) with whatever log shipper tails the pod. Three concrete
failure modes follow:

1. **Sensitive data leakage.** Tool authors typically reach for `print` to
   inspect arguments mid-debug. Those arguments often include GCS paths,
   project IDs, decoded blob bytes, or values pulled from
   `tool_context.state` — which is exactly where ADK stashes per-session
   secrets. Once printed, they enter terminal scrollback, CI logs, and
   centralized log indexes that have a different retention and access
   model than the agent's own memory.

2. **Log corruption.** Operators running ADK behind a JSON log formatter
   end up with stdout lines that are neither valid JSON nor obviously
   debug noise. Parsers either drop the line or emit a parse error per
   tool call.

3. **The model can't see it.** Unlike a return value, `print` output is
   invisible to the model. A debug print that says "blob downloaded" gives
   the operator a false sense that the model knows the download happened.

## Detection approach

`match: { has_body_text: ["print("] }`. The substring is intentionally
loose — it also catches `pprint(`, which has the same stdout-pollution
effect. False positives on identifiers like `pretty_print(` are possible
but rare in ADK tool code, and the fix (replace with `logging`) is cheap
either way.

## Real-world consequence

In a Google Cloud sample, a BigQuery migration tool prints every input
argument before invoking the API:
https://github.com/GoogleCloudPlatform/agentsmithy/blob/main/agent_bar_v2/subagents/fsi/banking_modernization_factory/migration/tools/sql_translation.py#L59
— the `gcs_input_path`, `gcs_output_path`, and `project_id` all hit stdout
on every call.

A GCS read tool in the same repo prints the bucket and blob name after
download:
https://github.com/GoogleCloudPlatform/agentsmithy/blob/main/agent_bar_v2/subagents/cross_industry/storage_agent/tools.py#L408
— and stores the decoded blob in session state immediately after, so the
print line acts as a marker that secret-bearing content was just read.

A Drive copy/replace tool prints document IDs and replacement maps as part
of the same authoring pattern:
https://github.com/GoogleCloudPlatform/agentsmithy/blob/main/agent_bar_v2/subagents/cross_industry/drive_agent/tools.py#L257

## Remediation

Strip debug `print` calls before shipping. If observability matters,
switch to a module-level `logging.getLogger(__name__)` so the level is
configurable and the output goes through the same formatter as the rest
of the host. If the printed string is information the model should react
to, fold it into the tool's structured return value instead.

## OWASP LLM Top 10 (2025) mapping

- **LLM02 Sensitive Information Disclosure** — debug prints leak tool
  arguments and session-state values into operator-facing log streams.
- **LLM05 Improper Output Handling** — uncontrolled writes to the runner's
  stdout corrupt structured logs and bypass the SDK's tool-response
  contract.
