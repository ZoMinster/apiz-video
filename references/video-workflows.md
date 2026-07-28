# APIZ Video Workflows

Use these production patterns with live APIZ model discovery. Every operation remains inside APIZ; do not add external media tools to complete a workflow.

## Contents

- Universal project structure
- Mode selection
- Single-shot video
- Multi-shot and long-form video
- Storyboard-to-video
- Product advertising
- Character-consistent stories
- Native-dialogue shorts
- Vlog and atmospheric video
- Cultural, children's, and explainer video
- Revision and extension
- Delivery manifests

## Universal Project Structure

Use this order:

```text
brief -> project card -> live model discovery -> reference preparation
-> shot plan -> prompt -> APIZ task -> review -> selective retry -> delivery manifest
```

Project card:

```text
title:
goal and audience:
platform:
aspect ratio:
total duration:
segment duration:
visual language:
audio plan:
characters/products/props:
input references:
continuity rules:
forbidden content or artifacts:
delivery: one clip / APIZ-assembled / ordered segments
```

Do not begin with a long prompt before this information is understood.

## Mode Selection

Choose after `apiz models list --category video --json` and `apiz models info`:

| Need | Preferred capability |
| --- | --- |
| visual exploration | text-to-video |
| stable person, product, scene, or style | image-to-video |
| identity plus scene/style/prop | multi-image reference |
| copied movement or camera | video reference or motion control |
| rhythm or voice texture | audio/video reference |
| exact opening and ending composition | first/last-frame mode |
| modify an existing clip | video edit mode |
| continue an existing clip | video extension mode |
| dialogue generated with visuals | native-audio video mode |

Use only modes exposed by the live APIZ contract. Do not emulate a missing mode with a non-APIZ dependency.

## Single-Shot Video

Use for one subject, one setting, and one main action.

1. Start with 5 seconds.
2. Use a fixed shot, slow push, or small orbit.
3. Describe a clear opening and ending state.
4. Generate one draft.
5. Review subject, action, camera, style, and exclusions.
6. Retry once only if the controlling change is clear.

Example command shape:

```bash
apiz generate "$PROMPT" \
  --model "$MODEL_ID" \
  --duration 5 \
  --aspect-ratio "16:9" \
  --wait \
  --json
```

## Multi-Shot And Long-Form Video

Most currently documented Seedance-style APIZ tasks produce 4-15 seconds. For a longer work:

1. Divide the story into 5-15 second segments.
2. Give every segment an opening state, one or two beats, and an end state.
3. Repeat character/product anchors.
4. Carry the end state forward in text and references.
5. Generate and approve segments in order.
6. Check APIZ for a current extension, edit, or fusion model.
7. If APIZ exposes a suitable assembly mode, use its live schema.
8. If not, deliver ordered segments. Do not claim a single merged file.

Before spending points, tell the user when the APIZ-only boundary means the result may be a segment set.

Segment table:

```text
S01 | 0-5s | establish | continuity out: subject turns toward door
S02 | 5-10s | reveal | continuity in: same turn and door position
S03 | 10-15s | reaction | continuity out: close-up and clean hold
```

For a 60-second short, four 15-second sections are often easier to control than one conceptual request. Give each section its own visual overview and ending hook.

## Storyboard-To-Video

Use when the project has several claims, locations, beats, or characters.

1. Generate a six-panel or nine-grid board through an APIZ image model.
2. Inspect whether it has the correct number of panels and stable subjects.
3. Use the board as a reference for a video task.
4. Explicitly forbid the board itself from appearing.
5. Reduce duration or split the sequence if APIZ reports a stage timeout.

Storyboard command shape:

```bash
apiz models list --category image --json
apiz models info <image-model-id> --lang zh --json

apiz generate "$STORYBOARD_PROMPT" \
  --model "$IMAGE_MODEL_ID" \
  --image-url "$SUBJECT_REFERENCE_URL" \
  --wait \
  --json
```

Video conversion command shape; populate `--params` only from live schema:

```bash
apiz generate "$VIDEO_PROMPT" \
  --model "$VIDEO_MODEL_ID" \
  --params '<schema-confirmed storyboard reference JSON>' \
  --wait \
  --json
```

Critical conversion sentence:

```text
The board is only a production plan. Convert each panel into full-frame continuous footage; never show panels, borders, cards, labels, time codes, or UI.
```

## Product Advertising

Use staged confirmation because later outputs inherit early errors.

