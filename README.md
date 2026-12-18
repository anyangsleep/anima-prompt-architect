# Anima Prompt Architect

[中文说明](#中文说明) | [English](#english)

> **中文：** 把模糊描述、散乱标签、自然语言镜头或局部修改需求，变成可直接粘贴到 ComfyUI Anima 工作流的全英文生产级提示词。
>
> **English:** Turn vague descriptions, scattered tags, shot ideas, or partial edits into production-grade English prompts that can be pasted directly into a ComfyUI Anima workflow.

一个面向 AI 图像提示词工程的 Agent Skill，适用于 Claude Code、Codex 以及任何支持 `SKILL.md`（Agent Skills）规范的 agent 环境。

---

## 中文说明

### 这是什么

`anima-prompt-architect` 不是一个简单的“提示词润色模板”。它在生成最终提示词前，强制 agent 完成一整套视觉设计与工程化取舍，并在交付前执行五门终检：

- **画面核心识别**：先锁定 1–3 个失去就让画面不成立的锚点（身份、核心动作/接触、关键表情/视线、关键道具、POV 或决定性瞬间、核心光色关系）。
- **视觉设计优先**：先确定镜头意图、焦点层级、构图动势、光色设计与决定性瞬间，再分配标签和细节预算。
- **双通道路由**：标签负责稳定识别，自然语言镜头段负责“谁、在哪、对谁、怎样发生”；核心锚点允许受保护重复，非核心重复才删除。
- **版本适配**：支持 Anima 的 `Base`、`Aesthetic`、`Turbo` 及未知版本，不同版本的质量词、score 标签与负面词策略不同。
- **三种工作模式**：`generate`（从零构建）、`edit`（局部改写）、`clean`（标签清洗，修复重复、冲突、无效别名、非标签散文等）。
- **交付前五门（P0 终检）**：标签合法性 → 职责分配与受保护重复 → 跨区域一致 → 摄影兼容 → 信息增益，任何一门不过就回退重写。
- **输出契约**：默认只输出两段正文——逗号分隔的正向标签段 + 经过视觉设计的英文镜头段（通常 3–5 句，复杂场景 4–6 句）；需要时追加最小的 `Negative:` 行。最终可复制区域必须全英文。

覆盖场景包括：全新生成、局部改写、标签清洗、多人关系、POV 第一人称、玻璃反射、复杂构图、物理与光学冲突消解、非人物场景（建筑/静物/文字海报）等。

### 安装

把整个 `anima-prompt-architect` 目录放到你所使用 agent 的 skills 目录下即可。SKILL.md 会通过相对路径读取 `references/` 下的文件，**请保持目录结构完整**。

**DeepSeek Harness (DSH)**

```powershell
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.dsh\skills\anima-prompt-architect"
```

**Claude Code**

```powershell
# 用户级（所有项目可用）
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.claude\skills\anima-prompt-architect"

# 或项目级
git clone https://github.com/anyangsleep/anima-prompt-architect.git ".claude\skills\anima-prompt-architect"
```

**Codex / OpenAI Agents**

```powershell
# 用户级
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.agents\skills\anima-prompt-architect"

# 或项目级
git clone https://github.com/anyangsleep/anima-prompt-architect.git ".agents\skills\anima-prompt-architect"
```

> 部分 Codex 版本与安装器也会扫描 `~/.codex/skills/`，两个位置都可以放置。

macOS / Linux 下把路径换成 `~/.dsh/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/` 即可。

仓库中的 `agents/openai.yaml` 是 OpenAI/Codex 的界面元数据（显示名、图标、隐式调用策略），不改变技能行为；其他 agent 会忽略它。

### 使用

通过显式名称调用，或直接描述任务让 agent 根据 description 自动触发：

```text
使用 $anima-prompt-architect，把下面这段话整理成可直接粘贴到 ComfyUI 的 Anima 提示词：
雨夜车站，一个女孩坐在长椅上低头看手机，冷蓝色环境里一束暖黄站台灯罩住她。
```

```text
用 anima-prompt-architect 清洗这段标签：1girl, solo, sitting, long_hair, sitting, ...
```

```text
用 anima-prompt-architect 做局部改写：保持人物、构图和光线不变，只把手里的咖啡杯换成透明玻璃杯。
```

输出示例（两段式，可直接复制）：

```text
masterpiece, best quality, 1girl, solo, sitting, long hair, ...
A quiet night train platform ... (visual-designed shot description)
```

### 目录结构

```text
anima-prompt-architect/
├── SKILL.md                              # 技能主文件：工作模式、固定管线、路由规则、五门终检
├── agents/openai.yaml                    # OpenAI/Codex 界面元数据
├── assets/icon.svg                       # 技能图标
└── references/
    ├── core-content-and-redundancy.md    # 画面核心、通道路由、受保护重复、场景适配矩阵
    ├── engineering-workflow.md           # 工程化工作流与判定表
    ├── final-lint.md                     # 五门终检完整判定表与兼容矩阵
    ├── focal-hierarchy.md                # 焦点竞争、F0/F1/F2、镜头短语拆解
    ├── tag-normalization.md              # 标签置信度 C1/C2/C3 与语义等价
    ├── examples.md                       # 完整示例
    ├── regression-eval.md                # 回归评测协议
    └── layers/                           # 01–15 层面的写入门槛与默认处理
        ├── 01-quality-meta.md
        ├── ...
        └── 15-negative-constraints.md
```

### 工作原理

固定管线：抽取并锁定 P0 需求 → 建立语义中间层 → 建立空间证据 → 选择唯一镜头 → 识别画面核心并做视觉设计 → 输出两段 → 执行最终验收。

其中“画面核心锚点”不会被信息增益检查误删，“精确归属、接触位置、光源关系、复杂景深层”由自然语言镜头段承担。所有稳定性规则、冲突处理优先级与输出契约详见 [SKILL.md](SKILL.md)。

### 贡献

欢迎 issue 和 PR：补充 Anima 版本差异、新增失效标签案例、扩展回归评测集或完善示例。提交前请先阅读 `references/regression-eval.md`，并尽量附上可复现的输入与期望输出。

### 许可证

[MIT](LICENSE) © 2026 anyangsleep

---

## English

### What it is

`anima-prompt-architect` is an Agent Skill for writing production-grade prompts for **ComfyUI Anima** image workflows. It is not a generic prompt paraphraser: before emitting a prompt, the agent must lock the user's hard constraints, design the image (shot thesis, focal hierarchy, composition, light and palette, decisive moment), route each fact to the right channel, and pass five delivery gates.

Key features:

- **Core-content first** — identifies 1–3 anchors without which the image fails, and protects them from over-deduplication.
- **Visual design before tags** — composition, camera intent, light and color are decided before detail budget is spent.
- **Dual-channel routing** — tags stabilize identity; a natural-language shot description carries ownership, interaction, spatial evidence and optical effects.
- **Version-aware** — policies for Anima Base, Aesthetic, Turbo and unknown versions.
- **Three modes** — `generate`, `edit`, and `clean`.
- **Five delivery gates (P0)** — tag validity, responsibility & protected repetition, cross-region consistency, photographic compatibility, and information gain. Fail any gate → revert and rewrite.
- **Output contract** — a comma-separated English tag line plus a visually-designed English shot paragraph (3–5 sentences, 4–6 for complex scenes), optionally followed by a minimal `Negative:` line. The copyable region is always English.

It handles multi-person scenes, POV, glass reflections, complex composition, conflict resolution, and non-character scenes (architecture, still life, typography/posters).

### Installation

Clone the folder into your agent's skills directory. Keep the whole directory intact — `SKILL.md` reads `references/` via relative paths.

- **DSH:** `~/.dsh/skills/anima-prompt-architect/`
- **Claude Code:** `~/.claude/skills/anima-prompt-architect/` (user) or `.claude/skills/anima-prompt-architect/` (project)
- **Codex / OpenAI agents:** `~/.agents/skills/anima-prompt-architect/` (user) or `.agents/skills/anima-prompt-architect/` (project). Some Codex versions and installers also scan `~/.codex/skills/`.

```bash
git clone https://github.com/anyangsleep/anima-prompt-architect.git ~/.agents/skills/anima-prompt-architect
```

`agents/openai.yaml` only supplies OpenAI/Codex UI metadata (display name, icon, implicit invocation policy); other agents ignore it.

### Usage

Invoke it by name, or let the agent trigger it from the description:

```text
Use $anima-prompt-architect to turn this into a ComfyUI Anima prompt:
A rainy night train platform, a girl sits on a bench looking at her phone,
cold blue ambient light with a single warm lamp pooling around her.
```

Modes: `generate` (default), `edit` (preserve everything not asked to change), `clean` (dedupe, resolve conflicts, fix invalid tags/aliases, version issues without adding content).

### License

[MIT](LICENSE) © 2026 anyangsleep
