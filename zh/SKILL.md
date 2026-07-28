---
name: apiz-video
description: 仅使用 APIZ CLI 规划、编写提示词、生成、监控和质检 AI 视频。适用于文生视频、图生视频、多参考或 Seedance 视频、分镜板、产品广告、角色一致性短片、原生对白、旁白对齐、视频延长或编辑、长视频分段项目，以及明确要求只使用 apiz 且不引入其他运行时依赖的任务。交付 APIZ 任务 ID、结果 URL、模型选择、参数，并如实说明尚未合并的分段。
---

# APIZ 视频生成

通过 APIZ 完成从需求到可用视频结果的全流程。把视频生成当作受控生产流程：明确交付物、检查 APIZ 实时能力、准备稳定参考素材、设计提示词和镜头、提交任务、检查结果，并只在有明确修改方案时重试。

## 严守依赖边界

- 只把 `apiz` 作为运行时可执行程序，只使用 APIZ 完成生成、存储、语音、对齐、解析和任务管理。
- 假定 APIZ CLI 已安装。找不到 `apiz` 时停止，并引导用户访问 `https://apiz.ai/cli`；不得调用其他程序安装它。
- 不得要求或调用 `ffmpeg`、`ffprobe`、`jq`、Python、Node.js、ImageGen、其他 MCP、其他模型 API、下载 Skill 或本地剪辑软件。
- 即使 APIZ 模型 ID 中出现其他提供商名称，也只能通过 `apiz` 调用图像、视频、音频和工具模型。
- 直接读取 JSON 输出，不得为了提取字段引入 `jq`。
- 不得在命令、日志、文件、对话或版本控制中暴露 API Key。优先运行不带明文 Key 的 `apiz auth login`。
- 不得声称独立片段已经合并。仅在 APIZ 模型明确支持延长、编辑或融合时完成合成，否则交付按顺序排列的片段。

## 按需读取参考资料

- 执行命令或排查认证、模型、上传、任务问题前，读取 [references/apiz-cli.md](references/apiz-cli.md)。
- 编写提示词、映射多模态素材、设计运镜、对白、声音、编辑或延长时，读取 [references/seedance-prompting.md](references/seedance-prompting.md)。
- 处理多镜头、分镜板、产品广告、角色短片、Vlog、科普或超过单任务时长的视频时，读取 [references/video-workflows.md](references/video-workflows.md)。
- 消耗积分前，以及决定是否重试前，读取 [references/quality-control.md](references/quality-control.md)。
- 只有在核对来源、教程覆盖或刷新文档时，读取 [references/sources.md](references/sources.md)。

## 执行完整生产流程

### 1. 判断任务类型

先判断用户需要的是：

- 创意、脚本、分镜或提示词，不生成；
- 一个视频片段；
- 一组有顺序的镜头；
- 可能需要 APIZ 延长或融合的长视频；
- 修改已有视频；
- 原生对白、生成旁白、音乐/节奏参考或静音画面。

用户只要求策划或提示词时，不得提交付费任务。用户明确要求“创建、生成、渲染、制作”时，才视为授权必要的 APIZ 任务。不得暗中增加任务数量：默认每个镜头先生成一个草稿，再只针对失败镜头重试。

收集或合理推断最小项目卡：

```text
用途与受众：
平台与画幅：
目标时长：
主体与场景：
必要动作或剧情节点：
视觉风格与镜头语言：
参考图片/视频/音频：
对白、旁白、音乐和音效：
必须保持的细节：
必须避免的内容：
交付形式：单片段、分段或 APIZ 合成结果
```

在不改变用户意图时采用以下默认值：

- 通用或横屏视频使用 `16:9`，竖屏社交视频使用 `9:16`。
- 单一动作先从 5 秒开始；只有镜头计划足够清晰时才使用 10-15 秒。
- 每个短镜头只安排一个主要动作和一种克制运镜。
- 用户没有明确要求时，不生成画面文字。

只有当未知信息会改变模型模式、参考素材映射、成本规模或交付类型时才提问。

### 2. 执行 APIZ 预检

提交付费任务前检查 CLI、登录状态和余额：

```bash
apiz --version
apiz auth status --json
apiz account balance --json
```

找不到 `apiz` 时停止，并引导用户访问 `https://apiz.ai/cli`。只有 APIZ CLI 可用后才能继续；不得从本 Skill 调用安装器或包管理器。

通过 APIZ 自身完成登录：

```bash
apiz auth login
```

认证或余额失败时，在生成前停止并说明准确的下一步。不得要求用户在对话中粘贴 Key。

### 3. 发现实时模型契约

每个新项目都重新查询，因为模型 ID、参数、可用状态、成功率和价格可能变化：

