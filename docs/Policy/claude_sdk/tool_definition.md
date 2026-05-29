# Policy Rationale: Tool Definition

**Policy ID:** `CSDK-policy`  
**File:** `claude_sdk/tool_definition.yaml`  
**Rules:** CSDK-008  
**Severities:** medium  
**Fix types:** code  
**References:** LLM05:2025, LLM09:2025

---

## What this policy covers

CSDK-008 fires when a Claude Agent SDK `@tool`-decorated function declares
a `**kwargs` catch-all parameter (matched via `param_name_matches.exact =
["kwargs"]`) and the decorator call does not also pass an explicit
`input_schema=` kwarg. The rule is scoped to `claude_sdk_tool` and runs at
tool scope.

## Why **kwargs without input_schema is a distinct risk

The Claude Agent SDK builds the JSON schema it ships to the model by
introspecting the tool's function signature. A signature whose only
parameter is `**kwargs` has nothing for the SDK to introspect — there are
no named parameters, no type annotations, no defaults. The published
schema collapses to an empty object, so the model has no idea which keys
the tool expects.

The SDK has an escape hatch: passing `input_schema=` (either a JSON
Schema dict or a Pydantic `BaseModel` subclass) to the `@tool` decorator
tells the SDK to use that schema as-is and skip signature inference.
When `**kwargs` is paired with an explicit `input_schema`, the contract
is clear and the body's `kwargs["x"]` reads line up with the declared
properties. When `**kwargs` is *not* paired with `input_schema`, the
model is asked to call a tool whose advertised arguments are `{}` — it
will either send nothing, or hallucinate keys based on the function
name, and the body's `kwargs["x"]` lookup raises `KeyError` deep inside
the invoke path rather than the SDK rejecting the call up front against
a schema.

## Detection approach

`match: { all: [ param_name_matches.exact=["kwargs"],
not(tool_decorator_kwarg_present=["input_schema"]) ] }`. The first clause
is a heuristic — it also matches the rare case of a regular parameter
literally named `kwargs`, which is uncommon in Python tool code. The
second clause suppresses the rule when the author provided an explicit
schema, which is the documented way to use `**kwargs` with the SDK.

## Real-world consequence

The `portofcontext/pctx` test suite shows the SDK's expectation directly.
Each of these test functions uses `**kwargs` and the author had to also
pass `input_schema=` to make the test pass — without it the SDK has no
contract to publish:

- https://github.com/portofcontext/pctx/blob/main/pctx-py/tests/test_tool_decorator.py#L697
- https://github.com/portofcontext/pctx/blob/main/pctx-py/tests/test_tool_decorator.py#L717
- https://github.com/portofcontext/pctx/blob/main/pctx-py/tests/test_tool_decorator.py#L744

In `test_input_schema_dict_rejects_invalid_input` (line 717) the explicit
dict schema is what produces a `jsonschema.ValidationError` on bad input;
strip the schema and the model sees `{}`, the bad value sails through to
the body, and `kwargs["x"] + 1` raises `TypeError: unsupported operand
type` instead. A tool author who copies the `**kwargs` shape from these
tests but forgets the decorator kwarg ends up shipping a tool the model
has no usable contract for.

## Remediation

Prefer named, type-annotated parameters — that is what the SDK was
designed around, and it gives both the model and `mypy`/`pyright` a real
surface to reason about. When `**kwargs` is genuinely required (dynamic
schemas, forwarding to a sub-tool), pass `input_schema=Args` with a
Pydantic model, or `input_schema={...}` with a JSON Schema dict, so the
schema published to the model matches the keys the body reads.

## OWASP LLM Top 10 (2025) mapping

- **LLM05 Improper Output Handling** — without a published schema the
  model emits free-form arguments the tool body cannot validate, and the
  failure mode is an uncontrolled `KeyError`/`TypeError` rather than a
  structured rejection.
- **LLM09 Misinformation** — an empty parameter contract pushes the
  model to invent plausible-looking keys based on the tool name, which
  produces confidently-wrong tool invocations.

## False positives to expect

The predicate matches any parameter literally named `kwargs`, so a
function declared `def fn(kwargs: dict)` (no `**`) will trip the rule.
This is rare in practice and the fix (rename, add type) is cheap either
way. The rule will also fail to fire on tools that pair `**kwargs` with
an `input_schema` supplied indirectly — e.g. assigned to a variable and
spread via `**decorator_kwargs`. Authors using that pattern should
inline the kwarg or accept the silent skip.
