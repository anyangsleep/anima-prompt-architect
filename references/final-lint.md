# 交付前五门审查

本文件是最终验收的执行协议。目标是在不降低视觉设计的前提下，提高标签合法性、语言精度和工程可靠性。五门按顺序执行；前一门失败时先修复，不进入下一门。审查过程不输出给用户。

五门分别是：

1. 标签合法性与规范化
2. 标签与自然语言的职责分配
3. 标签段、镜头段、Negative 行的跨区域一致性
4. 相机、透视、景深等摄影参数兼容性
5. 基于信息增益的冗余删除

五门之前先做“画面核心识别”：先标记 1–3 个核心锚点，再按 references/core-content-and-redundancy.md 的路由分配标签和自然语言。没有核心识别，后面的去重会退化为“为了短而删”。

本文第 2 节的路由与受保护重复分级是摘要，唯一权威见 references/core-content-and-redundancy.md。标签置信度和语义等价见 references/tag-normalization.md，焦点层级和镜头短语拆解见 references/focal-hierarchy.md。出现冲突时，用户 P0、版本说明、上述权威文件和本文件的门禁依次优先，层文件只补充字段规则。

标签与自然语言的依据是 Anima 官方提示词约定：模型使用 Danbooru 风格标签、自然语言说明及其组合；标签小写、空格代替下划线（`score_N` 例外）；标签顺序为质量/元信息/年份/安全 → 人数 → 角色 → 作品 → 画师 → 通用标签；画师标签必须带 `@`；Danbooru 与 Gelbooru 写法不一致时优先 Gelbooru 版本；模型训练时使用了随机标签丢弃（tag dropout），不需要把所有相关标签都写满。

## 1. 标签合法性与规范化

### 1.1 先过“四问”

每个候选标签都要回答：

1. **它是不是标签？** 它是否在目标 Anima 词表中作为独立概念存在，而不是一句描述、一个关系或一个数量？拿不准就移到自然语言。
2. **它是否指向当前画面？** 被裁切、遮挡或完全看不到的部位和物体，不写细节。当前镜头看不见的标签删掉。
3. **它是否在承载关系？** 标签负责“是什么”；拥有者、接触、方向、数量差异和结果属于自然语言。
4. **它是否版本安全？** 质量词、时间词、权重、画师语法按 profile 处理。用户提供的专用 token、LoRA、权重和大小写原样保留；普通描述词不是专用 token。

### 1.2 顺序

Anima 的标签段顺序固定为：

```
[质量/元信息/年份/安全] [人数] [角色] [作品] [画师] [通用标签]
```

本 skill 在“通用标签”内部继续按可读的视觉顺序排列：外观 → 服装道具 → 动作表情 → 场景 → 构图 → 镜头 → 光影 → 色彩 → 材质。官方只规定到通用标签，通用部分可以调整，但不要把人数标签放在角色或作品之后。

正确：

```
1girl, kurumi (blue archive), blue archive, green eyes, pov
```

错误：

```
kurumi (blue archive), blue archive, 1girl, green eyes, pov
```

角色名与作品名之间、角色消歧括号都属于标签写法，不要改写成自然语言句子。自然语言段落中的人物名和作品名按英文正常大小写。

### 1.3 规范化动作

| 情况 | 处理 | 示例 |
|---|---|---|
| 复合短语不是目标词表的独立标签 | 拆分；拆分不改变语义就拆，改变不了就移到自然语言 | `open-mouth smile` → `smile, open mouth`；`long blonde hair` → `long hair, blonde hair` |
| 颜色+物品是已验证的规范复合标签 | 保留，不要机械拆分 | `green halo`, `white serafuku`, `black sailor collar`, `green gloves` |
| 别名或零使用标签 | 先按 C1/C2/C3 和语义等价检查；若替换会改变物体或语义，移到自然语言；edit/clean 默认保留用户冻结 token | `seated` 只有在 profile 已核对时才可换成 `sitting`；`holding glass` 不自动换成 `holding cup` |
| 关系、接触、动作结果 | 移到自然语言 | `clinking glasses`, `raising glass`, `two hands`, `two glasses` |
| 镜头/构图散文 | 标签只放有证据支持的镜头标签，其余移到自然语言 | `medium shot` 若目标词表未确认就保留为自然语言，不自动改成 `upper body`/`cowboy shot`；`eye-level`, `foreground hand`, `table edge`, `chair back` 移到镜头段 |
| 光影、配色、材质描述 | 标签只放有证据支持的光色/材质标签，其余移到自然语言；不能删除用户要求的透明性或反射性 | `soft window light`, `warm cream and amber palette`, `green accents` 移到镜头段；`transparent glass` 保留 `glass` 并在镜头段写 clear/transparent surface |
| 否定表达 | 优先写成可见的正向状态；无法正向表达才进 Negative | `no other guests` → `empty restaurant`/`unoccupied tables` 或 Negative |
| 画师风格 | 只有用户明确要求画师时才写 `@artist`；不要自动加 | `@artist` 放在作品名之后 |

