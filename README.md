# Anima Prompt Architect

[中文说明](#中文说明) | [English](#english)

> **中文：** 把模糊描述、散乱标签、自然语言镜头、局部修改或实际生图反馈，变成可直接粘贴到 ComfyUI Anima 工作流的全英文提示词。
>
> **English:** Turn vague descriptions, scattered tags, shot ideas, partial edits, or generated-image feedback into production-grade English prompts for ComfyUI Anima workflows.

一个面向 Anima 的 Agent Skill，适用于 Claude Code、Codex、DSH 及任何支持 `SKILL.md` 规范的 agent 环境。它先做视觉设计，再经过显式的**模型可执行性编译**，最后才分配标签与自然语言。

---

## 中文说明

### 核心变化

这不是“让提示词更长”的版本。执行编译层会在最终输出前检查空间拓扑、透明边界、效果作用域、人物/家具尺度、交互竞争和标签的实际生成倾向；发现高风险时，它可以回退到视觉设计，修改非核心实体、交互方式、空间布局或视觉证据，但不能改动用户 P0。

- **用户需求锁**：抽取并保留数量、身份、核心动作/接触、视角、画幅、必须出现/排除项和用户冻结的专用 token。
- **视觉设计优先**：视觉命题、画面核心、F0/F1/F2、构图动势、镜头意图、光色和决定性瞬间先于标签数量。
- **模型执行编译**：单一世界、边界完整、效果作用域、尺度透视、交互竞争、执行负担、标签适配。
- **信息通道路由**：标签负责识别，自然语言负责拥有者、空间、关系、动作结果、光路和作用域；核心锚点允许受保护重复。
- **标签置信度 C1/C2/C3**：区分显式 token、可靠候选和不确定短语；不伪造词表检查，不引用未采集的使用量或成功率。
- **两种执行审查结果**：合法的标签仍可能不适合当前场景；有具体冲突时，删除非必要标签、换表达、迁移到自然语言或重构场景，而不是追求标签覆盖率；未经验证的抽象风险不自动触发删除。
- **工作模式**：`generate`、`edit`、`clean`、`diagnose`、`repair`。实图反馈不再被迫塞进 edit。
- **复杂度路由**：Simple 仍完成视觉设计、标签与 P0 检查；只有 Full 场景才加载执行模型并做完整拓扑、尺度、交互和摄影审查。`edit` 不会因为局部修改自动重设计整张图。
- **适用终检 + 需求保真审计**：标签合法性与适配、职责与受保护重复、单一世界执行、摄影与视觉层级、信息增益与输出契约；按模式与复杂度执行适用范围，之后逐项回读 P0。
- **版本适配**：Base、Aesthetic、Turbo、未知版本的质量、score、权重、画师和 Negative 策略。
- **回归协议**：区分提示词文本质量（A）、跨 LLM 稳定性（B）和实际 Anima 图像执行（C）；提供受控消融协议，并禁止把未运行的测试写成已验证结果。
- **输出契约**：英文标签段 + 英文镜头段；需要时追加最小 `Negative:` 行。最终复制区全英文。

### 覆盖场景

全新生成、局部改写、标签清洗、多人关系、POV、复杂构图、透明玻璃内外空间、局部雨/蒸汽/反射、相似道具、人物与家具比例、复杂前景遮挡、环境/建筑、静物/材质、文字/海报、纯氛围，以及实际生成图的诊断与修复。

### 安装

把整个 `anima-prompt-architect` 目录放到 agent 的 skills 目录；SKILL.md 通过相对路径读取 `references/`，请保持目录完整。

**DeepSeek Harness (DSH)**

```powershell
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.dsh\skills\anima-prompt-architect"
```

**Claude Code**

```powershell
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.claude\skills\anima-prompt-architect"
```

**Codex / OpenAI Agents**

```powershell
git clone https://github.com/anyangsleep/anima-prompt-architect.git "$env:USERPROFILE\.agents\skills\anima-prompt-architect"
```

macOS / Linux 换成 `~/.dsh/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/`。仓库中的 `agents/openai.yaml` 只是 OpenAI/Codex 的界面元数据。

### 使用

```text
使用 $anima-prompt-architect，把下面这段整理成可直接粘贴到 ComfyUI 的 Anima 提示词：
雨夜，从街边透过玻璃窗看一家小咖啡馆。店内干燥，一个女孩坐在靠窗高脚凳上捧着白瓷杯，窗外有雨，玻璃上有节制的街灯反射。
```

```text
用 anima-prompt-architect 做局部改写：保持人物、构图和光线不变，只把饮料换成热咖啡。
```

```text
这是提示词和一张生成图。用 anima-prompt-architect 诊断为什么人物看起来在室外、手臂却穿过玻璃，并给出最小修复。
```

### 目录结构

```text
anima-prompt-architect/
├── SKILL.md                              # 工作模式、固定管线、输出契约、权威顺序
├── README.md
├── CHANGELOG.md                          # 审查、重构、测试与未验证边界
├── agents/openai.yaml
├── assets/icon.svg
└── references/
    ├── visual-design.md                  # 视觉设计、焦点、构图、相机栈
    ├── execution-model.md                # 单一世界、边界、效果、尺度、交互、标签适配
    ├── channel-routing.md                # 核心锚点、通道路由、受保护重复、删除测试
    ├── tag-normalization.md              # C1/C2/C3、语义等价、标签语法
    ├── diagnose-repair.md                # 实图诊断与最小修复
    ├── final-review.md                   # 按复杂度/模式适用的终检与最终 P0 保真
    ├── layers.md                         # 十五层面的专属专业知识
    ├── examples.md                       # 设计示例
    └── regression-eval.md                # A/B/C 回归与消融协议
```

### 工作原理

固定管线：需求锁 → 语义模型 → 视觉设计 → 执行编译 → 通道分配 → 成稿 → 适用终检 + P0 保真审计。

视觉设计不会因为有执行风险就被删成普通肖像；执行编译只处理具体的空间/效果/尺度/交互冲突。用户明确要求的复杂构图、层次和艺术表现力仍然是设计目标。

Anima 的标签分区、大小写、`score_N`、`@artist`、权重语法等遵循官方模型卡（[CircleStone-Labs/Anima](https://huggingface.co/circlestone-labs/Anima)）。具体词表覆盖仍以当前 profile 为准；本 Skill 不附带完整词表，也不虚构词表证据。

### 验证边界

本仓库不附带 Anima 运行时，也没有不同 LLM 的测试台。能在此仓库内做的是静态文本回归；实际生图与跨模型稳定性需要外部环境，并按 `references/regression-eval.md` 记录模型版本、工作流、参数和种子。未执行的测试不会写成已通过。首次本地 Base pilot 与静态回归的实际结果、限制和未验证项见 [CHANGELOG.md](CHANGELOG.md)；它只是探索性样本，不是对所有版本或提示词的验证。

### 贡献

欢迎 issue/PR：补充 Anima 版本差异、受控实图结果、失效案例、标签适配证据和回归样例。提交前请阅读 `references/regression-eval.md`，区分观察事实、工作假设和未验证结论。

### 许可证

[MIT](LICENSE) © 2026 anyangsleep

---

## English

### What it is

`anima-prompt-architect` is an Agent Skill for writing production-grade prompts for **ComfyUI Anima**. It designs the image first, runs an explicit **model-executability compilation** step, and only then assigns tags and natural language. It is not a prompt paraphraser and does not trade visual ambition for generic safety.

Key capabilities:

- **Requirement lock** for quantity, identity, core action/contact, viewpoint, frame, required/excluded content, and user-frozen special tokens.
- **Visual design first**: shot thesis, 1–3 core anchors, F0/F1/F2 focal hierarchy, compositional device, camera intent, light/palette, and a decisive visible moment.
- **Executability compiler**: single-world topology, transparent/reflective boundaries, effect scope, scale and perspective, interaction competition, execution pressure, and tag fitness.
- **Channel routing**: tags for stable recognition; natural language for ownership, space, relations, action results, light paths and scope. Core anchors may be intentionally repeated; non-core repetition is removed.
- **C1/C2/C3 tag confidence**: explicit tokens, supported candidates, and uncertain phrases are kept distinct. No fabricated vocabulary checks, usage statistics, or success rates.
- **Execution-aware tag decisions**: a legal tag can still be wrong for the scene. When there is a concrete conflict, remove non-essential tags, replace them with precise visual language, migrate semantics to natural language, or redesign the shot while preserving the user's meaning; unverified abstract risk does not trigger automatic deletion.
- **Modes**: `generate`, `edit`, `clean`, `diagnose`, `repair`.
- **Complexity routing**: simple scenes still get visual design, tag and P0 checks; only Full scenes load the execution model and full topology/scale/interaction/photography review. Local edits do not trigger a full redesign.
- **Applicable final gates + P0 fidelity audit**: tag validity/fit, responsibility/protected repetition, single-world execution, camera/visual hierarchy, information gain/output contract, executed to the depth required by mode and complexity, then item-by-item fidelity to the locked requirement.
- **Version profiles**: Base, Aesthetic, Turbo, unknown.
- **Regression protocol** covering A (prompt text quality), B (cross-LLM stability), and C (actual Anima image execution), with controlled ablation protocols and explicit unverified boundaries.
- **Output contract**: English tag line + English shot paragraph; a minimal `Negative:` line only when needed. Copyable region is English-only.

### Modes

- `generate`: build from vague concepts or tags, actively designing non-core environment, furniture, secondary props and atmosphere.
- `edit`: change only the named field and necessary dependents; do not redesign the shot.
- `clean`: deduplicate, resolve conflicts, fix invalid/invisible tags without adding content.
- `diagnose`: analyze a prompt and an actual generated image without silently rewriting.
- `repair`: diagnose, then make the smallest effective change; only rework failure-related non-core scene expression when local patches cannot resolve the failure, never silently replace P0 or the overall visual concept.

### Install and layout

Copy the folder into your agent's skills directory. Keep `references/` intact. The directory layout and install commands in the Chinese section apply to both languages.

### Validation boundary

No Anima runtime and no multi-LLM test harness are bundled. The repository supports static review and can prepare controlled protocols; actual image execution must be recorded with model version, workflow, settings, seeds and outputs. Results are not claimed until they are actually run. See [references/regression-eval.md](references/regression-eval.md) and [CHANGELOG.md](CHANGELOG.md) for the first static/pilot results and their limits.

### License

[MIT](LICENSE) © 2026 anyangsleep
