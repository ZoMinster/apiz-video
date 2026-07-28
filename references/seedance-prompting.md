# Seedance And Multimodal Prompting

Use this guide for prompt construction and reference control. Treat the selected APIZ model's live schema and policy as authoritative. The external Seedance prompt guide contributes creative method, not a second runtime or a universal APIZ contract.

## Contents

- Authority and limits
- Prompt architecture
- Reference mapping
- Camera and shot language
- Timed beats
- Character and product anchors
- Native dialogue and sound
- Storyboard conversion
- Extension, editing, and motion reference
- Prompt templates
- Anti-patterns

## Authority And Limits

Before using any multimodal input, run:

```bash
apiz models info <model-id> --lang zh --json
apiz models docs <model-id> --lang zh
```

Use the current APIZ contract for accepted file types, counts, sizes, duration, resolution, ratio, mode, pricing, and reference syntax.

The referenced Seedance guide gives these conservative planning limits:

| Input | Planning limit from the guide |
| --- | --- |
| Images | up to 9 |
| Videos | up to 3 |
| Audio files | up to 3 |
| Total files | up to 12 |
| Output duration | 4-15 seconds |

It also describes image files under 30 MB, video files under 50 MB with a short combined reference duration, and audio files under 15 MB with a combined duration up to 15 seconds. Verify all of these against APIZ before submission. Use the lower limit when documentation conflicts.

Do not copy platform-specific face restrictions from another product into APIZ as facts. Follow current APIZ policy and the selected model's returned errors.

## Prompt Architecture

Write only what can be seen or heard. Use this sequence:

```text
1. Reference roles
2. Subject or product identity
3. Setting and time
4. Primary action
5. Framing and camera movement
6. Timed beats or shot sequence
7. Transition or effects
8. Dialogue, music, ambience, and sound effects
9. Style, lighting, mood, and texture
10. Explicit exclusions
```

A compact formula:

```text
[subject anchor] + [setting] + [visible action] + [camera/framing]
+ [timed progression] + [sound] + [style/light] + [exclusions]
```

Avoid adjective piles such as "高级、唯美、电影感" without an action, lens, light source, or composition.

## Reference Mapping

Assign one or more explicit roles to every input:

| Role | Prompt wording |
| --- | --- |
| first frame | Use reference image 1 as the opening frame |
| last frame | End on the composition from reference image 2 |
| identity | Preserve the face, hair, age, and clothing from image 1 |
| product | Preserve exact shape, proportion, material, color, logo, and packaging |
| scene | Use image 2 only for environment and lighting |
| wardrobe | Use image 3 only for clothing |
| camera | Reproduce the camera movement from video 1 |
| action | Reproduce the body movement from video 1 |
| effect | Reproduce only the transition/effect from video 2 |
| rhythm | Follow the beat and cut rhythm of audio/video 1 |
| voice | Match the tone and delivery of the referenced audio when supported |
| sound effect | Reuse only the referenced sound character when supported |

Use the exact token documented by the model. Examples seen across APIZ and Seedance materials include `@图片1`, `【@图片1】`, and `@image_file_1`. Never mix syntaxes speculatively.

For multi-reference work:

- put the most important subject reference first;
- add one scene or style reference second;
- add more only when each resolves a named ambiguity;
- keep the array order stable between parameters and prompt;
- do not upload files that the prompt never assigns.

## Camera And Shot Language

Prefer simple, compatible directions.

| Need | Useful direction |
| --- | --- |
| stability | fixed shot; very slow push-in |
| reveal | slow pull-back; tilt up from detail to subject |
| product form | slight orbit, about 15-20 degrees |
| following movement | smooth tracking shot |
| environment | wide establishing shot; aerial or high angle when justified |
| emotion | medium close-up or close-up with slow push-in |
| detail | macro or extreme close-up |
| subjective presence | first-person point of view |
| continuous action | one continuous take, no cuts |
| tension | restrained dolly zoom only when the scene can support it |

Do not combine incompatible directions such as a fixed camera and a full orbit in the same beat. Do not ask for several aggressive moves in a five-second shot.

Use varied shot sizes across a sequence:

```text
establishing wide -> medium action -> detail close-up -> emotional close-up -> closing wide
```

## Timed Beats

For clips longer than roughly eight seconds, state time windows:

```text
0-3s: establish subject and environment; stable wide shot.
3-7s: one primary action; move to medium shot.
7-12s: reveal the key detail or emotional change; restrained close-up.
12-15s: resolve movement and leave a clean closing composition.
```

Keep one primary action per beat. Make the end of one beat physically compatible with the start of the next.

For a multi-shot project, prefer separate APIZ tasks when continuity or control matters more than single-task convenience.

## Character And Product Anchors

Create an immutable character card:

```text
name:
age range and visual identity:
hair and face anchors:
wardrobe and accessories:
temperament:
must not change:
```

Repeat the short anchor in every shot:

```text
Lin Xia, black medium-length hair, white trench coat, silver earring on the left ear; preserve the same face, age, hair, and clothing.
```

Describe micro-expressions as muscle and eye behavior, not labels alone:

```text
Her eyes lose focus for a moment, lower eyelids tighten, lips press into a thin line, jaw sets, then she exhales and looks back up.
```

Create an immutable product card:

```text
product name:
shape and proportions:
material and finish:
color and markings:
logo/packaging geometry:
allowed motion:
must not be redesigned:
```

