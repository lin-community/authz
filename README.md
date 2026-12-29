# authz

English | [简体中文](README.zh-CN.md)

Pure-Lin unified authorization engine (`v0.1.2`, `Lin >= 0.22.0`) combining **RBAC**, **Multi-Tenant Domain isolation**, **ABAC** (powered by `lin-community/expr` bounded bytecode VM), and **ReBAC** relation graphs with cycle and depth protection (`MAX_REBAC_DEPTH = 16`).

## Features

- **Unified Access Control Models**:
  - **RBAC**: Transitive role inheritance (`g, user, role, domain`) and resource groups (`g2, resource, group, domain`) with strict tenant boundary enforcement and cycle detection (`MAX_ROLE_DEPTH = 16`).
  - **Multi-Tenant Domains**: Explicit tenant scoping on policies, role bindings, and ReBAC tuples to prevent cross-tenant privilege escalation.
  - **ABAC**: Pre-compiled `expr.Program` conditions evaluated inside hard CPU/memory/depth limits (`expr.ExprLimits`), failing closed on non-boolean results or runtime errors.
  - **ReBAC**: Zanzibar-style relation tuples (`r, subject, relation, object, domain`), relation implications (`owner -> editor -> viewer`), userset indirection (`group:eng#member`), and parent inheritance (`doc -> parent -> folder`) guarded by `MAX_REBAC_DEPTH = 16`, `MAX_REBAC_VISITS = 512`, and visited-set cycle detection (`CycleDetected`).
- **Casbin-Compatible Loaders & Fluent Builder**:
  - Load `.conf` model definitions and `.csv` policy tables (`p`, `g`, `g2`, `r`, `ri`, `rh`) via `ParseModelConf` / `ParsePoliciesCsv`, or compose policies programmatically via `PolicyBuilder`.
- **Policy Combiners & Decision Audit Trace**:
  - `DenyOverride` (fail-closed default), `AllowOverride`, and `Priority` (lowest numeric priority wins; `Deny` breaks ties).
  - Every `Enforce` returns a structured `AuthDecision` containing `allowed`, `matchedRuleId`, `effect`, `reason`, `snapshotVersion`, and step-by-step `trace`.
- **Atomic Hot-Reload & DIP Storage**:
  - `PolicyStore` trait (`MemoryPolicyStore` included) and `Enforcer.ReloadFromStore` validate and compile the full candidate snapshot before atomically swapping it under `sync.RwLock`. Invalid CSV or expressions leave the live snapshot intact.

## Installation

Add `authz` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
authz = { pkg = "lin-community/authz", version = ">=0.1.0" }
```

## Quick Start

```lin
import expr
import authz

let enforcer = try authz.PolicyBuilder.New()
	.WithCombineStrategy(.DenyOverride)
	.AddRoleInDomain("alice", "editor", "acme")
	.Allow("r1", "editor", "acme", "/docs/*", "read|write", "attrs.clearance >= 2")
	.Deny("r2", "editor", "acme", "/docs/secret", "*", "")
	.BuildEnforcer()

var attrs: Map[String, expr.ExprValue] = [:]
attrs.Set("clearance", .Int(3))
let decision = try enforcer.Enforce(authz.AuthRequest{
	subject: "alice"
	domain: "acme"
	object: "/docs/design"
	action: "write"
	attrs: attrs
})
// decision.allowed == true
```

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `--opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup |
| --- | --- | --- | --- |
| `BenchPolicyRbacEnforce` | `5.2 us` (`2.5 KB / 41 allocs`) | `920.3 ns` (`15 B / 1 alloc`) | **5.65x** |
| `BenchPolicyAbacCompiledExprEnforce` | `9.4 us` (`5.4 KB / 53 allocs`) | `2.0 us` (`782 B / 5 allocs`) | **4.70x** |
| `BenchPolicyRebacMultiHop` | `3.7 us` (`1.1 KB / 33 allocs`) | `653.5 ns` (`16 B / 1 alloc`) | **5.66x** |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux --include-tests`, `x86_64-windows --include-tests`, and `wasm32-wasi`.
- Dependency: `lin-community/expr` (`>=0.1.2`, locked to `0.1.4`).
- Resource limits include `MAX_REBAC_DEPTH = 16`, `MAX_ROLE_DEPTH = 16`, `MAX_REBAC_VISITS = 512`, and `MAX_POLICY_RULES = 100000`. Persistent backing stores can be plugged in via the `PolicyStore` trait (`MemoryPolicyStore` is included out of the box).

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
