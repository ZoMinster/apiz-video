# APIZ CLI 参考

本文件已于 2026-07-28 按公开 APIZ CLI `v0.3.3` 核对。若本文件与实时 `--help` 或模型元数据冲突，以实时结果为准。

## 目录

- 运行时边界
- 安装与配置
- 命令树
- 视频预检
- 模型发现
- 素材准备
- 生成与任务
- 语音与对齐
- JSON 处理
- 故障处理

## 运行时边界

所有生产操作只使用 `apiz`。不得依赖 JSON 解析器、媒体检查器、转码器、下载器、SDK 或其他服务。直接读取 CLI 的 JSON 输出。

本 Skill 不自行安装依赖。找不到 `apiz` 时停止，并引导用户访问 `https://apiz.ai/cli`。APIZ 可用后再继续；不得从 Skill 调用其他可执行程序、安装器或包管理器。

## 安装与配置

检查 CLI：

```bash
apiz --version
apiz --help
```

交互式登录，避免把 Key 写入命令历史：

```bash
apiz auth login
apiz auth status --json
```

CLI 按以下优先级读取配置：

1. `--api-key`、`--base-url`、`--profile` 等全局参数。
2. `APIZ_API_KEY`、`APIZ_BASE_URL`、`APIZ_TIMEOUT` 和 APIZ 存储相关环境变量。
3. `~/.config/apiz/config.toml` 中保存的配置档案。
4. 内置默认值，包括 `https://api.apiz.ai`。

除非隔离的自动化环境明确要求，否则不要在命令中传递真实 Key。不得在项目中打印或保存 Key。

常用全局参数：

```text
--json
--yaml
--table
--profile <name>
--timeout <duration>
--max-retries <count>
--base-url <url>
```

Agent 工作流优先使用 `--json`。

## 命令树

`v0.3.3` 顶层命令：

| 命令 | 用途 |
| --- | --- |
| `account` | 查询余额和每日签到 |
| `align` | 根据音频和已知文本生成逐词时间戳 |
| `auth` | 管理 APIZ 配置档案与 API Key |
| `blog` | 发布 APIZ 教程 Markdown |
| `completion` | Shell 自动补全 |
| `generate` | 提交生成任务 |
| `models` | 列出模型并查询元数据/文档 |
| `parse` | 解析支持的公开视频分享链接 |
| `skills` | 列出和发布 APIZ Skill |
| `speak` | APIZ 语音合成 |
| `tasks` | 查询或等待异步任务 |
| `transfer` | 把公网图片或音频转存到 APIZ CDN |
| `upload` | 把本地文件上传到 APIZ 存储 |
| `user` | 查询或更新当前 APIZ 用户资料 |
| `voices` | 列出公共声音和账户声音 |

视频工作流通常只需要 `auth`、`account`、`models`、`upload`、`transfer`、`parse`、`generate`、`tasks`、`voices`、`speak` 和 `align`。

## 视频预检

每次会话首次提交付费任务前运行：

```bash
apiz --version
apiz auth status --json
apiz account balance --json
```

准确区分错误：

- 找不到命令：停止并引导用户使用 APIZ 官方安装入口；
- 没有活动配置：运行 `apiz auth login`；
- 认证错误：重新登录或选择正确配置；
- 余额不足：在生成前停止并告知用户；
- 命令树过旧：引导用户通过 APIZ 官方入口更新。

## 模型发现

列出当前视频模型：

```bash
apiz models list --category video --json
```

查看单个模型：

```bash
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

`models list` 可返回当前 ID、分类、可用性、热门/新模型标记和任务统计。`models info` 与 `models docs` 可能返回描述、参数结构、模式、价格和示例。文档为空不代表可以猜参数。

以下情况必须重新查询：

- 开始新的生成项目；
- 模型返回参数结构错误；
- 用户要求当前模型未显示的能力；
- 价格、质量、速度、时长、音频或参考素材数量会影响选择。

2026-07-28 的 APIZ 能力快照：

| 模型 | APIZ 返回的能力摘要 |
| --- | --- |
| `st-ai/super-seed2-lite` | 可组合文字、图片、视频和音频参考；输出 4-15 秒。 |
| `st-ai/super-seed2` | 文生、图生、首尾帧、多模态参考、原生音频与口型同步；最多 9 图、3 视频、3 音频；4-15 秒；最高 2K。 |
| `ark/seedance-2.0` | Mini/Fast/Standard；文生、首尾帧、混合参考、编辑、延长、联网增强和 Asset URI；4-15 秒；分辨率取决于变体。 |

该表只用于选择候选模型，不是参数契约。每次付费任务前都要重新读取模型。

## 素材准备

上传本地图片、视频或音频：

```bash
apiz upload <local-file> \
  --folder apiz-video/<project> \
  --remark "<role>" \
  --json
