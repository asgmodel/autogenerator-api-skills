# Core backend generation procedure

The default end-to-end workflow for a new or existing ASP.NET Core backend built with WasmAI.AutoGenerator.API. Each step ends with a **gate**: do not move on until it holds.

For a narrow repair or a validator-only task, inspect the host, reuse the stages that are already complete and do only what is missing. Use the target project's conventions and the [architecture dependencies](architecture.jsonld). Never create a second generator, duplicate domain models or a parallel service layer.

## 1. Inspect the target project

Work in the user's project, not in this skill repository.

Identify:

- the solution, startup `.csproj`, target framework and SDK;
- resolved packages and project references (including central package management such as `Directory.Packages.props`);
- existing entities, the `DbContext`, and the identity user, role and key types;
- `Program.cs` (or equivalent startup), the database provider and connection-string key;
- existing generated API roots (for example `v1`) and custom layers;
- `git status`, so uncommitted work is protected.

If no project exists, create an ASP.NET Core host only within the requested scope.

Do not assume `PaymentDbContext`, `ApplicationUser`, `v1` or SQL Server when the target already uses something else.

**Gate:** you can name the startup project directory, the candidate entities, the existing architecture and any blockers.

## 2. Select or create ITModel entities

Pick the domain entities that should take part in generation, from the requirements and the EF model.

- **Prefer existing classes.** Add the real `AutoGenerator.ITModel` marker only to selected entities that do not already implement it, directly or through a base class.
- **Keep everything else** on the class: base classes, interfaces, keys, nullability, attributes, navigation properties, foreign keys, table mappings and business rules.
- **Do not mark** DTOs, view models, helpers, identity or system entities, abstract classes or unrelated tables.
- **Do not remove** existing markers to narrow scope without the user's agreement.
- **Create only missing entities**, from the project's actual requirements. Never add duplicate classes.

### Convention for a new translatable entity

Maintainer-provided convention for a new string-keyed entity:

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using AutoGenerator;

public class CategoryModel : ITModel
{
    [Key]
    public string? Id { get; set; } = $"catm_{Guid.NewGuid():N}";

    [Required]
    [ToTranslation]
    public string? Name { get; set; }

    [ToTranslation]
    public string? Description { get; set; }
}
```

- `ITModel` is only a marker. The ID comes from the property initializer. Use the prefix + GUID pattern only for **new** string keys; keep existing keys as they are.
- `[ToTranslation]` (defined in `AutoGenerator`) drives the library's multilingual DTO/VM mapping. It does not call a translation service. Apply it only to fields meant to be translated, then check the generated types, persistence format and language mapping.

### Check discovery

Both EF and the generator must see the selected entities.

- In the reviewed source, `AddAutoBuilderCore<TModel>` sets `AssemblyModels` to `typeof(TModel).Assembly`, where `TModel` is the `TUser` passed to the API wrapper. Setting `option.AssemblyModels` alone does **not** override this in that snapshot.
- The generator may pick up **every** eligible `ITModel` class in the scanned assembly, not only the ones you selected.

List every discovered type, including pre-existing markers. If unrelated models would be generated, or the selected models live in another assembly, stop and resolve it with a supported discovery option or an isolated compatible host. Never move entities or change identity types silently.

If entities live outside the startup project, that project must also reference the real assembly that defines `ITModel` and `ToTranslation`. Never fabricate local marker interfaces.

**Gate:** the list of selected entities is final, and you know exactly which types the scan will discover.

## 3. Install or reuse the library

Reuse a compatible existing reference. Do not add duplicate package or project references and do not upgrade blindly.

- [AutoGenerator on NuGet](https://www.nuget.org/packages/WasmAI.AutoGenerator.API)
- [AutoGenerator source](https://github.com/asgmodel/WasmAI.AutoGenerator.API)
- [ConditionChecker on NuGet](https://www.nuget.org/packages/WasmAI.ConditionChecker)

The reviewed source targets .NET 8 and declares API version `1.0.0-c`, which depends on ConditionChecker `1.0.1`. Add ConditionChecker explicitly only if the host needs a direct reference.

Source-documented install for a compatible .NET 8 startup project:

```bash
dotnet add package WasmAI.AutoGenerator.API --version 1.0.0-c
dotnet restore
```

Run it from the startup project directory, or pass the project explicitly (`dotnet add <project> package …`). Confirm the version is available and compatible first, and respect central package management. If restore fails, report the diagnostic; never pretend the install succeeded.

**Gate:** `dotnet restore` succeeds with exactly one reference to the library.

## 4. Configure DbContext and Program.cs

### DbContext

Register the selected models in the existing context (`DbSet` and/or model configuration), keeping its mappings, provider and identity types. Add a context and identity setup only for a new host that needs them.

The upstream example uses `AutoIdentityDataContext<TUser, TRole, TKey>` and `ITAutoDbContext`. Use that convention when it fits; it is not a replacement for an existing context. The wrapper itself only requires `TContext : DbContext` and `TUser : class`; check any further requirements downstream.

Do not create or apply destructive migrations as part of scaffolding.

### Program.cs

Maintainer's SQL Server sample. Adapt the types and namespaces to the host. It assumes a compatible `PaymentDbContext` and `ApplicationUser`, a configured `DefaultConnection`, and no other `DbContext` registration.

```csharp
using System.Reflection;
using AutoGenerator;
using AutoGenerator.Config;
using WasmAI.PaymentProvider.Data;
using WasmAI.PaymentProvider.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();

