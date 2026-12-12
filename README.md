# dev-skeleton

<p align="center">
  <img src="assets/dev-skeleton-banner.webp" width="100%" alt="dev-skeleton banner: a central code workspace held within a sparse, open structural framework">
</p>

[中文](#中文) · [English](#english)

---

<a id="中文"></a>

## 中文

`dev-skeleton` 是一组面向 AI 编程助手的仓库定向文件、Skill 和模板，帮助助手理解项目的设计意图，找到负责相关行为的代码。

定向文件记录长期有效的项目约束。Skill 提醒助手留意容易忽略的设计取舍，具体做法由助手结合任务和源码判断。

### 设计取舍

- **让改动尽量留在局部。** 依赖清楚、影响范围有限时，可以保留局部分支和少量重复。如果一次普通修改就得同时理解几个无关模块，值得重新审视职责边界。
- **观察哪些逻辑需要一起改。** 同一条规则总要在多处修正时，可以考虑共享。针对不同调用方的特例越来越多时，也可以缩小共享范围。例如，归档预览和实际归档可以共用筛选规则，事务和失败恢复留给写入端。
- **按风险验证行为。** 即使只重写一个模块，也可能影响关键行为。少量代表性样本可以揭示改动前后的差异，需求和契约帮助判断哪些差异属于回归。样本可以随实际用法和故障模式的变化而调整。

### 仓库定向文件

- `SKELETON.md` 记录项目目的、职责边界、设计取舍和稳定的源码入口。
- `REVIEW_SKELETON.md` 记录审查重点、项目红线和验证预期。
- `AGENTS.md` 说明助手在仓库中工作时需要遵循的约束。

代码、配置、测试、发布产物和维护中的文档是核实当前行为的依据。日常重构通常无需更新这些定向文件。

### 在 Codex 中安装

```bash
codex plugin marketplace add glenzli/marketplace --ref main
codex plugin add dev-skeleton@glenzli-marketplace
```

本仓库用于开发。安装或更新时，请从已注册的 marketplace 选择经过验证的 `dev-skeleton` 发布快照。

### 选择 Skill

在 Codex 中可以直接点名 Skill，例如「用 `$skeleton-init` 为这个仓库补齐定向文件，沿用已有约定」。

| Skill | 适用场景 | 调用方式 |
| --- | --- | --- |
| [skeleton-init](skills/skeleton-init/SKILL.md) | 首次采用时，按仓库实际情况补齐定向文件 | 显式调用 |
| [skeleton-refresh](skills/skeleton-refresh/SKILL.md) | 更新长期约束、职责归属或导航入口，也可迁移旧版 `DEV_SKELETON.md` | 显式调用 |
| [skeleton-audit](skills/skeleton-audit/SKILL.md) | 检查定向文件是否过时、重复源码细节或引入多余的流程 | 显式调用 |
| [maintain-source-cohesion](skills/maintain-source-cohesion/SKILL.md) | 判断职责归属、复用边界和较大改动的回归风险 | 显式或自动调用 |
| [review-skeleton](skills/review-skeleton/SKILL.md) | 根据项目约束审查代码、设计或文档，用实际证据说明问题 | 显式或自动调用 |

也可以直接从 `templates/` 复制所需文件，按项目实际情况裁剪。手动分发 Skill 时，请保留其完整目录，包括调用元数据和按需读取的参考文件。`skeleton-init` 还依赖插件包顶层的 `templates/`。

### 项目导航

- [插件清单](.codex-plugin/plugin.json)
- [Skill 说明](skills/README.md)
- [模板](templates/)
- [本仓库的 Skeleton](SKELETON.md)
- [本仓库的审查约束](REVIEW_SKELETON.md)

## English

`dev-skeleton` provides repository orientation files, skills, and templates that help AI coding agents understand a project's design and find the code responsible for a behavior.

The orientation files record lasting project constraints. The skills highlight design tradeoffs that are easy to overlook, leaving the agent to choose an approach that fits the task and the code.

### Design tradeoffs

- **Keep changes local.** Branches and a little repetition can be reasonable when dependencies are clear and effects stay contained. If a routine change requires understanding several unrelated modules, the boundary deserves a second look.
- **Notice what changes together.** Repeated fixes to the same rule across callers suggest an opportunity to share it. As caller-specific exceptions accumulate, a narrower abstraction may work better. For example, an archive preview and the archive operation can share selection rules while the write path owns transactions and recovery.
- **Match verification to risk.** A rewrite within a single module can still affect critical behavior. A few representative cases can reveal what changed. Requirements and contracts help distinguish intended changes from regressions. The cases can evolve as usage and failure modes change.

### Repository orientation files

- `SKELETON.md` records project purpose, ownership boundaries, design tradeoffs, and stable source entry points.
- `REVIEW_SKELETON.md` records review priorities, blocking conditions, and verification expectations.
- `AGENTS.md` describes the constraints agents need to follow in the repository.

Verify current behavior against code, configuration, tests, release artifacts, and maintained documentation. Routine refactors rarely call for edits to these orientation files.

### Install with Codex

```bash
codex plugin marketplace add glenzli/marketplace --ref main
codex plugin add dev-skeleton@glenzli-marketplace
```

This repository is for development. For installs and updates, select a validated `dev-skeleton` release snapshot from the registered marketplace.

### Choosing a skill

You can name a skill directly in Codex. For example, “Use `$skeleton-init` to add the missing orientation files for this repository, following its existing conventions.”

| Skill | When to use it | Invocation |
| --- | --- | --- |
| [skeleton-init](skills/skeleton-init/SKILL.md) | Create missing orientation files tailored to a repository adopting dev-skeleton | Explicit |
| [skeleton-refresh](skills/skeleton-refresh/SKILL.md) | Update guidance after a change in ownership, constraints, or navigation. Also handles legacy `DEV_SKELETON.md` migration | Explicit |
| [skeleton-audit](skills/skeleton-audit/SKILL.md) | Find stale guidance, duplicated implementation details, or unnecessary process | Explicit |
| [maintain-source-cohesion](skills/maintain-source-cohesion/SKILL.md) | Assess ownership, shared abstractions, and regression risks in substantial changes | Explicit or automatic |
| [review-skeleton](skills/review-skeleton/SKILL.md) | Review code, designs, or documentation against project constraints and available evidence | Explicit or automatic |

You can also copy and adapt individual files from `templates/`. When distributing skills manually, keep each directory intact, including its invocation metadata and conditional references. `skeleton-init` also needs the plugin bundle's top-level `templates/` directory.

### Project navigation

- [Plugin manifest](.codex-plugin/plugin.json)
- [Skill notes](skills/README.md)
- [Templates](templates/)
- [This repository's Skeleton](SKELETON.md)
- [This repository's review constraints](REVIEW_SKELETON.md)

## License

MIT. See [LICENSE](LICENSE).
