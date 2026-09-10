# dev-skills

维护开发用 Agent Skills，供开发者按需安装到实际工作的代码仓库。

## Frontend RBC Mng

`frontend-rbc-mng/` 收录 11 个适用于 `rts-rbc-mng-fe-react` 项目的前端 Skill，覆盖 React、TypeScript、状态、路由、UI、国际化、校验与测试。

这组 Skills 保留该项目的目录、依赖和工程约定，适用于该项目及采用相同约定的代码库；安装到其他项目时需先核对适用性。Skill 中的 `src/`、`docs/`、`test/` 和配置文件路径均相对于使用它的目标 codebase，而非本仓库或 Skill 安装目录。执行时先读取目标项目的 `AGENTS.md` 并核对实际代码与依赖。

### 安装

先进入目标 codebase，再执行下列命令。命令不带 `-g`，为项目级安装；Codex 使用的文件位于目标项目 `.agents/skills/<skill-name>/`。

以下 GitHub 命令使用本仓库 `develop` 分支的 `frontend-rbc-mng/` 目录，需该目录已推送到远端。

查看可安装的前端 Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --list
```

安装整组前端 Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill '*' --agent codex -y
```

按需安装单个 Skill：

| Skill | 简要作用 | 安装命令 |
| --- | --- | --- |
| [react-19](frontend-rbc-mng/react-19/SKILL.md) | 指导 React 19 组件、Compiler、ref、异步交互与副作用的实现。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill react-19 --agent codex -y` |
| [typescript](frontend-rbc-mng/typescript/SKILL.md) | 约束 TypeScript 5.8 的领域类型、联合类型、类型收窄与数据边界。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill typescript --agent codex -y` |
| [react-router](frontend-rbc-mng/react-router/SKILL.md) | 指导 HashRouter 路由、导航、鉴权守卫与权限元数据维护。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill react-router --agent codex -y` |
| [zustand-5](frontend-rbc-mng/zustand-5/SKILL.md) | 指导 Zustand 5 状态归属、selector、持久化与测试隔离。待确认项目。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill zustand-5 --agent codex -y` |
| [zod-4](frontend-rbc-mng/zod-4/SKILL.md) | 指导 Zod 4 表单和不可信结构化输入的运行时校验。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill zod-4 --agent codex -y` |
| [i18next](frontend-rbc-mng/i18next/SKILL.md) | 规范界面文案、错误提示、翻译资源与本地化展示。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill i18next --agent codex -y` |
| [shadcn-radix](frontend-rbc-mng/shadcn-radix/SKILL.md) | 指导现有 UI primitives 的选择、组合、可访问性与组件安装。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill shadcn-radix --agent codex -y` |
| [tailwind-4](frontend-rbc-mng/tailwind-4/SKILL.md) | 规范 Tailwind CSS 4 主题 token、class 组合与响应式样式。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill tailwind-4 --agent codex -y` |
| [tanstack-table](frontend-rbc-mng/tanstack-table/SKILL.md) | 指导表格、服务端分页、行虚拟化与无限滚动的实现选择。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill tanstack-table --agent codex -y` |
| [unit-testing](frontend-rbc-mng/unit-testing/SKILL.md) | 规范 Vitest 与 React Testing Library 测试布局、交互、隔离及运行命令。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill unit-testing --agent codex -y` |
| [tooling](frontend-rbc-mng/tooling/SKILL.md) | 指导 Vite 配置、环境与资源边界，以及类型、Lint 和构建验证。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend-rbc-mng --skill tooling --agent codex -y` |

部分 Skill 会参考同组其他 Skill；执行完整前端开发流程时可安装整组。

### 更新

在安装过 Skills 的目标 codebase 中执行：

```bash
# 更新指定 Skill
npx skills update react-19 -p

