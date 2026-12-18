# 13-material-detail

字段：surface, texture, highlight, translucency, brushwork

## 触发条件
液体、玻璃、金属、皮肤或画材需要稳定表现

## 生成规则
1. 只写一到两个关键材质及其可见高光、透明、纹理或反射。材质必须有对应物体和当前光线下的可见结果。
2. 玻璃/液体优先用自然语言写：clear glass、iced amber drink、visible ice cubes、condensation beading、small bright glint、edge-limited low-opacity reflection。`glass` 不自动包含 transparent，用户要求的透明性必须保留在自然语言中。`iced drink` + `ice cubes` + `glass` 不要叠成同义链，标签只留有 profile 证据的 `glass`、`drink` 等识别锚点。
3. 材质标签只在目标词表确认时使用（如 `glass`、`water`、`condensation` 等；`metal` 在 Danbooru 已弃用，标签只写具体金属物体名称，`metallic sheen` 等只能用于镜头段自然语言）；`ice cubes`、`glossy` 等若不确定为规范标签，放镜头段。`condensation` 若属于核心材质，可与 NL 的 `condensation beading` 按 Tier 路由并存；只有非核心的机械重复才避免。
4. 透明、反射、折射必须服从光路和遮挡：玻璃反射限定在边缘和低不透明度区域，不横穿脸、手、关键道具；玻璃里的液体/冰/冷凝与杯沿的接触可验证。
5. 高光放在视觉焦点上，不要全身/全画面撒满“shiny”。材质细节服务主焦点，不能制造第二个叙事中心。
6. 画材类材质（笔触、颗粒、纸纹）只在风格确实需要时写，且不要与干净线稿/赛璐璐风格冲突。
7. 如果材质/反射是画面核心，NL 必须写表面、透明、高光和接触结果；对象/材质标签保留为宽泛锚点。不要因为 NL 提到玻璃/冷凝就删 `glass`、`condensation` 等有效标签。

## 标签与自然语言
- 标签：确认过的材质/物体标签；透明性优先写在自然语言中，不把 `transparent glass` 当作可由 `glass` 自动替代的语义；不写 `shiny`, `highly detailed` 等无对象描述。
- 镜头段：表面、透明度、高光、冷凝、反射和冰/液体的可见状态；材质细节一次说清；核心材质标签与 NL 关系可并存。
- 删除：被更强标签蕴含的材质词、重复的材质/高光词、没有光源或光路支持的反射、无构图功能的装饰。

## 验收
- 材质词有对应物体，透明/反射/高光符合光路，且不抢焦点。
- 材质细节没有以伪标签形式进入标签段，也没有用蕴含词重复。
- 主焦点材质稳定，背景材质不产生额外焦点。
