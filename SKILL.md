---
name: apiz-video
description: Use the APIZ CLI exclusively to plan, prompt, generate, monitor, and quality-check AI videos. Trigger for text-to-video, image-to-video, multi-reference or Seedance video, storyboards, product ads, character-consistent shorts, native dialogue, voiceover alignment, video extension or editing, long-form segmented projects, and requests that explicitly require only apiz with no other runtime dependency. Return APIZ task IDs, result URLs, model choices, parameters, and an honest account of any unassembled segments.
---

# APIZ Video

Create usable video deliverables through APIZ from brief to result. Treat video generation as a controlled production workflow: clarify the deliverable, inspect live APIZ capabilities, prepare stable references, build prompts and shots, submit tasks, inspect results, and retry only with a concrete change.

When the user's working language is Chinese, read and follow the localized [zh/SKILL.md](zh/SKILL.md), including its Chinese references.

## Enforce The Dependency Boundary

- Use `apiz` as the only runtime executable and APIZ as the only generation, storage, speech, alignment, parsing, and task service.
- Assume the APIZ CLI is already installed. If `apiz` is absent, stop and direct the user to the official `https://apiz.ai/cli` installer; do not execute another program to install it.
- Do not require or invoke `ffmpeg`, `ffprobe`, `jq`, Python, Node.js, ImageGen, another MCP, another model API, a downloader Skill, or a local editing application.
- Call image, video, audio, and utility models only through `apiz`, even when the APIZ model ID names another provider.
- Read JSON directly. Do not add `jq` merely to extract fields.
- Do not expose an API key in commands, logs, files, chat, or version control. Prefer `apiz auth login` without an inline key.
- Do not silently claim that separate clips were merged. Use an APIZ model's documented extension, edit, or fusion mode when available; otherwise return an ordered segment set.

## Load The Right References

- Read [references/apiz-cli.md](references/apiz-cli.md) before running commands or diagnosing authentication, model, upload, or task behavior.
- Read [references/seedance-prompting.md](references/seedance-prompting.md) when writing prompts, mapping multimodal references, directing cameras, dialogue, sound, editing, or extension.
- Read [references/video-workflows.md](references/video-workflows.md) for multi-shot projects, storyboards, product ads, character stories, Vlogs, explainers, or videos longer than one model task.
- Read [references/quality-control.md](references/quality-control.md) before spending points and again before deciding whether to retry.
- Read [references/sources.md](references/sources.md) only when provenance, tutorial coverage, or a documentation refresh matters.

## Follow The Production Workflow

### 1. Classify The Request

Determine whether the user wants:

- a concept, script, storyboard, or prompt only;
- one generated clip;
- a set of ordered shots;
- a final long-form video that may require APIZ extension or fusion;
- a revision of an existing video;
- native dialogue, generated voiceover, music/rhythm reference, or silent visuals.

Do not submit a paid task when the user asked only for planning or prompting. A direct request to create, generate, render, or produce authorizes the necessary APIZ task. Do not silently multiply tasks: generate one draft per shot by default, then retry selectively.

Collect or infer the smallest useful project card:

```text
purpose and audience:
platform and aspect ratio:
target duration:
subject and setting:
required actions or story beats:
visual style and camera language:
reference image/video/audio inputs:
dialogue, voiceover, music, and sound:
must-preserve details:
must-avoid details:
delivery expectation: one clip, segments, or APIZ-assembled result
```

Use sensible defaults when they do not materially change the result:

- `16:9` for general or landscape video; `9:16` for vertical social video.
- Start with 5 seconds for a single action and 10-15 seconds only when the shot plan justifies it.
- Use one primary action and one restrained camera move per short shot.
- Omit generated text in the frame unless the user explicitly requires it.

Ask only when an unknown would change the model mode, reference mapping, cost scale, or deliverable type.

### 2. Run APIZ Preflight

Confirm the CLI, profile, and balance before a paid task:

```bash
apiz --version
apiz auth status --json
apiz account balance --json
```

If `apiz` is absent, stop and direct the user to `https://apiz.ai/cli`. Resume only after the APIZ CLI is available. Do not invoke an installer or package manager from this Skill.

Then authenticate through APIZ itself:

```bash
apiz auth login
```

If authentication or balance fails, stop before generation and state the exact next step. Never ask the user to paste a key into chat.

### 3. Discover The Live Model Contract

Do this for every new production session because model IDs, schemas, availability, success rates, and prices can change:

