# 10-camera-view

字段：viewpoint, height_angle, shot_size, lens_feel, focus_strategy, dof_layers

## 触发条件
始终写入。相机参数只服务于一个主视点、一个主体取景范围和一套焦点策略。焦点策略可以包含一个主焦点单元和一个仍然可读的辅助焦点。

## 生成规则
1. 先写内部相机栈：视点属于谁 → 机位高度/角度 → 取景范围 → 镜头感/透视 → 焦平面 → 前中后景清晰度。只保留一个主视点；辅助光、前景物和次要动作不能产生第二套相机逻辑。
2. 视点。POV 就是视点人物的眼睛：可以有手、手臂或腿入镜，不能同时把其完整头脸或后背当作另一个人物展示。POV 的镜头段必须写清“从谁的座位/位置看”。若用户要看到视点人物的肩膀或背部，改用 over-the-shoulder 构图或第三人称镜头，并删除 `pov`。
3. 取景。一个主体只用一个主取景标签或描述（`close-up`、`upper body`、`cowboy shot`、`full body` 等）；不要把 `close-up` 与 `full body`、`upper body` 与 `full body` 指向同一主体。POV 中的取景标签指对侧主体；前景手、桌面或遮挡改变裁切时，在镜头段写清主体被切到哪里以及前景占哪里。
4. 槽位拆解。`three-quarter` 是水平角度或人物朝向，不是景别；`close`、`medium-wide` 和 `wide` 是距离/取景范围；`water-level`、`vine height`、`desk height` 和 `chest height` 是机位高度。先拆成角度、距离和高度，再反查脸、手、姿态、支撑面和背景是否都能出现。详细短语表见 [focal-hierarchy.md](../focal-hierarchy.md)。
5. 镜头感。默认用自然语言写可见结果（前景手放大、背景压缩、透视平直或夸张）；只有在目标词表确认时才用镜头标签。不要并列 wide-angle 与 telephoto。默认不写焦距/f 值数字；用户要求时，数字必须与前景尺度、背景压缩和景深一致。
6. 焦点策略与景深。景深按前/中/后景分层。F0 主焦点单元或决定瞬间最清晰，F1 的关键脸、眼睛、接触点或动作结果保持可读，F2 背景和框景降低对比或清晰度。前景 hero object 与角色脸部都属于 P0 时，使用紧密主焦点单元或足够景深，不写两个独立的浅景深锐平面。不要同时写 “everything in focus” 与 “shallow depth of field/creamy bokeh”。
6. 玻璃/镜面反射。反射只作为光学层，不覆盖主焦点。玻璃位于镜头与人物之间时，镜头段限定 reflection 区域和强度，并写清不穿过脸、手和关键道具。
7. POV 与取景是核心锚点时，`pov`/`upper body` 等标签与 NL 的观看位置、裁切和前景关系都保留（Tier A）；不要因为 NL 写了 viewer's seat 或 framed from the waist up 就删标签。标签规范化和语义等价按 [tag-normalization.md](../tag-normalization.md) 执行，不把 `pov` 自动当作 `eye-level`，也不把 `medium shot` 自动当作 `upper body`。

## 标签与自然语言
- 标签：`pov`、`upper body`、`cowboy shot`、`close-up`、`from above`、`from below`、`straight-on`、`depth of field`、`blurry background` 等，只在当前版本/词表确认且能稳定识别时使用；一段只保留一个主视点、一个主取景、一个主景深/焦点标签。
- 镜头段：视点归属、POV 手/手臂、前景物、主体裁切、角度、距离、焦点策略和景深层、镜头感。标签已写的核心取景/视点若只被机械重复为 “medium shot”，要重写成具体关系；POV 标签与视点说明的受保护重复保留。F0/F1 的清晰度用可见结果表达，不输出内部焦点术语。
- 删除：未经 profile 核对的 `eye-level`、`foreground hand`、`table edge`、`chair back` 等构图散文不放标签段。`eye-level` 不是由 `pov` 自动覆盖的高度，用户明确要求时保留在镜头段；POV 标签与 NL 的视点说明都保留，不删“第一人称视角”这一核心关系；与当前取景冲突的镜头标签直接删。

## 兼容性检查
- `pov` 与 over-the-shoulder 构图/`from behind` 冲突；看到视点人物的肩背就改后者。
- `pov` 与视点人物的完整头脸冲突；只保留手/手臂，或改第三人称。
- `pov` + `looking at viewer` 可以共存：对侧角色看向镜头就是看向观看者。
- `pov` + `upper body` 可以共存：取景针对对侧主体；前景手/桌面在镜头段补充。
- `close-up` + `full body`、`upper body` + `full body`（同一主体）冲突。
- `wide-angle` + `telephoto` 冲突；`shallow depth of field` + sharp background/everything in focus 冲突。前景 hero object + 角色脸部可以兼容，但要使用一套焦点策略，让 F0 最清晰并保持 F1 可读。
- 前景手遮挡主体必须是有意设计，并写清遮挡范围和主体可见性。

## 写入模板
- 标签：`pov, upper body` 或 `pov, close-up`；需要时加 `from above`/`from below`/`straight-on`，不把 `eye-level` 当标签。
- 镜头段：From the viewer's seat … framed from the waist up … focus on … near hand slightly soft … background softly blurred.
- 删除条件：与取景冲突的镜头标签、只机械重复标签的镜头句、无因果的焦距/f 值、与浅景深并存的 sharp background，以及已经由同等精度自然语言表达的非核心镜头重复。POV 标签和视点说明不删。用户明确要求的机位高度不能因为存在 `pov` 而删除。

## 验收
- 相机栈唯一且可画；POV 视点人物没有以完整头脸/后背出现。
- 取景范围与身体可见性一致；前景遮挡和主体可见性同时成立。
- 焦点落在主焦点单元或决定瞬间；前中后景清晰度分层合理，F1 的关键脸、眼睛或动作结果仍然可读。
- 镜头、景深、光线和主体关系不互相矛盾。
