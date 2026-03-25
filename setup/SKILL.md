---
name: setup
description: "交互式项目初始化向导。引导用户完成环境检查、依赖安装、配置填写、构建验证和首次运行。自动诊断启动失败并修复（最多 3 轮）。Use when user says 'setup', 'configure', 'init', '初始化', '环境配置', '项目配置', 'first run', 'get started', 'quick start'."
---

# Setup

Interactive wizard: check env → configure → install deps → build → validate → run.

---

## Pipeline

```
Preflight → Configure → Install → Validate → Run → Usage Guide
```

> Auto-fix: if any step fails, diagnose → fix → retry (≤3 rounds).

### Step 1: Preflight

检测项目类型和运行环境：

```bash
# 检测项目类型
ls package.json          # Node.js
ls pyproject.toml        # Python
ls go.mod               # Go
ls Cargo.toml           # Rust

# 检测运行时版本
node --version          # Node.js ≥ v18
python3 --version       # Python ≥ 3.10
go version              # Go ≥ 1.21
```

### Step 2: Configure

检查并引导用户完成配置：

1. 如果存在 `.env.example`：`cp .env.example .env`
2. 使用 `AskQuestion` 收集必要配置：
   - API 端点 / API Key（如 LLM 服务）
   - 数据库连接（如 Redis / PostgreSQL URL）
   - 其他项目特定配置

```bash
cp .env.example .env    # 从模板创建
```

### Step 3: Install

根据项目类型安装依赖：

| 项目类型 | 安装命令 |
|---------|---------|
| Node.js | `npm install` |
| Python | `pip install -e .` 或 `pip install -r requirements.txt` |
| Go | `go mod download` |
| Rust | `cargo build` |

### Step 4: Validate

```bash
# 类型检查（如适用）
npx tsc --noEmit        # TypeScript
mypy .                  # Python

# 运行测试
npm test                # Node.js
pytest                  # Python
go test ./...           # Go
```

### Step 5: Run

识别并执行启动命令：

```bash
# 从 package.json scripts 中识别
npm run dev             # 开发模式
npm run cli             # CLI 模式
npm start               # 生产模式

# 或从 README / Makefile 中识别
make run
python main.py
```

### Step 6: Usage Guide

生成项目使用指南：

```
Setup Complete!

Commands:
  {dev_command}      — 开发模式
  {test_command}     — 运行测试
  {build_command}    — 构建

Endpoints (if applicable):
  {list API endpoints from code}

Config:  .env
Docs:    PROJECT_SPEC.md / README.md
```
