# authz Architecture (`0.1.4`)

> Pure-Lin (`0` `unsafe`, `0` FFI) unified authorization engine combining RBAC, Multi-Tenant Domain isolation, ABAC (`lin-community/expr` bounded bytecode VM), and ReBAC relation graphs with atomic hot-reload snapshots and audit traces. Requires `Lin >= 0.22.0`.

## 1. Acyclic DAG Layering & Dependencies

`authz` compiles cleanly across `native`, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi` with a single pure-Lin dependency (`lin-community/expr >=0.1.2`):

```text
Layer 3 (Facade/Reload) : src/enforcer.lin, src/store.lin, src/loader.lin
Layer 2 (Eval Engines)  : src/eval.lin, src/compiled.lin, src/abac.lin, src/rebac.lin, src/matcher.lin
Layer 1 (Model/Errors)  : src/model.lin, src/errors.lin
```

### Direct Registry Dependency (`lin.toml`)
- `lin-community/expr` (`>=0.1.2`, locked `0.1.5`): pre-compiled bounded bytecode expression VM (`expr.Program`, `expr.ExprLimits`, `expr.ExprValue`) for ABAC predicates.

## 2. Core Authorization Models & Snapshot Contract

1. **Immutable Compiled Snapshot + Atomic Hot-Reload (`src/enforcer.lin`, `src/compiled.lin`, `src/store.lin`)**:
   - `PolicyStore` DIP trait (`MemoryPolicyStore` included) supplies model/policy sources; `PolicyBuilder` or Casbin-compatible `ParseModelConf` / `ParsePoliciesCsv` (`p`, `g`, `g2`, `r`, `ri`, `rh`) builds a candidate snapshot.
   - `Enforcer.ReloadFromStore` validates all CSV rows and pre-compiles every ABAC `expr.Program` **before** atomically swapping the active snapshot under `sync.RwLock`. Invalid updates fail closed and leave the live snapshot untouched.
2. **RBAC & Multi-Tenant Domain Isolation (`src/eval.lin`, `src/matcher.lin`)**:
   - Transitive role inheritance (`g, user, role, domain`) and resource grouping (`g2, resource, group, domain`) scoped strictly to tenant `domain` with cycle detection and `MAX_ROLE_DEPTH = 16`.
3. **ABAC Safe Bytecode Evaluation (`src/abac.lin`)**:
   - Evaluates pre-compiled `expr.Program` conditions against request `attrs: Map[String, expr.ExprValue]` under hard CPU/memory/depth budgets (`expr.ExprLimits`). Non-boolean outputs or VM runtime errors fail closed.
4. **ReBAC Zanzibar-Style Relation Graph (`src/rebac.lin`)**:
   - Resolves relation tuples (`r, subject, relation, object, domain`), relation implications (`owner -> editor -> viewer`), userset indirection (`group:eng#member`), and parent inheritance (`doc -> parent -> folder`).
   - Hard-guarded by `MAX_REBAC_DEPTH = 16`, `MAX_REBAC_VISITS = 512`, and visited-set cycle detection (`CycleDetected`).
5. **Policy Combiners & Audit Trace (`src/eval.lin`)**:
   - Supports `DenyOverride` (fail-closed default), `AllowOverride`, and `Priority` (lowest numeric priority wins; `Deny` breaks ties).
   - Every `Enforce(AuthRequest)` returns a structured `AuthDecision` (`allowed`, `matchedRuleId`, `effect`, `reason`, `snapshotVersion`, `trace`).

## 3. Failure Degradation & Security Boundaries

- **Fail-Closed Defaults**: Default combine strategy is `DenyOverride`; unmatched requests, ABAC evaluation errors, non-boolean predicates, and cycle/depth limit violations never grant access.
- **Hard Resource Budgets**: `MAX_REBAC_DEPTH = 16`, `MAX_ROLE_DEPTH = 16`, `MAX_REBAC_VISITS = 512`, and `MAX_POLICY_RULES = 100000` prevent graph-explosion and memory-exhaustion DoS.
- **Zero-Downtime Bad-Policy Isolation**: Failed `ReloadFromStore` calls never partially mutate in-flight authorization state.

## 4. Explicit Non-Goals

- **No built-in persistent SQL/Redis adapter in core**: storage backends plug in cleanly via the `PolicyStore` DIP trait (`MemoryPolicyStore` ships in core).
- **No distributed Zanzibar consensus/caching server**: `authz` is an embedded pure-Lin authorization engine designed to run inside services, gateways, or WASM policies.
- **No authentication / JWT parsing**: combine `authz` with `jwt`, `oauth2`, or `webauthn` for identity verification.
