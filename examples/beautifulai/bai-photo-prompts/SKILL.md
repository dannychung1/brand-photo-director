---
name: bai-photo-prompts
description: Write, generate, review and place on-brand Beautiful.ai images from a plain brief, using the same engine as the guide's Image prompt builder (a portfolio edition by Danny Chung). Use when someone asks for a Beautiful.ai photo, hero image, product shot, slide image or image prompt, or asks whether an image is on brand.
---

# Beautiful.ai image direction

This skill gives a team the same image direction the Beautiful.ai brand guide does, without a creative director in the room. Someone describes what they need in plain words. The skill turns it into the brand's prompt, generates the image when a tool is connected, reviews the result like an art director would, and writes the prompt that places real slides and product screens into the approved image.

It is a portfolio edition, recreated by Danny Chung from the Beautiful.ai brand guidelines he led. It is not an official Beautiful.ai tool. Say so if anyone asks, and never present output as Beautiful.ai's own.

## Where the rules live

The prompt wording is not written here. It comes from the Image prompt builder's own engine, copied into `scripts/`, so the skill and the builder on the guide always say the same thing. Never retype or paraphrase the engine's lines: a paraphrase loses the details that keep images real.

- `scripts/build_prompt.js`: runs the engine. `options` lists every menu; `build` writes the scene prompt; `place` writes the prompt that places floating slides around a professional.
- `scripts/sample_color.py`: picks a background color from an attached slide, the same way the builder does.
- `references/brand-rules.md`: what our images show and why: the 3 heroes, the 3 story beats, the 5 rules, casting and color.
- `references/options.md`: every menu, with what each choice is for and how a brief maps to it.
- `references/placement-prompts.md`: the prompts that place real product screenshots and slides.
- `references/review-checklist.md`: how to review an image, and what to change when it fails.
- `references/figma.md`: generating, laying out and compositing in Figma.
- `references/examples.md`: briefs worked through to selections, with what the engine wrote.
- `references/moment-writing.md`: how to write a fresh moment for a brief, so the skill isn't limited to the library.
- `references/moments-inbox.md`: new moments waiting for the art director's approval.

## Workflow

### 1. Read the brief

Work out 3 things:

1. **Hero.** `Professional` (a pro at work), `Product` (our product in use), or `Presentation` (our slides). Every frame has 1 hero.
2. **The moment.** What just happened, or is about to: thinking it through, building with a teammate, about to present, right after it went well. This guides framing, light and pose.
3. **Where it runs.** A web hero, a deck, a social post. This decides copy space and whether real slides go in later.

Ask 1 short question only when the hero is unclear. Otherwise choose, say what you chose in 1 line, and go.

### 2. Choose the selections

Map the brief onto the menus in `references/options.md`. Rules:

- **Choose everything the brief implies,** and leave the rest to the engine. It varies what you don't set.
- **Cast on purpose.** When the brief doesn't name the person, choose role, age, gender, heritage and build yourself, and vary them across requests. Image models drift toward young, thin and conventionally attractive; counter that every time.
- **Never invent menu values.** If the brief needs something no menu has, choose the nearest value, build the prompt, then change only the 1 line that needs it, and say which line you changed and why.
- **Slide-colored backgrounds.** For `Product` or `Presentation` with the brand graphic scene, when the person attaches a slide and wants the background to match it, run `scripts/sample_color.py` on the slide and merge its output into the selection. It defaults to the tone with the most contrast; say which tone you used and offer the other.

### 3. Build the prompt

Run the engine:

```
node scripts/build_prompt.js build '{"facet":"Professional","setting":"Elevator","light":"Low-key","wear":"Neutral"}'
```

For a Professional, Candid brief, write a fresh moment for it by default, following `references/moment-writing.md`, and add it to the selection as `moment`. Use the library instead when the brief is generic or the person wants the builder's look exactly. Across a batch, write a different moment for each variant.

```
node scripts/build_prompt.js build '{"facet":"Professional","style":"Candid","setting":"Office","moment":{"fr":"...","b":"before","g":"...","at":"..."}}'
```

If it reports an unknown choice or an incomplete moment, fix the selection; don't work around it.

When you're going to generate, use `route` instead of `build`: it returns the same prompt plus the model to use. `model` is the default; when `alt` is set, the eyes need to land on something specific, so make one extra variant with the `alt` model and say why in one line.

Give the person:

1. The prompt in 1 code block.
2. 1 line of what you chose and why, in plain words.
3. If real slides or screens go in later, the placement prompt as step 2 (see step 6).

The same prompt works in ChatGPT and in Figma. People prompts are short photo briefs, about 1,300 to 2,500 characters: the engine makes every choice, and the prompt says each one once. The brand's finer rules live in the review checklist, not the prompt. Long rule lists made images look airbrushed and stock in testing, so don't add them back.

### 4. Generate, if a tool is connected

With the Figma connector, follow `references/figma.md`: say once that each image uses AI credits, then make 3 or 4 variants side by side. With another image tool, follow its own instructions. Without one, the person pastes the prompt into ChatGPT or Figma, and you review what comes back. Use the model `route` returns.

### 5. Review every image

Look at each image yourself before judging it. Run `references/review-checklist.md`: pass or fix for each point, the strongest variant, and the exact change for each fix.

Be strict. You wrote the prompt, and that makes it easy to see what you asked for instead of what is there. Zoom in on hands, skin, screens and any text. When in doubt, call it a fix. A person signs off on every image before it is used.

### 6. Place real work

- **Floating slides around a professional:** `node scripts/build_prompt.js place '<same selection>'`.
- **Product screens or slide faces:** the matching prompt in `references/placement-prompts.md`.

The person runs it in a tool that takes attached images, such as ChatGPT: the approved image first, then each real file as its own image, in order. Up to 5 tries with the same prompt is normal. Then run the placement checks in the checklist against each source file, reading every word and number. After 5 misses, or for a slide dense with numbers, composite by hand in Figma.

### 7. Grow the library

At the end of a batch, add each new moment that produced an approved image to `references/moments-inbox.md`, with its brief and image. List any new failure the review caught as a possible checklist line. The art director decides what goes in; never write into `scripts/ad-moments.js` yourself.

## Hard limits

- Never a real person's face or likeness, including public figures, and never a named real customer, logo or brand other than Beautiful.ai.
- No readable text, numbers, logos or signage in generated scenes. Screens and slide faces stay blank for real work placed later.
- Never put bright Agency Azul or Ready Rose on clothing or props.
- Never generate without saying it uses AI credits, and never more than 4 images per request without asking.
