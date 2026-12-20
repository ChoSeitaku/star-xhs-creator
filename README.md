# AI 小红书爆文创作工具

> RedNote Content Studio：将 Markdown 长图文转换为 3:4 小红书图片卡片的 TypeScript 全栈项目。

导入一篇 Markdown 长文后，AI 会生成卡片初稿；编辑台在浏览器中真实测量排版高度，修版 Agent 根据测量结果迭代修改；人工精修后，可一键导出一组图片卡片。

## 项目截图

以下为图文工作台界面截图。

| 作品库 | AI 写初稿 |
| --- | --- |
| ![作品库](作品库.png) | ![AI 写初稿](ai写初稿.png) |

| 排版体检 | 修版对比 |
| --- | --- |
| ![排版体检](排版.png) | ![修版对比](修版.png) |

## 核心能力

- **文章导入**：支持 Markdown 文件或正文粘贴；服务端解析内容块、转存配图，并按标题拆分章节
- **AI 初稿**：通过 OpenAI 兼容协议调用模型，以结构化 JSON 生成封面和内页；服务端清洗内容、校验截图字段并检查漏写章节
- **浏览器真实测高分页**：编辑台按真实样式渲染内容块，测量高度后完成分页和排版体检
- **测高驱动修版**：修版 Agent 根据每页填充率和体检结果，按块 id 提交增量补丁，保留最优版本
- **MCP 服务**：通过 stdio MCP Server 对外暴露写稿、修版和排版检查工具
- **多主题**：内置 5 套主题及多种强调色，编辑台、预览和导出共用同一套渲染组件
- **在线编辑**：支持直接修改文字、撤销重做、拖放贴纸、AI 批注、单块重写和按页重新生成
- **浏览器内导出**：导出高清 PNG 并打包为 ZIP，导出前检查内容是否被裁切

## 系统架构

项目由三个应用和一个共享包组成：

| 模块 | 职责 |
| --- | --- |
| `apps/server` | NestJS 后端：登录认证、文章导入、配图转存、卡片稿持久化、AI 调用 |
| `apps/web` | React 编辑台：卡片渲染、测高分页、修版循环、在线编辑和导出 |
| `apps/mcp` | MCP Server：通过 stdio 把工作台能力暴露给 Cursor、Claude、Codex 等外部工具 |
| `packages/shared` | 共享内容模型、主题定义、排版规则和常量 |

### 核心流程

```text
导入文章 → AI 写初稿 → 浏览器测高分页 → 修版 Agent 迭代修改 → 人工精修 → 导出 PNG
```

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 | NestJS 11、TypeScript、Prisma 6、PostgreSQL、JWT |
| 前端 | React 19、Vite 6、TypeScript、Zustand、react-router-dom |
| MCP | `@modelcontextprotocol/sdk`、Zod、stdio 传输 |
| 内容处理 | markdown-it、图片转存、结构化 JSON 初稿 |
| 浏览器测高与渲染 | DOM 测量、分页算法、排版体检 |
| 导出 | modern-screenshot、JSZip |
| AI 模型 | OpenAI 兼容协议（默认 DeepSeek）、Gemini 图片生成（可选） |
| 工程化 | pnpm workspace、tsup、esbuild、Docker Compose |

## 目录结构

```text
xhs-ai-creator-main/
├── apps/
│   ├── server/             # NestJS 后端与 Prisma
│   ├── web/                # React 编辑台
│   └── mcp/                # MCP Server
├── packages/
│   └── shared/             # 共享类型、主题、平台规则
├── .cursor/
│   ├── mcp.json            # 本地 MCP 配置
│   └── skills/rednote-studio/
├── docs/                   # 本地运行指南和架构截图
├── examples/               # 示例文章和卡片稿
├── scripts/                # 示例数据导入、MCP 调试
├── docker-compose.yml
├── Dockerfile
├── package.json
└── pnpm-workspace.yaml
```

## 快速开始

### 环境要求

- Node.js >= 20
- pnpm >= 10（执行 `corepack enable` 安装）
- Docker（用于运行 PostgreSQL；本机已有 PostgreSQL 可跳过）
- DeepSeek API Key（内置 AI 初稿和修版需要；只通过 MCP 写稿时可暂不填）
- Gemini API Key（可选，仅 AI 封面图使用）

Windows 用户建议使用 Git Bash 执行以下命令。

### 1. 安装依赖

```bash
pnpm install
```

### 2. 配置后端环境变量

```bash
cp apps/server/.env.example apps/server/.env
```

至少修改：

| 变量 | 说明 |
| --- | --- |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | 初始管理员账号，仅在用户表为空时创建 |
| `JWT_SECRET` | JWT 签名密钥，生产环境必须修改 |
| `LLM_BASE_URL` / `LLM_API_KEY` / `LLM_MODEL` | 模型服务地址、密钥和模型名 |
| `GEMINI_API_KEY` | 可选，AI 封面图使用 |

