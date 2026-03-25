---
name: package
description: "清理和打包项目以便分发。移除 node_modules、构建产物、IDE 文件、密钥文件等。Use when user says 'package', 'clean', '打包', '清理项目', 'prepare for distribution'."
---

# Package

Clean the project for distribution: remove caches, secrets, build artifacts.

## Pipeline

```
Detect → Dry-run → Confirm → Execute → Verify
```

### Step 1: Detect

自动检测项目类型和需要清理的内容：

```bash
# 检测项目类型
ls package.json         # Node.js
ls pyproject.toml       # Python
ls go.mod              # Go
ls Cargo.toml          # Rust
```

### Step 2: Dry-run

展示将要删除的内容，分为通用和项目特定两部分：

**通用清理**：

| Category | Patterns |
|----------|----------|
| Dependencies | `node_modules/`, `venv/`, `.venv/`, `vendor/` |
| Build output | `dist/`, `build/`, `target/`, `__pycache__/` |
| IDE files | `.idea/`, `.vscode/`, `*.swp`, `*~` |
| Coverage | `coverage/`, `.coverage`, `htmlcov/` |
| Secrets | `.env` (但保留 `.env.example`) |
| OS files | `.DS_Store`, `Thumbs.db` |

**项目特定**（从 `.gitignore` 和项目结构推断）：

| Category | Patterns |
|----------|----------|
| Agent data | `~/.{project}/`, `.{project}/` |
| Cache | `.spec_hash`, `.cache/` |
| Logs | `*.log`, `logs/` |

### Step 3: Confirm

向用户确认清理范围。

### Step 4: Execute

```bash
rm -rf node_modules dist coverage build target __pycache__
rm -rf .idea .vscode
find . -name "*.swp" -o -name "*~" -o -name ".DS_Store" | xargs rm -f 2>/dev/null
rm -f .env
```

### Step 5: Verify

```bash
# 重新安装并测试
npm install && npm test && echo "Clean build OK"     # Node.js
pip install -e . && pytest && echo "Clean build OK"   # Python
```

## 不删除

| Category | Reason |
|----------|--------|
| Source code (`src/`, `tests/`) | 核心代码 |
| Config (`package.json`, `tsconfig.json`) | 项目配置 |
| Documentation (`*.md`) | 文档 |
| `.env.example` | 配置模板（无密钥） |
| `.gitignore` | Git 配置 |
| Skills (`.claude/skills/`, `skills/`) | 技能定义 |