重要：不要因为一个标签由多个词组成就误判为非法。`white serafuku`、`black sailor collar`、`green halo`、`green gloves` 在 Danbooru 都是规范标签。判断依据是目标词表是否把它当作一个概念，而不是词数。

### 1.4 抽查对照

以下抽查只用于说明“规范标签”和“散文”的区别，不能替代当前 Anima profile 的词表核对。没有当前词表证据时，按 references/tag-normalization.md 的 C3 处理，移到自然语言。Anima 官方建议 Danbooru 与 Gelbooru 写法不一致时优先 Gelbooru，因此最终以实际使用的 Anima 词表和工作流为准。

| 写法 | Danbooru 情况 | 处理 |
|---|---|---|
| `green halo` | 规范标签，使用量高 | 保留 |
| `white serafuku` | 规范标签，使用量中等 | 保留 |
| `black sailor collar` | 规范标签，使用量高 | 保留 |
| `green gloves` | 规范标签，使用量高 | 保留 |
| `green eyes`, `fox ears`, `choker` | 规范标签，使用量高 | 保留 |
| `pov`, `upper body`, `sitting`, `leaning forward` | 规范标签，使用量高 | 保留 |
| `smile`, `open mouth`, `looking at viewer` | 规范标签，使用量高 | 保留 |
| `smiling` | 可能是别名或自然语言形态 | 只有 profile 词表确认等价时用 `smile`，否则移到自然语言 |
| `solo`, `alone` | `solo` 为规范标签；`alone` 存在但零使用 | 需要单人缩略时用 `solo`；孤独语义写镜头段 |
| `open-mouth smile` | 不是规范标签 | 拆为 `smile, open mouth` |
| `long blonde hair` | 不是规范标签 | 拆为 `long hair, blonde hair`，或放自然语言 |
| `clinking glasses` | 关系或动作阶段短语，是否为标签需 profile 证据 | 核心碰杯不得删除；标签不确定时移到镜头段，写清两只杯和杯沿接触 |
| `raising glass` | 关系、方向或动作阶段短语 | 核心举杯不得删除；标签不确定时移到镜头段 |
| `two hands` | 数量短语，不能独立表达归属 | 由镜头段绑定两只手的所有者和任务；用户明确要求时不得静默删除 |
| `two glasses` | 数量短语，不能独立表达归属和接触 | 在镜头段写数量和拥有者；核心碰杯时保留接触结果 |
| `transparent glass` | 复合物体与材质短语，透明性不能由 `glass` 自动包含 | 标签只在 profile 已核对时使用；否则保留 `glass`，在镜头段写 clear/transparent surface |
| `eye-level` | 机位高度/角度短语，不由 `pov` 自动包含 | 需要时移到镜头段，不能因为有 `pov` 就删除用户要求的高度 |
| `seated` | 可能是零使用标签，也可能是用户冻结 token | generate 只有在 profile 核对后才可换成 `sitting`；edit/clean 默认保留或移到自然语言 |
| `calm` | 状态词，是否为规范标签需 profile 证据 | 用具体表情或自然语言表达；不要凭空创造替代标签 |
| `medium shot` | 景别短语，不能自动等同于 `upper body`/`cowboy shot` | profile 未核对时放镜头段，按可见范围保留中景语义 |
| `holding glass` | 物体类别可能与 `cup` 不同 | profile 已核对且完全等价时才规范化；否则使用 `holding` 或移到镜头段，保留 glass 的材质/形状语义 |
| `holding` | 规范通用动作标签，使用量高 | 核心动作没有专属规范标签时保留为动作锚点；对象、归属和接触放镜头段 |
| `table edge` | 存在但零使用 | 放镜头段 |
| `chair back`, `pendant lamps`, `soft window light` | 未检出为规范标签 | 放镜头段 |
| `warm cream and amber palette`, `green accents` | 配色设计，不是标签 | 放镜头段一次 |

上表中标为规范的词只是在有对应词表证据时作为 C2 示例。若当前 Anima profile、用户词表或工作流不能核对，按 C3 处理并移到自然语言，不能把表格本身当作自动授权。

### 1.5 Anima 标签语法

