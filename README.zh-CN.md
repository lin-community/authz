# authz

[English](README.md) | 简体中文

纯 Lin 统一权限引擎（`v0.1.2`，`Lin >= 0.22.0`）：融合 **RBAC**、**多租户域隔离**、**ABAC**（基于 `lin-community/expr` 有界字节码虚拟机）与 **ReBAC** 关系图（内置环路检测与深度防线 `MAX_REBAC_DEPTH = 16`）。

## 核心特性

- **统一访问控制模型**：
  - **RBAC**：支持传递角色继承（`g, user, role, domain`）与资源组（`g2, resource, group, domain`），严格执行租户边界隔离与环路检测（`MAX_ROLE_DEPTH = 16`）。
  - **多租户域隔离**：策略、角色绑定与 ReBAC 关系元组均显式绑定租户域，防止跨租户提权。
  - **ABAC**：预编译 `expr.Program` 条件在硬性 CPU/内存/深度上限（`expr.ExprLimits`）内求值，非布尔结果或运行时错误默认拒绝（fail-closed）。
  - **ReBAC**：Zanzibar 风格关系元组（`r, subject, relation, object, domain`）、关系蕴含（`owner -> editor -> viewer`）、用户组间接引用（`group:eng#member`）与父资源继承（`doc -> parent -> folder`），受 `MAX_REBAC_DEPTH = 16`、`MAX_REBAC_VISITS = 512` 与访问集合环路检测（`CycleDetected`）保护。
- **Casbin 兼容加载器与链式构建器**：
  - 通过 `ParseModelConf` / `ParsePoliciesCsv` 加载 `.conf` 模型与 `.csv` 策略表（`p`、`g`、`g2`、`r`、`ri`、`rh`），也可使用 `PolicyBuilder` 以代码方式组合策略。
- **组合策略与决策审计轨迹**：
  - 支持 `DenyOverride`（默认拒绝优先）、`AllowOverride` 与 `Priority`（数值越小优先级越高，同级 `Deny` 优先）。
  - 每次 `Enforce` 返回结构化 `AuthDecision`，包含 `allowed`、`matchedRuleId`、`effect`、`reason`、`snapshotVersion` 与逐步 `trace`。
- **原子热更新与 DIP 存储抽象**：
  - 提供 `PolicyStore` Trait（内置 `MemoryPolicyStore`）与 `Enforcer.ReloadFromStore`，在 `sync.RwLock` 下先完整校验并编译候选快照，再执行原子切换；非法 CSV 或表达式不会破坏线上快照。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
authz = { pkg = "lin-community/authz", version = ">=0.1.0" }
```

## 快速上手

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

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`--opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 |
| --- | --- | --- | --- |
| `BenchPolicyRbacEnforce` | `5.2 us`（`2.5 KB / 41 allocs`） | `920.3 ns`（`15 B / 1 alloc`） | **5.65x** |
| `BenchPolicyAbacCompiledExprEnforce` | `9.4 us`（`5.4 KB / 53 allocs`） | `2.0 us`（`782 B / 5 allocs`） | **4.70x** |
| `BenchPolicyRebacMultiHop` | `3.7 us`（`1.1 KB / 33 allocs`） | `653.5 ns`（`16 B / 1 alloc`） | **5.66x** |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux --include-tests`、`x86_64-windows --include-tests` 与 `wasm32-wasi` 零警告检查。
- 依赖：`lin-community/expr`（`>=0.1.2`，锁至 `0.1.4`）。
- 默认安全上限包含 `MAX_REBAC_DEPTH = 16`、`MAX_ROLE_DEPTH = 16`、`MAX_REBAC_VISITS = 512` 与 `MAX_POLICY_RULES = 100000`。内置 `MemoryPolicyStore`，持久化存储可通过实现 `PolicyStore` Trait 接入。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
