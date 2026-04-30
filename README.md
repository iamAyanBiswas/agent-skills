# 🤖 Ayan's Agent Skills

A personal collection of reusable AI agent skills following the [Agent Skills open standard](https://agentskills.io).

## 📦 Skills

> Skills will be added here.

## 🚀 Install a skill

```bash
# Install all skills
npx skills add AyanBiswas/agent-skills

# Install a specific skill only
npx skills add AyanBiswas/agent-skills --skill <skill-name>

# List available skills without installing
npx skills add AyanBiswas/agent-skills --list
```

## 📁 Structure (per skill)

```
skill-name/
├── SKILL.md        # Required: YAML frontmatter + instructions
├── scripts/        # Optional: helper scripts
├── references/     # Optional: detailed docs
└── assets/         # Optional: templates & data
```

## 📖 Resources

- [Agent Skills Spec](https://agentskills.io/specification)
- [Best Practices](https://agentskills.io/skill-creation/best-practices)
