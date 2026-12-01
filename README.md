# AutoGenerator API Skills

[![skills.sh](https://skills.sh/b/asgmodel/autogenerator-api-skills)](https://skills.sh/asgmodel/autogenerator-api-skills)
[![Verify skills](https://github.com/asgmodel/autogenerator-api-skills/actions/workflows/verify-skills.yml/badge.svg)](https://github.com/asgmodel/autogenerator-api-skills/actions/workflows/verify-skills.yml)

An agent skill that teaches AI coding agents to build and maintain ASP.NET Core backends with [WasmAI.AutoGenerator.API](https://github.com/asgmodel/WasmAI.AutoGenerator.API) and [WasmAI.ConditionChecker](https://github.com/asgmodel/WasmAI.ConditionChecker).

The skill guides the agent; it does not install the .NET package or generate code by itself. The generator does the mechanical scaffolding, and the agent writes the business rules, integrates the layers and verifies the result.

## What it covers

| Area | Coverage |
| --- | --- |
| Host and models | .NET 8, EF Core, `ITModel`, `DbContext` and assembly discovery — [generation guide](skills/autogenerator-api-skills/references/generation.md) |
| Generation | Standard CRUD and the BPR Builder, Share and DSO modes — [generation guide](skills/autogenerator-api-skills/references/generation.md#5-recommend-one-bpr-mode-and-hand-off-the-command) |
| ConditionChecker runtime | Source-reviewed contracts, binding, lookup and failure behavior — [contract](skills/autogenerator-api-skills/references/condition-checker.md) |
| Validator generation | Template, Product / Category examples and a test matrix — [validator guide](skills/autogenerator-api-skills/references/validator-generation.md) |
| Condition Validators | Attribute registration, typed filters, nested checks and a corrected legacy example — [ModelAI example](skills/autogenerator-api-skills/references/condition-validators.md) |
| Integration and DI | Lifetimes, injector, procedures and scope safety — [integration guide](skills/autogenerator-api-skills/references/ai-generation.md) |
| Source landmarks | Where to look in the upstream repository — [landmarks](skills/autogenerator-api-skills/references/repository.md) |
| Architecture | Dependency and verification ontology — [architecture.jsonld](skills/autogenerator-api-skills/references/architecture.jsonld) |
| Quality | Safe regeneration, build, tests and troubleshooting — [scenarios](skills/autogenerator-api-skills/references/examples.md) |

## Install

Run inside the consuming project, with a supported Node.js version and the [Skills CLI](https://www.skills.sh/docs/cli):

```bash
npx skills add asgmodel/autogenerator-api-skills --list
npx skills add asgmodel/autogenerator-api-skills --skill autogenerator-api-skills
```

For Codex:

```bash
npx skills add asgmodel/autogenerator-api-skills --skill autogenerator-api-skills -a codex
```

To check a local checkout of this repository, run `npx skills add . --list` from its root.

## Use

Open the target ASP.NET Core project in your coding agent and ask for the skill by name, for example:

> Use autogenerator-api-skills to inspect my Product entity, generate Builder CRUD in an isolated checkout, preserve custom code, and report the build and test results.

For a new or complete backend the agent follows the [core generation procedure](skills/autogenerator-api-skills/references/generation.md). For a targeted fix it reuses the stages that are already done.

```mermaid
flowchart TD
    A[Inspect target project] --> B[Select or create ITModel entities]
    B --> C[Install or reuse compatible library]
    C --> D[Configure DbContext and Program.cs]
    D --> E[Recommend one BPR mode and hand off command]
    E --> F[Generate and review files]
    F --> G[Complete condition validators]
    G --> H[Integrate BPR layers]
    H --> I[Build, test and report evidence]
```

The agent gives you the package link, the project directory and a ready-to-run generation command, and runs it itself only when you ask. For a simple new CRUD resource the default mode is **Builder**, not every mode at once.

## Ready-to-use requests (Arabic)

Copy a request into your coding agent and adapt the domain to your project. These five prompts mirror the `UsageExample` nodes in the [architecture ontology](skills/autogenerator-api-skills/references/architecture.jsonld).

### توليد مشروع كامل

> استخدم autogenerator-api-skills لإنشاء نظام إدارة المستشفيات من الصفر.

### تطوير مشروع موجود

> استخدم autogenerator-api-skills لفحص مشروعي الحالي وتجهيز الموديلات باستخدام ITModel وتوليد الطبقات الناقصة.

### توليد Validators فقط

> استخدم autogenerator-api-skills لتوليد Validators لجميع الموديلات المطلوبة وربط الشروط باستخدام IConditionChecker.

### إضافة موديل جديد

> استخدم autogenerator-api-skills لإضافة موديل Coupon وربطه بالطلبات وتوليد طبقات BPR والشروط اللازمة.

### فحص المعمارية وإصلاحها

> استخدم autogenerator-api-skills لتحليل المعمارية الحالية وإصلاح أخطاء DI والـ Validators والـ Repositories والتحقق من البناء.

## Generator commands

Run from the consuming startup project, ideally in an isolated checkout, after checking the installed version:

| Mode | Command |
| --- | --- |
| Standard | `dotnet run -- generate` |
| Builder (default) | `dotnet run -- generate /bpr c:build` |
| Share | `dotnet run -- generate /bpr c:share` |
| DSO | `dotnet run -- generate /bpr c:dso` |
| All | `dotnet run -- generate /bpr c:all` |

These are alternatives, not a sequence: pick one. In the reviewed source, `c:all` is parsed differently from the other modes, so check its real output before relying on it. Merge and auth flags, and their caveats, are in the [generation guide](skills/autogenerator-api-skills/references/generation.md#advanced-flags-and-compatibility). Package: [NuGet](https://www.nuget.org/packages/WasmAI.AutoGenerator.API).

## Repository layout

```text
skills/
  autogenerator-api-skills/
    SKILL.md                         # entry point the agent loads
    agents/openai.yaml               # Codex metadata
    assets/icon.svg
    assets/templates/ValidatorContext.cs.txt
    assets/examples/validators/      # example models and validators (compiled by the smoke test)
    references/
      generation.md                  # core procedure
      condition-checker.md           # runtime contract (source of truth)
      validator-generation.md
      condition-validators.md        # legacy ModelAI example, defects and fix
      ai-generation.md               # DI, lifetimes, procedures
      repository.md                  # upstream source landmarks
      examples.md                    # scenarios
      architecture.jsonld            # dependency ontology
scripts/                             # verification
tests/ValidatorSmoke/                # runtime smoke harness
```

No upstream source code is bundled; the references point at pinned upstream commits.

## Verification

```bash
python3 scripts/check_skill.py
bash scripts/test-validators.sh
```

- `check_skill.py` checks the skill frontmatter, every relative link, the ontology graph (no dangling edges or cycles), that README prompts match the ontology, and that example enums match their attribute bindings.
- `test-validators.sh` needs Git, .NET 8 and network access to GitHub and NuGet. It compiles the example validators with the real API wrapper code and an in-memory host, and runs them against both the pinned checker source (declares 1.0.0) and the published 1.0.1 package. It does not replace the target application's own EF integration tests.

Both run in GitHub Actions on every push and pull request.

## Maintenance

- Keep detailed generator and procedure examples in `references/`, and add only commands you have verified.
- Do not claim runtime compatibility without checking the resolved package and running the relevant tests.
- When you change a README prompt, change the matching `UsageExample` in the ontology too; the check script enforces this.
- The Skills.sh leaderboard is based on install telemetry, so publishing alone does not guarantee a listing. See the [Skills.sh FAQ](https://www.skills.sh/docs/faq).