builder.Services
    .AddWasmAutoGeneratorApi<PaymentDbContext, ApplicationUser>(new()
    {
        Arags = args,
        NameRootApi = "v1",
        Assembly = Assembly.GetExecutingAssembly(),
        DbConnectionString = builder.Configuration.GetConnectionString("DefaultConnection"),
    });

var app = builder.Build();

app.UseWasmAutoGeneratorApi();
app.UseHttpsRedirection();
app.MapControllers();
app.Run();
```

When adapting it:

- **Merge, don't replace.** Add only the missing registrations to the existing `Program.cs`, keeping middleware order, authentication, authorization, routing, Swagger, DI and mapper setup.
- **Keep the upstream spelling `Arags`** and pass `args` through.
- **API root:** reuse the existing one; use `v1` for a new host.
- **Database:** a non-null `DbConnectionString` makes the wrapper call `AddDbContext` with `UseSqlServer`. If the host already registers its context, leave this option out (if the resolved version allows) so the provider is not replaced or registered twice. Never embed credentials.
- **Auth:** if the host owns authentication, check `IsAutoAuth` and turn off the wrapper's automatic auth in both the service and middleware options instead of overriding the host's policy.

Build the host before generating. In the sample, a generation run may continue into `app.Run`. Use an isolated local workspace with development settings, and stop the process once generation finishes. Never start production hosts or background jobs, connect to a production database, or publish anything just to generate files.

**Gate:** `dotnet build` succeeds on the configured host.

## 5. Recommend one BPR mode and hand off the command

Recommend **one** mode from the requirements, the existing layer shape and the complexity, with a one-sentence reason. Never run all modes one after another.

| Mode | Command | Choose it when |
| --- | --- | --- |
| Builder | `dotnet run -- generate /bpr c:build` | **Default.** Straightforward CRUD and a smaller stack (Builder DTO and repository). |
| Share | `dotnet run -- generate /bpr c:share` | DTO and repository boundaries must be shared across services or resources. The reviewed folder template also includes the Builder structures. |
| DSO | `dotnet run -- generate /bpr c:dso` | Rich domain or service orchestration, or explicit DSO contracts. The reviewed folder template includes Builder, Share and DSO. |
| All | `dotnet run -- generate /bpr c:all` | Only after checking the installed version's real output. In the reviewed parser it sets `GenType = Dso` directly instead of calling `SetGenType`, so do not claim it covers everything. Prefer `c:dso` when you know the DSO structure is wanted. |

For a non-BPR request the command is `dotnet run -- generate`. The `--` separates application arguments from `dotnet run` options; the maintainer's own examples omit it.

### Handoff

By default, prepare the project and give the user:

- the startup directory (or the exact `--project` path);
- the install status and the selected models;
- the chosen mode, the reason, and the ready-to-run command.

Ask the user to run it and share the output if you cannot. Run it yourself only when the user asks and a safe, authorized workspace is available. On an existing project, work in an isolated checkout or scratch copy, inspect the diff, and bring back only changes within the approved scope.

Never say files were generated because you proposed a command.

**Gate:** the user has one mode, its reason and an exact command, or you have generation output to review.

## 6. Review generated files and organize layers

Inspect the generated root (for example `v1`) and `git status` / `git diff`, including new files. Check:

- selected models and DTO / DSO / VM contracts;
- base generics, repositories, controllers, and the service, Builder and Share layers;
- mappings and validator infrastructure.

Do not invent folder names or move generated files around; keep the selected pattern and the existing root. Generated validators can be incomplete stubs, so **never treat scaffolding as implemented business rules.** If the generator produced invalid code, rebuild and start from the first diagnostic.

**Gate:** you know what was generated, it builds, and the stubs that still need business logic are listed.

## 7. Complete validators and integrate layers

For each model that needs rules, follow the [ConditionChecker contract](condition-checker.md) and [validator generation](validator-generation.md).

- Keep the real marker interfaces, typed condition handlers, existing enum values, the scoped `IConditionChecker` and actual `DataFilter` semantics.
- Write meaningful business conditions, including checks against related models.
- Make sure the injector is assigned and that `AddAutoValidator` exists and is called **once** at normal startup. `AddWasmAutoGeneratorApi` alone does not guarantee it.
- Integrate through the existing BPR layer, controller, service or procedure. Do not duplicate validation logic.

See [AI-native integration](ai-generation.md) for DI lifetimes, business operations and scope safety. For a narrow change, reuse the generated layers.

**Gate:** every requested rule is implemented, registered and reachable from the layer that enforces it.

## 8. Verify and report

Run `dotnet build` and the available tests. Validate DI registration, mapper contracts, routes, condition registration and behavior, **including negative cases**. Touch a database only if it is an authorized development or test database.

Report:

- install links and the commands you ran (or the user should run);
- selected models and BPR mode;
- modified and generated paths;
- build and test evidence.

If the SDK, packages or database are unavailable, describe the blocker and give the exact next commands. Never mark generation, build or tests as passed without evidence.

## Advanced flags and compatibility

| Intent | Command and parser behavior |
| --- | --- |
| Merge into existing files | `dotnet run -- generate /m /bpr c:build`. In the reviewed parser, `/m` and `/m/ai` are recognized only immediately after `generate`. |
| Auth config scaffolding | `dotnet run -- generate /bpr c:build e:auth` runs the config generator if the auth settings file is missing; `e:nauth` runs it unconditionally. Inspect what it writes and try it in a disposable checkout first. |

Parser notes from the reviewed source:

- `c:all` is consumed and assigns `GenType = Dso` directly, without `SetGenType`. Check the resulting files before describing what that mode covers.
- There is no `e:payment` handling.
- Unconsumed positional tokens in the core generation branch can be treated as output root names, so pass only flags the installed build supports.

File-writing behavior in the reviewed Coder:

- New files are saved. Existing files can be overwritten when the selected generator sets `IsEditFile`.
- For other existing files, merge mode can rewrite content; ordinary mode reads them back.
- AI merge applies only to some generator types. Inspect its data flow and keep it off unless the user explicitly asks and it suits the source being processed.

Source references (commit `4ef638f`): [API configuration](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator/Config/Config.cs), [core discovery and registration](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Config/Base/InstallServiceCollection.cs), [BPR folder templates](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Coder/Config/Config.cs), [marker interfaces](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Config/Base/Interfaces.cs), [translation attribute](https://github.com/asgmodel/WasmAI.AutoGenerator.API/blob/4ef638f1d1c6209d633f76e1d5bc6b8e309dff02/WasmAI.AutoGenerator.Config/Base/Attributes.cs). The snapshot does not prove binary compatibility with the installed package.
