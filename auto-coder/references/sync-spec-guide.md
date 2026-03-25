# Spec Sync Guide

将 `PROJECT_SPEC.md` 按章节拆分为独立文件，便于 agent 按需加载而非每次读取完整 SPEC。

## 拆分规则

按 `## N.` 级别的 Markdown 标题拆分：

| 章节标题匹配 | 输出文件 |
|-------------|---------|
| `## 1.` | `references/01-overview.md` |
| `## 2.` | `references/02-features.md` |
| `## 3.` | `references/03-tech-stack.md` |
| `## 4.` | `references/04-testing.md` |
| `## 5.` | `references/05-architecture.md` |
| `## 6.` | `references/06-schedule.md` |
| `## 7.` | `references/07-future.md` |

## 同步脚本示例（Python）

```python
#!/usr/bin/env python3
"""Split PROJECT_SPEC.md into chapter-based reference files."""

import hashlib
import re
from pathlib import Path

SPEC_FILE = "PROJECT_SPEC.md"
OUTPUT_DIR = Path(".claude/skills/auto-coder/references")
HASH_FILE = OUTPUT_DIR / ".spec_hash"

CHAPTER_MAP = {
    "1": "01-overview.md",
    "2": "02-features.md",
    "3": "03-tech-stack.md",
    "4": "04-testing.md",
    "5": "05-architecture.md",
    "6": "06-schedule.md",
    "7": "07-future.md",
}

def main():
    spec = Path(SPEC_FILE).read_text(encoding="utf-8")
    current_hash = hashlib.sha256(spec.encode()).hexdigest()

    if HASH_FILE.exists() and HASH_FILE.read_text().strip() == current_hash:
        print("SPEC unchanged, skipping sync.")
        return

    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    chunks = re.split(r"(?=^## \d+\.)", spec, flags=re.MULTILINE)

    for chunk in chunks:
        match = re.match(r"^## (\d+)\.", chunk)
        if match and match.group(1) in CHAPTER_MAP:
            filename = CHAPTER_MAP[match.group(1)]
            (OUTPUT_DIR / filename).write_text(chunk, encoding="utf-8")

    HASH_FILE.write_text(current_hash)
    print(f"Synced {len(CHAPTER_MAP)} chapters.")

if __name__ == "__main__":
    main()
```

## 使用方式

```bash
python3 scripts/sync_spec.py          # 增量同步（hash 不变则跳过）
python3 scripts/sync_spec.py --force  # 强制重新同步
```

根据项目实际路径调整 `SPEC_FILE` 和 `OUTPUT_DIR`。
