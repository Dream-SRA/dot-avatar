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
