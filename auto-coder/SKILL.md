---
name: auto-coder
description: "Spec-driven 自主开发 Agent。读取 PROJECT_SPEC.md，定位下一个待实现任务，按规范架构编码、测试（最多 3 轮自修复），持久化进度。Use when user says 'auto code', '自动开发', '自动写代码', 'auto dev', '一键开发', 'autopilot', '继续开发', or wants fully automated spec-to-code workflow."
---

# Auto Coder

One trigger completes **read spec → find task → code → test → persist progress**.

Optional: append task ID (`auto code M2-3`) or `--no-commit` to skip git commit.

---

## Pipeline

```
Pre-check → Sync Spec → Find Task → Implement → Test (≤3 fix rounds) → Persist
```

### 0. Pre-check

Before writing any code:

1. **Is the SPEC up to date?** — Read the task description in the schedule chapter. Check if the feature section has enough detail.
2. **Need tech research first?** — If the task involves new algorithm, new dependency, architecture pattern, or user-facing design → **STOP and trigger tech-researcher first**.
3. **Has the user confirmed the approach?** — SPEC must be updated with confirmed approach before coding.

```
Need research? ──YES──→ tech-researcher → user confirms → update SPEC → continue
       │
       NO → Sync Spec → Find Task → ...
```

### 1. Sync Spec

If `references/` directory exists with chapter files, check if they need re-syncing from `PROJECT_SPEC.md`. Otherwise, read `PROJECT_SPEC.md` directly to get task statuses.

Task markers:

| Marker | Status |
|--------|--------|
| `✅` | Completed |
| `🔧` | Needs optimization |
| `📋` | Not yet implemented |

### 2. Find Task

Pick the first `🔧` task, then the first `📋`. If user specified a task ID, use that directly.

Quick-check predecessor artifacts exist (file-level only). On mismatch, log warning and continue — only stop if the target task itself is blocked.

### 3. Implement

1. **Read relevant spec sections**: architecture, tech stack, testing conventions
2. **Extract** from spec: inputs/outputs, design principles, file list, acceptance criteria
3. **Plan** files to create/modify before writing any code
4. **Code** following project conventions:
   - Treat spec as single source of truth
   - Use project config constants, never hardcode paths
   - Match existing codebase patterns (language conventions, architecture style)
   - Follow the error handling pattern of the project (Result type / exceptions / etc.)
   - Use DI pattern established in the project
5. **Write tests** alongside code:
   - Mock external deps (LLM, DB, external APIs)
   - Tests mirror `src/` structure
6. **Self-review** before running tests

### 4. Test & Auto-Fix

```
Round 0..2:
  Run test suite + type check
  If pass → go to step 5
  If fail → analyze error, apply fix, re-run

Round 3 still failing → STOP, show failure report to user
```

### 5. Persist

1. **Update `PROJECT_SPEC.md`**: change task status `📋` → `✅`
2. **Show summary & ask**:

```
✅ [M2-3] {task name} — done
   Files: {created/modified files}
   Tests: {pass count}/{total count} passed
   Commit message: {suggested commit message}

   "commit" → git add + commit
   "skip"   → end
   "next"   → commit + start next task
```

On "next", loop back to step 1.

---

## Spec Chapter Reference Map

For large projects, split SPEC into chapter files under `references/` for efficient loading:

| File | Content | When to Read |
|------|---------|-------------|
| `01-overview.md` | Project overview & goals | First task or project context |
| `02-features.md` | Feature specifications | Implementing feature tasks |
| `03-tech-stack.md` | Tech stack & dependencies | Choosing libraries/patterns |
| `04-testing.md` | Testing conventions | Writing tests |
| `05-architecture.md` | Architecture & module design | Creating/modifying modules |
| `06-schedule.md` | Task schedule & status | Every cycle |
| `07-future.md` | Future roadmap | Planning or assessing scope |

Use a sync script to split `PROJECT_SPEC.md` by chapter headers into these files. Re-sync when the SPEC changes.