- 标签默认小写；加入提示词时用空格代替下划线。`score_7`、`score_8` 等 score 标签是例外，保留下划线。
- 标签之间用英文逗号分隔，不用句号、分号或中文逗号。角色消歧括号和画师 `@` 属于合法写法。
- 画师标签必须写成 `@artist`。只有用户明确要求画师或已有用户给出的画师 token 时才加入。
- 权重写法是 `(tag:weight)`，例如 `(chibi:2)`。Anima 的权重通常需要高于 SDXL 常用值。默认不加权；只有用户明确要求强调时才用。未知版本不要自动加权，也不要使用 BREAK 或其他模型的交替/衰减语法。P0 关系优先通过规范标签、自然语言绑定和最小重复解决，不靠加权掩盖冲突。
- 训练使用了随机标签丢弃，标签不是越多越好。不要为了“保险”把同义标签、派生标签和所有可能相关的标签都堆进去；但“标签不是越多越好”不等于删掉核心身份/基础外观/标志服装/核心动作/POV 标签，删的是同义、派生和噪声。
- 人数标签只统计可见角色，不统计手、手臂、杯子、倒影或 POV 中的第一人称肢体。POV 中只出现观看者的手和手臂时，仍然使用 `1girl`；如果观看者的头脸、躯干或以可识别方式入镜，再按可见实体增加人数。
- 单主体默认不同时写 `1girl` 和 `solo`；版本或用户明确需要数量标签时才保留。

## 2. 标签与自然语言的职责分配

标签与自然语言不是互斥的。下面的路由是默认值：核心概念可以同时出现在两个通道；非核心内容才按单通道或删除处理。

### 2.1 默认路由

| 信息类型 | 默认主通道 | 另一通道 | 执行要点 |
|---|---|---|---|
| 角色身份 | 标签为主 | 自然语言可选引用 | 标签必须在；NL 复现只在属于核心锚点时受保护；不因 NL 提到而删标签 |
| 基础外观/标志服装 | 标签为主 | 自然语言可选引用 | 标签作为识别锚点；NL 可按核心锚点引用；非核心不要求 NL 重复 |
| 核心动作/接触 | 标签+自然语言 | — | 标签放动作锚点；NL 放对象、方向、归属、接触和结果；受保护 |
| 第一人称视角 | 标签+自然语言 | — | `pov` 与视点说明都在；受保护 |
| 核心表情/视线 | 标签+自然语言 | — | 标签放表情/视线锚点；NL 放方向、对象、强度和瞬间；受保护 |
| 关键道具/hero object | 标签+自然语言 | — | 标签道具名 + NL 拥有者、位置、结果；受保护 |
| 精确物体归属 | 自然语言为主 | 标签只留宽泛锚点 | 谁的手、哪只杯、哪只手套 |
| 杯口/手部接触位置 | 自然语言为主 | — | 接触点、先后、结果 |
| 光源与照明对象的关系 | 自然语言为主 | 宽泛光/景深标签可选 | 方向、落点、阴影、反射对象 |
| 复杂景深层级 | 自然语言为主 | 宽泛景深标签可选 | 前/中/后景清晰度 |
| 次级环境/装饰/氛围 | 单通道 | 不必重复 | 非核心，按信息增益处理 |
| 质量/风格/画师 | 按 profile；若自己是主目标则按核心处理 | — | 风格/媒介/画师本身是主目标时纳入核心锚点，否则不纳入核心冗余保护 |

核心动作没有规范专属标签时，用规范通用动作标签（如 `holding`）或只交给自然语言；不能为了满足“标签+NL”自造伪标签。身份、基础外观、标志服装、POV 和关键道具没有确切规范标签时，不降级成泛标签，交给自然语言。标签合法性优先于路由形式。

### 2.2 受保护的冗余

默认路由为“标签+自然语言”的核心锚点，有可用规范标签时两个通道都保留；不要求第二次出现新增关系。无可用规范标签时由 NL 承担且不造伪标签：

- 核心动作/接触：标签动作锚点 + NL 的对象、方向、归属、接触和结果。
- 第一人称视角：`pov` + 谁的座位/眼睛、手和前景关系。
- 作为主事件的表情/眼神：`smile, open mouth, looking at viewer` + “laughing with her mouth open, green eyes on the viewer.”
- 关键道具/hero object：标签 + NL 中的拥有者、位置和结果。

标签为主的核心锚点（身份、基础外观、标志服装）保留标签；NL 可以引用，**不要因为 NL 也写出发色、瞳色、服装或手套就删标签**。但受保护重复的 NL 一侧只适用于当前 1–3 个核心锚点：非核心身份/基础外观/标志服装标签保留在标签段即可，不要求也不强制在 NL 重复。NL 为主的关系（精确归属、接触位置、光源与照明对象、复杂景深层）保留 NL；标签只做宽泛锚点。

受保护重复不等于复制全部标签。非核心内容仍按单通道处理。

示例：

