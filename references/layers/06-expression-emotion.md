# 06-expression-emotion

字段：gaze, brows, mouth, posture, affect

## 触发条件
用户要求表情或情绪

## 生成规则
1. 把情绪转成眉眼、嘴、视线和姿态。每个主体只保留一个主情绪；不要同时写互相矛盾的情绪。
2. 标签使用规范写法：`smile`、`open mouth`、`looking at viewer`。`smiling` 是 `smile` 的别名，`open-mouth smile` 不是规范标签；拆为 `smile, open mouth`。`calm` 等零使用状态词按目标词表校正或放自然语言。
3. 视线必须与 POV 一致：`looking at viewer` 在 POV 中就是看向观看者；看向镜头时不能同时闭眼；看向画外时不能同时声称看着观看者。`looking at viewer` 与 `pov` 可以共存。
4. 一个表情标签只属于一个主体；双人场景要绑定是谁在笑、谁在看、谁张嘴。POV 中视点人物的表情不在画面中，不要写成可见表情。
5. 镜头段可以写主焦点瞬间的表情关系，例如“her laugh carries across the table, eyes holding the viewer's gaze”；这属于主焦点重复，但不要把所有表情词再列一遍。
6. 如果表情/视线是核心锚点，表情标签和 NL 的表情关系都保留（Tier A）；不要因为 NL 复述了笑/张嘴/看向观看者就删标签。

## 标签与自然语言
- 标签：规范表情标签；必要时加视线标签；不写 `smiling`、`open-mouth smile`、`calm expression` 等别名/伪标签。
- 镜头段：表情的方向、对象、瞬间和视线关系；核心表情/视线可复现，不要机械列完整标签清单。
- 删除：矛盾情绪、无主体表情、被更强标签覆盖的表情、与 POV 不一致的视线。

## 验收
- 可见表情与视线一致，不同时写互相矛盾的情绪。
- 表情归属唯一，POV 视点人物没有凭空出现可见表情。
- 表情标签没有与镜头段形成无意义重复。
