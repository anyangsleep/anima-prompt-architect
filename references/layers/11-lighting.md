# 11-lighting

字段：source, direction, hardness, shadow, reflection

## 触发条件
光源影响可见性或氛围

## 生成规则
1. 写一个主光源，或一组有明确功能分工的光源；给出方向、硬度、受光面、阴影和反射。不要把多个同等强度的光源写成互相矛盾的主光。
2. 光的设计优先用自然语言：`soft window light from the left`、`pendant lamps receding into warm bokeh`。`soft window light`、`pendant lamps` 等未确认短语不进入标签段；只使用目标词表确认的光/景深标签（如 `backlighting`、`depth of field`、`blurry background`）；`rim light`/`rim lighting` 用自然语言写。
3. 不要机械重复同一光源类别；标签给类别时，镜头段补充方向、落点和阴影；标签没有时，镜头段完整承担光的因果。核心光源与照明对象的关系是 Tier C，宽泛光标签与 NL 关系可并存。
4. 玻璃/镜面反射是光学层：`edge-limited, low-opacity reflection`，never over face, hands, or cup；不得横穿主焦点和关键道具。反射与光源方向一致。
5. 副光只做背景、轮廓或环境；如果吊灯作为背景虚化，就不能同时说它塑造了主体的主阴影。冷暖对比可以保留，但受光面和阴影方向必须各自可解释。
6. 光色设计服务焦点层级：主光照亮 hero 或决定性瞬间，背景光和空气层不抢焦点。
7. 如果光源与照明对象的关系是核心，NL 必须承担方向、落点、阴影和反射；标签只保留宽泛光/景深锚点，不用标签替代关系。若同时有有效光标签和 NL 关系，两者都保留。

## 标签与自然语言
- 标签：确认过的光/景深标签；不写 `soft window light`、`warm cream and amber palette`、`pendant lamps` 等光色散文。
- 镜头段：主光/副光分工、方向、硬度、阴影、反射边界、色温和落点；核心光源关系按 Tier C 写清，不要机械逐项复述非核心光色。
- 删除：无功能的光源、重复光色描述、冲突方向、覆盖主体的反射、与浅景深冲突的全清晰背景。

## 验收
- 光源方向与阴影一致，主次光功能清楚，反射不遮挡主体和关键道具。
- 光色设计服务焦点，不与镜头、构图和材质冲突。
- 光影描述没有以伪标签形式进入标签段。