- 标签 `holding` + 镜头段 “Kurumi's gloved hand lifts her glass to meet the viewer's glass”：核心动作在标签有锚点，杯子的归属和接触在 NL。
- 标签 `pov` + 镜头段 “From the viewer's own seat”：视点归属被写清；两边都保留。
- 标签 `upper body` + 镜头段 “framed from the waist up”：取景规格被具体化；两边都保留。
- 标签 `green eyes, green halo` + 镜头段 “green eyes on the viewer ... window light rims her ... green halo”：这是身份/基础外观的受保护复现，删除标签是过度精简。
- 标签 `long hair, blonde hair` + 镜头段 “her long blonde hair”：标签是识别锚点，NL 是自然措辞，两者都保留。

### 2.3 需要删除的非核心重复

只删除非核心冗余：

- 同一通道内的同义堆叠：只有在语义完全等价且非核心时删除，例如已核对的 `smiling` + `smile`。`seated` + `sitting`、`glass` + `cup`、`holding` + `clinking` 不能默认视为同义。
- 蕴含关系：只有在另一处以同等精度表达时才删除。`transparent glass` 不被 `glass` 自动包含，`eye-level` 不被 `pov` 自动包含，碰杯关系也不被 `holding` 自动包含。
- 跨通道机械翻译：镜头段按标签顺序把标签念一遍，却没有承担任何归属、接触、光源或景深关系。这里要重写的是 NL 的机械形式，不是删除核心标签。
- 非核心的光色、环境、材质描述在两个通道机械重复，且没有新增光路、阴影、材质或位置信息。
- 第二通道只重复一个非核心类别，不补充拥有者、位置、方向、遮挡、焦点或结果。

身份/基础外观/标志服装/核心动作/POV 的跨通道出现属于 Tier A/B 的受保护重复，不是这里的删除对象。

### 2.4 排除项

否定句不是标签。`no other guests`、`never over face` 这类表达不能放进标签段。

- 优先写成可见的正向状态：`empty restaurant`、`unoccupied tables`、`bare hand`、`single glass`。
- 只有无法正向表达、且该排除项确实是 P0 或高风险伪影时，才使用 Negative 行。
- Negative 行只列最小的当前风险，不是通用负面清单，也不设固定数量。

## 3. 跨区域一致性

### 3.1 建立实体表

交付前在内部建立实体表，逐个实体回读标签段、镜头段和 Negative 行：

| 实体 | 标签中的写法 | 镜头段中的写法 | Negative | 拥有者 | 数量 | 位置/可见部位 |
|---|---|---|---|---|---|---|
| Kurumi | `kurumi (blue archive)`, `1girl` | Kurumi | 无 | 唯一 | 1 | 桌面另一侧，腰部以上 |
| 观看者 | `pov` | viewer's bare hand | 无 | 唯一 | 不计入人数标签（仅第一人称手） | 左下前景，手和手臂 |
| 杯子 A | `glass, drink` | viewer's glass | 无 | 观看者 | 1 | 前景，非中心 |
| 杯子 B | `glass, drink` | Kurumi's glass | 无 | Kurumi | 1 | 中心，与杯子 A 相碰 |
| 手套 | `green gloves` | Kurumi's gloved hand | 无 | Kurumi | 1 双 | 只在 Kurumi 手上 |

### 3.2 必查的一致性

- **身份与计数**：人数标签、角色标签、镜头段人物、Negative 不互相增减。POV 手不等于第二个人；两个杯子不等于两个人物；倒影/反射像要判断是否是可识别实体。
- **拥有者**：每个颜色、服装、手套、道具、身体局部都有明确归属。标签里写 `green gloves`，镜头段必须能看出是 Kurumi 的；如果观看者的手也入镜，必须写清观看者的手是裸手还是也戴手套。不允许让模型猜。
- **数量**：每件道具的数量和成对关系明确。两只手、两只杯、一副眼镜、一双鞋不能靠模糊的数量标签表达。需要写清“一只手一只杯”还是“两只手共同拿一只杯”。
- **位置与可见部位**：左右、前后、遮挡、裁切与镜头一致。只看到椅背就不要声称整把椅子可见；看到腰部以上就不要写腿部动作。
- **动作与接触**：动作有主体、方向、对象和结果。碰杯关系需要两只可区分的杯子、两只各自的持有手、杯沿接触点和可见结果。
- **视线**：`looking at viewer` 与 POV 摄像机一致；看向镜头时不能同时闭眼；看向画外时不能同时声称看着观看者。POV 中角色看向镜头就是看向观看者。
- **光与反射**：主光方向、受光面、阴影、反射路径一致。玻璃位于镜头和人物之间时，默认把反射限定在玻璃边缘或低不透明度区域，不得无意横穿脸、手和关键道具。用户明确要求反射覆盖这些区域时，按 P0 写清覆盖范围、强度和焦点结果。背景虚化与主体清晰不矛盾。
- **排除项**：Negative 不否定 P0 或正向锚点；正向状态与 Negative 不矛盾。

