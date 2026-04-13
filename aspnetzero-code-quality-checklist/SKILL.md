---
name: aspnet-zero-code-quality-checklist
description: >
  Pre-commit quality gate for ASP.NET Zero (ABP): runs three scans (code quality, coding
  practices, security) on staged files before the developer commits. Produces a scored
  report with Critical/Warning/Suggestion findings and actionable fixes. Use after git
  staging, before commit, or when the user asks for an ASP.NET Zero pre-commit review,
  staged-file review, or ABP architecture/security check.
---

# ASP.NET Zero Code Quality Checklist

**Primary workflow:** the developer **stages** changes (`git add …`), then invokes this skill **before** `git commit`. The agent runs **three independent scans** on **staged files** and outputs **one consolidated report** with a **quality score (0–100)**.

**This skill is blocking by default** — the workflow must **not** proceed to commit until the skill reports clean or the developer explicitly overrides (Step 7).

**Scans (same order every run)**

1. **Code Quality** — C#/TypeScript hygiene, performance, N+1, logging, async
2. **Coding Practices** — layered architecture, ABP/ASP.NET Zero patterns, multi-tenancy, Angular/MVC/Blazor conventions, API/DTO usage
3. **Security** — injection, authz, secrets, XSS/SSRF, supply-chain signals

---

## Skill definition (quick reference)

| Field | Value |
|-------|--------|
| **Name** | `aspnet-zero-code-quality-checklist` |
| **Purpose** | Pre-commit ASP.NET Zero / ABP review on staged changes |
| **Enforcement** | **Blocking** — do not commit until `CLEAN` or documented override (Step 7) |

### Inputs

