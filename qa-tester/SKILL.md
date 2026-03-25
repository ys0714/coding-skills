---
name: qa-tester
description: "全自动 QA 测试 Agent。执行测试套件，诊断失败，自动修复（最多 3 轮）。支持单元测试、集成测试、类型检查。Use when user says 'run QA', 'QA test', 'QA 测试', '执行测试', '跑测试', 'test and fix', 'run tests', or wants to run the full test suite."
---

# QA Tester

全自动测试 — 运行所有测试套件，诊断失败，自动修复。

Optional: 指定测试文件或目录 (`run QA guardrails`, `run QA tests/unit/`)。

---

## Pipeline (严格串行)

```
1. Discover → 2. Run → 3. Diagnose → 4. Fix (≤3 rounds) → 5. Report
```

### Step 1: Discover

探测项目的测试基础设施：

```bash
# 检测包管理器和测试框架
cat package.json | grep -E "vitest|jest|mocha|pytest"  # Node.js
cat pyproject.toml | grep -E "pytest|unittest"          # Python
```

识别测试命令：
| 项目类型 | 测试命令 | 类型检查 |
|---------|---------|---------|
| Node.js (Vitest) | `npx vitest run` | `npx tsc --noEmit` |
| Node.js (Jest) | `npx jest` | `npx tsc --noEmit` |
| Python (pytest) | `pytest` | `mypy .` |
| Go | `go test ./...` | `go vet ./...` |

### Step 2: Run

执行完整测试套件，捕获输出：

```bash
# 全套
{test_command}

# 单文件
{test_command} {specific_file}

# 类型检查
{type_check_command}
```

### Step 3: Diagnose

分析失败输出，分类失败原因：

| 失败类型 | 特征 | 修复策略 |
|---------|------|---------|
| 类型错误 | `Type '...' is not assignable` | 修正类型定义或 mock |
| 导入错误 | `Cannot find module` | 修正导入路径或安装依赖 |
| 断言失败 | `Expected ... Received ...` | 检查实现逻辑或更新断言 |
| 超时 | `Timeout` | 检查异步逻辑或增加超时 |
| 运行时错误 | `TypeError`, `ReferenceError` | 修复实现代码 |

### Step 4: Fix & Retry

```
Round 0..2:
  Analyze specific error → Apply targeted fix → Re-run
  If all pass → go to Step 5

Round 3 still failing → STOP, show failure report
```

修复原则：
- 优先修复测试代码（mock 不匹配、断言过时）
- 其次修复实现代码（仅当逻辑确实有 bug）
- 不修改测试来"绕过"真实的 bug

### Step 5: Report

```
QA Report:
  ✅ Total: {pass_count}/{total_count} passed
  ✅ Type check: 0 errors
  
  Failed (if any):
  ❌ {test_name}: {failure reason} — {fix applied or needs manual review}
  
  Fix rounds used: {0-3}
```

---

## 测试模式参考

### Mock 外部依赖

```typescript
// Vitest example
const mockLLM = vi.fn().mockResolvedValue({ content: 'mock response' });
const service = new MyService({ llm: mockLLM });
```

### 事件系统测试

```typescript
const events: Event[] = [];
eventBus.subscribe('test:event', (e) => events.push(e));
await service.doSomething();
expect(events).toHaveLength(1);
```

### API 端点测试

```typescript
const response = await app.inject({
  method: 'POST',
  url: '/api/endpoint',
  payload: { key: 'value' },
});
expect(response.statusCode).toBe(200);
```