```bash
apiz models list --category video --json
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

Select by required mode, current availability, quality, speed, reference types, native audio, duration, and balance. Use these only as starting heuristics, never as a substitute for live discovery:

- `st-ai/super-seed2-lite`: default first candidate for short APIZ video drafts and mixed-reference workflows.
- `st-ai/super-seed2`: first candidate for fuller Seedance multimodal control or higher-fidelity work when the live contract supports the request.
- `ark/seedance-2.0`: consider when the user needs an APIZ-exposed Ark variant, first/last frames, edit, extension, or asset workflow confirmed by its live schema.
- Task-specific text, image, reference, or motion endpoints: prefer them when their live contract more directly matches the brief.

Never invent a parameter. If `models docs` is empty, use `models info`, the accepted CLI flags, and the selected model's returned metadata. On a validation error, re-read the live contract before changing the command.

### 4. Normalize References Through APIZ

Upload local inputs:

```bash
apiz upload <local-file> --folder apiz-video/<project> --json
```

Mirror public image or audio URLs when stability matters:

```bash
apiz transfer <public-url> --type image --json
apiz transfer <public-url> --type audio --json
```

Resolve a supported public video share link through APIZ when applicable:

```bash
apiz parse <share-url> --json
```

Use a public video URL directly only when the selected model accepts it. Otherwise ask for a local file and upload it with `apiz upload`.

Record every returned URL and preserve array order. Map each reference to one explicit role: subject identity, first frame, last frame, scene, wardrobe, product, prop, camera, motion, effect, rhythm, voice, music, or sound effect.

### 5. Plan Shots Before Writing The Final Prompt

For a single clip, define a beginning state, one main change, and an end state. For multi-shot work, build a shot table first:

```text
shot | duration | subject/scene | action | camera | continuity in | continuity out | audio | references
```

Split complex work when any of these is true:

- the target is longer than the selected model's maximum duration;
- a shot contains multiple unrelated actions;
- character, product, prop, or scene continuity matters across cuts;
- dialogue density exceeds two or three short lines per 15 seconds;
- a storyboard or reference board would reduce ambiguity.

Repeat immutable character or product anchors in every shot. Carry the previous shot's end state into the next shot's opening description.

### 6. Build A Filmable Prompt

Use this order:

```text
reference roles + subject anchors + setting + visible action + camera/framing
+ timed beats + transition/effects + dialogue/sound + style/light/mood + exclusions
```

For 10-15 second clips, use timed beats such as `0-3s`, `3-7s`, `7-12s`, `12-15s`. Keep each beat physically achievable.

Use the selected model's exact reference syntax. APIZ tutorials may show `@图片1`, while some model contracts use tokens such as `@image_file_1`; array order and the live model contract are authoritative. State what each reference controls instead of writing a vague "参考素材".

Before submission, check:

- every input has a named purpose;
- camera instructions do not conflict;
- duration matches action density;
- character, product, prop, and wardrobe anchors are explicit;
- unwanted text, watermark, duplicate subjects, or redesigns are excluded;
- dialogue lines name the speaker, timing, emotion, and visible mouth movement when native dialogue is required.

### 7. Submit Through APIZ

Use simple flags when they cover the live schema:

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --duration "$DURATION" \
  --aspect-ratio "$ASPECT_RATIO" \
  --wait \
  --wait-timeout 10m \
  --json
```

For image-to-video:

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

Use `--params '<json>'` only for fields confirmed by the live model contract, including arrays of images, videos, or audio. Do not copy stale parameter names from a tutorial without checking.

When `models docs` is empty, the APIZ tutorial-backed multi-image form below is an allowed fallback for `st-ai/super-seed2-lite` only:

```bash
apiz generate "$PROMPT" \
  --model st-ai/super-seed2-lite \
  --params '{"image_files":["<primary-reference-url>","<scene-reference-url>"]}' \
  --duration 8 \
  --aspect-ratio "16:9" \
  --wait \
  --json
```

Keep reference order aligned with the prompt. Do not generalize `image_files` to a different model without current APIZ evidence.

For asynchronous work, preserve the returned task ID:

```bash
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --interval 5s --wait-timeout 10m --json
```

Read `status`, `result`, `error`, and `message`. Treat only a terminal success with a usable result URL as complete.

### 8. Inspect And Retry Deliberately

Review the whole result, not only its cover frame. Score subject fidelity, action, camera, continuity, style, audio/dialogue, and exclusions. Follow [references/quality-control.md](references/quality-control.md).

Retry only after naming the failure and changing the controlling input:

- subject drift: improve or reduce references and strengthen immutable anchors;
- action failure: reduce to one main action;
- camera instability: use a fixed shot or slow push;
- literal storyboard output: say the board is a plan, not an object to display;
- stage timeout: shorten duration, reduce reference count, or split the shot;
- missing native dialogue: reduce line count and put exact timed lines in the video prompt.

Never resubmit an unchanged failed task. Never switch outside APIZ.

### 9. Deliver A Reproducible Result

Return:

- final APIZ result URL or ordered segment URLs;
- task ID for every delivered result;
- APIZ model ID and key parameters;
- the final prompt or a concise prompt summary;
- reference-role mapping;
- any known limitation, failed segment, or unassembled boundary;
- the exact APIZ command when it helps reproducibility, with secrets omitted.

For long-form projects, provide a segment manifest in story order. If APIZ did not produce one assembled output, say so directly.
