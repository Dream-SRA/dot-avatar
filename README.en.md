# Dot Avatar

[Русская версия](README.md)

**One character, many movements.** This workflow turns reference images into poses, gestures, and reactions. Use it to make your first avatar or give an existing one a new look without starting over. No 3D model required.

**Input:** One or more reference images and a clear idea of what must stay consistent.  
**Output:** A set of animations you can preview and, where supported, a separate frame sheet you can install in your app.

## Two ways to use the same frames

```text
16 gaze directions
├─ By time       → the eyes move around the circle on their own
└─ By pointer    → the app selects the appropriate direction
```

The artwork can be identical. The difference is **what selects the next frame**. Before building the full set, fill in a [motion card](TEMPLATE.md#english) for one gesture: where it starts, what it looks like, and what triggers it.

## A worked example with a 3D mannequin

The mannequin is only an illustration. The app gets **flat PNG frames**, not a 3D model.

### 1. Motion: base pose → wave → the same base pose

![Sixteen frames from rest through a wave and back to rest](motion.png)

Frame 01 is rest, 02–05 raise the hand, 06–12 wave, 13–15 lower the hand, and 16 is the same rest PNG as 01. The camera and the mannequin's footing stay fixed. The example stores 01–08 in row 2 and 09–16 in row 3, left to right. **Storage order does not guarantee playback across two rows:** the app can select them as separate states. For one complete gesture in an eight-frame slot, fit the whole gesture into one row: rest → lift → wave → lower → rest.

#### Practical version: one row, eight frames

![The entire wave in one row of eight frames](motion-one-row.png)

Take frames **01, 03, 05, 07, 10, 13, 15, and 16** from the storyboard above. Renumber them 01–08 and place them left to right **in one eight-frame row**: rest → lift → wave out and in → lower → rest. The new frame 08 matches the new frame 01 pixel for pixel.

[Download the full transparent sheet with the wave in one row](mannequin-sheet-wave-8.png). The entire wave is in row 2; row 3 holds rest frames instead of the second half of the gesture. Pointer directions are unchanged in rows 10–11. The sheet passed format validation; we did not test triggering this gesture in Dot.

### 2. How many cells does this format require?

![The Dot v2 sheet map with the number of required frames per row](sheet-map-v2.svg)

The verified **Dot v2** sheet is a transparent **1536 × 2288 px** PNG. It uses **192 × 208 px** cells in **11 rows × 8 columns**. Fill **73 of 88 cells**: `6, 8, 8, 4, 5, 8, 6, 6, 6, 8, 8` from top to bottom. Fill each row from the left; leave the remaining **15 cells** transparent. Grid lines, numbers, and labels belong in the diagram only. 73 is the number of occupied cells, not the number of unique drawings; the rest frame can be reused.

This is not a universal avatar format. The [public guide for web Pets](https://learn.chatgpt.com/docs/pets), for example, specifies **1536 × 1872 px**. The two sheets are not interchangeable.

### 3. Pointer tracking uses 16 separate directions

![Pointer angle reference: zero at the top, clockwise in 22.5° steps](pointer-angle-scale.svg)

![Sixteen gaze directions, clockwise from up](pointer.png)

1. Start from a single rest frame. Keep the head and scale fixed; move only the pupils.
2. Make 16 directions around the avatar's center: **up = 0°**, then clockwise in **22.5°** increments. Frame 01 is up, 05 right, 09 down, and 13 left.
3. Put directions 01–08 in **row 10**, and 09–16 in **row 11**, left to right. In pointer-tracking mode, a client can select a frame by pointer direction instead of playing the row. This is the direction layout, not a guarantee that a client uses those rows only for tracking. A PNG alone cannot enable pointer tracking.
4. Test by holding the pointer above, right, below, and left of the avatar. The gaze should hold each direction instead of continuing around the circle.

**Angle in each cell.** Columns 1–8 in the table are ordered left to right within each row.

| Row | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **10** | 0° | 22.5° | 45° | 67.5° | 90° | 112.5° | 135° | 157.5° |
| **11** | 180° | 202.5° | 225° | 247.5° | 270° | 292.5° | 315° | 337.5° |

**Windows observation:** moving the pointer in the test showed the light-gray row 10 and the gold row 11 in the Dot side card. The pointer directly above (0°) selected the first cell in row 10; directly below (180°), it selected the first cell in row 11. The bars matched the listed cells at the angles reported in the test. This is frame selection by pointer position, not timed playback. The exact switching thresholds between angles were not measured.

[Download the transparent mannequin sprite sheet](mannequin-sheet.png). The dimensions and filled cells passed format validation. We did not install the mannequin as the active avatar or verify its playback in the client.

### 4. What the “Dot is thinking” test showed

Yulia's test gave every physical row its own color and marked each frame with a different number of bars. This separated row selection from playback order within a row. Rows below are numbered from 1, top to bottom.

| Where we tested | Idle | During Dot activity (“Dot is thinking”) |
| --- | --- | --- |
| Chat header on Android | Row **1** | Row **9** |
| Chat header in the Windows app | Row **1** | Row **8** during “Thinking” |

On Android, both rows played six frames from left to right. Row 9 appeared during search and reading and when sending a prepared reply: it signals visible activity, not reasoning specifically. On Windows, we initially took the dark avatar for gray row 10. Comparing the screenshot with the sprite sheet identified row 8 in the chat header while the status read “Thinking.” In a second screenshot with the same “Thinking” status, the header displayed row 1 while the side-panel avatar displayed row 8. These two locations can display different rows. Row 10 is not confirmed as a Dot activity reaction. **Row 10 also holds the first eight directions in the pointer-tracking layout**: replacing it with a separate reaction removes those gaze frames from the sheet. These observations do not establish how other clients or all avatar locations behave.

## 10 steps

1. **Choose the look.** Start with one image or take different cues from several. Make one portrait and preview it inside the actual avatar circle at display size. Is the silhouette still recognizable? Are important details cropped? Get that one image right before making dozens of frames.
2. **Make three reference cards.** **Color:** base colors, highlights, shadows, and accents. **Texture:** what the fur, cloth, or other materials look like up close and at avatar size. **Anatomy:** how many parts there are, where they attach, and how big they are relative to one another. Label the source of each sample.
3. **Decide what the character will do.** Start with meaning: “I noticed” → raise an ear; “hello” → wave a paw. Keep gestures separate from transitions between poses. Don't cut ideas just to fit the app's preset reactions.
4. **Choose base poses and framing.** A base pose is one that several movements can start or end in. Pick a resting pose. Save one clean PNG per base. Mark which movements need a full-body shot and which need a close-up.
5. **Storyboard each movement.** Start → anticipation → main action → recovery. End in the starting pose or land in a different base pose. If two movements meet at the same pose, use the same image file at that junction.
6. **Find the missing frames.** Open the existing images and clips instead of trusting their names. Mark which key drawings are ready, which in-between frames are missing, and where a frame can repeat for a pause. Make only what is missing. If the color is wrong, don't redraw the entire frame just to fix it.
7. **Build and watch a test animation.** Start with one short sequence. Watch it at full size and at avatar size, then step through the frames. Look for shifts in color, scale, or position, missing details, and a jump at the loop point. Save clean PNG frames; use GIF or MP4 for previews.
8. **Pack a sheet for the target app.** A sprite sheet is a PNG with frames arranged in specific grid cells. Start from the app's actual requirements or its last working template: check dimensions, cell order, and transparency. The order you designed for a clip may not be the order the app plays.
9. **Preview and verify in the app.** Keep the previous working sheet. After swapping it, check three things separately: the app accepted the sheet, the profile is using it, and the intended movement or reaction is visible where it matters. Check the sidebar and chat header separately if both show an avatar. For cursor tracking, move the pointer. A smooth loop in a GIF doesn't prove the eyes follow the mouse.
10. **Save the finished kit.** Keep the reference cards, base images, storyboards, clean frames, working GIF/MP4 previews, and installable sheet. Note what works in the app, what remains a standalone clip, and which sheet to restore if a swap fails. On your next revision, start at the step that changed, not at step one.

## Example: “I noticed something”

| Stage | What you see |
| --- | --- |
| Start | A relaxed face in close-up. |
| Anticipation | One ear starts to rise. |
| Action | The ear is up; the eyes turn toward the source. |
| Recovery | The ear comes down; the animation returns to the same resting frame. |

Eyes moving in a circle are a **timed sequence of frames**. Eyes following a cursor are **frames selected by pointer direction**. The two can use the same artwork, but test each behavior separately. The same distinction applies to triggering a reaction: a user pressing a button and an assistant choosing to play a gesture both require app support. A sprite sheet alone adds neither.

## Where this workflow came from

The method grew out of making Brumzel, a six-legged avatar for Dot. Yulia brought the references, proposed turning the work into a repeatable standard, and insisted on separating base poses from transitions. Dot and GPT-6.2 documented the workflow in two guides; this README combines them. This is an independent guide, not an official OpenAI specification.
