# APIZ Video Quality Control

Use this checklist before submission, after every result, and before any retry. Stay inside APIZ; visual playback can use the client's existing media preview but must not become a new required dependency.

## Contents

- Before spending points
- Result acceptance rubric
- Workflow-specific checks
- Retry rules
- Failure matrix
- Final delivery audit

## Before Spending Points

Confirm:

- `apiz auth status --json` succeeds;
- `apiz account balance --json` shows usable balance;
- the model appears in the current video catalog;
- `models info` was read for the selected model;
- duration, ratio, mode, and references match the live schema;
- every reference has one explicit purpose;
- the prompt has no camera or style contradiction;
- a complex project was divided into feasible shots;
- the user asked for generation rather than prompt-only help;
- the number of tasks is visible and not silently multiplied.

For a multi-shot or multi-variant job, start with one representative draft before scaling.

## Result Acceptance Rubric

Score each area from 0 to 2:

| Area | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Subject fidelity | wrong or missing | recognizable drift | correct and stable |
| Action | broken or absent | partly correct | clear and natural |
| Camera | chaotic/conflicting | usable with issue | intentional and stable |
| Continuity | disconnected | minor jump | state carries cleanly |
| Style/light | wrong | approximate | consistent with brief |
| Audio/dialogue | missing/wrong | partly usable | correct and intelligible |
| Exclusions | severe artifact | minor artifact | all key exclusions respected |

Interpretation:

- `12-14`: deliver.
- `9-11`: deliver with a named caveat or make one targeted retry when value justifies cost.
- `0-8`: do not present as final; change the controlling input or model mode.

If audio was not requested, mark the audio row not applicable rather than awarding points automatically.

## Workflow-Specific Checks

### Character

- same face, age, hair, wardrobe, and accessory;
- no unexplained duplicate character;
- facial expression changes gradually and visibly;
- hands and props do not mutate;
- next segment begins from the previous segment's state.

### Product

- exact shape, proportions, color, material, logo, and packaging;
- no invented feature, quantity, price, or label;
- the product remains the focal point;
- interaction does not deform hands or product;
- board/card references do not appear literally.

### Storyboard Conversion

- full-frame footage, not paper, panels, cards, or UI;
- shot order follows the board;
- the number of beats fits the duration;
- captions, time codes, and labels are absent unless explicitly requested.

### Native Dialogue

- final video contains audible speech;
- correct speaker says each line;
- mouth movement is visible when the character speaks;
- key nouns and names are clear;
- no line is replaced only by subtitles;
- no more than two or three critical lines occur per 15 seconds.

### Long Form

- every segment has a task ID and URL;
- segment order is explicit;
- character/product/prop continuity holds;
- assembly status is truthful;
- missing or failed segments are named.

## Retry Rules

Never retry merely because the result is imperfect. Identify the primary failure and change the input that controls it.

| Failure | First change |
| --- | --- |
| wrong subject | replace/clean reference or strengthen immutable anchor |
| face drift | repeat concise character anchor and reduce unrelated references |
| product redesign | tighten exact-preservation language and reduce motion |
| action missing | reduce to one visible action |
| action overload | split into separate shots |
| shaky camera | fixed shot or slow push-in |
| clutter | remove background objects and style modifiers |
| literal storyboard/grid | say it is a plan/source, not an output object |
| text gibberish | remove generated text; keep only short essential copy |
| native dialogue missing | put exact timed lines in prompt and reduce line count |
| reference ignored | state one explicit role and verify array/token mapping |
| stage timeout | shorten duration, reduce references, or split |

Change one main variable at a time so the result teaches something. Preserve the original task ID.

Do not repeat an unchanged task after a terminal failure. A wait timeout is not a terminal generation failure; query the existing task before creating another.

## Failure Matrix

### `apiz` Missing

Stop and direct the user to the official APIZ installer at `https://apiz.ai/cli`. Do not invoke an installer or install helper packages from this Skill.

### Authentication Failure

Stop. Ask the user to complete `apiz auth login` locally. Do not request the key in chat.

### Insufficient Balance

Stop before submission. Report the balance issue and the planned number of tasks.

### Invalid Model Or Field

Re-run:

```bash
apiz models list --category video --json
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

Remove or rename only fields contradicted by the live contract. Do not switch to a non-APIZ API.

### Reference Cannot Be Read

- local file: `apiz upload`;
- public image/audio URL: `apiz transfer`;
- supported public video share URL: `apiz parse`;
- ordinary local video: `apiz upload`;
- unsupported remote video: ask for a local file or a directly accessible URL accepted by the model.

### `stage_timeout`

Do not submit the same 15-second task again unchanged. Try, in order:

1. 10 seconds instead of 15.
2. Fewer references.
3. Fewer beats.
4. Two short tasks.
5. Another currently available APIZ model with a matching contract.

### Task Wait Timeout

Keep the task ID. Use:

```bash
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --interval 5s --wait-timeout 10m --json
```

Do not create a duplicate while the first task may still be processing.

### Completed Without A Usable URL

Inspect the full `result`, `error`, and `message` fields. If no requested media exists, report the inconsistency as a failed deliverable and preserve the task ID.

### Long Video Cannot Be Assembled

Search the live APIZ catalog for edit, extension, or fusion capability and inspect its schema. If no APIZ option can create a single file, return an ordered segment manifest and state that APIZ-only assembly was unavailable. Do not invoke an external merger.

## Final Delivery Audit

Before saying the work is complete, verify that the response includes:

- a usable APIZ URL for every delivered media item;
- a task ID for every URL;
- model ID, duration, ratio, and important schema-confirmed parameters;
- reference-role mapping;
- a result review, not just task status;
- explicit segment order and assembly status for long work;
- no API key or sensitive profile data;
- no claim that an external or unperformed operation occurred.
