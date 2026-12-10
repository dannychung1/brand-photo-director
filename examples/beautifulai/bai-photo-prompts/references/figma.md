# Working in Figma

Use the Figma connector's tools. Tool names and options change over time, so check the connector's own instructions before the first call.

## Before generating

1. **Start a session.** The Figma connector asks for a session on the target file before other file tools. Follow its instructions.
2. **Pick the file.** Ask the designer for the Figma file link they're working in. If they don't have one, offer to make a new design file in their drafts. Use their plan, and ask which one if they have several.
3. **Say what it costs.** Each generated image uses Figma AI credits on that file's plan, and models cost different amounts. Say this once, in 1 line, before the first generation.

## Generating

- Generate 3 or 4 variants from the same prompt, unless the designer asks for fewer.
- **Aspect ratio: 3:2 landscape by default** (width 1536, height 1024). It's the most usable start: it crops to 16:9 for slides and web heroes and to 4:5 for social without regenerating, and the prompt asks for room around the person so both crops work. Only change it when the designer names a single placement.
- **Model.** Use what `scripts/build_prompt.js route` returns. The default is `gpt-image-2.5-flare`: in December 2026 side-by-sides it gave the most natural hands and props, the moodiest motivated light, fewer logos and a full 1536×1024 image. When `route` also returns `alt` (`gemini-3.1-flash-image`), the eyes need to land on something distant, through glass or across a space, which GPT Image often misses (a colleague beside them is fine); make one extra variant with Gemini. `gpt-image-2.5-sunburst` is a fine brighter, more polished option when someone asks for that, but it's off our look by default.
- Paste the prompt as the builder wrote it. If realism is poor, try the other model before rewriting the prompt, and never add rule lists to it.

## Laying out the results

- Place the variants in a row with even spacing, and name each frame clearly, such as "BAI photo · pro · beat 2 · v1".
- Put the prompt used on the canvas beside the row as a text note, so the designer can see what produced each image and reuse it.
- Keep a clean, unlabeled copy of the chosen image for export.

## Reviewing

Look at each generated image before judging it, using the image the tool returns or a screenshot of the frame. Then run `review-checklist.md`. Never pass an image you haven't looked at.

## Placing real work

The Figma connector generates from a text prompt only, so it can't place attached slides into an image. Run the placement prompts in `placement-prompts.md` in a tool that accepts several attached images, such as ChatGPT. Then bring the result back into the same Figma file beside the base image, and run the placement checks in `review-checklist.md`.

## Compositing by hand (fallback)

Use this when 5 tries at AI placement haven't landed, or when a slide is dense with numbers that must be exact.

1. Upload the real slides or product screenshots into the same Figma file, or use the Figma frames they live in.
2. Place each one on the blank screen or slide face. The designer sets the corners by hand or with a perspective plugin, so the content and ratio stay exact.
3. Match the scene: a soft shadow where the scene would cast one, a faint reflection on a screen, and the same light direction as the photo.
4. Check every word and number against the source.
