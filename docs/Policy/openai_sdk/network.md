# Policy Rationale: Network

**Policy ID:** `OAI-policy`  
**File:** `openai_sdk/network.yaml`  
**Rules:** OAI-014  
**Severities:** medium  
**Fix types:** code  
**References:** LLM06:2025, LLM02:2025

---

## What this policy covers

OAI-014 fires when an OpenAI Agents SDK `@function_tool` issues an HTTP request whose URL is not a string literal — the URL is built at call time from a parameter, attribute, or other dynamic value (f-string interpolation, `+` concatenation, `.format()`, etc.). The check is AST-level and ignores the request method.

## Why dynamic-URL outbound calls are a distinct hazard for agent tools

Inside a non-agent web service, "URL built from a parameter" is a known SSRF pattern but the parameter is usually a query string the developer can reason about. Inside an agent tool the "parameter" is whatever the model decided to put there based on system prompt, prior tool output, retrieved documents, and the user's last message. The threat model collapses: any of those upstream surfaces becomes a way to control the request target. The OpenAI Agents SDK does not gate egress on the tool's behalf — once the function runs, it talks to whatever host the URL resolves to.

Two consequences follow. First, SSRF: the request can be steered to internal addresses the worker can reach (cloud metadata services, internal admin endpoints, neighbouring containers) that an external caller could not. Second, exfiltration: the request body, headers, and any bearer tokens the client attaches travel to the chosen host, so a prompt-injected URL is also a data-exfil channel for whatever the tool would have sent to the legitimate backend.

## Real-world consequence

The biochirp microservices wire a model-controlled `connection_id` directly into the outbound URL of each backend lookup tool:

- https://github.com/abhi1238/biochirp/blob/main/ttd_service/app/ctd_tool.py#L32
- https://github.com/abhi1238/biochirp/blob/main/ttd_service/app/hcdt_tool.py#L33
- https://github.com/abhi1238/biochirp/blob/main/ttd_service/app/ttd_tool.py#L31

Each tool computes `url = f"{API_URL}?connection_id={connection_id}"` and `POST`s the user's interpreted query to it. A prompt-injection that convinces the orchestrating agent to pass `connection_id="x HTTP/1.1\\r\\nHost: attacker..."` or simply a different absolute URL changes which host receives the JSON payload (which carries the parsed user query and is a useful exfil target). Because the surrounding `except Exception` swallows the failure and returns a benign-looking empty `DatabaseTable`, the agent never sees that anything went wrong.

## How the rule decides

The rule uses the `has_dynamic_url_call` predicate, which reports true when the engine sees an HTTP-style call (requests/httpx/urllib/aiohttp) whose first positional argument is anything other than a string literal — an f-string, a `Name`, a `BinOp`, or a `.format()` call. The predicate fires once per qualifying call site inside the `@function_tool` body.

## Suggested fix

Pin the host. Build the URL from a hard-coded base and treat the model-supplied value as a path or query segment that must pass an allow-list check before it is appended. For an opaque identifier (`connection_id`, `account_id`), enforce a regex (e.g. `^[A-Za-z0-9_-]{1,64}$`) on the value before interpolation. If the tool genuinely needs to reach a chosen host (a webhook tester, say), keep an explicit allow-list of permitted hosts and reject anything else with a structured error so the model can recover via `failure_error_function` (see OAI-004).

## False positives to expect

The predicate cannot tell a model-controlled f-string from a developer-controlled one assembled from environment variables. A tool that does `url = f"{os.environ['API_BASE']}/v1/lookup"` will trip the rule even though no model input flows in. Triage by checking whether any value reaching the URL originates from a tool parameter or another tool's return; if not, suppress with confidence.
