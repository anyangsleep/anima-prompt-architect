# 01-quality-meta

字段：quality, metadata, year, safety

## 触发条件
用户指定版本、质量标签或数据集模式

## 生成规则
1. 质量/元信息/年份/安全位于标签段最前；随后才是人数、角色、作品、画师和通用标签。
2. 只保留与 profile 匹配的质量信息。Base 在用户未提供质量词时才用 `masterpiece, best quality, safe`，可保留一个 `score`（官方推荐 `score_7`）；Aesthetic 省略 score 和重复质量词；Turbo 只留高价值质量信息；未知版本省略版本专属质量词。
3. `score_N` 是唯一保留下划线的 score 标签；其他标签用空格代替下划线。不要同时堆叠多个人工质量词和多个 score。
4. 时间标签（`year 2025`、`newest`、`recent`、`mid`、`early`、`old`）只在用户指定时代或画风确实依赖时间时使用；年份和时期不要互相冲突。
5. 安全标签（`safe`、`sensitive`、`nsfw`、`explicit`）按用户要求或 profile 使用，不能改变主体含义。元信息标签（`highres`、`absurdres`、`anime screenshot`、`official art` 等）只在目标明确时使用；模型有 tag dropout，不需要全部堆上。
6. 质量词不能替代主体、构图和光线信息。画师标签属于 02 层，质量元信息层不自动添加画师。

## 标签与自然语言
- 标签：质量、元信息、年份、安全只放规范标签；不把“warm light”“soft window light”“highly detailed anime illustration”这类描述塞进质量层。
- 镜头段：不重复质量词；风格和渲染需要自然语言时按 02 层写。
- 删除：重复质量词、多个冲突的 score、未知版本的专属质量词、与当前时间/安全设定无关的元信息标签。

## 验收
- 只有一个 profile 的质量策略；质量词不重复，score 数量受控。
- 时间、安全、元信息不冲突，也不改变主体含义。
- 没有把普通描述短语伪装成质量标签。
