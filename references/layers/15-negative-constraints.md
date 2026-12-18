# 15-negative-constraints

字段：exclusions, artifact control, reconciliation

## 触发条件
用户明确排除或当前构图有高风险伪影

## 生成规则
1. 只写最小的当前任务风险，不设固定数量。禁止通用负面长串；Turbo 默认省略负面。每个负面项应对应一个正向约束或已知伪影。
2. 排除项优先写成可见的正向状态：empty、unoccupied、bare、single、one glass per hand；无法正向表达或风险很高时才进 Negative。不要把 `no other guests` 写成标签或长篇正向否定句。
3. Negative 行是独立的英文行，不进入标签段；不否定 P0、不否定主体、不否定必要道具。每个负面词都要与正向约束核对，不能互相矛盾。
4. 常见当前风险：第三只手、第三只杯、多余手套、背景其他客人、反射横穿脸/手/杯、看向镜头却闭眼、与当前镜头冲突的完整身体。只在当前构图真的有此风险时列。
5. 负面不等于风格清单。不要把 `lowres`、`bad anatomy`、`worst quality` 等通用词全部堆上；Base 可按官方推荐使用精简的通用负面，Aesthetic 可省略 score 相关负面，Turbo/未知版本不要自动加通用负面。
6. 若负面来自用户的明确排除项，优先保留；若是模型为风格自行加的排除项，删除。
7. P0 排除项和核心风险优先于通用负面；Positive 里的核心锚点不因 Negative 被误删。Negative 行不是核心标签的替代通道。

## 标签与自然语言
- 标签：不写否定标签；排除项不进入标签段。
- 镜头段：用 empty/unoccupied/bare/single 等正向状态表达排除；必要时在 Negative 行写简短风险词。
- 删除：通用负面长串、与正向矛盾项、无对应风险的愿望词、Turbo 的通用负面。

## 验收
- 每个负面都对应一个正向约束或已知伪影，数量和范围受控。
- 标签段没有否定句；Positive 与 Negative 不互相矛盾。
- Turbo 和未知版本没有自动生成通用负面；P0 排除项没有被忽略。
