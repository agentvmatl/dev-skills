# dev-skills

维护开发用 Agent Skills，供开发者按需安装到实际工作的代码仓库。

## Frontend

`frontend/` 收录11 个前端适用 Skill，覆盖 React、TypeScript、状态、路由、UI、国际化、校验与测试。

这组 Skills 保留该项目的目录、依赖和工程约定，适用于该项目及采用相同约定的代码库；安装到其他项目时需先核对适用性。Skill 中的 `src/`、`docs/`、`test/` 和配置文件路径均相对于使用它的目标 codebase，而非本仓库或 Skill 安装目录。执行时先读取目标项目的 `AGENTS.md` 并核对实际代码与依赖。

### 安装

先进入目标 codebase，再执行下列命令。命令不带 `-g`，为项目级安装；Codex 使用的文件位于目标项目 `.agents/skills/<skill-name>/`。

以下 GitHub 命令使用本仓库 `develop` 分支的 `frontend/` 目录，需该目录已推送到远端。

查看可安装的前端 Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --list
```

安装整组前端 Skills：

```bash
npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill '*' --agent codex -y
```

按需安装单个 Skill：

| Skill | 简要作用 | 安装命令 |
| --- | --- | --- |
| [react-19](frontend/react-19/SKILL.md) | 指导 React 19 组件、Compiler、ref、异步交互与副作用的实现。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill react-19 --agent codex -y` |
| [typescript](frontend/typescript/SKILL.md) | 约束 TypeScript 5.8 的领域类型、联合类型、类型收窄与数据边界。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill typescript --agent codex -y` |
| [react-router](frontend/react-router/SKILL.md) | 指导 HashRouter 路由、导航、鉴权守卫与权限元数据维护。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill react-router --agent codex -y` |
| [zustand-5](frontend/zustand-5/SKILL.md) | 指导 Zustand 5 状态归属、selector、持久化与测试隔离。待确认项目。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill zustand-5 --agent codex -y` |
| [zod-4](frontend/zod-4/SKILL.md) | 指导 Zod 4 表单和不可信结构化输入的运行时校验。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill zod-4 --agent codex -y` |
| [i18next](frontend/i18next/SKILL.md) | 规范界面文案、错误提示、翻译资源与本地化展示。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill i18next --agent codex -y` |
| [shadcn-radix](frontend/shadcn-radix/SKILL.md) | 指导现有 UI primitives 的选择、组合、可访问性与组件安装。仅适用于 mng-fe-react。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill shadcn-radix --agent codex -y` |
| [tailwind-4](frontend/tailwind-4/SKILL.md) | 规范 Tailwind CSS 4 主题 token、class 组合与响应式样式。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill tailwind-4 --agent codex -y` |
| [tanstack-table](frontend/tanstack-table/SKILL.md) | 指导表格、服务端分页、行虚拟化与无限滚动的实现选择。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill tanstack-table --agent codex -y` |
| [unit-testing](frontend/unit-testing/SKILL.md) | 规范 Vitest 与 React Testing Library 测试布局、交互、隔离及运行命令。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill unit-testing --agent codex -y` |
| [tooling](frontend/tooling/SKILL.md) | 指导 Vite 配置、环境与资源边界，以及类型、Lint 和构建验证。 | `npx skills add https://github.com/agentvmatl/dev-skills/tree/develop/frontend --skill tooling --agent codex -y` |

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
