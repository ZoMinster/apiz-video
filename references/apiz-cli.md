# APIZ CLI Reference

Verified against the public APIZ CLI `v0.3.3` on 2026-07-28. Treat live `--help` and model metadata as authoritative when they differ from this snapshot.

## Contents

- Runtime boundary
- Installation and configuration
- Command tree
- Video preflight
- Model discovery
- Media preparation
- Generation and tasks
- Speech and alignment
- JSON handling
- Failure handling

## Runtime Boundary

Use the `apiz` binary for all production operations. Do not require a JSON parser, media inspector, transcoder, downloader, SDK, or another service. Read CLI JSON output directly.

This Skill does not bootstrap its own dependency. If `apiz` is missing, stop and direct the user to the official installer at `https://apiz.ai/cli`. Resume only after APIZ is available; do not invoke another executable, installer, or package manager from the Skill.

## Installation And Configuration

Check the binary:

```bash
apiz --version
apiz --help
```

Login interactively so the key is not placed in shell history:

```bash
apiz auth login
apiz auth status --json
```

The CLI reads configuration in this order:

1. Global flags such as `--api-key`, `--base-url`, and `--profile`.
2. `APIZ_API_KEY`, `APIZ_BASE_URL`, `APIZ_TIMEOUT`, and storage-related APIZ environment variables.
3. A saved profile in `~/.config/apiz/config.toml`.
4. Built-in defaults, including `https://api.apiz.ai`.

Do not pass a real key in a command unless an isolated automation environment explicitly requires it. Never print or persist the key in a project.

Useful global flags:

```text
--json
--yaml
--table
--profile <name>
--timeout <duration>
--max-retries <count>
--base-url <url>
```

Prefer `--json` for agent workflows.

## Command Tree

The `v0.3.3` top-level commands are:

| Command | Purpose |
| --- | --- |
| `account` | Balance and daily check-in |
| `align` | Word-level timestamps from audio plus known text |
| `auth` | Saved APIZ profiles and API keys |
| `blog` | Publish APIZ tutorial Markdown |
| `completion` | Shell completion |
| `generate` | Submit generation work |
| `models` | List models and inspect metadata/docs |
| `parse` | Resolve supported public video share links |
| `skills` | List and publish APIZ Skills |
| `speak` | APIZ speech synthesis |
| `tasks` | Get or wait for async tasks |
| `transfer` | Mirror a public image or audio URL into APIZ CDN |
| `upload` | Upload a local file to APIZ storage |
| `user` | Read or update the current APIZ user profile |
| `voices` | List public and account voices |

The video workflow normally needs only `auth`, `account`, `models`, `upload`, `transfer`, `parse`, `generate`, `tasks`, `voices`, `speak`, and `align`.

## Video Preflight

Run before the first paid task in a session:

```bash
apiz --version
apiz auth status --json
apiz account balance --json
```

Interpret failures precisely:

- missing command: stop and direct the user to the official APIZ installer;
- no active profile: run `apiz auth login`;
- authentication error: re-login or select the correct profile;
- insufficient balance: stop before generation and tell the user;
- old command tree: update APIZ from the official installer.

## Model Discovery

List the current video catalog:

```bash
apiz models list --category video --json
```

Inspect one model:

```bash
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

`models list` can expose current IDs, categories, availability, hot/new markers, and task statistics. `models info` and `models docs` may expose description, schema, accepted modes, pricing, and examples. Some models do not return human-readable docs; do not treat empty docs as permission to invent parameters.

Re-run discovery when:

- beginning a new user production;
- a model returns a schema error;
- the user asks for a capability not present in the current selection;
- price, quality, speed, duration, audio, or reference count matters.

Current APIZ capability snapshot, verified on 2026-07-28:

| Model | APIZ-reported capability summary |
| --- | --- |
| `st-ai/super-seed2-lite` | Text, image, video, and audio references can be combined; 4-15 second output. |
| `st-ai/super-seed2` | Text-to-video, image-to-video, first/last frame, multimodal reference, native audio and lip sync; up to 9 images, 3 videos, and 3 audio files; 4-15 seconds; up to 2K. |
| `ark/seedance-2.0` | Mini/Fast/Standard variants; text, first/last frame, mixed references, edit, extension, search enhancement, and Asset URI workflows; 4-15 seconds; variant-dependent resolution. |

This table is a selection aid, not a parameter schema. Re-read the model before every paid task.

## Media Preparation

Upload a local image, video, or audio file:

```bash
apiz upload <local-file> \
  --folder apiz-video/<project> \
  --remark "<role>" \
  --json
