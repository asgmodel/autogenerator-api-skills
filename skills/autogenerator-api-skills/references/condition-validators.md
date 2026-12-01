# Condition Validators: the ModelAI example

A maintainer-supplied, host-specific example of `AutoGenerator.Conditions` from the LAHJA API. It is kept for history and to show the attribute-registration pattern. **It is not canonical code and has known defects.** Use the corrected version below, the [reusable template](validator-generation.md) and the [runtime contract](condition-checker.md) when writing new validators. For async correctness, registration and scoped DI, see [AI-native integration](ai-generation.md).

## Design

| Component | Role |
| --- | --- |
| `ModelValidatorStates` | Enum that names each condition. |
| `ModelFeatureValidatorKeys` | String constants linking conditions to external feature keys. |
| `ValidatorContext<ModelAi, ModelValidatorStates>` | Base context for the model and its states. |
| `ITValidator` | Marker that makes the validator discoverable. |
| `IConditionChecker` | Injected checker, used by the base context and for nested checks. |
| `RegisterConditionValidator` | Attribute declaring the enum type, state, failure message and optional fixed `Value`. |
| `DataFilter<TValue, TModel>` | Carries the expected `Value` and the `Share` model. |
| `ConditionResult` | Carries `Success`, `Message` and the `Result` payload. |

## Known defects in the original

Verified against the pinned checker source. The resolved package may differ, so re-check in the target.

| Defect in the original | Why it is wrong | Fix |
| --- | --- | --- |
| `Value = ModelFeatureValidatorKeys.Category` (also language, dialect) | A matching attribute `Value` **overwrites** the caller's value, so the handler compares against the literal `"category"`. It is not a feature-key lookup. | Remove `Value` for runtime comparisons. Keep key mapping in the host (or in `Name` / `Items`). |
| `Value = "is_standard"` on a `DataFilter<bool, …>` handler | The string does not match `bool`, so it is ignored, and a missing input silently becomes `false`. | Use `DataFilter<bool?, …>` and require a value. |
| `ToFailureAsync("Category mismatch.")` | The one-argument overload puts the text in `Result`, not `Message`. | `ToFailureAsync(null, "…")`. |
| `f.Share?.Category == f.Value` | If `Value` is null and `Share` is null, the comparison is `true`. | Reject a missing `Share` first. |
| `(ModelGateway?)res.Result` | A hard cast throws on an unexpected payload type. | Use a type pattern (`res.Result is ModelGateway gateway`). |

## Corrected version

An illustrative rewrite that applies every fix above. It still depends on the original host's types (`ModelAi`, `ModelGateway`, `ModelGatewayValidatorStates`) and is not compiled by this repository.

```csharp
using System.Threading.Tasks;
using AutoGenerator.Conditions;
using LAHJAAPI.Models;
using LAHJAAPI.V1.Validators.Conditions;

namespace ApiCore.Validators;

public enum ModelValidatorStates
{
    HasCategory,
    HasLanguage,
    IsStandardModel,
    HasDialect,
    HasService,
}

public class ModelAIValidator : ValidatorContext<ModelAi, ModelValidatorStates>, ITValidator
{
    public ModelAIValidator(IConditionChecker checker) : base(checker) { }

    protected override void InitializeConditions() { }

    [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasCategory,
        "Model category does not match the required value.")]
    private Task<ConditionResult> CheckHasCategory(DataFilter<string, ModelAi> f)
        => f.Share is not null && f.Value is not null && f.Share.Category == f.Value
            ? ConditionResult.ToSuccessAsync(f.Share)
            : ConditionResult.ToFailureAsync(null, "Model category does not match the required value.");

    [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasLanguage,
        "Model language does not match the required value.")]
    private Task<ConditionResult> CheckHasLanguage(DataFilter<string, ModelAi> f)
        => f.Share is not null && f.Value is not null && f.Share.Language == f.Value
            ? ConditionResult.ToSuccessAsync(f.Share)
            : ConditionResult.ToFailureAsync(null, "Model language does not match the required value.");

    [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.IsStandardModel,
        "Model standard flag does not match the required value.")]
    private Task<ConditionResult> CheckIsStandard(DataFilter<bool?, ModelAi> f)
        => f.Share is not null && f.Value is bool expected && f.Share.IsStandard == expected
            ? ConditionResult.ToSuccessAsync(f.Share)
            : ConditionResult.ToFailureAsync(null, "Model standard flag does not match the required value.");

    [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasDialect,
        "Model dialect does not match the required value.")]
    private Task<ConditionResult> CheckHasDialect(DataFilter<string, ModelAi> f)
        => f.Share is not null && f.Value is not null && f.Share.Dialect == f.Value
            ? ConditionResult.ToSuccessAsync(f.Share)
            : ConditionResult.ToFailureAsync(null, "Model dialect does not match the required value.");

    [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasService,
        "Model service is missing.")]
    private async Task<ConditionResult> CheckHasModel(DataFilter<string, ModelAi> f)
    {
        if (f.Share is null)
            return ConditionResult.ToFailure(null, "Model AI is not found.");

        var res = await _checker.CheckAndResultAsync(
            ModelGatewayValidatorStates.HasModel, f.Share.ModelGatewayId);
        if (res.Success != true)
            return res;

        if (res.Result is not ModelGateway gateway)
            return ConditionResult.ToFailure(null, "Invalid model gateway result.");

        f.Share.ModelGateway = gateway;
        return ConditionResult.ToSuccess(f.Share);
    }
}
```

