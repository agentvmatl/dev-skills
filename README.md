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

## Frontend Helix Mng

`frontend-helix-mng/` 收录 10 个适用于 `helix-terminal-fe` 的前端 Skill，覆盖页面交付、路由、状态、国际化、样式、类型、测试和工程验证，不包含 `tanstack-table`。

Skill 名称保留原名，均允许按明确范围隐式匹配；`zod-4` 按需用于实际 Schema、运行时边界校验或影响已有 Schema 的 API 合同变更。表中优先级是使用建议，不是运行时调度配置。路径均相对于目标 codebase，执行时读取目标 `AGENTS.md`，结合实际代码、已批准 PRD、canonical Storybook 和 `DESIGN.md`。

### 安装

进入 Helix 的实际 codebase 后执行。命令不带 `-g`，仅安装到该项目的 `.agents/skills/<skill-name>/`；不要将项目专属版本安装到全局。本组以固定标签 `frontend-helix-mng-v1.1.1` 分发；已发布标签不移动、不复用。`dev-skills/frontend-helix-mng/` 是唯一编辑源，Helix 将批准版本的安装副本和 `skills-lock.json` 一起纳入 Git。已有副本随 clone/checkout 获取，日常开发无需重新安装。

```bash
# 查看本组 Skills
npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --list

# 安装整组
npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill '*' --agent codex --copy -y
```

| Skill | 优先级 | 简要作用 | 单项安装命令 |
| --- | --- | --- | --- |
| [react-19](frontend-helix-mng/react-19/SKILL.md) | 常规 | 指导 Helix 的 React 19、Compiler、ref、Effect 和异步 UI 实现。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill react-19 --agent codex --copy -y` |
| [typescript](frontend-helix-mng/typescript/SKILL.md) | 常规 | 约束领域类型、未知输入收窄及模块间类型边界。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill typescript --agent codex --copy -y` |
| [react-router](frontend-helix-mng/react-router/SKILL.md) | 高 | 维护 Data Router、无租户标识的页面 URL、组合身份及已批准的认证导航合同。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill react-router --agent codex --copy -y` |
| [zustand-5](frontend-helix-mng/zustand-5/SKILL.md) | 高 | 规范同步 Store、selector、标签页组合身份隔离及异步操作归属。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill zustand-5 --agent codex --copy -y` |
| [i18next](frontend-helix-mng/i18next/SKILL.md) | 高 | 维护双语资源、命名空间、语言切换和可访问文案。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill i18next --agent codex --copy -y` |
| [shadcn-radix](frontend-helix-mng/shadcn-radix/SKILL.md) | 高 | 复用 design/shadcn 组件，保持 canonical UI 和交互行为。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill shadcn-radix --agent codex --copy -y` |
| [tailwind-4](frontend-helix-mng/tailwind-4/SKILL.md) | 高 | 按 DESIGN.md 记录的固定设计源及采用范围实现样式、字号与响应式布局。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill tailwind-4 --agent codex --copy -y` |
| [unit-testing](frontend-helix-mng/unit-testing/SKILL.md) | 高 | 指导根级 test/ 下的 Vitest 测试，并提供组件测试基础设施建设方案。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill unit-testing --agent codex --copy -y` |
| [tooling](frontend-helix-mng/tooling/SKILL.md) | 常规 | 选择应用与测试类型检查、quality 及定向验证，明确打包副作用。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill tooling --agent codex --copy -y` |
| [zod-4](frontend-helix-mng/zod-4/SKILL.md) | 低／按需 | 维护实际 Schema 与 API 边界校验，保留独立接口类型及既有错误、未知字段策略。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/frontend-helix-mng-v1.1.1/frontend-helix-mng --skill zod-4 --agent codex --copy -y` |

本组与 `frontend-rbc-mng/` 存在同名 Skill。安装时明确指定本分类目录，不从仓库根目录混合发现或把两套同名版本安装到同一个项目。安装前核对已有同名文件和全局来源；项目与全局同名 Skill 可能同时被发现，不能依赖自动覆盖选择正确版本。

### 更新与测试前提

目标项目同时跟踪 `.agents/skills/` 内批准的 10 个 Skill、相关 references 和 `skills-lock.json`。锁文件中每项的 `source` 为 `agentvmatl/dev-skills`，`skillPath` 为 `frontend-helix-mng/<skill-name>/SKILL.md`，`ref` 为 `frontend-helix-mng-v1.1.1`；`computedHash` 是 Skill 目录内容摘要，不是 Git commit。目标项目的维护文档另行记录标签对应的完整源提交。

修改先回到本仓库完成并验证，再发布新的固定标签；不要直接编辑 Helix 安装副本。升级时，将上述明确分类 URL 中的标签换成经过审查的新标签，重新运行 `add`，核对安装内容、来源、目录摘要以及受影响项目约束，将安装副本、锁文件和版本说明一并提交。不要从仓库根目录混装同名 Skill。

`npx skills update -p` 沿锁文件中的固定 `ref` 检查，不会自动升级到新标签，不作为跨版本升级命令。新 clone 或从包含分发提交的分支创建的工作树会直接取得副本；现有工作树按任务与分支合同判断是否引入该提交，不批量覆盖，不使用指向可变源目录的共享软链接。

安装 `unit-testing` 不会安装 React Testing Library、user-event、jsdom 或测试配置。当前适配包含[组件测试建设方案](frontend-helix-mng/unit-testing/references/component-testing.md)，基础设施实施需另行完成；现有测试沿用 Vitest 及根级单数 `test/` 布局，测试专用 helper/fixture 同样放在 `test/`；类型检查分别使用 `pnpm type-check` 和 `pnpm type-check:test`。
