# Claude Skills Collection

> **4,258 Claude Code skills** — curated from the best public repositories, organized and ready to install.

This is a personal archive of Claude Code skills collected from GitHub. All skills are compatible with Claude Code CLI and can be activated by copying to `~/.claude/skills/`.

---

## Quick Install

```bash
# Install all skills at once
find ./SKILL -name "SKILL.md" -exec dirname {} \; | while read dir; do
  cp -r "$dir" ~/.claude/skills/
done
```

Or install from a specific folder:

```bash
cp -r ./ECC/* ~/.claude/skills/
```

---

## Collection Overview

| Folder | Skills | Description |
|--------|--------|-------------|
| [alirezarezvani-claude-skills](./alirezarezvani-claude-skills/) | **1,321** | Largest collection — automation, dev, business, AI |
| [awesome-claude-skills 2](./awesome-claude-skills%202/) | **864** | Curated awesome list of Claude skills |
| [ECC](./ECC/) | **773** | Enterprise Claude Code — professional-grade skills |
| [claude-skills](./claude-skills/) | **540** | General-purpose skill collection |
| [rmyndharis-antigravity-skills](./rmyndharis-antigravity-skills/) | **305** | Antigravity skills — advanced workflows |
| [claude-skills-vault](./claude-skills-vault/) | **75** | Vault collection — specialized skills |
| [claude-trading-skills](./claude-trading-skills/) | **72** | Trading, finance, market analysis skills |
| [jeffallan-claude-skills](./jeffallan-claude-skills/) | **66** | Developer-focused skills |
| [daymade-claude-code-skills](./daymade-claude-code-skills/) | **55** | Code-focused skills by daymade |
| [marketingskills](./marketingskills/) | **36** | Marketing, SEO, content skills |
| [extra-skills](./extra-skills/) | **32** | Extra skills not in other repos |
| [data-analytics-skills](./data-analytics-skills/) | **31** | Data analysis & analytics |
| [anthropics-skills](./anthropics-skills/) | **18** | Official Anthropic skills |
| [oh-my-claudecode](./oh-my-claudecode/) | **38** | Oh-my-zsh style Claude skills |
| [Understand-Anything](./Understand-Anything/) | **8** | Deep understanding skills |
| [taste-skill](./taste-skill/) | **8** | Taste & aesthetic skills |
| [academic-research-skills](./academic-research-skills/) | **4** | Academic research workflows |
| [ai-website-cloner-template](./ai-website-cloner-template/) | **3** | Website cloning skills |
| [skillx](./skillx/) | **2** | Skill templates |
| [notebooklm-research](./notebooklm-research/) | **1** | NotebookLM research integration |
| [notebooklm-skill](./notebooklm-skill/) | **1** | NotebookLM skill |
| [notebooklm-youtube](./notebooklm-youtube/) | **1** | NotebookLM YouTube integration |
| [omni-processor](./omni-processor/) | **1** | Omni file processor |
| [prompt-master](./prompt-master/) | **1** | Prompt mastery skill |
| [andrej-karpathy-skills](./andrej-karpathy-skills/) | **1** | Karpathy-style coding skill |
| [ui-ux-pro-max](./ui-ux-pro-max/) | **1** | Pro-level UI/UX design skill |

**Total: 4,258 SKILL.md files across 26 repos**

---

## Skill Categories

### Development & Engineering
- Backend, frontend, fullstack patterns
- Python, TypeScript, Go, Rust, Kotlin, Swift, Java, C#, PHP, Ruby
- FastAPI, Django, Laravel, Spring Boot, NestJS, Next.js, Vue, React
- Docker, Kubernetes, Terraform, CI/CD, DevOps
- TDD workflows, testing patterns, code review

### AI & Machine Learning
- LLM application development
- RAG implementation & vector databases
- ML pipelines, MLOps, fine-tuning
- Agent design & orchestration
- Prompt engineering & optimization

### Business & Professional
- CEO, CTO, CFO, CMO, CPO advisor skills
- Product management, roadmap, OKR
- Sales, marketing, SEO, content strategy
- Financial analysis, trading, market research
- HR, legal, compliance, GDPR, SOC2, ISO27001

### Automation (500+ integrations)
- Salesforce, HubSpot, Stripe, Shopify
- Slack, Notion, Jira, Linear, Asana
- Google Workspace, Microsoft 365
- 500+ API automation skills (Composio-powered)

### Security
- OWASP, SAST, penetration testing
- Cloud security, secrets management
- Code security review, threat modeling
- Compliance audits

### Data & Analytics
- Data engineering, ETL pipelines
- SQL optimization, database design
- Business intelligence, dashboards
- Statistical analysis

### Trading & Finance
- Stock screening, technical analysis
- Backtesting frameworks
- Market analysis, earnings tracking
- Options strategy, portfolio management

### Research & Writing
- Academic paper writing & review
- Content creation, SEO writing
- Deep research workflows
- NotebookLM integration

### NotebookLM Integration
- Research workflows with NotebookLM
- YouTube content analysis
- Source material processing

---

## How to Use Skills

### 1. Install Claude Code CLI
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Copy skills to active directory
```bash
# Single skill
cp -r ./ECC/some-skill ~/.claude/skills/

# All skills from a folder
cp -r ./alirezarezvani-claude-skills/*/ ~/.claude/skills/

# Everything
find . -name "SKILL.md" -exec sh -c 'cp -r "$(dirname "$1")" ~/.claude/skills/' _ {} \;
```

### 3. Use in Claude Code
```
/skill-name
```

Skills are automatically listed when you type `/` in Claude Code.

---

## Stats

```
Total SKILL.md files:     4,258
Unique skill names:       2,161
Repos collected:             26
Active skills installed:  2,165
```

---

## Sources

All skills collected from public GitHub repositories:

- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- [anthropics/skills](https://github.com/anthropics/skills)
- [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills)
- [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills)
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills)
- And many more...

---

## Owner

**Sadman Rahman Maein** — [@srmaein](https://github.com/srmaein)

> Collected and organized for personal use. All original skills belong to their respective authors.
