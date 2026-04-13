# ASP.NET Zero Code Quality Checklist — Reference

Progressive detail for [SKILL.md](SKILL.md). Keep [SKILL.md](SKILL.md) as the entry point. Primary flow: **staged files → three scans → report → commit gate**.

---

## Rule configuration

Optional YAML consumed via the `rulesConfig` input (inline or file path). If omitted, all applicable categories default to **enabled**.

```yaml
version: 1
defaults:
  enabled: true
categories:
  architecture: { enabled: true }
  multitenancy: { enabled: true }
  authorization_security: { enabled: true }
  csharp_standards: { enabled: true }
  angular: { enabled: true }
  performance: { enabled: true }
  abp_patterns: { enabled: true }
  api_design: { enabled: true }
rules:
  # Per-rule override (examples)
  ARCH-001: { enabled: true }
  MT-002: { enabled: false }
```

**Scope hints:** When `projectType` is `mvc`, set `angular.enabled: false`. When reviewing only `Domain` layer files, disable `angular`, `api_design`, and parts of `authorization_security` that apply only to app services.

---

## Severity mapping

| Level | When to use |
|-------|-------------|
| 🔴 **Critical** | Authz bypass risk, tenant data leak, injection, secrets in logs, confirmed security flaw |
| 🟠 **Warning** | Layer violation, N+1, missing `AbpAuthorize`, wrong HttpPost on Get list DTO, entity exposed on API |
| 🔵 **Suggestion** | Naming, readability, minor RxJS/style, optional logging improvements |

Map to numeric penalties in [SKILL.md](SKILL.md) scoring if needed.

---

## Rule registry

Stable `ruleId`s for toggles and CI. Add new rows for project-specific rules; keep IDs immutable once published.

| ruleId | Category | Default | Summary |
|--------|----------|---------|---------|
| ARCH-001 | architecture | on | No business logic in Web controllers |
| ARCH-002 | architecture | on | Application services use DTOs; no entity return to clients |
| ARCH-003 | architecture | on | No `DbContext` in Application/Core/Web outside EF project |
| ARCH-004 | architecture | on | DTOs live in Application.Shared (or project convention) |
| MT-001 | multitenancy | on | Tenant entities implement correct tenant interface |
| MT-002 | multitenancy | on | `TenantId` set from session on create/update where required |
| MT-003 | multitenancy | on | Queries cannot leak other tenants’ data |
| AUTH-001 | authorization_security | on | Sensitive app service methods have `AbpAuthorize` (or equivalent) |
| AUTH-002 | authorization_security | on | Permissions align with feature/module |
| AUTH-003 | authorization_security | on | DTOs validated; no mass assignment of protected fields |
| CS-001 | csharp_standards | on | Async/await used consistently for I/O |
| CS-002 | csharp_standards | on | No empty catch; logging follows project rules |
| PERF-001 | performance | on | No DB/repo calls inside loops (N+1) |
| PERF-002 | performance | on | Paged queries for large lists |
| ABP-001 | abp_patterns | on | Repositories via `IRepository<T>` in application layer |
| ABP-002 | abp_patterns | on | `[HttpPost]` on `Get*` **list** methods with **custom input DTO** (NSwag/proxy) |
| ABP-003 | abp_patterns | on | No app-service-injects-app-service if repo forbids |
| API-001 | api_design | on | Appropriate HTTP verbs and status codes |
| API-002 | api_design | on | Validation errors return consistent 400 payloads |
| NG-001 | angular | on | Prefer generated service proxies over ad-hoc HTTP |
| NG-002 | angular | on | Avoid heavy logic in templates; localize user strings |
| NG-003 | angular | on | RxJS: prefer composition; cleanup long-lived subscriptions |

---

## JSON export (optional machine-readable summary)

For tooling, the agent may emit:

```json
{
  "skill": "aspnet-zero-code-quality-checklist",
  "version": 1,
  "score": 72,
  "inputs": {
    "projectType": "angular",
    "layer": "Application",
    "tenantAware": true,
    "featureOrModule": "Products"
  },
  "issues": [
    {
      "ruleId": "AUTH-001",
      "severity": "critical",
      "file": "ProductsAppService.cs",
      "line": 54,
      "message": "Public method without AbpAuthorize",
      "fix": "Add [AbpAuthorize(AppPermissions....)] matching operation",
      "reference": "ABP Authorization"
    }
  ]
}
```

---

## Execution flow (diagram)

Aligned with [SKILL.md](SKILL.md) Steps 1–7: **staged files** → rules → three scans → report → gate.

```mermaid
flowchart TD
  S1[Step 1: Get staged files] --> S2[Step 2: Rule sources]
  S2 --> S3[Step 3: Code Quality scan]
  S2 --> S4[Step 4: Coding Practices scan]
  S2 --> S5[Step 5: Security scan]
  S3 --> R[Step 6: Consolidated report + score]
  S4 --> R
  S5 --> R
  R --> G[Step 7: Decision gate]
```

---

## Best-practice references (generic)

Point reviewers to official sources as appropriate:

- ASP.NET Boilerplate: [https://aspnetboilerplate.com/Pages/Documents](https://aspnetboilerplate.com/Pages/Documents)
- ASP.NET Zero documentation (paid template): project’s own Zero version docs
- EF Core performance: Microsoft docs on async queries and splitting queries

Repo-specific `AGENTS.md` / `.cursor/rules/aspnetzero.mdc` take precedence when present.