```

Optional upload flags include `--content-type`, `--folder`, `--remark`, and `--uploader`.

Mirror a public image or audio URL:

```bash
apiz transfer <external-url> --type image --json
apiz transfer <external-url> --type audio --json
```

`transfer --type` is documented for `image` or `audio`, not arbitrary video. For a public video share link supported by APIZ:

```bash
apiz parse <share-url> --json
```

For an ordinary local reference video, use `apiz upload`. Preserve the returned public URL and content type.

## Generation And Tasks

Generation syntax:

```bash
apiz generate <prompt> [flags]
```

Documented generation flags in `v0.3.3`:

| Flag | Purpose |
| --- | --- |
| `--model <id>` | APIZ model ID |
| `--image-url <url>` | One image input for image-to-image/video |
| `--image-size <value>` | Image output size when applicable |
| `--aspect-ratio <ratio>` | Video/image ratio such as `16:9` or `9:16` |
| `--duration <seconds>` | Requested video duration |
| `--params '<json>'` | Model-specific fields and arrays |
| `--wait` | Wait for a terminal result |
| `--interval <duration>` | Poll interval with `--wait` |
| `--wait-timeout <duration>` | Total wait budget, default 10 minutes |

Text-to-video example:

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --duration 5 \
  --aspect-ratio "16:9" \
  --wait \
  --wait-timeout 10m \
  --json
```

Image-to-video example:

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --image-url "$IMAGE_URL" \
  --duration 5 \
  --aspect-ratio "9:16" \
  --wait \
  --json
```

For multimodal arrays, construct `--params` only from the selected model's live contract:

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --params '<schema-confirmed JSON>' \
  --wait \
  --json
```

Do not assume that `image_files`, `image_urls`, `video_files`, `audio_files`, `ratio`, or `resolution` are interchangeable across models.

If `models docs` is empty, APIZ's public Seedance tutorial provides this fallback for multiple images on `st-ai/super-seed2-lite`:

```bash
apiz generate "$PROMPT" \
  --model st-ai/super-seed2-lite \
  --params '{"image_files":["<primary-reference-url>","<scene-reference-url>"]}' \
  --duration 8 \
  --aspect-ratio "16:9" \
  --wait \
  --json
```

This fallback is model-specific. Preserve array order and use explicit roles in the prompt. Do not infer video/audio field names from it.

Asynchronous flow:

```bash
apiz generate "$PROMPT" --model "$MODEL_ID" --json
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --interval 5s --wait-timeout 10m --json
```

`tasks get` performs one read. `tasks wait` polls until success, failure, or timeout.

## Speech And Alignment

List voices:

```bash
apiz voices list --status active --json
```

Generate speech:

```bash
apiz speak "$VOICEOVER" \
  --model speech-2.8-hd \
  --voice <voice-id> \
  --speed 1.0 \
  --output-file voiceover.mp3 \
  --json
```

Supported `speak` speed is documented as `0.5` to `2.0`. Available speech model choices and voice IDs can change; inspect live output.

Upload the audio through APIZ and align known text:

```bash
apiz upload voiceover.mp3 --folder apiz-video/<project>/audio --json

apiz align "$VOICEOVER" \
  --audio "$VOICEOVER_URL" \
  --mode speech \
  --output-file alignment.json \
  --json
```

`align` accepts `speech` or `singing`, a required public audio URL, an optional punctuation mode, and a wait timeout. This creates timing data; it does not itself merge audio into video.

For native dialogue generated inside the video, put exact timed dialogue in the video prompt. An `audio_files` reference is not a reliable substitute for final spoken lines.

## JSON Handling

Always retain the full APIZ response until the task is delivered. Read these fields when present:

```text
task_id
status
model
result
error
message
price or usage
```

Result shapes differ by model. Inspect the actual `result` object and identify usable image, video, or audio URLs without assuming one universal path.

Do not report success when:

- status is pending or processing;
- a wait operation timed out;
- status says completed but no usable result URL exists;
- the returned media type does not match the requested deliverable.

## Failure Handling

- Authentication failure: stop and ask the user to run or complete `apiz auth login`.
- Balance failure: stop and report the required balance action.
- Invalid field: re-run `models info` and remove or rename only the rejected field.
- Inaccessible reference: upload the local file through APIZ or transfer a supported public image/audio URL.
- `stage_timeout`: shorten duration, reduce reference count, or split the shot; do not repeat unchanged input.
- Task wait timeout: preserve the task ID and use `apiz tasks get` or `apiz tasks wait` again before resubmitting.
- Model unavailable: select another currently listed APIZ model only after matching its live schema to the same intent.

## Primary Sources

- APIZ website and installer: https://apiz.ai/
- APIZ CLI installer: https://apiz.ai/cli
- APIZ model catalog: https://api.apiz.ai/api/v3/mcp/models?lang=zh
- APIZ tutorials: https://apiz.ai/#/v2/tutorials
- APIZ CLI source: https://github.com/apiz-ai/apiz-cli
