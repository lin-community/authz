# authz Roadmap (`0.1.4`)

## 1. Current Baseline (`v0.1.4` · `Lin >= 0.22.0`)

- Pure-Lin (`0` `unsafe`, `0` FFI) unified RBAC + Multi-Tenant + ABAC (`expr`) + ReBAC engine, checked with `0` warnings across `native`, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi`.
- Verified `Lin 0.22.0` (`aarch64-macos`, `--opt speed --time 100ms --samples 3`) benchmarks:
  - `BenchPolicyRebacMultiHop`: `544.4 ns` (`14 B / 1 alloc`, `-39.6%` vs `0.1.3`)
  - `BenchPolicyRbacEnforce`: `723.9 ns` (`13 B / 1 alloc`, `-42.9%` vs `0.1.3`)
  - `BenchPolicyAbacCompiledExprEnforce`: `2.0 us` (`785 B / 5 allocs`, `-33.6%` vs `0.1.3`)

## 2. Staged Evolution

| Stage | Focus | Key Deliverables | Upstream Prerequisites |
| :--- | :--- | :--- | :--- |
| **Stage 1 (Current `0.1.x`)** | Unified Core & Hot-Path Speed | RBAC/Domain/ABAC/ReBAC unification, Casbin `.conf`/`.csv` loaders, `PolicyStore` atomic `RwLock` hot-reload, structured `AuthDecision` traces, sub-microsecond RBAC/ReBAC enforcement. | `lin-community/expr >= 0.1.2` |
| **Stage 2 (`0.2.x`)** | Batch Enforcement & Store Adapters | Batch `EnforceMany` / reverse object listing (`ListObjects` with hard visit budgets), incremental ReBAC tuple indexing, and optional external DB/kv `PolicyStore` reference adapters. | `expr` zero-alloc attribute views, `db`/`kv` adapters |
| **Stage 3 (`1.0-rc`)** | Pre-1.0 Contract Freeze | Freeze `Enforcer`, `PolicyStore`, `PolicyBuilder`, `AuthRequest`, and `AuthDecision` (`semver-check 0 breaking`), publish high-concurrency hot-reload + enforcement soak evidence. | `Lin 1.0`, `expr 1.0-rc` |

## 3. Honest Grade Exit Criteria (C -> B -> A -> S)

- **Grade C**: Compiles `0` warnings across native & `wasm32-wasi`; passes RBAC/ABAC/ReBAC unit tests.
- **Grade B**: Cycle/depth guards (`MAX_REBAC_DEPTH = 16`, `MAX_ROLE_DEPTH = 16`, `MAX_REBAC_VISITS = 512`), atomic fail-closed hot-reload tests, `0` `unsafe`/FFI.
- **Grade A**: All non-test `.lin <= 600L`, `0 Channel[Bool](1)`, `fmt`/`check`/`test` (def + `--opt speed` + `--race`) + cross-target checks + `semver-check 0 breaking` + `publish --dry-run` PASS, real `Lin 0.22.0` benchmarks, and complete Tier 2 docs (`README*.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `llms.txt`).
- **Grade S**: Sustained concurrent read/reload stress & adversarial policy-bomb soak (`>= 60s` local + 24h `x86_64-linux` soak) verifying zero torn snapshots, zero privilege escalations, and bounded memory.
