# Validator generation

How to plan, write and verify condition validators. The [ConditionChecker contract](condition-checker.md) is the source of truth for runtime behavior; this guide does not repeat it.

## Inputs and outputs

**You need:** the entity declaration, its key and relationships, existing validators, the operation's constraints, the resolved checker version, namespaces and DI setup.

**You produce:** one enum owned by one validator, typed attributed handlers, the consumer integration, and tests.

Generate from the target's real model and domain rules. Product and Category below are examples, not entities every project needs. Preserve existing names, feature keys, enum values and custom behavior.

## Plan each state first

Before writing code, fill in one row per state. Cover every relevant property, but do not invent rules the domain does not require.

| State | Predicate | Input source | `TValue` | Failure message | Success payload | Depends on | Tests |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `IsFound` | entity exists | ID → trusted lookup | `string` | "Product not found." | `Product` | — | missing ID, unknown ID |
| `MatchesActive` | `IsActive == expected` | caller value | `bool?` | "Active state does not match." | `Product` | `IsFound` | true, false, absent |
| `IsDigital` | `Kind == "digital"` | fixed attribute constant | `string` | "Product is not digital." | `Product` | `IsFound` | digital, physical, caller override |
| `CanPublish` | name, tags, price, active category | composite | `string` | first failing rule | `Product` | the rules it composes | each failure path, full pass |

Input source is one of: **ID** (trusted server-side lookup), **trusted model**, **caller value**, or **fixed constant**.

## Generate

1. **Inspect the host.** Find the existing wrapper and registration, the concrete `ValidatorContext` base and its constructor. Do not switch to FluentValidation or a replacement checker. Generate infrastructure only if it is missing, and let AutoGenerator scaffold what it supports.
2. **Fill the template.** Copy [the template](../assets/templates/ValidatorContext.cs.txt) and replace every `__TOKEN__` with real types, namespaces and predicates.
   - Handlers: `private Task<ConditionResult> Name(DataFilter<TValue, TModel> f)`.
   - Keep `InitializeConditions()` empty in attribute mode.
   - No duplicate enum owners or states, and no hard-coded success.
   - Distinguish fixed attribute values from caller values, as the contract describes.
3. **Compose, don't duplicate.** Reuse pure helpers and checker calls to related registered states. Run conditions in order and return the first failure. Load models through the existing host, and keep no per-request state in a singleton. Never rely on `CheckAllAsync` or the other fail-open helpers in the contract.
4. **Integrate only as requested,** through the existing controller, service or procedure. Keep authorization separate from business rules: use the trusted identity, authorized lookups and the established response contract. Stop before any side effect when a condition fails.
5. **Build and test every state** through the real checker (see the matrix below). Keep the evidence in the target project.

## Examples

| File | Shows |
| --- | --- |
| [Models](../assets/examples/validators/Models.cs.txt) | Example `ITModel` entities |
| [Category](../assets/examples/validators/CategoryValidator.cs.txt) | Existence and active state |
| [Product](../assets/examples/validators/ProductValidator.cs.txt) | Property rules, dynamic nullable `bool`, list input, two attributes on one handler, fixed constants, a related validator, and a composite publication gate |
| [ModelAI (legacy)](condition-validators.md) | Historical maintainer example with a defects table and a corrected version |

The examples are illustrations, not production code. Non-negative price, optional HTTP(S) URL and required tags are assumptions made for the example.

### Calling the checker

```csharp
// Persisted entity lookup (use an authorized, server-side ID).
var found = await _checker.CheckAndResultAsync(ProductValidatorStates.IsFound, productId);

// Runtime comparison: the caller supplies a typed value; no attribute default.
var match = await _checker.CheckAndResultAsync(
    ProductValidatorStates.MatchesActive, new DataFilter { Id = productId, Value = false });

// Fixed comparison: the attribute supplies "digital".
var digital = await _checker.CheckAndResultAsync(ProductValidatorStates.IsDigital, productId);

// Composite gate: strict success and the original failure message.
var canPublish = await _checker.CheckAndResultAsync(ProductValidatorStates.CanPublish, productId);
if (canPublish.Success != true)
{
    // Return the host's safe failure response; do not run the operation.
}
```

## Verification

From the repository root:

```bash
python3 scripts/check_skill.py      # static structure, links and example bindings
bash scripts/test-validators.sh     # compiles and runs the examples against the pinned checker
```

The smoke harness compiles the example files above with the real API wrapper code and a minimal in-memory host, against both the pinned checker source and the published 1.0.1 package. It does not prove the full ASP.NET / EF pipeline. In the consuming project, run its own build and DI / EF / integration tests, and report anything you could not run.

### Expected behavior matrix

| Case | Expected |
| --- | --- |
| Missing entity or unregistered state | Fails |
| Required value blank | Fails |
| Optional URL null | Passes |
| URL with a non-HTTP(S) scheme | Fails |
| Explicit `false` compared with `false` | Passes |
| Absent or wrongly typed value | Fails |
| Fixed attribute value vs. caller value | Attribute wins |
| Runtime string | Preserved as sent |
| Value in allowed list | Passes |
| Nested entity missing or inactive | Fails; active passes |
| Composite with one failing rule | Stops at that rule |
| Two scopes | No model state leaks between them |
| Any failure | Text is in `Message`; `Result` is not a message string |
