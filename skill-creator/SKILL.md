---
name: skill-creator
description: Guide for creating effective agent skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends the agent's capabilities with specialized knowledge, workflows, or tool integrations. Use when user says "create skill", "new skill", "build a skill", "update skill", or asks to make a reusable capability package.
---

# Skill Creator

This skill provides guidance for creating effective skills.

## About Skills

Skills are modular, self-contained packages that extend the agent's capabilities by providing specialized knowledge, workflows, and tools.

### What Skills Provide

1. Specialized workflows - Multi-step procedures for specific domains
2. Tool integrations - Instructions for working with specific file formats or APIs
3. Domain expertise - Company-specific knowledge, schemas, business logic
4. Bundled resources - Scripts, references, and assets for complex and repetitive tasks

## Core Principles

### Concise is Key

The context window is a public good. **Default assumption: The agent is already very smart.** Only add context the agent doesn't already have.

### Set Appropriate Degrees of Freedom

- **High freedom (text instructions)**: Multiple valid approaches, context-dependent
- **Medium freedom (pseudocode/scripts with params)**: Preferred pattern, some variation
- **Low freedom (specific scripts)**: Fragile operations, consistency critical

### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/     - Executable code
    ├── references/  - Documentation loaded into context as needed
    └── assets/      - Files used in output (templates, icons, fonts)
```

#### SKILL.md Frontmatter

- `name`: lowercase, hyphens for spaces
- `description`: Primary triggering mechanism. Include **what** the skill does AND **when** to use it.

#### Bundled Resources

- **scripts/**: Token efficient, deterministic, may execute without reading into context
- **references/**: Keeps SKILL.md lean, loaded only when needed. If large (>10k words), include grep patterns in SKILL.md
- **assets/**: Templates, images, boilerplate — not loaded into context, used in output

#### What NOT to Include

No README.md, INSTALLATION_GUIDE.md, CHANGELOG.md, etc. Only files needed for the agent to do the job.

### Progressive Disclosure

1. **Metadata (name + description)** — Always in context (~100 words)
2. **SKILL.md body** — When skill triggers (<5k words)
3. **Bundled resources** — As needed (unlimited)

Keep SKILL.md under 500 lines. Split into references when approaching this limit.

## Skill Creation Process

### Step 1: Understand with Concrete Examples

Ask: "What functionality?", "Examples of use?", "Trigger phrases?"

### Step 2: Plan Reusable Contents

Analyze each example: what scripts, references, and assets would help when repeating this task?

### Step 3: Initialize

```bash
python skills/skill-creator/scripts/init_skill.py <skill-name> --path skills/
```

### Step 4: Edit the Skill

Consult:
- [references/workflows.md](references/workflows.md) for multi-step processes
- [references/output-patterns.md](references/output-patterns.md) for output format patterns

Write SKILL.md with imperative/infinitive form. Start with reusable resources, then update SKILL.md.

### Step 5: Iterate

Use the skill on real tasks → Notice struggles → Update → Test again.
