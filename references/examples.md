# 输入到成品示例

## 示例一，玻璃候车亭

输入：夜晚末班车站，Kurumi 坐在候车长椅上，手捧热饮，透过玻璃看向镜头，安静有故事感。未知版本。

输出：

1girl, kurumi (blue archive), blue archive, long hair, blonde hair, fox ears, green eyes, green halo, school uniform, black sailor collar, sitting, holding cup, looking at viewer, bus stop, bench, night, upper body

The camera waits outside one large pane of the glass shelter at eye level, straight on, placing Kurumi slightly right of center inside. On the wooden bench, framed from the waist up with the bench edge visible, she holds one paper cup in both hands; a thin thread of steam rises from the warm drink. Her eyes hold the viewer's gaze across the glass; her expression is calm and quiet. The focus stays on her face and the cup; a low-opacity reflection clings to the window edges and never crosses her face, hands, or the cup, while cool blue platform light and warm fluorescent shelter light separate her from an empty platform that remains legible as it softens. Rendered as a clean-lined anime illustration.

这里的 `holding cup` 与镜头段“holds one paper cup in both hands”、`looking at viewer` 与“Her eyes hold the viewer's gaze”是核心动作/视线的受保护重复；不要因为 NL 复现就删标签。

## 示例二，两人碰杯

输入：两个角色在餐厅相对坐着，第一人称视角，桌上碰杯，保持两只杯子可区分。

输出特征：必须写 camera position、table edge、one glass per person、rims touching、hands and owners、distinct foreground and background planes；这些关系写入镜头段。标签段只保留当前 profile 有证据支持的规范识别锚点，可以用规范通用动作标签 `holding` 锚定核心动作。未知 profile 时不要把 `cheers`、`holding glass`、`two hands`、`two glasses`、`clinking glasses` 当作已验证标签，保留它们的语义并移到镜头段。

## 示例三，局部修改

输入：将原提示词中的晴天改成下雨，其他不动。

处理方式：只替换 weather、ground reflection、window or umbrella evidence 及受影响的 lighting。保留身份、服装、构图、镜头和原始专用 token。不要新增夜景、霓虹或人物。

## 示例四，冲突询问

输入：人物必须闭眼看向镜头，且必须表现清晰的眼神交流。

处理方式：询问“眼神交流是否改为面部朝向镜头”，只问这一项。不要输出一段同时包含闭眼和清晰眼神的提示词。

## 规格书写法与视觉设计写法

规格书写法只会列出 camera outside glass, sitting, bench visible, bus-stop sign, empty platform, blue night, warm light。它能说明有什么，却不能说明观众先看什么。

视觉设计写法应当把这些约束组织成镜头意图：

A quiet final-bus moment held behind rain-streaked glass. The eye-level camera stays outside the shelter, using the window frame as a dark vertical split that places Kurumi slightly off-center and guides the gaze from reflected streetlights to her face and steaming cup. A narrow amber pool of shelter light isolates her hands and cheek against the cobalt platform, while an edge-limited, low-opacity reflection never crosses her face, hands, or cup. The bus stop recedes into legible, softened shapes, leaving the warm cup as the only bright foreground accent.

这段文字仍然包含玻璃、机位、人物位置、热饮、反射、背景和光色约束，但它们被组织成视觉命题、视线路径、构图装置、焦点层级和决定性瞬间。

## 语义路由示例
标签保留 kurumi、fox ears、green eyes、holding cup、bench 等稳定识别锚点。镜头段表达玻璃位于镜头与人物之间、窗框如何分割画面、视线如何从反射移动到眼睛和热饮、机位与焦点以及光线如何保持脸和手清晰；这些关系不写进标签段。
用户明确的角色、数量、核心动作和玻璃关系进入不可变需求锁。模型自行选择的雨痕、车灯、色调和构图装置属于可变视觉设计，不得反向覆盖用户要求。

## 语言输出规则
无论用户使用中文、英文或混合语言，最终提示词的标签段、自然语言镜头段和 Negative 行均使用英文。用户语言只影响理解，不影响最终提示词语言。

## 示例五，受保护重复：近成品
另一个 DSH 窗口生成的 Kurumi 碰杯提示词（完整候选见 references/final-lint.md 第 6 节）已经非常接近成品：

- 标签段保留身份、基础外观、标志服装、表情、场景、镜头和道具锚点。
- 镜头段复现 `long blonde hair`、`green eyes`、`fox ears`、`green halo`、`leaning forward` 等内容。这些属于当前核心锚点的身份/基础外观/动作受保护重复；`laughing with her mouth open` 是 `smile, open mouth` 的强度强化，`green accents` 是 Tier C 的配色设计，不是标签复现。
- 唯一缺口是标签段缺少核心动作锚点：在未知 profile 时可补 `holding`（规范通用动作标签），也可以由自然语言承担。不要自动把 `holding glass` 改成 `holding cup`，也不要把动作从自然语言段删除。

这个样本说明：标签和镜头段都提到核心内容不是错误；过度精简标签、让标签段只剩风格和氛围，才是错误。完整五门检查见 references/final-lint.md 第 6 节，实体表见 references/final-lint.md 第 3.1 节，路由与受保护重复分级见 references/core-content-and-redundancy.md。
