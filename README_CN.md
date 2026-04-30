# Course Builder — 知识到课件的全自动流水线

> 一句话：你说主题，它搜知识、整资料、写脚本、做PPT，全流程搞定。

---

## 这是什么

Course Builder 是一个 AI agent 技能（skill），把"找资料→整知识→写微课脚本→做PPT"整条链路自动化了。适用于 Claude Code、OpenCode、Trae 等支持 skill/指令文件的 vibe coding 工具。你说一句"帮我找xxx的资料做成课件"，它就会：

1. **收集知识** —— 网上搜 + 本地 raw/ 和 wiki/ 文件夹内搜，整理成结构化 md 存入 `raw/`
2. **融合到wiki** —— 新知识与已有知识体系合并，建立 Obsidian 双向 `[[链接]]`
3. **设计脚本方案** —— 帮你规划多集系列微课（连续剧式、由浅入深），等你审批
4. **生成脚本** —— 一集一个脚本md，含解说词、画面设计、时长、金句
5. **做PPT**（可选）—— 一个脚本对应一个PPT，可依次做也可并行做，改到你满意

---

## 谁适合用

- **企业内训师**：需要把业务知识快速开发成系列微课的
- **业务专家**：肚子里有经验但不知道怎么整理成课程的
- **电力/电网行业从业者**：本项目面向国网课件开发场景，但工作流本身不限于电力行业
- **经常要做知识整理和课程开发的人**：省去从零搜集、整理、设计脚本的重复劳动

---

## 项目目录结构

```
课件制作/
├── .claude/skills/course-builder/   # ← 本技能文件
│   └── SKILL.md
├── raw/                             # 原始知识库（按主题分文件夹）
│   └── xxx原始知识/               # 例如：配网故障处置原始知识/
│       ├── 01-核心概念与定义.md
│       ├── 02-关键原理与机制.md
│       └── ...
├── wiki/                            # Obsidian 知识图谱
│   ├── 00-课程知识体系总览.md         # 知识体系总目录
│   ├── 01-xxx.md                    # 各模块知识条目
│   └── ...                          # 所有条目通过 [[wikilink]] 互相关联
├── 脚本/                             # 微课脚本
│   ├── 脚本参考/                     # 已有的脚本格式参考
│   └── xxx微课脚本/               # 例如：配网故障处置微课脚本/
│       ├── 第1讲-xxx.md
│       ├── 第2讲-xxx.md
│       └── ...
├── Clippings/                       # 微课设计原则（本项目核心参考）
│   ├── 01-微课堂设计核心原则与质量标准.md
│   ├── 02-微课脚本编写与内容组织.md
│   ├── 03-微课多媒体设计与制作技巧.md
│   └── 04-微课常见误区与最佳实践.md
└── ppt/                             # PPT 成品
    └── xxx系列微课ppt/            # 例如：配网故障处置系列微课ppt/
        ├── 第1讲-xxx.pptx
        └── ...
```

---

## 依赖项

### 需要安装的配套技能

以下技能需要在你的 AI Coding Agent 中安装，才能使用完整流程：

| 技能 | 用途 | 安装命令 |
|------|------|---------|
| **pptx** | 生成可编辑的 `.pptx` PowerPoint 文件 | Claude Code 内置。OpenCode/Trae 等可通过 `npx skills add anthropics/skills` 安装 |
| **html-ppt-skill** | 生成基于HTML的网页演示文稿（36套主题、31种布局、演讲者模式） | `npx skills add https://github.com/lewislulu/html-ppt-skill` |
| **obsidian-skills** | Obsidian 格式的 markdown 编辑、wikilink、CLI操作（包含5个子技能） | `npx skills add kepano/obsidian-skills` |

> **说明：** pptx 和 html-ppt-skill 二选一即可（对应 Phase 5 的两种PPT生成方式）。obsidian-skills 可选，但推荐安装以更好地管理 wiki 知识库。

### 无需其他依赖

- 不需要额外的 Python 包、Node.js 模块或运行时环境
- 在任何支持 skill/指令文件的 AI Coding Agent 中均可运行（Claude Code、OpenCode、Trae 等）

---

## 快速上手

### 1. 安装配套技能

```bash
# PPT生成（二选一即可）
npx skills add https://github.com/lewislulu/html-ppt-skill

# Wiki管理（可选但推荐）
npx skills add kepano/obsidian-skills

# 说明：pptx 一般为 Claude Code 内置，不需要额外安装
```

