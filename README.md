# 🤖 Ayan's Agent Skills

A personal collection of reusable AI agent skills following the [Agent Skills open standard](https://agentskills.io).

## 📦 Skills

| Skill | Description |
|-------|-------------|
| [`full-stack-nextjs`](./full-stack-nextjs/) | Production-ready full-stack Next.js — components, auth, database, API routes, performance & error handling |

## 🚀 Install

```bash
# All skills
npx skills add AyanBiswas/agent-skills

# One specific skill
npx skills add AyanBiswas/agent-skills --skill full-stack-nextjs

# See what's available
npx skills add AyanBiswas/agent-skills --list
```

## 📁 Structure (per skill)

```
skill-name/
├── SKILL.md          # Required: YAML frontmatter + instructions
├── references/       # Detailed domain docs (loaded on-demand)
├── scripts/          # Helper scripts
└── assets/           # Templates & data
```

## 📖 Resources

- [Agent Skills Spec](https://agentskills.io/specification)
- [Best Practices](https://agentskills.io/skill-creation/best-practices)
