# AI-native generation and integration

You, the coding agent, write and review the C# directly. This adapts the maintainer's LAHJA-AI validator-generation approach without Gradio, a Hugging Face model, network inference or any external code-generation service. The WasmAI generator remains responsible for the mechanical scaffolding it supports.

Use [the architecture ontology](architecture.jsonld) to find dependencies and required checks, then confirm in real code. An edge in the ontology is not proof that a component exists.

## Scope of this guide

For a complete backend, the [core generation procedure](generation.md) owns the ordered preparation steps and the BPR handoff. Do not duplicate or bypass its gates. This guide covers what comes after: agent-written business rules, service integration and scoped dependencies.

## Inspect and plan

- **Read the target:** resolved package versions, model classes, generated layers and custom code, startup and registration, and one comparable working resource. Record a baseline build and `git diff`.
- **Map requirements per property:** nullability, requiredness, identity, foreign keys, collections and business constraints. In batch generation, resolve each entity from **its own** declaration, namespace and rules. Never reuse one model's structure for another.
- **Split the work:** decide what the upstream generator produces and what you must write. Preserve state IDs, feature keys, API contracts, generated roots, manual logic and authorization.
- **Change models and `DbContext` registration only when needed.** Run the verified generator command for the selected BPR mode in isolation and review the output. Do not invent APIs or change the architecture silently.

## Condition validators

Follow [validator generation](validator-generation.md) and the [ConditionChecker contract](condition-checker.md). Base every handler on the real model declaration and domain rules, and resolve each entity independently in batch generation.

## Dependency injection and lifetimes

Observed in upstream snapshot [4ef638f1](https://github.com/asgmodel/WasmAI.AutoGenerator.API/tree/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02). Check the target's resolved version first.

| Marker / component | Observed registration |
| --- | --- |
| `ITSingleton` | `AddAutoSingleton` scans classes and registers the concrete type as **Singleton**. |
| `ITTransient` | `AddAutoTransient` scans classes and registers the concrete type as **Transient**. |
| `ITScope` | `AddAutoScope` handles share repositories, `IUse` service interfaces and `ITBuilder` concrete types. The marker alone does **not** register arbitrary classes. |
| `ITFactoryInjector` | `AddAutoValidator` registers `ITFactoryInjector` / `TFactoryInjector` as **Scoped**. |
| `IConditionChecker` | `AddAutoValidator` creates a **Scoped** `ConditionChecker` and calls `BaseConfigValidator.Register(checker, assembly)`. |
| `ValidatorContext` | `BaseConfigValidator` discovers concrete `ITValidator` classes and constructs them with the checker. Do not also register validators yourself as singletons. |

Sources: [markers](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Config/Base/Interfaces.cs), [scanner](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Config/Config/Config.cs), [validator registration](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WebApplication1/v1/Validators/Conditions/Config.cs), [reflection registration](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator/Conditions/Config.cs).

### Rules

- **Injector assignment.** The observed template and generated `ConditionChecker` constructor never assign the readonly injector. If the target has this bug, fix the local constructor (or the owning template, if that is in scope):

  ```csharp
  _injector = injector ?? throw new ArgumentNullException(nameof(injector));
  ```

  Then confirm `checker.Injector` is non-null and belongs to the current scope. Do not patch upstream just because the snapshot has the bug.
- **`AddAutoValidator` once.** Confirm it is called exactly once and scans the assembly that contains the validators. Keep its one-checker factory, and do not resolve `IConditionChecker` from the container while constructing it (circular resolution).
- **Singletons stay stateless.** A singleton must be thread-safe and must not capture `DbContext`, the scoped checker or injector, scoped repositories, request data or per-user caches. For background work that needs scoped services, create and dispose a scope per operation with `IServiceScopeFactory` and keep nothing from it. Follow the host's DI pattern and avoid duplicate registrations.
- **Prove it in tests.** Turn on scope and build validation in development or tests using the host's configuration. Check that one scope gets one checker, two scopes get different checkers, the injector and context are valid, and no model leaks across requests. Inspect the actual service descriptors. Never call `BuildServiceProvider` during registration.

## Procedures and integration

The library source covers entity and validator generation, not a Procedure API. Here, a *procedure* means a business operation in the target host. Do not invent a `Procedure` base class, marker, registration or method; inspect an existing procedure or application service first.

1. **Define the contract:** input, output, authorization, dependencies, failure semantics, and which layer owns the orchestration. Reuse the generated BPR repository / builder contracts and the scoped checker where rules apply.
2. **Order the work:** validate input and access → load the entities → evaluate prerequisite conditions in dependency order and stop on the first failure → perform the operation.
3. **Keep side effects contained.** Leave transaction ownership in the existing layer. Avoid nested saves, duplicate writes and unrequested external calls. Return the established result contract with its error details.
4. **Integrate through the existing flow** (service, controller, mapping). Keep unrelated rules out of controllers and never bypass authorization. Register through the verified scanner, or explicit DI only where the implementation needs it.
5. **Record gaps honestly.** If a procedure example or library API is missing, note the missing contract and implement only what the target proves.

## Verification and completion

Use the ontology's `dependsOn` graph to plan, selecting only the applicable stages. Its checks are obligations to produce evidence, not tests that have already run.

Verify:

- model and output contracts;
- condition discovery and unique state mapping;
- positive, negative, null and nested-failure cases;
- injector assignment and scope isolation;
- procedure success and failure, with no unintended writes;
- the build and the relevant existing tests.

Compare generated diffs and rerun safe generation where it applies. Mark something verified only when you saw it pass, report blocked steps, and keep logs and evidence in the consuming project, never in this repository.
