# 输入到成品示例

以下示例用于展示设计流程，不是实际生图验证，也不是固定模板。所有标签都只是候选：交付时按当前 profile/词表的证据确认；不能把示例里的词当作 Anima 全局覆盖度或成功率的证明。示例中的视觉判断是设计选择，不是已验证的模型规律。

## 示例一：简单角色肖像

输入：黄昏的图书馆，一个短发女孩靠在窗边读一本旧书；暖色台灯和冷色窗光，安静，近景，她低头看书。

输出：

```
1girl, short hair, black hair, black sweater, sitting, holding, book, library, upper body

From across the library table at seated eye level, the camera frames her from the waist up, the curved chair back just visible behind her left shoulder and a tall dark window at her right. She leans over an open hardcover in both hands, eyes lowered to the page; the book and her fingers are the sharpest event. A warm reading lamp catches her knuckles and the paper edges while cold dusk light rims her short black hair, and the tall shelves behind her recede into soft, legible bands.
```

设计与检查要点：

- 视觉命题是“书页和低垂的眼睛被一束暖灯抓住”，不是“图书馆里有女孩和书”。
- F0 是打开的书和她的眼睛，F1 是双手，F2 是书架与窗；台灯只落在手和书页，冷窗光勾住头发。
- 标签只保留稳定身份/外观、坐姿、核心动作锚点和场景；`upper body` 与镜头段的腰以上取景一致。没有写画外的裙摆、腿或鞋。
- `holding` 不承担“双手拿书”的关系；后者由 NL 写清。`sitting` 有椅背、腰部和坐姿作为支撑证据。
- 这是简单场景，但仍有明确的观看关系、光线路径和决定性停点，不是物件清单。

## 示例二：POV 碰杯与受保护重复（压力示例）

输入：两个人隔着餐厅桌面碰杯，第一人称视角；一只是我的杯子，一只是 Kurumi 的；两只杯子必须可区分，不要出现多余的手；暖色傍晚窗光。

输出：

```
1girl, kurumi (blue archive), blue archive, long hair, blonde hair, green eyes, fox ears, green halo, white serafuku, black sailor collar, choker, green gloves, sitting, leaning forward, holding, smile, open mouth, looking at viewer, restaurant, table, glass, drink, pov, upper body

From the viewer's own seat at seated eye level, a wooden tabletop runs horizontally across the lower third, separating the viewer from the far side of a quiet restaurant. Only the viewer's bare left hand enters from the lower-left, holding a small clear tumbler of dark iced cola low near the table edge; the viewer's right arm stays out of view. Across the table Kurumi is framed from the waist up, the top of her chair back behind one shoulder; she leans forward, green eyes on the viewer, laughing with her mouth open, and her right green-gloved hand, its white sleeve visible at the wrist, raises her own small glass of pale amber iced tea at chest height, her left arm resting out of view behind the table edge. One small glass in each person's hand, the two rims touch just left of center with a small bright glint; her face stays clear above the glasses. Focus holds on her face and the touching rims while the near hand stays slightly soft, and pendant lamps and unoccupied tables soften behind her. Warm late-afternoon window light from the left rims her long blonde hair, fox ears, and green halo and catches the glass edges; the room holds cream-and-amber tones with green accents echoing her eyes.
```

设计与检查要点：

- P0 是 POV、两个人各持一只可区分的杯子、杯沿在中央接触；核心锚点是 POV 观看关系、碰杯事件和 Kurumi 的身份/表情。
- 标签提供身份、外观、服装、POV、场景、核心动作 `holding` 和镜头的稳定锚点；NL 承担两只杯子的拥有者、左右手、玻璃透明度、杯沿接触、景深和光色关系。
- `1girl` 只计 Kurumi，观看者的手不计人数；文本上把观看者裸手、Kurumi 绿手套分别绑定。这里需要验证模型是否真的只生成一只观看者的手。
- 标签与 NL 同时出现 Kurumi 的身份/外观、`pov`、`holding`、`smile/open mouth/looking at viewer` 等，是 Tier A/B 的受保护重复，不因 NL 复述而删标签。
- NL 写“one glass in each person's hand”和“two rims touch”，比标签 `two glasses` 更能保留归属和接触；这些关系不强行变成标签。
- 示例中的标签仍可能依 profile 变化；`holding glass`、`smiling`、`clinking glasses` 等未确认别名不应因为看起来专业就加入。