1. Inspect the supplied product image.
2. Upload it through APIZ.
3. If necessary, use an APIZ image-edit model to clean only background, lighting, crop, and edges.
4. Confirm that shape, proportion, color, material, logo, label, and packaging remain correct.
5. Create a six-panel story or a 3x3 benefit board through APIZ.
6. Confirm claims, product fidelity, and text density.
7. Generate the video with product and board references.
8. Keep exact copy short; prefer adding no generated text.

Four-shot product structure:

```text
S01 hero reveal
S02 material or form
S03 one feature in use
S04 product in context and clean closing packshot
```

Product failure controls:

- large camera orbit: reduce to 15-20 degrees;
- hand deformation: remove the hand and use an automatic product response;
- literal nine-grid: say it is a style/benefit source, not an object;
- large margins in vertical video: require full-frame 9:16 composition;
- invented claims: list only supplied, verified product benefits.

## Character-Consistent Stories

Prepare:

- one stable character reference;
- a short immutable character card;
- scene references only when necessary;
- a fixed prop card for story-critical objects;
- one color and lighting plan per location.

Use six shots for a 20-30 second story:

```text
wide entrance -> medium discovery -> hand/prop detail -> emotional close-up
-> transition -> new-location resolution
```

Repeat the character anchor in every prompt. Do not rely on "same person". Use the previous segment's result or final state as the next reference when the selected APIZ model supports it.

Describe emotional transitions as visible micro-actions:

```text
confusion -> lower eyelids tighten -> lips press -> breath stops briefly -> eyes lift in recognition
```

Avoid asking for a large body action, a difficult hand interaction, and a subtle facial change in the same short beat.

## Native-Dialogue Shorts

Use this when the final video model must generate speech internally.

1. Convert the story into sections of at most 15 seconds.
2. Give each section a beginning, escalation, and hook.
3. Limit each section to two or three short lines.
4. Build character and scene references through APIZ.
5. Optionally create a nine-grid overview for each section through APIZ.
6. Put exact lines, speakers, time windows, emotion, and mouth movement in the video prompt.
7. State that the final audio must contain the lines and that subtitles are not a substitute.
8. Review both picture and speech before generating the next section.

Do not use `audio_files` as a presumed dialogue injection mechanism. Tutorials found that a reference audio can still yield near-silent output. Use it only for a role the live model documents.

Dialogue density guideline:

```text
0-4s: one short setup line
6-10s: one reaction or confrontation line
12-15s: one hook or reveal line
```

Use explicit nouns instead of pronouns in critical lines to reduce speech-recognition and story ambiguity.

If a current APIZ speech-to-text model accepts the generated media URL, query its live schema and use it through `apiz generate` for optional dialogue verification. Do not add a separate transcription tool.

## Vlog And Atmospheric Video

Prioritize consistent light, time of day, point of view, and pace.

Four-shot pattern:

```text
S01 establishing path or place
S02 first-person object interaction
S03 environmental detail and breathing room
S04 open closing landscape with room for a title added elsewhere
```

Use gentle camera motion and one sensory sound per shot. Avoid overexposure, crowded extras, and aggressive lens flare.

If hands deform, replace a hand-held action with an object resting in the environment.

## Cultural, Children's, And Explainer Video

### Cultural

Lock costume, architecture period, prop, and color palette. Explicitly exclude modern objects.

### Children's

Use one main character, one action, one positive emotion, simple shapes, and a clean background. Avoid dense action or frightening details.

### Explainer

Give each segment one factual idea. Use simple visuals under the narration rather than letting visuals compete with information. Keep the voiceover short enough for the segment.

For all three, generate speech with `apiz speak` and timing with `apiz align` when precise narration is required. Final combination must still use a documented APIZ video/edit mode or remain a separate APIZ audio plus video deliverable.

## Revision And Extension

Classify the source before spending points:

| Source quality | Action |
| --- | --- |
| subject/action/camera correct | keep |
| minor background, timing, or small artifact issue | edit if an APIZ mode supports it |
| wrong identity, product structure, action, or camera logic | regenerate |
| clean ending with ongoing motion | eligible for extension |
| distorted or static bad ending | do not extend |

For retries, change one controlling variable at a time. Preserve task IDs and note why each version exists.

## Delivery Manifests

For one clip:

```text
result_url:
task_id:
model_id:
duration:
aspect_ratio:
reference_roles:
prompt_summary:
review_status:
```

For multiple segments:

```text
project:
assembly_status: APIZ-assembled | ordered segments only
S01: task_id, result_url, duration, continuity_out
S02: task_id, result_url, duration, continuity_out
S03: task_id, result_url, duration, continuity_out
known_limitations:
```

Never hide a failed or unassembled segment behind a generic "complete" statement.
