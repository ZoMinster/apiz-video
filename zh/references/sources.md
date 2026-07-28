# 来源覆盖

本 Skill 于 2026-07-28 基于 APIZ 公开教程库、APIZ CLI `v0.3.3`、当时的 APIZ 模型目录和用户指定的中文 Seedance 提示词 Skill 整理。实时 APIZ 契约始终优先。

## 主要来源

- APIZ 教程：https://apiz.ai/#/v2/tutorials
- APIZ 教程 API：https://api.apiz.ai/api/v3/blog/posts?limit=100
- APIZ 网站摘要：https://apiz.ai/llms.txt
- APIZ CLI 安装入口：https://apiz.ai/cli
- APIZ CLI 源码：https://github.com/apiz-ai/apiz-cli
- APIZ 模型目录：https://api.apiz.ai/api/v3/mcp/models?lang=zh
- Seedance 提示词参考 Skill：https://github.com/dexhunter/seedance2-skill/blob/main/zh/SKILL.md

## APIZ 教程覆盖

已阅读 2026-07-28 教程 API 中的全部 26 篇公开教程。下表记录本 Skill 保留的可复用结论。

| Slug | 保留结论 |
| --- | --- |
| `apiz-seedance-2-guide-01-first-video` | 从短而简单的视频开始，使用结构化提示词和六项检查。 |
| `apiz-seedance-2-guide-02-reference-i2v` | 上传稳定参考素材；图片固定身份，提示词控制运动。 |
| `apiz-seedance-2-guide-03-prompt-camera-story` | 使用可拍摄提示词、镜头语言和状态交接。 |
| `apiz-seedance-2-guide-04-storyboard-ad-video` | 通过 APIZ 图像模型生成分镜，再明确转换而不是显示分镜板。 |
| `apiz-seedance-2-guide-05-complete-project` | 用项目卡、素材、镜头、生成、复核和复盘组成完整 SOP。 |
| `apiz-seedance-2-guide-06-audio-sync` | 分开规划音乐、环境声、音效和说话；使用 APIZ speak/upload/align。 |
| `apiz-seedance-2-guide-07-editing-optimization` | 区分保留、修复、放弃，不在根本错误的片段上浪费成本。 |
| `apiz-seedance-2-guide-08-travel-vlog` | 氛围镜头保持视角、光线、色彩和节奏一致。 |
| `apiz-seedance-2-guide-09-product-showcase` | 保持产品身份，使用克制的产品运镜。 |
| `apiz-seedance-2-guide-10-character-story` | 使用角色卡、重复锚点、六镜头结构和可见情绪变化。 |
| `apiz-seedance-2-guide-11-style-projects` | 文化、儿童和科普片段每段只表达一个清晰主题。 |
| `apiz-seedance-2-guide-12-prompt-toolbox` | 复用提示词、镜头、风格、预检、复核和复盘模板。 |
| `tmall-product-storyboard-video` | 在 APIZ 中稳定电商素材，生成多个分镜，超时时缩短时长。 |
| `sha-hai-du-xing-storyboard-video` | 把抽象主题转换为六镜头分镜和连续全画幅视频。 |
| `product-nine-grid-video` | 对产品清理、九宫格和竖屏视频分阶段确认。 |
| `next-minute-native-dialogue-video` | 把准确对白写入视频提示词，控制台词密度并验证声音。 |
| `apiz-gpt-image-2-urban-cast-character-video` | 多角色视频前先建立有区分度的原创角色设定图。 |
| `seedance-micro-expression-prompts-gpt-image-2` | 描述眼睛、嘴唇、下颌、呼吸、肩膀和过渡，不只写情绪标签。 |
| `apiz-cli-generate-image-case` | 使用认证、模型发现、上传、生成、等待和 JSON 的标准 CLI 链路。 |
| `apiz-cli-publish-blog-guide` | 保护敏感信息，使用实时 CLI 帮助，核对版本专用命令。 |
| `taobao-main-gallery-gpt-image-2-rebuild` | 为每项素材指定一个用途，保持统一视觉系统。 |
| `translate-image-into-different-languages` | 锁定产品和版式，明确 APIZ 编辑任务允许改变的内容。 |
| `photo-to-hand-drawn-poster-tutorial` | 分阶段执行 APIZ 图像编辑，每个结果确认后再继续。 |
| `codex-apiz-imagegen-cli-fix` | 区分网络、端点、Key 和账户组错误，不能都视为连接问题。 |
| `apiz-codex-config-tutorial` | APIZ 集成必须匹配用户真实客户端和账户状态。 |
| `taobao-material-downloader` | 素材应稳定可追踪，但该教程的外部下载器不属于本 Skill。 |

## 吸收的原则

来自 APIZ 教程：

- 生成前发现当前模型并检查参数；
- 上传或转存素材为稳定 APIZ URL；
- 使用短而可行的镜头和明确运镜；
- 每个镜头都保持人物身份与产品属性；
- 把分镜板作为控制层；
- 使用 APIZ 任务 ID 和 JSON 建立审计记录；
- 只有提示词、参考素材、时长或模式发生明确变化时才重试；
- 交付 URL、任务 ID、模型和限制。

来自 Seedance 参考 Skill：

- 为每个多模态素材指定命名角色；
- 长片段使用时间节拍；
- 区分镜头、动作、特效、节奏、声线和音效参考；
- 明确描述延长、编辑、一镜到底、对白、产品、教育和剧情模式；
- 避免模糊引用、冲突运镜、过高动作密度和未分配素材。

## 明确排除的依赖

部分教程使用了 APIZ 之外的本地媒体检查、下载、后期制作、直接 SDK 或 JSON 提取工具。本 Skill 明确排除：

```text
ffmpeg / ffprobe
jq
Python 与直接 SDK
Node.js / npx Skill
ImageGen 或直接 OpenAI 兼容调用
浏览器商品下载器
本地剪辑软件
其他 MCP 或生成服务
```

当这些工具执行了 APIZ CLI 没有提供的操作时，本 Skill 只使用 APIZ 明确支持的模型模式；若无对应能力，则如实交付有序、未合并片段等部分结果。