### 3.3 常见跨区域故障

| 故障 | 表现 | 修复 |
|---|---|---|
| 属性飘移 | 标签有 `green gloves`，镜头段没写谁戴；POV 手和角色手都入镜 | 绑定 `Kurumi's gloved hand` / `viewer's bare hand`；或删除不属于 P0 的手套描述 |
| 数量膨胀 | `two hands` + `holding glass` + 两个人物/两只杯，生成第三只手或第三只杯 | 删除数量伪标签；在镜头段写清手、杯、拥有者的对应关系 |
| 实体合并 | 两只杯被写成一只杯，或两个人共同握一只杯 | 写清“one glass each”“two distinct glasses”“one glass per hand” |
| 可见性冲突 | 标签 `full body`，镜头段却写腰部以上；标签 `chair`，只露椅背 | 用同一取景范围；删除不可见描述或改镜头段 |
| 视线冲突 | `looking at viewer` + “eyes closed”；POV 却把视点人物的完整头脸当第三人物展示 | 按 P0 二选一；POV 改为只保留手/手臂，或改成 over-the-shoulder |
| 光源冲突 | 窗户在左却说阴影向右；吊灯作为主光却和窗光方向矛盾 | 指定一个主光；辅助光只做背景/环境，或明确其方向 |
| 反射冲突 | 玻璃反射横穿脸、手和杯；反射不透明度覆盖主体 | 限定 reflection 区域和强度，或删除反射 |

## 4. 摄影参数兼容性

### 4.1 相机栈

在输出前内部写出一条相机栈，只保留一个主视点、一个主体取景范围和一套焦点策略。焦点策略可以包含一个主焦点单元和一个可读的辅助焦点：

| 槽位 | 要回答的问题 | 可用标签示例 | 自然语言必须补充的内容 |
|---|---|---|---|
| 视点 | 摄像机属于谁/在哪 | `pov`, `from behind`, `from side` | POV 的视点人物、座位/站姿、手是否入镜 |
| 高度/角度 | 谁的眼睛高度、俯仰 | `from above`, `from below`, `straight-on` | POV 的坐姿/站姿；非标准高度用自然语言 |
| 取景范围 | 主体被切到哪里 | `close-up`, `upper body`, `cowboy shot`, `full body` | POV 中是对侧主体的取景；前景手/桌面是否改变裁切 |
| 镜头感/透视 | 广角、标准、长焦的可见结果 | 优先用自然语言 | 前景放大、背景压缩、透视夸张或平直 |
| 焦点策略 | 什么必须最清晰，什么必须可读 | `depth of field` 等确认过的标签 | F0 主焦点单元；F1 的脸、手、道具或动作结果；F2 背景节奏 |
| 景深层 | 前/中/后景如何虚化 | 优先用自然语言 | near hand slightly soft / subject sharp / background softly blurred |

### 4.2 POV 规则

- POV 就是摄像机位于视点人物的眼睛。镜头段必须写清“谁的眼睛”。
- `pov` 标签和镜头段的视点说明是核心锚点的受保护重复，两者都保留；不要因为 NL 写了 first-person/viewer's seat 就删掉 `pov`，也不要只留 `pov` 而不写视点归属、手和前景关系。
- POV 可以出现视点人物的手、手臂或腿，但不能同时把其完整头脸、后背或肩膀作为另一个人物展示。若用户要看到视点人物的肩膀/背部，改成 over-the-shoulder 或第三人称镜头，并删除 `pov`。
- POV 中的取景规格（如 `upper body`/`cowboy shot`）指的是对侧主体，不是视点人物。前景手、桌面和主体之间的裁切关系要在镜头段写清。
- `pov` 不自动等于“第一人称视角里有完整身体”；它首先规定视点。视点人物是否入镜、入镜多少，用自然语言补足。
- `pov` 与 `eye-level` 不是硬冲突，也不是自动等价。`pov` 说明视点归属，`eye-level` 说明高度/角度。只有高度确实影响画面关系时才保留，通常写在自然语言中；用户明确要求时不能因存在 `pov` 而删除。
- `pov` 与 `looking at viewer` 可以共存：对侧角色看向镜头就是看向观看者。

### 4.3 兼容与冲突