```

上传可选参数包括 `--content-type`、`--folder`、`--remark` 和 `--uploader`。

转存公网图片或音频：

```bash
apiz transfer <external-url> --type image --json
apiz transfer <external-url> --type audio --json
```

`transfer --type` 只声明支持 `image` 或 `audio`，不能假定支持任意视频。对于 APIZ 支持的公开视频分享链接：

```bash
apiz parse <share-url> --json
```

普通本地参考视频使用 `apiz upload`。保留返回的公开 URL 和内容类型。

## 生成与任务

生成命令：

```bash
apiz generate <prompt> [flags]
```

`v0.3.3` 已确认的生成参数：

| 参数 | 用途 |
| --- | --- |
| `--model <id>` | APIZ 模型 ID |
| `--image-url <url>` | 图生图或图生视频的单图输入 |
| `--image-size <value>` | 适用时指定图片输出尺寸 |
| `--aspect-ratio <ratio>` | `16:9`、`9:16` 等画幅 |
| `--duration <seconds>` | 视频时长 |
| `--params '<json>'` | 模型专用字段和数组 |
| `--wait` | 等待任务终态 |
| `--interval <duration>` | `--wait` 的轮询间隔 |
| `--wait-timeout <duration>` | 总等待时间，默认 10 分钟 |

文生视频：

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --duration 5 \
  --aspect-ratio "16:9" \
  --wait \
  --wait-timeout 10m \
  --json
```

图生视频：

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --image-url "$IMAGE_URL" \
  --duration 5 \
  --aspect-ratio "9:16" \
  --wait \
  --json
```

多模态数组只能按所选模型的实时契约构造：

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --params '<schema-confirmed JSON>' \
  --wait \
  --json
```

不得假定不同模型的 `image_files`、`image_urls`、`video_files`、`audio_files`、`ratio` 或 `resolution` 可以互换。

当 `models docs` 为空时，APIZ 官方 Seedance 教程为 `st-ai/super-seed2-lite` 提供了以下多图回退写法：

```bash
apiz generate "$PROMPT" \
  --model st-ai/super-seed2-lite \
  --params '{"image_files":["<primary-reference-url>","<scene-reference-url>"]}' \
  --duration 8 \
  --aspect-ratio "16:9" \
  --wait \
  --json
```

该写法只适用于此模型。保持数组顺序并在提示词中说明角色，不得据此猜测视频或音频字段名。

异步流程：

```bash
apiz generate "$PROMPT" --model "$MODEL_ID" --json
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --interval 5s --wait-timeout 10m --json
```

`tasks get` 查询一次；`tasks wait` 持续轮询到成功、失败或超时。

## 语音与对齐

列出声音：

```bash
apiz voices list --status active --json
```

生成语音：

```bash
apiz speak "$VOICEOVER" \
  --model speech-2.8-hd \
  --voice <voice-id> \
  --speed 1.0 \
  --output-file voiceover.mp3 \
  --json
```

`speak` 的速度范围为 `0.5` 到 `2.0`。模型和声音 ID 可能变化，以实时列表为准。

通过 APIZ 上传音频并对齐已知文本：

```bash
apiz upload voiceover.mp3 --folder apiz-video/<project>/audio --json

apiz align "$VOICEOVER" \
  --audio "$VOICEOVER_URL" \
  --mode speech \
  --output-file alignment.json \
  --json
```

`align` 接受 `speech` 或 `singing`，必须提供公网音频 URL，并可指定标点模式和等待时间。它只生成时间数据，不会自动把音频合入视频。

需要视频模型生成原生对白时，把带时间的准确台词写入视频提示词。`audio_files` 不能视为可靠的对白注入方式。

## JSON 处理

交付前保留完整 APIZ 响应，读取存在的以下字段：

```text
task_id
status
model
result
error
message
price 或 usage
```

不同模型的 `result` 结构可能不同。检查实际对象，识别可用图片、视频或音频 URL，不得假设统一路径。

以下情况不得报告成功：

- 状态仍为 pending 或 processing；
- 等待操作超时；
- 状态显示 completed，但没有可用结果 URL；
- 返回媒体类型不符合交付要求。

## 故障处理

- 认证失败：停止，让用户运行或完成 `apiz auth login`。
- 余额失败：停止并说明需要补充余额。
- 字段无效：重新运行 `models info`，只删除或重命名被拒绝字段。
- 参考素材不可访问：通过 APIZ 上传本地文件，或转存受支持的公网图片/音频。
- `stage_timeout`：缩短时长、减少参考素材或拆分镜头，不得原样重复。
- 等待超时：保留任务 ID，先再次运行 `apiz tasks get` 或 `apiz tasks wait`。
- 模型不可用：只在当前 APIZ 目录内选择契约与原意匹配的替代模型。

## 主要来源

- APIZ 网站与安装入口：https://apiz.ai/
- APIZ CLI 安装入口：https://apiz.ai/cli
- APIZ 模型目录：https://api.apiz.ai/api/v3/mcp/models?lang=zh
- APIZ 教程：https://apiz.ai/#/v2/tutorials
- APIZ CLI 源码：https://github.com/apiz-ai/apiz-cli