**压力提示**：POV 跨桌双杯接触是本 Skill 中风险最高的一类构图之一。实际 Base/1024 小样本测试中，不同种子出现了观看者两只手各持一杯、Kurumi 的手悬空/没有碰杯、以及杯子压住脸的情况；增加两只杯子的可见差异或强调“只一只手”时，也可能把失败的维度从所有权换成遮挡或比例。本节是按当前规则进一步修正后的设计展示，不是已稳定验证的模板。生产使用应先做多种子对比；若 P0 不肯放宽，可能需要姿态/深度等外部控制，或与用户确认是否必须保留“跨桌双手同时碰杯”这一具体瞬间。

## 示例三：玻璃边界、局部雨与人物-家具尺度

输入：雨夜，从街边透过玻璃窗看一家小咖啡馆。室内干燥温暖，一个短发女孩坐在靠窗高脚凳上，双手捧一只白瓷杯，望向窗外；窗外地面湿润，雨痕沿玻璃外侧流下，窗玻璃有节制地反射街灯。中近景，保留人物与家具比例。

输出：

```
1girl, short hair, brown hair, white sweater, sitting, holding, cup, cafe, window, night, upper body

From close to the rain-streaked café window at standing eye level, the glass fills most of the frame, with a narrow strip of wet pavement and blue night light along the bottom edge. The windowpane and its dark frame separate the camera from the warm, dry interior. A woman sits on a tall stool just inside, behind the narrow counter and cropped at the waist; the counter edge crosses her lower torso. She holds a white ceramic cup in both hands at chest height and looks out through the glass; her face, hands, and cup are the sharpest elements. Rain streaks run down the outer pane and streetlight reflections gather along the window frame, while the interior stays amber and dry. A warm pendant lamp pools on her hair and cup, and a row of cups and shelves softens behind her.
```

设计与检查要点：

- 空间拓扑：摄影机贴近室外玻璃，窗在镜头与主体之间，人物、杯子、凳子与吧台都在室内；动作对象与人物处于同一侧，不在玻璃两侧强行接触。
- 效果作用域：雨被绑定到“外侧玻璃”，室内空气、毛衣和杯子保持干燥。这里的 `rain` 没有进入标签段，是依据执行模型做的一个可测设计选择，不是已证明的规则；需要用同设置对照验证，而不是宣称删掉 `rain` 一定更好。
- 尺度与取景：首句先把贴近玻璃的相机和“窗填满画面”确立为主构图，再写室内；吧台边缘与腰部相交，给出可见的家具高度锚点。这里没有要求“臀部下的凳面必须可见”，因为当主体在吧台后、取景又是上半身时，凳面容易被吧台遮挡；强求它会造成物理上无法同时满足的证据要求。
- 光学：街灯反射落在玻璃边缘/窗框，脸、手和杯保持清楚；没有堆“never”否定句，而是把反射和载体范围写进可见状态。
- 时间与 P0 可见性：雨夜不能只靠 `night` 标签成立。画面底边保留一小条湿路面和蓝色夜景，使“雨夜/地面湿润”有可见证据；为了保住中近景而把全部外部环境裁掉，会丢失用户要求的时间与天气线索。
- 标签只保留稳定外观、坐姿、通用动作、杯/场景和取景锚点；`cafe`、`window`、`night` 等也应以当前 profile 的词表证据确认，不确定则迁移到 NL。
- 该示例不代表“雨只能这样写”，也不代表某个宽泛标签在所有 Anima 版本都会导致室内下雨。

## 示例四：局部修改与冲突处理

**局部修改**：用户要求只把上一张的冰饮改成另一个物件，其他不变。处理时冻结 P0 和未点名的 token，只改变饮料状态、温度/冷凝/蒸汽相关的可见结果和受影响的局部光效，并重新检查手、杯、接触与景深。不要顺手重写人物、构图、镜头或添加新场景。

**冲突**：用户要求“角色必须闭眼，同时要有清晰的眼神交流”。这是 P0 内部冲突，只问一个最小问题：“眼神交流是否改为面部朝向镜头？” 不要输出同时闭眼和“看向镜头”的提示词。

**清洁**：用户要求清洗重复标签时，只删除同义、重复、冲突、画外或 profile 不兼容的内容；把拥有者、接触、方向和数量关系移到 NL。不要用“更规范”为理由删除核心身份/外观/动作锚点，也不要新增内容。
