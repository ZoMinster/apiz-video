# Source Coverage

This skill was synthesized on 2026-07-28 from the public APIZ tutorial library, APIZ CLI `v0.3.3`, current APIZ model listings, and the referenced Chinese Seedance prompt skill. Live APIZ contracts remain authoritative.

## Contents

- Primary sources
- APIZ tutorial coverage
- Imported principles
- Deliberately excluded dependencies

## Primary Sources

- APIZ tutorials: https://apiz.ai/#/v2/tutorials
- APIZ tutorial API: https://api.apiz.ai/api/v3/blog/posts?limit=100
- APIZ website summary: https://apiz.ai/llms.txt
- APIZ CLI installer: https://apiz.ai/cli
- APIZ CLI source: https://github.com/apiz-ai/apiz-cli
- APIZ model catalog: https://api.apiz.ai/api/v3/mcp/models?lang=zh
- Referenced Seedance prompt skill: https://github.com/dexhunter/seedance2-skill/blob/main/zh/SKILL.md

## APIZ Tutorial Coverage

All 26 public tutorials present in the APIZ tutorial API on 2026-07-28 were read. The table records the reusable lesson retained by this video skill.

| Slug | Reusable lesson |
| --- | --- |
| `apiz-seedance-2-guide-01-first-video` | Start with a short, simple clip; use a structured prompt and six-part review. |
| `apiz-seedance-2-guide-02-reference-i2v` | Upload stable references; images anchor identity while prompts direct movement. |
| `apiz-seedance-2-guide-03-prompt-camera-story` | Use filmable prompt elements, shot language, and state handoff. |
| `apiz-seedance-2-guide-04-storyboard-ad-video` | Use an APIZ image model for a board, then explicitly convert rather than display it. |
| `apiz-seedance-2-guide-05-complete-project` | Run project card, assets, shots, generation, review, and retrospective as one SOP. |
| `apiz-seedance-2-guide-06-audio-sync` | Separate music, ambience, effects, and speech; use APIZ speak/upload/align. |
| `apiz-seedance-2-guide-07-editing-optimization` | Classify keep/fix/reject; do not spend effort on fundamentally broken clips. |
| `apiz-seedance-2-guide-08-travel-vlog` | Keep point of view, light, color, and pace consistent across atmospheric shots. |
| `apiz-seedance-2-guide-09-product-showcase` | Preserve product identity; use restrained product camera movement. |
| `apiz-seedance-2-guide-10-character-story` | Use character cards, repeated anchors, six-shot structure, and visible emotions. |
| `apiz-seedance-2-guide-11-style-projects` | Limit each cultural, children's, or explainer clip to one clear theme. |
| `apiz-seedance-2-guide-12-prompt-toolbox` | Reuse prompt, camera, style, preflight, review, and retrospective templates. |
| `tmall-product-storyboard-video` | Stabilize commerce assets in APIZ, create several boards, and reduce duration after stage timeout. |
| `sha-hai-du-xing-storyboard-video` | Convert abstract themes into six-shot boards and continuous full-frame films. |
| `product-nine-grid-video` | Use staged confirmation for product cleanup, grid creation, and vertical video. |
| `next-minute-native-dialogue-video` | Put exact dialogue into the video prompt; limit line density and verify speech. |
| `apiz-gpt-image-2-urban-cast-character-video` | Build differentiated original character sheets before multi-character video. |
| `seedance-micro-expression-prompts-gpt-image-2` | Describe eyes, lips, jaw, breath, shoulders, and transitions rather than emotion labels alone. |
| `apiz-cli-generate-image-case` | Use the standard CLI chain: auth, model discovery, upload, generate, wait, JSON. |
| `apiz-cli-publish-blog-guide` | Preserve secrets, use live CLI help, and validate version-specific commands. |
| `taobao-main-gallery-gpt-image-2-rebuild` | Give each asset one role and keep a consistent visual system. |
| `translate-image-into-different-languages` | Lock product/layout and state exactly what may change in an APIZ edit task. |
| `photo-to-hand-drawn-poster-tutorial` | Use staged APIZ image editing and wait for each accepted result. |
| `codex-apiz-imagegen-cli-fix` | Distinguish network, endpoint, key, and account-group failures rather than treating all as connectivity. |
| `apiz-codex-config-tutorial` | APIZ integrations must match the user's actual installed client and account state. |
| `taobao-material-downloader` | Stable, traceable source assets matter, but its external downloader is outside this skill. |

## Imported Principles

From the APIZ tutorials:

- discover current models and inspect parameters before generation;
- upload or transfer references into stable APIZ URLs;
- use short, feasible shots and explicit camera language;
- preserve identity and product attributes in every shot;
- use storyboards as a control layer;
- use APIZ task IDs and JSON as the audit trail;
- retry only after a concrete prompt, reference, duration, or mode change;
- report URLs, task IDs, models, and limitations.

From the referenced Seedance prompt skill:

- map every multimodal reference to a named role;
- use timed beats for longer clips;
- distinguish camera, action, effect, rhythm, voice, and sound references;
- describe extension, editing, one-take, dialogue, product, education, and dramatic patterns explicitly;
- avoid vague references, conflicting camera moves, excessive action density, and unassigned files.

## Deliberately Excluded Dependencies

Some tutorials used tools outside APIZ for local media inspection, downloading, post-production, direct SDK calls, or JSON extraction. This skill intentionally excludes them:

```text
ffmpeg / ffprobe
jq
Python and direct SDKs
Node.js / npx Skills
ImageGen or direct OpenAI-compatible calls
browser-based product downloaders
local editing applications
other MCP servers or generation services
```

When an excluded tool performed an operation that APIZ CLI does not expose, the skill either uses a documented APIZ model mode or returns an honest partial boundary such as ordered, unmerged segments.
