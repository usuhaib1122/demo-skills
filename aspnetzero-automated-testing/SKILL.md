---
name: aspnetzero-automated-testing
description: "Drives test creation from git-staged changes and runs verification automatically. Inspects staged diffs, adds or extends xUnit tests in the correct Governance.Tests (or GraphQL.Tests) layout, then executes dotnet build and dotnet test without deferring to the user. Use when finishing a feature, before commit, or when the user asks for tests for staged work, automated test runs, unit tests, integration tests, AppTestBase, Shouldly, or 'run the tests' after backend changes."
---

# ASP.NET Zero automated testing (staged-workflow)

This skill is the **end-to-end loop**: derive what to test from **currently staged** changes, write tests in the right project, then **automatically** build and run them.

For **assertion templates, CRUD examples, and `[MultiTenantFact]` usage**, follow the repo’s **`xunit-testing-patterns`** skill. This file defines **discovery from git**, **where files go**, **what to cover**, and **mandatory commands**.

## When this skill applies

- User has (or should have) **staged** the implementation they want covered.
- Goal: **unit/integration coverage** of that work plus **automated verification** (CLI), not manual-only instructions.

## 1. Inspect staged work first (mandatory)

Before writing tests, determine scope from the index:

1. List staged paths: `git diff --cached --name-only` (and `git diff --cached` for content when needed).
2. Map paths to layers:
   - `aspnet-core/src/**/Application/**/*.cs` → app services, domain orchestration → **Governance.Tests** (primary).
   - `**/GraphQL**` or `*GraphQL*` test targets → **Governance.GraphQL.Tests** when GraphQL code is staged.
   - `angular/**`, `react/**` → backend tests may still be required if proxies or contracts changed; pure UI-only changes may rely on existing `npm test` / e2e only if the user expects frontend verification (see §6).

If **nothing is staged**, either ask the user to stage relevant files or infer from **unstaged** changes only when they explicitly say the work is ready to test—but **prefer staged** as the source of truth for “what ships with this commit.”

## 2. Map staged types → test files

| Staged artifact | Test home |
|-----------------|-----------|
| `*AppService.cs`, domain service, helper used from Application | `aspnet-core/test/<ShortName>.Tests/<Area>/{ClassName}_Tests.cs` |
| GraphQL-specific code | `aspnet-core/test/<ShortName>.GraphQL.Tests/` |

Infer `<ShortName>` from the solution (this repo: **Governance**).

Conventions:

- **Namespace**: `<ShortName>.Tests.<Area>` matching siblings in that folder.
- **Class**: `{ClassUnderTest}_Tests`.
- **Methods**: `Should_{ExpectedBehavior}`; async tests return `Task`.
- **Base**: inherit **`AppTestBase`** (same pattern as existing tests in that area).

**Search** for an existing `*_Tests.cs` for the same type; **extend** it when present instead of duplicating setup.

## 3. What to cover (from the diff)

For each staged public behavior change:

- Happy path(s) for new or altered API surface.
- Meaningful failures: `UserFriendlyException`, validation, authorization when visible in the change.
- Persistence side effects with **`UsingDbContext` / `UsingDbContextAsync`** when creates/updates/deletes matter.
- **`[Fact]`** vs **`[MultiTenantFact]`** / **`[MultiTenantTheory]`** — match neighboring tests for the same module (`xunit-testing-patterns`).

Keep **one behavior per test**; Arrange–Act–Assert.

## 4. Automation: always build and run tests

After adding or editing tests, **run the commands yourself** (do not only suggest them):

```bash
dotnet build aspnet-core/test/<ShortName>.Tests/<ShortName>.Tests.csproj
dotnet test aspnet-core/test/<ShortName>.Tests/<ShortName>.Tests.csproj --no-build
```

Narrow when only one test class changed:

```bash
dotnet test aspnet-core/test/<ShortName>.Tests/<ShortName>.Tests.csproj --no-build --filter "FullyQualifiedName~YourClass_Tests"
```

If GraphQL tests were added or touched:

```bash
dotnet build aspnet-core/test/<ShortName>.GraphQL.Tests/<ShortName>.GraphQL.Tests.csproj
dotnet test aspnet-core/test/<ShortName>.GraphQL.Tests/<ShortName>.GraphQL.Tests.csproj --no-build
```

**Success criteria:** build succeeds; executed tests pass; failures are fixed or explained. **Report** a short summary: projects, filter (if any), pass/fail counts.

## 5. CI parity

- Prefer the same test project paths the solution uses in CI.
- Do not use `--no-build` on `dotnet test` without a successful **`dotnet build`** immediately before in the same session (unless the user just built).

## 6. Frontend-only staged changes

If staged files are only under `angular/` or `react/` and no backend contract tests are required:

- Optionally run the project’s frontend test script when appropriate (e.g. Angular `npm test` from `angular/`). These can be slow; **scope** to the user’s request.
- **NSwag-generated** `service-proxies.ts` changes alone usually do **not** need new C# tests—focus on any **backend** staged alongside.

## 7. What not to do

- Do not place tests under `src/`; use `aspnet-core/test/...`.
- Do not replace **Governance.Tests** integration style with ad-hoc `WebApplicationFactory` unless the repo already does for that case.
- Do not paste large blocks from `xunit-testing-patterns` into this skill—**reference** that skill for templates.

## Checklist before completion

- [ ] Staged (or agreed) scope reviewed; test files align with changed types.
- [ ] `AppTestBase`, login, and assertions match area conventions.
- [ ] `dotnet build` + `dotnet test` executed; results summarized.
- [ ] GraphQL project used only when GraphQL code/tests are in scope.