### 2. 克隆项目到本地，用 vibe coding 工具打开

```bash
git clone https://github.com/sakura-zero1/course-builder.git
```

把克隆下来的 `course-builder` 文件夹用你的 vibe coding 工具（Claude Code、OpenCode、Trae 等）打开，进入项目目录即可。技能文件放在 `.claude/skills/course-builder/SKILL.md`，AI agent 会自动发现并加载。如果用的是不识别 `.claude/` 目录的工具，把 skill 目录复制到对应工具的路径即可（如 `~/.opencode/skills/`、`~/.trae/skills/`）。

没有其他配置，打开就能用。

> **推荐搭配 Obsidian 使用：** 把本项目文件夹用 [Obsidian](https://obsidian.md) 打开为一个 vault。`wiki/` 里的知识条目都用了 `[[双向链接]]`，Obsidian 的关系图谱和反向链接面板能让你直观地浏览不断增长的知识网络，体验极佳。

### 3. 触发技能

直接说类似下面的话即可触发：

> "帮我找一些配网故障处置的资料，做成课件"

**触发词包括但不限于：** 找资料做成课件、做一个微课、整理成课程、帮我做课件、把这个做成系列课、开发一门微课、做PPT课件、create courseware、make a micro-course...

---

## 工作流程（五大阶段）

```
用户提供主题
        ↓
Phase 1 — 知识收集
  网上搜索 + 本地 raw/ wiki/ 搜索 → 整理为结构化 md → 存入 raw/xxx原始知识/
        ↓
Phase 2 — Wiki融合
  新知识融入 wiki/，建立双向 [[链接]]，更新知识体系总览
        ↓
Phase 3 — 脚本方案设计 ← 必须用户审批
  设计多集方案 → 展示给用户 → 根据反馈反复调整 → 直到用户满意
        ↓
Phase 4 — 脚本生成
  一集一个脚本 md → 存入 脚本/xxx微课脚本/
        ↓
Phase 5 — PPT制作（可选）
  询问用户 → 选择 pptx 或 html-ppt → 一对一生成PPT
  依次制作（一集一集来，每集反馈修改）或 并行制作（全部生成再逐个提意见）
```

---

## 核心设计原则

- **连续剧式叙事**：脚本之间像电视剧，层层递进，由简到难，前一集为后一集铺垫
- **一课一点**：每集聚焦一个知识点，5-10分钟，不贪多
- **三幕结构**：导入（设悬念）→ 内容讲授 → 总结（金句打包）
- **"输出→反馈→优化"**：每个产出阶段都要等用户反馈，不擅自推进
- **集数控制**：≥10集时自动询问用户是否压缩

---

## 用户交互规则

| 规则 | 说明 |
|------|------|
| **审批关卡** | Phase 3 脚本方案必须用户说"可以"后才能进入 Phase 4 |
| **PPT精准修改** | 一个脚本 = 一个PPT，用户说"第X讲PPT改xxx"时只改那一集，绝不改错 |
| **状态保持** | 用户说"不做PPT"不算结束，后续随时说"把脚本做成PPT"即可继续 |
| **用户说了算** | PPT工具选择、依次还是并行制作，每次都问用户，不做自动决策 |

---

## 常见问题

**Q: 我需要同时装 pptx 和 html-ppt-skill 吗？**
A: 不需要，二选一。pptx 产出可编辑的 PowerPoint 文件，html-ppt-skill 产出浏览器播放的网页演示（带键盘翻页和演讲者模式）。

**Q: 这个技能只能做电力行业的课件吗？**
A: 不是。工作流本身与行业无关。Clippings/ 里的设计原则是通用微课开发方法论，什么主题都适用。

**Q: 网上搜不到足够资料怎么办？**
A: 技能也会搜索本地 `raw/` 和 `wiki/` 目录。你可以提前把相关文档放到这些目录里，技能会用上。

**Q: 脚本生成完了想再加一集怎么办？**
A: 直接说"帮我在xxx系列里加一集关于xxx的内容"，它会追加到已有的系列里。

**Q: 能不能直接从已有脚本开始做PPT？**
A: 可以。说"把xxx的脚本做成PPT"，技能会定位到已有脚本文件夹，直接进入 Phase 5。

**Q: 并行做PPT时，我说"第3讲封面太丑了改一下"，会不会改错文件？**
A: 不会。技能会先确认你说的是哪一集，然后只修改那一个PPT文件。
