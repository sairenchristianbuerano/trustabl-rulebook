# Policy Rationale: Repo Hygiene

**Policy ID:** `CSDK-policy`  
**File:** `claude_sdk/repo_hygiene.yaml`  
**Rules:** CSDK-201  
**Severities:** low  
**Fix types:** config  
**References:** LLM06:2025, LLM09:2025

---

## What this policy covers

CSDK-201 fires once per scan when the repository's parsed Python code
shows the Claude Agent SDK in use (`repo_has_sdk_in_code:
[claude_agent_sdk]`) but no `CLAUDE.md` component is present at the
repository root or anywhere the recon pass scans for it
(`repo_component_present: [claude_md]` is false). The rule is scoped to
the `claude_sdk` repo category and runs once per scan, not per file.

## Why a missing CLAUDE.md in an SDK repo is a distinct risk

A repository that imports `claude_agent_sdk` is, by construction, a
codebase a Claude agent will be asked to read, modify, and execute
against. Anthropic's own guidance treats `CLAUDE.md` as the canonical
place to encode the project's conventions, test commands, lint rules,
and "do not touch" boundaries so that every new Claude session inherits
them — without it, the agent re-derives those rules from scratch on
every cold start and frequently guesses wrong.

Three concrete consequences:

1. **Build/test drift.** The agent picks `pytest` when the project uses
   `unittest`, runs `npm test` when there is a custom script, or skips
   the lint step entirely. Maintainers then waste review cycles
   correcting tooling choices the agent had no way to know.

2. **Safety boundary erosion.** Without an explicit "never touch
   `migrations/`" or "never push to `main`" instruction, the agent will
   try whichever destructive operation seems locally rational. The SDK
   does not enforce these boundaries for you — the project must declare
   them.

3. **Convention churn.** Commit message format, branch naming, code
   style, and review etiquette differ across teams. Each Claude session
   either reinvents them or copies whatever the most recent commit
   happened to do, both of which produce drift the maintainer has to
   reverse.

## Detection approach

`match: { all: [ repo_has_sdk_in_code=[claude_agent_sdk],
not(repo_component_present=[claude_md]) ] }`. The first clause restricts
firing to repos whose code actually imports the SDK — a repo that merely
lists `claude-agent-sdk` in a dependency manifest without using it does
not trigger the rule. The second clause checks the recon manifest for a
component classified as `claude_md`; the loader's component-discovery
pass tags files matching `CLAUDE.md` at the repo root (or per-directory
overrides) with this kind.

## Real-world consequence

This is a repo-scope rule and has no per-callsite source line. The
candidate set surfaced three repositories that ship Claude Agent SDK
code without any `CLAUDE.md` at all: `FogDong/soleclaw`,
`portofcontext/pctx`, and `InternScience/DrClaw`. Each one is a
codebase a Claude session would be expected to operate on — and each
one currently expects the agent to figure out the project's
conventions, test commands, and boundaries from the source tree alone.

## Remediation

Add a `CLAUDE.md` at the repo root that documents, at minimum: how to
build and install the project, the test command to run before
considering a change complete, the lint/format commands and where they
live, the coding conventions Claude is expected to honor, the
directories or files Claude must not modify, and any project-specific
safety guardrails (never run migrations, never push to main, never
delete user data). Keep the file under version control and treat
changes to it as part of the normal review process so it does not drift
away from how the project actually runs.

## OWASP LLM Top 10 (2025) mapping

- **LLM06 Excessive Agency** — without project-specific boundaries
  written down, the agent operates with implicit full authority over a
  codebase that may need much narrower limits.
- **LLM09 Misinformation** — an agent that has to infer project
  conventions from source code routinely emits confidently-wrong
  guidance ("the test command is `pytest`") that future sessions then
  propagate.

## False positives to expect

A repo that intentionally uses a different agent-guidance filename
(e.g. `AGENTS.md`, `.cursorrules`) will still trip the rule because the
component-kind tag is specific to `claude_md`. Teams that have
standardized on a non-Anthropic file should either add a stub
`CLAUDE.md` that points at the canonical file or accept that this rule
will flag their repo.
