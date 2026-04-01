# Claude Code 源代码

> ⚠️ **这不是 Anthropic 的官方仓库。**

本仓库包含 [Anthropic 的 Claude Code](https://www.anthropic.com/) CLI 工具的提取源代码 —— 这是 Anthropic 官方的 CLI 工具，让你可以直接在终端中使用 Claude 进行软件工程任务，如编辑文件、运行命令、搜索代码库、管理 git 工作流等。

## 📖 项目简介

Claude Code 是 Anthropic 开发的命令行界面工具，它让开发者能够在终端中直接与 Claude AI 交互，从而更高效地完成编程任务。

**主要特性：**
- 🤖 智能代码理解和编辑
- 🔍 代码库搜索和分析
- 🖥️ 终端命令执行
- 📁 文件操作和管理
- 🔧 Git 工作流集成
- 📊 项目结构分析

## 🔍 代码来源

本仓库的源代码是从 **npm 包** 的 **source map** 文件中提取出来的。

- **npm 包：** [@anthropic-ai/claude-code v2.1.88](https://www.npmjs.com/package/@anthropic-ai/claude-code/v/2.1.88)
- **官方主页：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)
- **提取时间：** 2026-04-01

### 如何发现的？

2026年3月31日，[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) 发现并公开了这个源代码泄露：

> *"Claude code source code has been leaked via a map file in their npm registry!"*
> 
> — [@Fried_rice](https://x.com/Fried_rice), March 31, 2026

已发布的 npm 包（`@anthropic-ai/claude-code`）包含了一个 source map 文件（`cli.js.map`），其中包含了完整的、未混淆的 TypeScript 源代码。source map 的 `sourcesContent` 字段保存了每一个被打包到 `cli.js` 中的原始 `.ts`/`.tsx` 文件，使得整个代码库可以被轻松提取。

## 🚀 如何使用

### 安装官方 CLI 工具

```bash
# 使用 npm 安装
npm install -g @anthropic-ai/claude-code

# 使用 pnpm 安装
pnpm add -g @anthropic-ai/claude-code

# 使用 bun 安装
bun add -g @anthropic-ai/claude-code
```

### 基本使用

```bash
# 启动 Claude Code
claude

# 查看帮助
claude --help

# 直接执行命令
claude "帮我重构这个函数"
```

## 📁 项目结构

```
src/
├── cli/                  # CLI 入口和参数解析
│   └── index.ts          # CLI 主入口
├── commands/             # 命令实现
│   ├── commit.ts         # Git commit 命令
│   ├── edit.ts           # 文件编辑命令
│   └── ...
├── components/           # UI 组件 (Ink/React)
│   ├── App.tsx           # 主应用组件
│   └── ...
├── constants/            # 常量和配置
├── context/              # 上下文管理
├── hooks/                # React hooks
├── ink/                  # 终端 UI (Ink 框架)
├── services/             # 核心服务
├── skills/               # 技能定义
├── tools/                # 工具实现（文件编辑、搜索等）
│   ├── Edit.ts           # 编辑工具
│   ├── Read.ts           # 读取工具
│   ├── Grep.ts           # 搜索工具
│   └── ...
├── types/                # TypeScript 类型定义
├── utils/                # 工具函数
├── main.tsx              # 主应用入口
├── query.ts              # 查询处理
└── ...
```

## 🛠 技术栈

- **语言：** TypeScript / JavaScript (ESM)
- **运行时：** Node.js >= 18.0.0
- **UI 框架：** Ink (React for CLI)
- **包管理：** npm / pnpm / bun
- **AI API：** Anthropic Claude API

## 📋 核心功能

### 1. 文件操作
- 读取文件内容
- 编辑和修改文件
- 创建新文件
- 文件搜索和替换

### 2. 代码搜索
- 使用 Grep 进行正则搜索
- 使用 Glob 进行模式匹配
- 代码语义分析

### 3. Git 集成
- 自动提交代码
- 查看 git 状态
- 创建 Pull Request
- 管理分支

### 4. 终端交互
- 执行 shell 命令
- 查看命令输出
- 错误处理

### 5. AI 交互
- 与 Claude 对话
- 上下文管理
- 历史记录

## 🎯 主要工具

Claude Code 实现了以下核心工具：

| 工具 | 功能 |
|------|------|
| `Read` | 读取文件内容 |
| `Edit` | 编辑文件（字符串替换） |
| `Write` | 写入新文件 |
| `Glob` | 文件模式匹配 |
| `Grep` | 内容搜索 |
| `Bash` | 执行 shell 命令 |
| `Ask` | 向用户提问 |
| `Agent` | 启动子代理 |

## 📚 提取源码 yourself

如果你想自己从 npm 包中提取源代码，可以按以下步骤操作：

```bash
# 1. 安装包
mkdir claude-code-extract && cd claude-code-extract
npm pack @anthropic-ai/claude-code@2.1.88
tar -xzf anthropic-ai-claude-code-2.1.88.tgz
cd package

# 2. 创建提取脚本
cat > unpack.mjs << 'EOF'
import { readFileSync, writeFileSync, mkdirSync } from "fs";
import { dirname, join } from "path";

const mapFile = join(import.meta.dirname, "cli.js.map");
const outDir = join(import.meta.dirname, "unpacked");

console.log("Reading source map...");
const map = JSON.parse(readFileSync(mapFile, "utf-8"));

const sources = map.sources || [];
const contents = map.sourcesContent || [];

console.log(`Found ${sources.length} source files.`);

let written = 0;
let skipped = 0;

for (let i = 0; i < sources.length; i++) {
  const src = sources[i];
  const content = contents[i];

  if (content == null) {
    skipped++;
    continue;
  }

  const outPath = join(outDir, src.replace(/^\.\.\//g, ""));
  mkdirSync(dirname(outPath), { recursive: true });
  writeFileSync(outPath, content);
  written++;
}

console.log(`Done! Wrote ${written} files to ${outDir}`);
if (skipped > 0) console.log(`Skipped ${skipped} files with no content.`);
EOF

# 3. 运行脚本
node unpack.mjs
```

提取的源代码将在 `unpacked/` 目录中。

## 📄 许可证

本仓库中的所有代码均为 [Anthropic](https://www.anthropic.com/) 的知识产权。本仓库**仅供教育和参考目的**。使用限制请参考 Anthropic 的[许可条款](https://www.npmjs.com/package/@anthropic-ai/claude-code/v/2.1.88)。

## ⚠️ 免责声明

- 本仓库**不**隶属于 Anthropic，也**未**获得 Anthropic 的认可或支持
- 本代码仅供学习和研究使用
- 请勿用于商业目的或违反 Anthropic 服务条款的用途
- 使用本代码的风险由用户自行承担

## 🔗 相关链接

- [Claude Code 官方文档](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic 官网](https://www.anthropic.com/)
- [Claude API 文档](https://docs.anthropic.com/)

## 🤝 贡献

本仓库是源代码的镜像，不接受外部贡献。如有改进建议，请参考 [Anthropic 的官方仓库](https://github.com/anthropics/claude-code)。

## 📞 联系方式

如有问题或建议，请通过以下方式联系：
- 提交 GitHub Issue
- 访问 [Anthropic 支持](https://www.anthropic.com/support)

---

**注意：** 本仓库的内容可能会随着时间的推移而过时。对于最新的 Claude Code 功能和更新，请参考官方发布渠道。