### 3. 初始化数据库并构建共享包

```bash
docker compose up -d postgres
pnpm --filter @rcs/shared build
pnpm db:push
```

### 4. 启动开发环境

```bash
pnpm dev
```

| 服务 | 地址 |
| --- | --- |
| 后端 API | http://localhost:18472 |
| 编辑台 | http://localhost:18473 |

使用 `.env` 中的管理员账号登录。

### 5. 导入示例数据（可选）

在没有配置 `LLM_API_KEY` 时，可以导入示例文章和两份示例卡片稿：

```bash
pnpm demo:seed
```

脚本使用 `examples/jev.md` 和示例卡片稿创建两份数据，用于查看编辑台和导出效果。

更完整的运行说明见 [docs/LOCAL_SETUP.md](docs/LOCAL_SETUP.md)。

## 常用命令

| 命令 | 说明 |
| --- | --- |
| `pnpm dev` | 同时启动所有应用 |
| `pnpm dev:server` | 启动后端 |
| `pnpm dev:web` | 启动前端 |
| `pnpm build` | 构建共享包和所有应用 |
| `pnpm start` | 启动构建后的后端 |
| `pnpm typecheck` | 运行所有包的类型检查 |
| `pnpm db:push` | 同步 Prisma 数据表结构 |
| `pnpm db:studio` | 打开 Prisma Studio |
| `pnpm demo:seed` | 导入示例文章和卡片稿 |
| `node scripts/mcpcall.mjs list` | 通过 MCP 客户端调用 MCP 服务，列出工具 |

## MCP 服务

`apps/mcp` 提供名为 `rednote-studio` 的 MCP Server，使用 **stdio** 传输，让 Cursor、Claude、Codex 等外部 AI 工具直接操作工作台。

已注册工具：

| 工具 | 说明 |
| --- | --- |
| `list_articles` | 列出已导入文章 |
| `import_article` | 导入 Markdown 文章 |
| `get_draft_brief` | 获取写作规则、原文和初稿 JSON 格式 |
| `submit_draft` | 提交整份卡片初稿 |
| `supplement_chapters` | 补写遗漏章节 |
| `get_deck` | 读取当前卡片稿 |
| `get_layout` | 获取编辑台实测的排版结果 |
| `revise_blocks` | 按块 id 增量修改卡片稿 |

Cursor 接入方式：

- 仓库根目录的 [.cursor/mcp.json](.cursor/mcp.json) 已配置本地 MCP 服务
- 技能说明位于 [.cursor/skills/rednote-studio/SKILL.md](.cursor/skills/rednote-studio/SKILL.md)
- 修改 `apps/mcp` 代码后执行 `pnpm --filter @rcs/mcp bundle` 重新打包单文件版本
- 使用 MCP 前需要先通过 `pnpm dev` 启动后端

## 排版体检与修版

编辑台在屏幕外按真实样式渲染每个内容块，测量高度后装箱到 1080×1440 的卡片中，并生成排版体检结果：

- 每页填充率
- 装不下的页
- 过空的页
- 每页包含的块 id 和摘要
- 本轮建议修改的问题块

修版 Agent 根据体检结果提交 `replace`、`remove`、`insert`、`setBreak` 等增量补丁，每次修改后重新测高、打分；效果变差时回退到最优版本。

## 导出

导出完全在浏览器内完成：

- 每张卡片导出为 2160×2880 PNG
- 按发布顺序打包为 ZIP
- 导出前检查内容是否被裁切

## 部署

```bash
cp apps/server/.env.example apps/server/.env
# 生产环境必改：JWT_SECRET、ADMIN_PASSWORD、LLM_API_KEY

docker compose --profile deploy up -d --build
```

浏览器访问 `http://服务器地址:18472`。安全组只需开放 `18472`，不要开放 `5432`。使用域名时可在前面增加 Nginx 反向代理，并同步修改 `CORS_ORIGIN` 和 `WEB_ORIGIN`。

## 文档

- [本地运行指南](docs/LOCAL_SETUP.md)
- [MCP 配置](.cursor/mcp.json)
- [rednote-studio 技能说明](.cursor/skills/rednote-studio/SKILL.md)

## 说明

- `examples/jev.md` 及 `examples/jev-deck-*.json` 用于 `pnpm demo:seed` 和演示排版效果，不参与生产运行
- 上传与转存图片的默认目录为 `apps/server/storage`，可通过 `STORAGE_DIR` 修改
- 模型服务切换只需修改 `LLM_BASE_URL`、`LLM_API_KEY`、`LLM_MODEL`