| Input | Required | Notes |
|-------|----------|--------|
| Staged files | Default | From `git diff --staged` (Step 1); **fallback:** snippets/paths if not in git scope |
| `projectType` | Recommended | `angular` \| `mvc` \| `blazor` \| `host-api` \| `mixed` — infer from paths if omitted |
| `layer` | Recommended | Infer from path/namespace when possible |
| `tenantAware` | Optional | `true` when entities/services are tenant-scoped |
| `featureOrModule` | Optional | Narrows permission/DTO expectations |
| `rulesConfig` | Optional | YAML — [reference.md](reference.md#rule-configuration) |

### Outputs

1. **Score** — 0–100 (see rubric in Step 6).
2. **Three scan sections** — each Passed or violations with file, line, severity, rule, issue, fix.
3. **Security findings** — narrative format when needed (evidence, risk, remediation).
4. **References** — ABP/ASP.NET Zero docs or repo `AGENTS.md` / `.cursor/rules/aspnetzero.mdc`.

**Score rubric:** start at 100; −15 per 🔴 Critical, −7 per 🟠 Warning, −3 per 🔵 Suggestion; floor at 0. Adjust if the review is partial.

---

## When this skill runs

- **Default:** Developer has **staged** work and wants a **pre-commit** check (before `git commit`).
- **Agents:** After implementation, stage files (or instruct user to stage), then run Steps 1–7.
- **Manual phrases:** “ASP.NET Zero pre-commit”, “check staged files”, “quality check before commit”, “review my staged changes”.
- **Also:** Snippet-only or path-only review when there is no git scope (use **Fallback** in Step 1).

---

## Step 1: Get staged files

Run in the repo root (PowerShell):

```powershell
git diff --staged --name-only
```

**If nothing is staged**, fall back to unstaged tracked changes (same as a last-chance view of what might be staged next):

```powershell
git diff --name-only
```

If **no files are changed at all** (staged or unstaged), report **No files to check** and return `CLEAN`.

**Filter** into review groups — apply **Exclusions** (below and end of skill) to every path:

- **C#:** `*.cs`
- **TypeScript/HTML:** `*.ts`, `*.html`

**Fallback (no git / ad-hoc only):** If the user pasted snippets or paths without git, use that content as the scope and skip the `git` commands; still apply the same three scans and report template.

**Changed hunks:** For each in-scope file from git, use `git diff --staged -- <file>` (or `git diff -- <file>` when using the unstaged fallback) so analysis focuses on **what will be committed**.

---

## Step 2: Read all rule sources

Load checks from these sources (use what exists; missing optional files are skipped):

1. **`rulesConfig`** — YAML toggles: [reference.md](reference.md#rule-configuration)
2. **Rule registry** — stable `ruleId`s: [reference.md](reference.md#rule-registry)
3. **Project overrides** (if present): `.cursor/rules/aspnetzero.mdc`, `AGENTS.md`

For git-based scope, use **`git diff --staged -- <file>`** per staged file first; use unstaged diff only when Step 1 used the fallback. Focus on **hunks that will be committed**.

---

## Step 3: Code Quality scan

Check every in-scope **C#** and **TypeScript** file. Skip categories disabled in Step 2 or irrelevant to `projectType` (e.g. no Angular file checks when scope is backend-only).

**C# — general**

- [ ] Awaitable methods are awaited (no fire-and-forget)
- [ ] No commented-out code blocks
- [ ] No redundant boolean literals (`== true`, `== false`)
- [ ] Cognitive complexity reasonable; no nested ternary abuse
- [ ] No `throw new Exception(...)` — use `UserFriendlyException` or project-standard typed exceptions
- [ ] No public fields — use properties

**C# — performance**

- [ ] No `.Count()` when `.Count` / `.Length` exists; avoid wasteful LINQ
- [ ] `nameof()` for symbol names where appropriate

**C# — N+1 / database (typically 🟠 or 🔴)**

- [ ] No `_repository.Get*`, `ToListAsync()`, `FirstOrDefaultAsync()`, `AnyAsync()`, `CountAsync()`, `SaveChangesAsync()` inside `foreach` / `for` / `while`
- [ ] No per-item query patterns (e.g. `.Select(id => repo.Get(id))`)
- [ ] Fix: batch load, then `Dictionary` lookup inside the loop

**C# — logging** (align with team rules if stricter)

- [ ] No string interpolation inside log calls if the project forbids it
- [ ] Exceptions passed to logger appropriately; no log-and-rethrow without policy

**TypeScript — quality**

- [ ] Constructor-injected fields `readonly` where applicable
- [ ] No unused imports; `const`/`let`, not `var`
- [ ] Prefer `??` / `?.` per modern TS style
- [ ] No unnecessary non-null assertions; avoid `any` without justification

---

## Step 4: Coding Practices scan (ASP.NET Zero / ABP)

**Architecture — all tiers**

- [ ] Layer separation: Domain / Application.Shared / Application / EntityFrameworkCore / Web per solution layout; **no business logic in controllers**; **no `DbContext` outside EF project**
- [ ] API uses **DTOs** — never expose EF entities over HTTP
- [ ] **Dependency injection** for services and repositories — no `new` for long-lived services
- [ ] App services inherit project base (e.g. `*AppServiceBase`)

**ABP / ASP.NET Zero**

- [ ] `[AbpAuthorize]` on public application service methods per project policy
- [ ] `IRepository<T>` in application layer; UoW as provided by ABP
- [ ] **`[HttpPost]`** on `Get*` **list** methods that take a **custom input DTO** (NSwag typed body); do not blanket-apply to `GetForEdit` / simple `EntityDto` gets — follow template docs
- [ ] **Multi-tenancy:** `IMustHaveTenant` / `IMayHaveTenant` as appropriate; `TenantId` from `AbpSession` on create/update when required; no cross-tenant leaks
- [ ] Confirm whether **app service → app service** injection is forbidden in this repo before approving

**API**

- [ ] REST/dynamic API conventions; correct status codes; validation errors consistent (e.g. 400 with details)

**Angular** (when TypeScript/HTML in scope)

- [ ] Prefer **NSwag-generated service proxies** — no duplicate hand-written API clients unless project allows
- [ ] Avoid heavy business logic in components; services/facades per project architecture
- [ ] RxJS: avoid nested subscriptions where operators suffice; teardown for long-lived streams
- [ ] Templates: localize user-facing strings; avoid heavy logic in templates; `OnPush` / `trackBy` if required by project standards

**MVC / Blazor** (when in scope)

- [ ] MVC: thin controllers, same DTO/auth rules as API
- [ ] Blazor: sensitive checks on server; don’t rely only on client-side guards for authorization

---

## Step 5: Security scan

Evaluate the **staged diff** (or whole file when no git). Base findings on **concrete evidence**. Separate confirmed issues from hypotheses.

- [ ] Injection (SQL, command, template, path traversal)
- [ ] Authn/authz bypasses; missing or wrong `AbpAuthorize` / permission boundaries
- [ ] Secrets, tokens, insecure logging
- [ ] Unsafe deserialization, SSRF, XSS, CSRF
- [ ] Dependency/supply-chain risk from new packages or patterns

---

## Step 6: Build the consolidated report

Include **quality score** in the header, then **three sections** matching the scans. Every violation needs: **file**, **line** (if known), **severity** (🔴 / 🟠 / 🔵 or CRITICAL/WARNING/SUGGESTION), **rule**, **issue**, **fix**.

Use this structure:

```markdown
## ASP.NET Zero — Code Quality Review

**Score:** XX/100
**Scope:** Staged files — [N] file(s) | [projectType / layer / feature / tenant-aware as applicable]

---

### Code Quality

#### Code Quality: Passed
No violations in scope.

— OR —

#### Code Quality: X violation(s)

| File | Line | Severity | Rule | Issue | Fix |
|------|------|----------|------|-------|-----|
| path/File.cs | 42 | Warning | N+1 | `GetAsync` in foreach | Batch load + dictionary |

---

### Coding Practices

#### Coding Practices: Passed
No architecture or ABP convention violations in scope.

— OR —

#### Coding Practices: X violation(s)

| File | Line | Severity | Rule | Issue | Fix |
|------|------|----------|------|-------|-----|

---

### Security

#### Security: No high-confidence issues

— OR —

#### Security: X finding(s)

**Finding 1 — [Severity]: [Title]**
- **Location**: path/file.cs line N
- **Evidence**: …
- **Risk**: …
- **Remediation**: …
```

---

## Step 7: Decision gate

### If all three scans are clean

```text
## ASP.NET Zero Code Quality Review: PASSED
All scans passed. No violations found in X staged file(s). Score: 100/100 (or adjusted if partial file review).
```

Return `CLEAN`. The developer may **proceed with commit**.

### If any violations are found

```text
## ASP.NET Zero Code Quality Review: BLOCKED
X total violation(s) across Y staged file(s). Score: Z/100. Do not commit until resolved or explicitly overridden.
```

Present the full consolidated report from Step 6, then ask via **AskQuestion** (or equivalent):

| Option | Action |
|--------|--------|
| **Fix violations now** | Apply fixes, re-stage if needed, **re-run from Step 1** |
| **Override and commit anyway** | Append `[aspnet-zero-quality-skip: N violations]` to the **commit message body**, then proceed with commit |
| **Cancel** | Do not commit — stop the workflow |

**Fix now:** loop until clean or user cancels.

**Override:** only when the user explicitly chooses it; the tag documents skipped findings for reviewers.

**Cancel:** do not run `git commit` as part of this flow.

---

## Exclusions

Always skip:

- `**/Migrations/**`
- `**/nswag/**`
- `**/obj/**`
- `**/bin/**`
- `**/node_modules/**`
- `**/*.spec.ts` (unless the user explicitly includes tests)
- `**/*.min.js`, `**/*.min.css`

---

## Integration notes

- **Pre-commit (primary):** Developer stages → runs this skill → **commit only if PASSED or overridden** (Step 7).
- **Agents:** After implementing a ticket, ensure changes are staged (or prompt the user), run Steps 1–7, auto-fix when possible, re-run from Step 1 until `CLEAN` or user overrides.
- **CI:** Optional duplicate of the same three scans on a PR branch; fail the job if violations match team policy.
- **Ad-hoc:** Snippet/path-only review uses the Fallback in Step 1; Step 7 override wording is optional when not committing.

---

## Extensibility

- Add rules in [reference.md](reference.md#rule-registry); toggle via `rulesConfig`.
- Future areas (microservices, events): use namespaced `ruleId`s.

---

## Examples (expected signal)

**Application service** (`layer: Application`, `tenantAware: true`)

| Severity | Example |
|----------|---------|
| 🟠 | `GetProducts(GetProductsInput)` without `[HttpPost]` — NSwag/proxy typing issue for custom list input |
| 🔴 | Public create/update without `[AbpAuthorize]` |
| 🟠 | N+1 in a loop |
| 🟠 | `TenantId` not set after DTO → entity on create |

**Angular** (`projectType: angular`)

| Severity | Example |
|----------|---------|
| 🟠 | Raw `HttpClient` instead of generated proxy |
| 🟠 | Heavy logic in template |
| 🔵 | Long-lived subscription without teardown |

---

## Additional resources

- Rule IDs, YAML config, severity mapping: [reference.md](reference.md)
