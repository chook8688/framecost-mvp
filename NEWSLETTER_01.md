# Newsletter Draft #01 (NOT SENT)

**Subject:** AI video without per-clip credits
**Preview:** Three workflows, and a fix for text that breaks on zoom.

---

Hi,

The generator's price is only part of what an AI video costs. Retries count too. These three workflows from the FrameCost directory handle that differently:

- **2D Documentary (0 video credits):** animate generated stills with FFmpeg instead of paying for video clips. The limit is your daily image quota.
- **Shorts batch with automated cuts:** script your cuts once, then reuse them. Keep filter chains short, or the audio can drift.
- **Keyframe + selective motion clips:** use video credits only on shots that need movement. Regenerating a full shot for a minor fix burns them fast.

## Bottleneck of the week: tiny text breaking on zoom

Small lettering inside a generated image often falls apart once the camera moves. To avoid it:

1. Generate the image without text.
2. Upscale it before applying the zoom.
3. Add labels in FFmpeg afterwards, so they stay sharp.
4. Check the result on a phone before rendering the full video.

Which bottleneck costs you the most time? Reply and tell us.

FrameCost

[Unsubscribe link]
