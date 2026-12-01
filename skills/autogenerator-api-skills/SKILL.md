---
name: autogenerator-api-skills
description: Generate, extend, integrate and repair ASP.NET Core backends built with WasmAI.AutoGenerator.API and WasmAI.ConditionChecker. Use when the user asks to scaffold ITModel entities, generate CRUD or BPR layers (Builder, Share, DSO), write condition validators with RegisterConditionValidator, DataFilter and IConditionChecker, wire repositories, controllers and DI, configure DbContext and Program.cs, or regenerate safely without losing custom code.
---

# AutoGenerator API Skills

You are working on an ASP.NET Core host that uses the real WasmAI libraries. **The generator does the mechanical scaffolding; you write the business rules and the integration.** Never replace either library, invent APIs, or call an external AI service to produce code.

## Ground rules

These apply to every task, large or small.

1. **Inspect before you change.** Read the target `.csproj`, resolved package versions, `Program.cs`, entities, `DbContext` and one comparable working resource before editing anything.
2. **Preserve what exists.** Keep namespaces, enum numeric values, feature keys, routes, public contracts, authorization and every piece of custom code. Protect uncommitted changes.
3. **Reuse finished stages.** For a narrow fix, do only the stage that is missing. Do not regenerate the whole backend.
4. **Source snapshots are not proof.** The references describe pinned upstream commits. Confirm behavior against the version the target actually resolves.
5. **Fail closed.** A condition passes only when `Success == true`. Never use the fail-open aggregate APIs for mandatory gates (see the [ConditionChecker contract](references/condition-checker.md#result-factories-and-consumers)).
6. **Respect DI lifetimes.** Never capture `DbContext`, the checker or the injector in a singleton.
7. **No unverified claims.** Report only builds, tests and generated files you have actually seen.

## Route the task

Match the request by meaning, not exact wording. [architecture.jsonld](references/architecture.jsonld) maps typical requests (`UsageExample` nodes) to the stages they touch; use it to plan, not as a list you must execute.

| The user wants… | Read first | Then |
| --- | --- | --- |
| A new backend, or new models / CRUD / BPR layers | [Core generation procedure](references/generation.md) | [Repository landmarks](references/repository.md) |
| Validators, conditions, feature values or nested rules | [ConditionChecker contract](references/condition-checker.md) | [Validator generation](references/validator-generation.md) and its template |
| DI, host registration, procedures or service integration | [AI-native integration](references/ai-generation.md) | [Core generation procedure](references/generation.md#7-complete-validators-and-integrate-layers) |
| An audit or repair of an existing host | [Repository landmarks](references/repository.md) | The guide for the failing layer |
| An example prompt or scenario | [Usage scenarios](references/examples.md) | — |

## Core procedure

For a new backend, or when extending the full generated stack, follow these steps **in order**. Each step has a gate in [generation.md](references/generation.md); do not skip the model-selection and host-preparation gates.

1. **Inspect** the target project and record the startup project, entities, existing layers and blockers.
2. **Select or create ITModel entities.** Mark only real domain entities; check what the generator's assembly scan will pick up.
3. **Install or reuse** a compatible `WasmAI.AutoGenerator.API` reference.
4. **Configure** `DbContext` and merge the required registrations into `Program.cs`. Build.
5. **Recommend one BPR mode** (Builder by default) with a one-line reason and the exact command. Hand it off, or run it in an isolated workspace when the user asks and it is safe.
6. **Review generated files** and the diff. Treat validator stubs as unfinished.
7. **Complete validators and integrate** through the existing layers.
8. **Build, test and report.**

## Writing condition validators

Read the [contract](references/condition-checker.md) before writing handler code. In short:

- One enum per validator, owned by exactly one class. Never renumber persisted values.
- Handlers are `private Task<ConditionResult> Name(DataFilter<TValue, TModel> f)` with `[RegisterConditionValidator]`, and `InitializeConditions()` stays empty.
- Caller-supplied values → no attribute `Value`. Fixed rules → a typed attribute constant. Use nullable `TValue` for required value types.
- Failures use `ToFailureAsync(null, "message")` (or `ToFailure(null, …)` after `await`). The one-argument form puts the text in `Result`, not `Message`.
- Compose related rules with ordered `CheckAndResultAsync` calls and return early on failure.

Start from the [template](assets/templates/ValidatorContext.cs.txt) and the [Product / Category examples](references/validator-generation.md#examples).

## When something breaks

Look at the actual generated files, the **first** compiler diagnostic, the resolved package versions, the assembly scan and DI registration before touching the library. Change upstream code only with the user's explicit approval.

## Final report

End every task with a short report the user can verify:

- **Changed:** files created or modified (paths).
- **Commands:** what you ran, or what the user should run, with the working directory.
- **Decisions:** selected models, BPR mode and why.
- **Evidence:** build and test results you actually observed.
- **Blocked / next:** anything you could not verify, and the exact next command.

Keep logs and evidence in the target project, never in this skill repository.