For product video, stability beats spectacle. Use a fixed shot, slow push, or small orbit before attempting disassembly, fast spin, or hand interaction.

## Native Dialogue And Sound

For native dialogue generated by the video model:

- say that final video audio must contain the spoken lines;
- name the speaker for every line;
- give a time window, emotion, and visible mouth movement;
- keep at most two or three short lines per 15 seconds;
- replace ambiguous pronouns with explicit names or objects;
- forbid subtitles when the user wants spoken dialogue without generated text;
- do not treat audio reference files as guaranteed dialogue injection.

Template:

```text
Generate native Mandarin dialogue in the final video audio. Do not replace speech with subtitles and do not output a silent clip.
0-4s, Character A, restrained and breathless, visibly speaks: "..."
6-10s, Character B, low and urgent, visibly speaks: "..."
12-15s, Character A, almost whispering, visibly speaks: "..."
Keep mouth movement aligned as closely as possible. No on-screen captions or readable text.
```

For precise voiceover, use APIZ speech and alignment:

```bash
apiz voices list --json
apiz speak "$VOICEOVER" --model speech-2.8-hd --output-file voiceover.mp3 --json
apiz upload voiceover.mp3 --folder apiz-video/<project>/audio --json
apiz align "$VOICEOVER" --audio "$VOICEOVER_URL" --mode speech --output-file alignment.json --json
```

This creates audio and timing data inside the APIZ workflow. It does not automatically merge that audio into a video. Use a selected APIZ video model's documented audio-reference or edit mode if final assembly is required.

Sound planning layers:

```text
music: emotion and tempo
ambience: room tone, wind, rain, street, surf
effects: footsteps, fabric, page turn, product click, transition whoosh
dialogue/voiceover: information and character
```

Write effects at the visible action point. Keep music beneath speech.

## Storyboard Conversion

Use an APIZ image model to create a storyboard when shot order, product claims, character continuity, or long-form segmentation needs a visual plan.

Storyboard prompt essentials:

```text
Create a professional 16:9 multi-panel storyboard pitch board.
Use exactly 6 panels in two rows of three.
Each panel has a shot number, time range, shot title, cinematic frame, and one short note.
Follow: establish -> reveal -> action -> evidence/detail -> climax -> closing image.
Preserve the supplied character/product references.
Do not create a single poster.
```

When turning the board into video, always say:

```text
Use the storyboard only as a plan for shot order, composition, and action.
Do not display the storyboard, panels, borders, time codes, labels, cards, or UI.
Convert its content into a continuous full-frame cinematic video.
```

For a square nine-grid design board feeding a vertical ad, add:

```text
Fill the 9:16 frame. Do not slide the square grid across the screen or leave large white margins. Use individual ideas as full-frame scenes or benefit cards.
```

## Extension, Editing, And Motion Reference

Use these only if the live APIZ model contract explicitly exposes the required mode and fields.

For extension:

- start from a clean, stable end frame;
- describe only the new duration, not the original duration;
- carry forward subject position, direction of travel, lighting, and camera motion;
- avoid extending a clip whose final frame is already distorted.

For video editing:

- state what must remain unchanged;
- identify the exact subject, region, property, or plot event to change;
- avoid using a local fix when identity, product structure, or camera logic is fundamentally wrong;
- regenerate the shot when the base clip is not worth preserving.

For motion or camera reference:

- say whether to copy action, camera, rhythm, expression, transition, or sound;
- do not ask the model to copy an entire reference when only one property matters;
- map each video input to a single dominant purpose.

## Prompt Templates

### Text-To-Video

```text
[subject] in [setting] performs [one visible action].
[shot size and camera move]. [lighting and style].
[sound or native audio requirement].
Do not include [artifacts, extra subjects, text, watermark, conflicting style].
```

### Image-To-Video

```text
Preserve the subject from reference image 1: [immutable details].
The subject performs [one action] in [setting].
Use [camera direction], [lighting], and [style].
Do not change [identity/product details]; do not add [unwanted elements].
```

### Product Ad

```text
Preserve the exact product shape, proportions, material, color, logo, and packaging.
0-3s: full-frame product reveal.
3-7s: demonstrate one core benefit.
7-11s: material/detail close-up.
11-15s: clean product packshot and visual resolution.
Stable premium commercial photography. No price, watermark, QR code, platform UI, random text, or product redesign.
```

### Character Story

```text
[character anchor]. [scene and inherited state].
0-4s: establish one action.
4-9s: reveal the prop or conflict.
9-13s: show one facial change using visible micro-expression details.
13-15s: leave a clean hook for the next segment.
Preserve face, age, hair, wardrobe, accessory, prop, and color grade.
```

## Anti-Patterns

- Vague reference: "参考视频1" without naming camera, action, effect, rhythm, or sound.
- Conflicting camera: fixed shot plus orbit plus handheld whip pan in one beat.
- Overload: several locations, transformations, and major actions in five seconds.
- Orphan input: uploading a file never referenced in the prompt.
- Identity drift: saying "the same girl" without repeated immutable anchors.
- Product drift: asking for spectacle without preserving geometry, material, color, and logo.
- Text dependence: asking the video model to render long, exact copy inside frames.
- Literal storyboard: failing to say that panels and labels must not appear.
- Dialogue overload: more than two or three critical lines per 15 seconds.
- Unchanged retry: resubmitting the same failed prompt and parameters.