# 更新当前项目安装的全部 Skills
npx skills update -p
```

保留安装生成的 `skills-lock.json`，以便 CLI 追踪来源。项目规则更新时先修改本仓库的源文件，再通过安装或更新同步到使用方。

## Superpowers

`superpowers/` 收录 13 个开发流程 Skill，覆盖需求设计、实施计划、任务执行、工作区隔离、调试、测试、代码评审与完成验证。

本组保留已调整的调用边界及评审、验证去重规则：8 个 Skill 通过 `agents/openai.yaml` 禁止 Codex 隐式调用，5 个允许按描述匹配隐式调用。安装时需保留完整目录及策略文件；可使用 `$skill-name` 显式调用，例如 `$brainstorming`。

### 安装

先进入目标 codebase，再执行命令。不带 `-g` 为项目级安装；Codex 使用的文件位于目标项目 `.agents/skills/<skill-name>/`。以下 GitHub 命令使用 `develop` 分支的 `superpowers/` 目录，需该目录已推送到远端。

查看可安装的 Superpowers Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --list
```

安装整组 Superpowers Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill '*' --agent codex -y
```

按需安装单个 Skill：

| Skill | Codex 调用策略 | 简要作用 | 安装命令 |
| --- | --- | --- | --- |
| [using-superpowers](superpowers/using-superpowers/SKILL.md) | 仅显式 | 指导 Skill 的发现、选择与调用流程。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill using-superpowers --agent codex -y` |
| [brainstorming](superpowers/brainstorming/SKILL.md) | 仅显式 | 澄清需求、比较方案并形成实施前的设计。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill brainstorming --agent codex -y` |
| [writing-plans](superpowers/writing-plans/SKILL.md) | 仅显式 | 将已明确的需求或设计拆分为可执行、可验证的实施计划。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill writing-plans --agent codex -y` |
| [executing-plans](superpowers/executing-plans/SKILL.md) | 仅显式 | 按既定计划执行任务，并在检查点汇报进展。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill executing-plans --agent codex -y` |
| [subagent-driven-development](superpowers/subagent-driven-development/SKILL.md) | 仅显式 | 通过子代理实施任务，组织任务级和整体代码评审。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill subagent-driven-development --agent codex -y` |
| [using-git-worktrees](superpowers/using-git-worktrees/SKILL.md) | 仅显式 | 为开发任务创建或复用隔离工作区。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill using-git-worktrees --agent codex -y` |
| [finishing-a-development-branch](superpowers/finishing-a-development-branch/SKILL.md) | 仅显式 | 在实现和验证完成后处理分支集成与工作区收尾。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill finishing-a-development-branch --agent codex -y` |
| [dispatching-parallel-agents](superpowers/dispatching-parallel-agents/SKILL.md) | 仅显式 | 并行分派无共享状态或先后依赖的独立任务。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill dispatching-parallel-agents --agent codex -y` |
| [systematic-debugging](superpowers/systematic-debugging/SKILL.md) | 允许隐式 | 定位未解决的软件缺陷与异常根因，排除预期 TDD 失败及已有领域诊断流程。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill systematic-debugging --agent codex -y` |
| [test-driven-development](superpowers/test-driven-development/SKILL.md) | 允许隐式 | 对范围内的生产代码变更执行测试先行，排除非代码工作及已有等价测试流程。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill test-driven-development --agent codex -y` |
| [requesting-code-review](superpowers/requesting-code-review/SKILL.md) | 允许隐式 | 为非琐碎代码变更组织一次独立评审，复用同一未变化 diff 的等价评审。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill requesting-code-review --agent codex -y` |
| [receiving-code-review](superpowers/receiving-code-review/SKILL.md) | 允许隐式 | 核验可执行的代码或 PR 评审反馈，再决定如何修改。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill receiving-code-review --agent codex -y` |
| [verification-before-completion](superpowers/verification-before-completion/SKILL.md) | 允许隐式 | 在最终完成或正确性声明前检查证据，允许复用范围匹配且未过时的验证结果。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/superpowers --skill verification-before-completion --agent codex -y` |

部分 Skill 会引用同组其他 Skill；需要完整开发流程时可安装整组。

### 更新

在安装过 Skills 的目标 codebase 中执行：

```bash
# 更新指定 Skill
npx skills update systematic-debugging -p

# 更新当前项目安装的全部 Skills
npx skills update -p
```

保留安装生成的 `skills-lock.json`，以便 CLI 追踪来源。后续在本仓库维护 Skill 正文、辅助资源及调用策略，再同步到使用方。