| 组合 | 判定 | 处理 |
|---|---|---|
| `pov` + over-the-shoulder 构图/`from behind` | 冲突：一个要求视点人物的眼睛，一个要求看到其肩/背 | 二选一；看到肩膀就改成 over-the-shoulder 构图 |
| `pov` + 视点人物完整头脸 | 冲突 | 只保留手/手臂，或改第三人称 |
| `close-up` + `full body`（同一主体） | 冲突 | 二选一；多主体时分别绑定，不能只靠全局标签 |
| `upper body` + `full body`（同一主体） | 冲突 | 二选一 |
| `wide-angle` + `telephoto` | 冲突 | 二选一；用前景尺度和背景压缩写出可见结果 |
| `shallow depth of field` + `sharp background` | 冲突 | 明确前/中/后景；删掉其中一个 |
| 前景 hero object + 角色脸部都是 P0 | 可以兼容 | 把两者设为紧密主焦点单元，或让 F0 最清晰、F1 仍可读；不要制造两个独立的浅景深锐平面 |
| `upper body` + 前景手/桌面 | 可以兼容 | 在镜头段写清主体取景和前景遮挡；目标取景仍是主体的上半身 |
| `pov` + `holding`/`holding cup` + 多只手 | 标签不足以表达归属 | 保留动作标签时，在镜头段写清谁持哪只杯、每只手对应什么；必要时把精确接触移到镜头段 |
| `looking at viewer` + `eyes closed` | 冲突 | 按 P0 二选一 |
| 玻璃/镜面反射 + 主体清晰 | 可以兼容 | 反射限定在边缘、低不透明度，并写清不穿过脸、手、关键道具 |

### 4.4 镜头与景深写法

- 先拆分景别、水平角度、机位高度和镜头感，再写可见结果。`three-quarter` 是角度，`close` 和 `medium-wide` 是距离，`water-level` 和 `vine height` 是高度，不能混成一个标签。详细短语表见 references/focal-hierarchy.md。
- 先写可见结果，再考虑是否加镜头标签。`85mm f/1.4` 这类数字不会自动变成可见画面，默认不写；用户要求或透视确实依赖数字时，数字必须与前景尺度、背景压缩和景深一致。
- 景深必须分层。复杂 POV 可以写：`focus on her face and the meeting rims; near hand slightly soft; background softly blurred`。若前景 hero object 与角色脸部都是 P0，可以写 `the foreground object stays crisp while her eyes remain clearly readable behind it`，不要同时写两个互相冲突的独立锐焦平面。不要同时写“全是清晰”和“浅景深奶油虚化”。
- 如果前景手遮挡主体，必须是有意设计并写清遮挡范围与主体可见性；不能既要求前景手很大，又要求主体完全无遮挡。
- 背景可以保留地点证据，但不要同时要求 `detailed background` 和浅景深。用 `legible background cues, softly blurred` 这类自然语言表达“可读但虚化”。
- 标签段最多保留一个视点标签、一个主取景标签和一个主焦点/景深标签；互相竞争的同级标签删除。`pov` + `upper body` + `looking at viewer` 可以并存，因为它们分别控制视点、取景和视线。`pov` 不自动包含 `eye-level`，`medium shot` 不自动等同于 `upper body`，除非当前 profile 已核对。

## 5. 信息增益与受保护重复

### 5.1 删除测试

先标记 1–3 个核心锚点。核心锚点不参与删除测试；受保护重复按 2.2 和 references/core-content-and-redundancy.md 保留。

只对非核心标签或短语做一次删除测试：

删掉它以后，下面任何一项是否受影响？

- 主体/角色/作品识别
- 人数、拥有者、数量或成对关系
- 接触、方向、遮挡、空间位置
- 取景、视点、焦平面或景深
- 主光、阴影、焦点色或配色结构
- 决定性瞬间或时间感

如果一项都不受影响，删除。不要为了“更保险”保留同义词；Anima 训练使用了随机标签丢弃，冗余标签不会按预期增加权重。

如果删掉会导致 P0 漂移、属性无主、数量歧义或关键关系丢失，保留。但如果它放错了通道，移动而不是删除。如果它是核心身份/基础外观/标志服装、核心动作、POV、核心接触或决定瞬间，恢复，不要用“去重”为理由删掉。

### 5.2 非核心信息优先删除的类型

以下只针对非核心信息：

1. **同义堆叠**：只有在语义完全等价且非核心时删除，例如 profile 已核对的 `smiling` + `smile`。`seated` + `sitting`、`holding` + `raising`、`raising` + `clinking` 不默认等价。
2. **蕴含关系**：不把 `transparent glass` 视为 `glass` 的完整替代，不把 `eye-level` 视为 `pov` 的高度，不把 `two hands` 视为已写清的双手归属。只有另一处以同等精度表达时才删除。
3. **非核心跨通道逐项复述**：镜头段把非核心标签清单按顺序翻译一遍；核心身份/基础外观/标志服装/核心动作/POV 的复现见 2.2，不在此列。
4. **重复的关系/数量词**：`clinking glasses` + “rims touch in the center”；`two glasses` + “one glass per hand”。
5. **无构图功能的环境装饰**：与主光、遮挡、地点证据或色彩结构无关的背景物件。
6. **装饰性副词**：beautiful, perfect, stunning, highly detailed, masterpiece（版本需要除外）等不产生可见约束的词。
7. **不可验证或不可见的细节**：看不到的部位、被裁切的衣饰、被遮挡的动作。

