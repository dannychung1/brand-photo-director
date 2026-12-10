# Generating in Figma

Use the Figma connector's tools. Tool names change over time, so check the connector's own instructions before the first call.

1. **Start a session** on the target file, as the connector asks. If there's no file, offer to make one in the person's drafts.
2. **Say what it costs.** Each image uses Figma AI credits. Say so once, in one line, before the first generation.
3. **Pick the model.** Start with `gpt-image-2.5-flare`: in side-by-side testing it gave the most natural hands and props, moodier motivated light and fewer logos. When the eyes need to land on something distant, through glass or across a space (people arriving beyond a glass wall, a building across the street), also make one variant with `gemini-3.1-flash-image`, which follows gaze more often. `gpt-image-2.5-sunburst` is brighter and more polished, a fine pick when that's the look you want.
4. **Aspect ratio.** 3:2 by default (width 1536, height 1024). It crops to 16:9 and 4:5.
5. **Lay out the results** in a row with even spacing. Put the brief used beside each image as a text note, with a pass or fix label after review.
6. **Show every image in the chat,** as a contact sheet if there are several. The person shouldn't have to open Figma to see results.

## Cleaning up

A faint logo on a lid or a readable sign in the background takes a minute to remove by hand in Figma or Photoshop. A real shoot gets retouched the same way.
