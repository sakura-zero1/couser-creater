# Course Builder — Automated Knowledge-to-Courseware Pipeline

> Turn any topic into a multi-episode micro-course series: research → organize → script → PPT, all in one workflow.

---

## What It Does

Course Builder is an AI agent skill that automates the entire journey from raw knowledge to finished courseware. It works with Claude Code, OpenCode, Trae, and other vibe coding tools that support skills/instructions files. You provide a topic (e.g., "distribution network fault handling"), and it:

1. **Collects knowledge** — searches the web + local files, organizes into structured markdown files in `raw/`
2. **Integrates into wiki** — merges new knowledge into the Obsidian wiki with bidirectional `[[wikilinks]]`
3. **Designs a script plan** — creates a multi-episode micro-course plan (TV-series style, progressive difficulty) for your approval
4. **Generates scripts** — produces one detailed script `.md` per episode (with visuals, narration, timing, golden quotes)
5. **Produces PPTs** (optional) — converts scripts into `.pptx` or HTML slide decks, one PPT per episode

---

## Who Is This For

- **Corporate trainers** building internal training courses on technical/operational topics
- **Subject matter experts** who need to turn their knowledge into structured micro-lessons
- **Power grid / utility professionals** (the project was built for State Grid courseware, but the workflow is domain-agnostic)
- **Anyone** who regularly needs to research a topic and produce educational content from it

---

## Project Structure

> **Note:** The `raw/` and `wiki/` folders come pre-populated with sample knowledge about power grid operations (distribution network fault handling, summer peak load management, etc.). Feel free to **clear them out** and replace with your own domain knowledge — that's exactly how you build your own knowledge base and courseware system from scratch.

```
课件制作/
├── .claude/skills/course-builder/   # ← This skill
│   └── SKILL.md
├── raw/                             # Raw knowledge base (per-topic folders)
│   └── xxx原始知识/               # e.g., 配网故障处置原始知识/
│       ├── 01-核心概念与定义.md
│       ├── 02-关键原理与机制.md
│       └── ...
├── wiki/                            # Obsidian knowledge graph
│   ├── 00-课程知识体系总览.md         # Master index
│   ├── 01-xxx.md                    # Topic modules
│   └── ...                          # All interlinked with [[wikilinks]]
├── 脚本/                             # Micro-course scripts
│   ├── 脚本参考/                     # Reference scripts (format examples)
│   └── xxx微课脚本/               # e.g., 配网故障处置微课脚本/
│       ├── 第1讲-xxx.md
│       ├── 第2讲-xxx.md
│       └── ...
├── Clippings/                       # Micro-course design principles
│   ├── 01-微课堂设计核心原则与质量标准.md
│   ├── 02-微课脚本编写与内容组织.md
│   ├── 03-微课多媒体设计与制作技巧.md
│   └── 04-微课常见误区与最佳实践.md
└── ppt/                             # PPT output
    └── xxx系列微课ppt/            # e.g., 配网故障处置系列微课ppt/
        ├── 第1讲-xxx.pptx
        └── ...
```

---

## Dependencies

### Required Skills

These companion skills must be installed in your AI coding agent for the full workflow:

| Skill | Purpose | Install Command |
|-------|---------|-----------------|
| **pptx** | Generate editable `.pptx` PowerPoint files | Built-in with Claude Code. Also available via `npx skills add anthropics/skills` for OpenCode/Trae. |
| **html-ppt-skill** | Generate HTML-based web presentations (36 themes, 31 layouts, presenter mode) | `npx skills add https://github.com/lewislulu/html-ppt-skill` |
| **obsidian-skills** | Obsidian markdown editing, wikilinks, CLI operations | `npx skills add kepano/obsidian-skills` |

> **Note:** pptx and html-ppt-skill are alternatives for Phase 5 (PPT generation). You only need one. obsidian-skills is optional but recommended for wiki management.

### No Other Dependencies

- No Python packages, Node.js modules, or other runtime dependencies
- Works with any AI coding agent that supports skill/instruction files (Claude Code, OpenCode, Trae, etc.)