### 5.3 保留优先级

按以下顺序保留，冲突时从下往上删：

1. 画面核心锚点、P0 硬约束和不可变锚点。
2. 核心动作/POV/关键道具的 Tier A 受保护重复。
3. 主体身份、数量与归属，以及身份/基础外观/标志服装的 Tier B 识别标签。
4. 精确归属、接触位置、光源关系与景深层（Tier C）。
5. 视点、取景与焦平面。
6. 次级主光、阴影、色彩结构、关键材质、氛围与时间瞬间。
7. 装饰细节。

信息增益不是“越短越好”，也不是“标签越少越好”。删除同义和重复，但不要删除维持数量、归属、接触、身份识别或观看关系所需的区分信息。`two distinct glasses` 比一个 `glass` 更值钱；`one glass per person's hand` 比 `two glasses` 更值钱；`green halo` 标签不会因为 NL 也写到就变得多余。

## 6. 近成品案例：Kurumi 碰杯 POV

候选来自另一个 DSH 窗口使用本 skill 生成，已经非常接近成品：

标签段：

```
1girl, kurumi (blue archive), blue archive, long hair, blonde hair, green eyes, fox ears, green halo, white serafuku, black sailor collar, choker, green gloves, sitting, leaning forward, smile, open mouth, looking at viewer, restaurant, table, glass, drink, pov, upper body
```

镜头段：

```
From the viewer's own seat at seated eye level, a wooden tabletop runs horizontally from edge to edge across the lower third of the frame, separating the viewer's near side from the far side of a quiet restaurant. The viewer's bare hand enters from the lower-left foreground, holding a clear glass of iced amber drink with visible ice cubes and condensation beading on the glass, the arm reaching diagonally toward the center. Across the table Kurumi is framed from the waist up, the top of her chair back visible behind one shoulder; she leans forward, green eyes on the viewer, laughing with her mouth open, and her gloved hand raises her own glass to meet the viewer's, one glass in each person's hand, until the two rims touch just left of center with a small bright glint. Focus holds on her face and the touching rims while the near hand stays slightly soft, and pendant lamps and unoccupied tables read as soft shapes in the blurred background. Warm late-afternoon window light from the left rims her long blonde hair, fox ears, and green halo and catches the glass edges, while the room behind her holds cream-and-amber tones with green accents echoing her eyes and halo.
```

核心锚点（内部，1–3 个）：

1. **POV across a restaurant table**：`pov`、`upper body`、`restaurant`、`table` + NL 的 viewer's seat / tabletop。
2. **Two glasses meet**：`holding`、`glass`、`drink` + NL 的归属、方向和杯沿接触。
3. **Kurumi identity/expression**：`1girl`、角色/作品、身份/基础外观/标志服装标签、`smile, open mouth, looking at viewer` + NL 的视线、笑和主光。

### 6.1 五门检查

| 门 | 检查 | 结论 |
|---|---|---|
| 1 标签合法性 | 顺序、规范标签、POV 人数、无别名/零使用标签 | 通过。唯一缺口是标签段缺少核心动作锚点：profile 已核对时加规范动作标签，未知时用 `holding` 或由 NL 承担。不要把 `holding glass` 自动改成 `holding cup`，也不要把动作从 NL 删除。 |
| 2 职责与受保护重复 | 身份/基础外观/标志服装在标签；核心动作/POV 在标签+NL；NL 复现 `long blonde hair`、`green eyes`、`fox ears`、`green halo`、`leaning forward` | 这些重复属于当前核心锚点的 Tier A/B 受保护重复，保留。NL 的 `laughing` 是 `smile, open mouth` 的强度扩展，`green accents` 是 Tier C 配色设计，不是标签复现；不要因为 NL 提到就删除 `green eyes`、`green halo`、`green gloves`、`white serafuku` 等标签。 |
| 3 跨区域一致 | viewer's bare hand / Kurumi's gloved hand；one glass in each person's hand；two rims；`1girl`；`green gloves` | 一致，无第三只手/杯。POV 手不计人数。 |
| 4 摄影兼容 | `pov` + `upper body` + viewer's seat；focus on face/rims；near hand soft；background blur | 一致；没有冲突镜头标签或景深声明。 |
| 5 信息增益 | 非核心重复/无效标签；核心覆盖 | 未见需要删除的非核心堆砌；不要为了简洁删核心标签。只补 `holding`。 |