```bash
apiz models list --category video --json
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

根据任务模式、当前可用性、质量、速度、参考素材类型、原生音频、时长和余额选择模型。以下仅作为起点，不能代替实时查询：

- `st-ai/super-seed2-lite`：短视频草稿和混合参考流程的首选候选。
- `st-ai/super-seed2`：需要更完整 Seedance 多模态控制或更高质量时的首选候选，但必须确认实时契约支持需求。
- `ark/seedance-2.0`：需要 APIZ 暴露的 Ark 变体、首尾帧、编辑、延长或 Asset 流程时考虑，字段必须由实时契约确认。
- 文生、图生、参考或动作控制专用端点：当其契约更直接匹配需求时优先使用。

不得臆造参数。`models docs` 为空时，使用 `models info`、CLI 已确认参数和模型返回的元数据。遇到参数校验错误，先重新读取契约再修改命令。

### 4. 通过 APIZ 统一素材

上传本地素材：

```bash
apiz upload <local-file> --folder apiz-video/<project> --json
```

需要稳定保存公网图片或音频时：

```bash
apiz transfer <public-url> --type image --json
apiz transfer <public-url> --type audio --json
```

解析 APIZ 支持的公开视频分享链接：

```bash
apiz parse <share-url> --json
```

只有模型明确接受公网视频 URL 时才直接使用。否则要求用户提供本地文件，并通过 `apiz upload` 上传。

记录所有返回 URL，并保持数组顺序。为每个素材指定明确角色：主体身份、首帧、尾帧、场景、服装、产品、道具、镜头、动作、特效、节奏、声音、音乐或音效。

### 5. 先规划镜头再写最终提示词

单片段要定义开始状态、一个主要变化和结束状态。多镜头项目先写镜头表：

```text
镜头 | 时长 | 主体/场景 | 动作 | 运镜 | 连续性输入 | 连续性输出 | 声音 | 参考素材
```

出现以下情况时必须拆分：

- 目标时长超过所选模型最大时长；
- 一个镜头包含多个无关动作；
- 多镜头之间需要保持角色、产品、道具或场景连续；
- 15 秒内超过两三句短对白；
- 分镜板或参考板能明显减少歧义。

在每个镜头重复不可变的角色或产品锚点。把上一镜头结束状态写入下一镜头开场描述。

### 6. 编写可拍摄提示词

按以下顺序组织：

```text
参考素材角色 + 主体锚点 + 场景 + 可见动作 + 景别/运镜
+ 时间节拍 + 转场/特效 + 对白/声音 + 风格/光线/情绪 + 排除项
```

10-15 秒视频使用 `0-3s`、`3-7s`、`7-12s`、`12-15s` 等时间段。每一段都必须在物理上可实现。

使用所选模型要求的准确引用语法。APIZ 教程可能写 `@图片1`，有些模型契约使用 `@image_file_1`；以数组顺序和实时模型契约为准。明确说明每个素材控制什么，不要只写“参考素材”。

提交前确认：

- 每个输入都有命名用途；
- 运镜要求互不冲突；
- 动作密度符合时长；
- 角色、产品、道具和服装锚点明确；
- 明确排除不需要的文字、水印、重复主体和重新设计；
- 原生对白注明说话者、时间、情绪和可见口型。

### 7. 通过 APIZ 提交

实时契约允许时优先使用简单参数：

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --duration "$DURATION" \
  --aspect-ratio "$ASPECT_RATIO" \
  --wait \
  --wait-timeout 10m \
  --json
```

图生视频：

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --image-url "$IMAGE_URL" \
  --duration "$DURATION" \
  --aspect-ratio "$ASPECT_RATIO" \
  --wait \
  --wait-timeout 10m \
  --json
```

只有字段已由实时模型契约确认时，才使用 `--params '<json>'` 传递图片、视频或音频数组。不得直接复制未核对的旧教程参数。

当 `models docs` 为空时，以下多图写法只能作为 `st-ai/super-seed2-lite` 的 APIZ 官方教程回退方案：

```bash
apiz generate "$PROMPT" \
  --model st-ai/super-seed2-lite \
  --params '{"image_files":["<primary-reference-url>","<scene-reference-url>"]}' \
  --duration 8 \
  --aspect-ratio "16:9" \
  --wait \
  --json
```

保持素材数组与提示词角色顺序一致。没有当前 APIZ 证据时，不得把 `image_files` 推广到其他模型。

异步任务必须保留任务 ID：

```bash
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --interval 5s --wait-timeout 10m --json
```

读取 `status`、`result`、`error` 和 `message`。只有终态成功且存在可用结果 URL 时，才能视为完成。

### 8. 检查并有针对性地重试

检查完整视频，不能只看封面帧。评估主体一致性、动作、运镜、连续性、风格、音频/对白和排除项。遵循 [references/quality-control.md](references/quality-control.md)。

先明确失败原因，再修改控制该问题的输入：

- 主体漂移：改进或减少参考图，加强不可变锚点；
- 动作失败：缩减为一个主要动作；
- 镜头不稳：改为固定镜头或缓慢推进；
- 直接显示分镜板：明确分镜板只是计划，不是画面对象；
- `stage_timeout`：缩短时长、减少参考素材或拆分镜头；
- 缺少原生对白：减少台词，把准确台词和时间直接写入视频提示词。

不得原样重提失败任务，也不得切换到 APIZ 之外的工具。

### 9. 交付可复现结果

返回：

- 最终 APIZ 结果 URL，或按顺序排列的片段 URL；
- 每个交付结果的任务 ID；
- APIZ 模型 ID 和关键参数；
- 最终提示词或简明提示词摘要；
- 参考素材角色映射；
- 已知限制、失败片段或尚未合并的边界；
- 有助于复现时提供准确 APIZ 命令，并去除敏感信息。

长视频必须按故事顺序提供分段清单。如果 APIZ 没有输出一个合成结果，要明确说明。