---

## Quick Start

### 1. Install companion skills

```bash
# PPT generation (pick at least one)
npx skills add https://github.com/lewislulu/html-ppt-skill

# Wiki management (optional but recommended)
npx skills add kepano/obsidian-skills
```

### 2. Clone and open the project

```bash
git clone https://github.com/sakura-zero1/course-builder.git
```

Open the cloned `course-builder` folder in your vibe coding tool (Claude Code, OpenCode, Trae, etc.). That's it — the skill is auto-discovered from `.claude/skills/course-builder/SKILL.md` and ready to use. For non-Claude-Code tools that don't auto-detect `.claude/`, copy or link the skill to the appropriate location (e.g., `~/.opencode/skills/`, `~/.trae/skills/`).

> **Pro tip:** Open this project folder as an [Obsidian](https://obsidian.md) vault. The `wiki/` folder uses `[[bidirectional wikilinks]]`, and Obsidian's graph view and backlink panel make navigating your growing knowledge base a delight.

### 3. Trigger the skill

Say something like:

> "帮我找一些配网故障处置的资料，做成课件"

Or in English:

> "Find materials on distribution network fault handling and create courseware"

**Trigger phrases include:** 找资料做成课件, 做一个微课, 整理成课程, 帮我做课件, 把这个做成系列课, 开发一门微课, create courseware, make a micro-course, build a course series...

---

## Workflow (The 5 Phases)

```
User provides topic
        ↓
Phase 1 — Knowledge Collection
  Web search + local file search → structured .md files → raw/xxx原始知识/
        ↓
Phase 2 — Wiki Integration
  New knowledge merged into wiki/ with bidirectional [[wikilinks]]
        ↓
Phase 3 — Script Plan Design ← REQUIRES USER APPROVAL
  Multi-episode plan designed → presented to user → iterate until approved
        ↓
Phase 4 — Script Generation
  One script .md per episode → 脚本/xxx微课脚本/
        ↓
Phase 5 — PPT Production (optional)
  Ask user → pick pptx or html-ppt → one PPT per script
  Sequential (one at a time, feedback per slide) or Parallel (all at once)
```

---

## Key Design Principles

- **TV-series narrative:** Scripts flow like episodes — progressive, simple-to-complex, each builds on the last
- **One lesson, one point:** Each episode focuses on a single knowledge point, 5–10 minutes
- **三幕结构 (Three-act structure):** Hook → Core Content → Summary + Golden Quote
- **Output → Feedback → Optimize:** Every phase that produces output waits for user feedback before proceeding
- **Episode limit:** If ≥10 episodes, asks user whether to compress

---

## User Interaction Rules

| Rule | Detail |
|------|--------|
| **Approval gate** | Phase 3 script plan MUST be approved before Phase 4 starts |
| **PPT targeting** | One script = one PPT. User feedback on "Episode X" only modifies that episode's PPT |
| **State persistence** | Saying "no PPT for now" doesn't end — state is remembered for later continuation |
| **No auto-decisions** | PPT tool choice and parallel/sequential mode are always asked, never assumed |

---

## FAQ

**Q: Do I need both pptx AND html-ppt-skill?**
A: No. Pick one based on your output preference. pptx gives you editable PowerPoint files. html-ppt-skill gives you browser-based presentations with keyboard navigation and presenter mode.

**Q: Can I use this for topics outside power grid / utilities?**
A: Absolutely. The workflow is domain-agnostic. The Clippings/ design principles are general micro-course best practices.

**Q: What if web search doesn't find enough information?**
A: The skill also searches local `raw/` and `wiki/` directories. You can pre-populate those with documents and the skill will use them.

**Q: Can I add more episodes after scripts are generated?**
A: Yes. Tell Claude to "add a new episode about xxx" and it will append to the existing script series.

**Q: Can I skip straight to PPT from an existing script?**
A: Yes. Say "把xxx的脚本做成PPT" and the skill will locate existing scripts and start from Phase 5.