### 6.2 修正后

标签段（只加一个核心动作标签）：

```
1girl, kurumi (blue archive), blue archive, long hair, blonde hair, green eyes, fox ears, green halo, white serafuku, black sailor collar, choker, green gloves, sitting, leaning forward, holding, smile, open mouth, looking at viewer, restaurant, table, glass, drink, pov, upper body
```

镜头段保持候选原文不变。

### 6.3 为什么这次不是“标签和 NL 都写就是冗余”

- `long hair, blonde hair`、`green eyes`、`fox ears`、`green halo`、`white serafuku`、`black sailor collar`、`choker`、`green gloves` 是 Tier B 身份/基础外观/标志服装标签，必须保留。NL 复现它们不是删除标签的理由。标签覆盖与 NL 受保护重复是两件事：这些标签必须在，但 NL 受保护复现只针对上面列出的三个核心锚点，不是要求所有标签都在 NL 出现。
- `holding` 可以作为核心动作的通用锚点，但是否使用专属短语按 tag-normalization.md 的 C1/C2/C3 判断。`clinking glasses` 等关系短语即使不进入标签段，也必须在核心碰杯场景的 NL 中保留。动作的对象、归属和接触位置放在 NL，不因去重而删除。
- `pov` 与 NL 的“From the viewer's own seat at seated eye level”是 Tier A 受保护重复；两边都保留。
- `smile, open mouth, looking at viewer` 是标签表情/视线锚点；NL 的“laughing with her mouth open, green eyes on the viewer”是核心表情/视线的自然强化，两边都保留。`laughing` 本身是规范标签，但本例未把“大笑”设为 P0，因此不额外加；若用户明确要求大笑，再加 `laughing`。
- `upper body` 与“framed from the waist up”、`restaurant` 与“quiet restaurant”、`glass, drink` 与“clear glass of iced amber drink”属于当前核心锚点 1/2；它们受保护是因为被列入这两个锚点，不是“所有场景道具自动受保护”。
- `green accents` 是 Tier C 的配色设计，只在 NL 出现，不是受保护重复；不要为了给它找标签而硬加。
- 精确归属、杯口接触位置、光源与照明对象的关系、复杂景深层只在 NL 承担；不给它们发明标签。
- 删除的是同义堆叠、无效别名、非核心环境和装饰重复；不是删除核心标签或核心动作。这个候选的标签段已经保留了身份、基础外观、标志服装、表情、场景、镜头和道具锚点，只差一个核心动作标签 `holding`。

## 7. 交付前 30 秒检查

1. 先写下 1–3 个画面核心锚点。它们在标签段和镜头段中分别落在正确通道吗？只是“标签和 NL 都提到”不算失败；核心锚点缺一边才是失败。
2. 只看标签段：顺序对吗？每个 token 都是目标词表中的规范标签或已验证的复合标签吗？有没有关系、数量、镜头散文、光色散文、否定句？标签段还能认出该场景的核心锚点吗（人物场景：身份/基础外观/标志服装/核心动作/POV；环境、静物、文字场景：尺度/几何、材质/光路、精确短文本）？如果只剩风格和氛围，说明被过度精简。
3. 只看镜头段：是否以自然语言建立了视点、拥有者、接触、方向、遮挡、裁切、焦点和光色因果？是否只是把标签清单机械翻译了一遍（核心锚点复现不算；看是否形成关系）？核心事件和结果在 NL 里可读吗？
4. 三区回读：标签段、镜头段、Negative 的实体、数量、拥有者、颜色、位置、可见部位、视线、光源和反射是否一致？有没有第三只手、第三只杯、无主的手套或爆掉的反射？
5. 相机回读：是否只有一个视点、一个主体取景范围和一套焦点策略？POV 是否只显示视点人物的手/手臂，而没有把其完整头脸当第二人物？F0 是否最清晰，F1 的关键脸、眼睛或动作结果是否可读，景深是否按前/中/后景明确？
6. 删除测试只对非核心信息执行：逐项删掉非核心标签或短语，若识别、归属、数量、关系、镜头、光色和决定瞬间都不受影响，就删。核心身份/基础外观/标志服装/核心动作/POV 的受保护重复不要删；不要为了长度删除关系区分。
7. 复制区域：是否全英文、逗号分隔、Negative 行独立、无解释性前缀、无中文标点、无审查备注？

五门全部通过才交付。任何一门失败，回到对应的语义编译或视觉设计步骤，不要用更多形容词掩盖结构问题。
