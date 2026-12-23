# Generating in Figma

Use the Figma connector's tools. Tool names change over time, so check the connector's own instructions before the first call.

1. **One new file per chat.** Make it in the person's drafts, named for the run ("Brand photos · [headline] · [date]"), then start a session on it, as the connector asks.
2. **Read the model list on every run.** The connector's models lag the Figma app and change names. Use what the connector offers today, never a name from memory.
3. **Check the tool still makes photographs.** From about Dec 18, 2026, the connector's image tool drew every prompt as a cartoon or painting, on every model, while Figma's own Make an image still made photographs from the same prompt. That's why every run starts with one test image (SKILL.md step 4). If it's drawn, stop using Figma for the run: move to Higgsfield if it's connected (`higgsfield.md`), otherwise hand back the briefs. Don't spend credits rewording.
4. **Pick the model.**
   - **Simple mode (the default):** lead with the Gemini image model (`gemini-3.1-flash-image` in Dec 2026). In mid-December tests it gave the most filmic texture and the most believable expressions. Write its light as where it lands (see `brief-format.md`).
   - **When directional light matters most** and Gemini keeps dropping it, make one variant with the GPT Image Flare model (`gpt-image-2.5-flare`), which follows light, layout and build best.
   - **Run every brief on both Gemini and GPT Image Flare**, and let the review pick the stronger. Hand back 3 per story, as usual, each tagged with its model. Keep the runner-ups in the Figma record. Log the winner and the shot type for each, so a real rule can come later. Run other models only when a designer asks to compare. Sunburst is brighter and glossier, closest to stock; Flash Lite is nearly as filmic as Gemini at a lower cost.
5. **Say what it costs** in one line before the first generation. Figma doesn't show per-model prices through the connector; a published table put Sunburst at about 2 credits, Gemini Lite at 6 and full Gemini at 16. Treat these as approximate.
6. **Aspect ratio.** 3:2 by default (1536 × 1024; Gemini returns 1264 × 848). Social: 4:5. It crops to 16:9 and 4:5; center crops on the hero's face, not any face (reflections fool face finders).
7. **Lay out the record:** one section per story, one row per shot, labeled A · Detail, B · Mid and C · Wide (1A, 1B and so on with more stories). Each row runs left to right: the failed tries, then the passing image last. Name each frame with its version and exact model. Under each image, a text note: the brief (or what changed from the last try), the verdict, why it passed or failed, and the fix. The record is for learning and picking up later; the download board shows only what passed.
8. **Show every image in the chat** on the download board. The person shouldn't need to open Figma.

## Out of credits

Figma returns an error when the plan's AI credits run out. Stop at the first one and follow "Out of credits or over a limit" in SKILL.md step 4: say so in one line, then give one copy-ready prompt per photo for any image model, and the reset date if Figma gives one.

## Cleaning up

A faint logo on a lid or a readable sign is a minute to remove by hand in Figma or Photoshop, faster than a rerun.
