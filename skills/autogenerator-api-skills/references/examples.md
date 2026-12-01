# Usage scenarios and example roadmap

These are agent prompts, not executed examples. Use the consuming host's actual types, installed package and source before selecting any command. The original reference snapshot is linked in [repository.md](repository.md).

| Section | Starter request | Evidence needed for a complete example |
| --- | --- | --- |
| Host setup | Inspect my ASP.NET Core host and integrate the generator without replacing its auth or DbContext. | `.csproj`, `Program.cs`, context and identity type |
| Model discovery | Inspect my `Product` entity and determine whether the generator discovers it via `ITModel`. | Entity, key, relationships and scanned assembly |
| Builder DTO | Generate Builder CRUD for `Product` in an isolated checkout. | Host, generated DTOs, repository, controller, validator and build |
| Share DTO | Generate Share DTO output for the selected resource and inspect the diff. | Resolved generator version and generated files |
| DSO | Generate DSO output for the selected resource and verify its contracts. | Resolved generator version and generated files |
| Controllers and validation | Trace the create/read/update/delete routes and validate request mappings. | Actual generated routes, inherited actions and validators |
| Validator template | Generate Product and Category validators with typed filters and nested conditions. | [C# template, examples and test matrix](validator-generation.md) |
| Condition Validators | Implement a typed, attribute-registered business condition and a nested checker call. | [Maintainer example](condition-validators.md); host types, resolved package, registration and tests |
| AI-native batch generation | Generate validators for selected entities from their own source declarations and domain rules. | [AI generation guide](ai-generation.md), per-model property coverage, build and tests |
| Procedures | Integrate a business operation with the existing BPR layer and condition checker. | Existing procedure/service contracts, authorization, DI and behavior tests |
| DI and mapping | Diagnose a missing repository registration or AutoMapper map. | First diagnostic, constructor and registration code |
| SQL Server and auth | Verify development database registration and Swagger/JWT without exposing secrets. | Redacted configuration, middleware and test environment |
| Regeneration and QA | Regenerate without losing custom code; show changes and run applicable checks. | Baseline, diff, build and available tests |

## Getting started

See the five general user-facing prompts in [the main ontology](architecture.jsonld) and [README](../../../README.md). This reference covers narrower technical scenarios and evidence requirements.

## Adding a verified example

For each new example, record:

- the source version and the host files it needs;
- the exact command or API call;
- the expected output paths;
- the actual diff and test results.

Keep secrets and real customer data out of the repository, and add only commands you have verified; never infer generator methods or flags.

**Status:** the Product / Category validators are compiled and run by the smoke harness. The ModelAI Condition Validator is documented with a corrected version but is not compiled here. Verified examples for the Share, DSO and procedure scenarios are still pending.
