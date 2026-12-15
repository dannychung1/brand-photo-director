# Generating in Figma

Use the Figma connector's tools. Tool names change over time, so check the connector's own instructions before the first call.

1. **Start a session** on the target file, as the connector asks. If there's no file, make one in the person's drafts.
2. **Read the model list on every run.** The connector's models lag the Figma app and change names. Use what the connector offers today, never a name from memory.
3. **Pick the model.**
   - **Simple mode (the default):** lead with the Gemini image model (`gemini-3.1-flash-image` in Dec 2026). It gives the most filmic texture and the most believable expressions. Write its light as where it lands (see `brief-format.md`).
   - **When directional light matters most** and Gemini keeps dropping it, make one variant with the GPT Image Flare model (`gpt-image-2.5-flare`), which follows light, layout and build best.
   - **Compare mode, for designers:** one image per available model on the same brief. Sunburst is brighter and glossier, closest to stock; Flash Lite is nearly as filmic as Gemini at a lower cost.
4. **Say what it costs** in one line before the first generation. Figma doesn't show per-model prices through the connector; a published table put Sunburst at about 2 credits, Gemini Lite at 6 and full Gemini at 16. Treat these as approximate.
5. **Aspect ratio.** 3:2 by default (1536 × 1024; Gemini returns 1264 × 848). Social: 4:5. It crops to 16:9 and 4:5; center crops on the hero's face, not any face (reflections fool face finders).
6. **Lay out the results:** passing images on the brief's page, each named with its exact model and version; failures moved to a "Not used" page with their review notes.
7. **Show every image in the chat** on the download board. The person shouldn't need to open Figma.

## Out of credits

Figma returns an error when the plan's AI credits run out. Stop, say when they reset, and hand over the remaining briefs to paste into any image tool.

## Cleaning up

A faint logo on a lid or a readable sign is a minute to remove by hand in Figma or Photoshop, faster than a rerun.