Callers now pass the expected value explicitly, for example `new DataFilter { Id = modelId, Value = "translation" }`. If clients send feature keys such as `"category"`, map them to states in the host before calling the checker.

## Condition mapping (original intent)

| State | Feature key | Input | Behavior |
| --- | --- | --- | --- |
| HasCategory | `category` | string | Compares `Category` with the requested value |
| HasLanguage | `language` | string | Compares `Language` with the requested value |
| IsStandardModel | `is_standard` | bool | Compares `IsStandard` with the requested value |
| HasDialect | `dialect` | string | Compares `Dialect` with the requested value |
| HasService | — | string | Runs `ModelGatewayValidatorStates.HasModel` on `ModelGatewayId`; on success assigns `ModelGateway` |

`HasService` ignores the incoming value. Its link to `HasModel` is specific to that application.

## Original example (do not copy)

Retained unchanged for reference. See the defects table above.

```csharp
using ApiCore.Validators.Conditions;
using AutoGenerator.Conditions;
using LAHJAAPI.Models;
using LAHJAAPI.V1.Validators.Conditions;
using LAHJAAPI.Validators;
using Microsoft.EntityFrameworkCore;
using System.Linq;
using System.Threading.Tasks;
using V1.DyModels.Dso.ResponseFilters;

namespace ApiCore.Validators
{
    public enum ModelValidatorStates
    {
        HasCategory,
        HasLanguage,
        IsStandardModel,
        HasDialect,
        HasService,
    }

    public class ModelFeatureValidatorKeys
    {
        public const string Category = "category";
        public const  string Language = "language";
        public const  string IsStandard = "is_standard";
        public const  string Dialect = "dialect";
    }

    public class ModelAIValidator : ValidatorContext<ModelAi, ModelValidatorStates>, ITValidator
    {
        public ModelAIValidator(IConditionChecker checker) : base(checker)
        {
        }

        protected override void InitializeConditions()
        {
            // All conditions now registered via attributes
            

        }

        [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasCategory, "Model category does not match the required value.", Value = ModelFeatureValidatorKeys.Category)]
        
        private Task<ConditionResult> CheckHasCategory(DataFilter<string, ModelAi> f)
        {
            return f.Share?.Category == f.Value
                ? ConditionResult.ToSuccessAsync(f.Share)
                : ConditionResult.ToFailureAsync("Category mismatch.");
        }

        [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasLanguage, "Model language does not match the required value.", Value = ModelFeatureValidatorKeys.Language)]
        private Task<ConditionResult> CheckHasLanguage(DataFilter<string, ModelAi> f)
        {
            return f.Share?.Language == f.Value
                ? ConditionResult.ToSuccessAsync(f.Share)
                : ConditionResult.ToFailureAsync("Language mismatch.");
        }

        [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.IsStandardModel, "Model is not marked as standard.", Value = ModelFeatureValidatorKeys.IsStandard)]
        private Task<ConditionResult> CheckIsStandard(DataFilter<bool, ModelAi> f)
        {
            return f.Share?.IsStandard == f.Value
                ? ConditionResult.ToSuccessAsync(f.Share)
                : ConditionResult.ToFailureAsync("Model is not marked as standard.");
        }

        [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasDialect, "Model dialect does not match the required value.", Value = ModelFeatureValidatorKeys.Dialect)]
        private Task<ConditionResult> CheckHasDialect(DataFilter<string, ModelAi> f)
        {
            return f.Share?.Dialect == f.Value
                ? ConditionResult.ToSuccessAsync(f.Share)
                : ConditionResult.ToFailureAsync("Dialect mismatch.");
        }

        [RegisterConditionValidator(typeof(ModelValidatorStates), ModelValidatorStates.HasService, "Model service is missing")]
        private async Task<ConditionResult> CheckHasModel(DataFilter<string, ModelAi> f)
        {
            if (f.Share != null)
            {
                var res = await _checker.CheckAndResultAsync(ModelGatewayValidatorStates.HasModel, f.Share.ModelGatewayId);

                if (res.Success==true)
                {
                    f.Share.ModelGateway = (ModelGateway?)res.Result;
                    return ConditionResult.ToSuccess(f.Share);
                }

                return res;
            }

            return ConditionResult.ToFailure(null,"Model AI is not found");
        }

    }
}
```

## Test checklist for an adaptation

- Equal and unequal category, language and dialect, plus null input and null `Share`.
- `IsStandardModel` with `true`, `false` and a missing value. Matching `false` is a success.
- Nested lookup: success, propagated failure, null `Share`, null result and unexpected result type.
- Case sensitivity of comparisons, and whether assigning the navigation property is intended. Avoid circular condition dependencies.
- Registration, discovery of private handlers, dispatch and DI with the resolved package version.

## Agent usage

> Use autogenerator-api-skills to create an attribute-registered Condition Validator for my existing entity. Define the state enum, inherit ValidatorContext, use typed DataFilter handlers, and return ConditionResult with the message in Message. For a cross-entity condition, inspect the target validator and reuse IConditionChecker. Follow the host's actual package API, preserve contracts, and test success, mismatch, null and nested failures.
