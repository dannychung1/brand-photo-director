---
name: brand-photo-director
description: Art-direct on-brand AI lifestyle photography for B2B brands from a quick intake. Writes short photo briefs from the brand profile, generates the images, reviews every one against the brand checklist, retries failures once, and hands back only the images that pass, ready to download. Use when someone asks for a brand photo, hero image, blog or social image, lifestyle shot, campaign image or image prompt, or asks whether an image is on brand.
---

# Brand photo director

This skill gives a team its brand's photo direction without a creative director in the room. Someone answers a quick intake; the skill writes the briefs, generates the images, reviews them like a photo editor and hands back only the ones that pass, ready to download. No post-production. A person still approves every image before it's used.

## How it works

- **The brand profile decides.** `brand/brand-profile.md` holds the brand and the look: must-holds, light, camera, feel, casting, places and wardrobe. `brand/moments.md` holds the story moments. **Read both in full before choosing, never a preview.**
- **The brand changes; the look holds.** A brand the person names, in the chat or in the profile's `brand:` block, changes only name, industry, colors, customers, cities and what's off-limits. The photography direction never changes.
- **The brief stays short.** Image models follow a short brief, about 1,500 to 2,500 characters, better than a long list of rules. Say each choice once. Lore and reasoning pick the moment; they never go into the prompt.
- **The rules live in the review.** `references/review-checklist.md` holds the finer rules. A failure found in review becomes a new checklist line, never a new rule in the prompt.
- **Quick in, finished photos out.** One intake, then generation, review and retry run without stopping. The chat reply stays to a line or two; the board carries the detail.

## Workflow

### 0. The brand: ask once, remember it

Before the intake, find the brand, in this order:

1. **A brand the person names in the chat** wins for this run.
2. **Filled-in `brand:` block** in `brand/brand-profile.md` (a team's own copy).
3. **Claude's memory.** If the memory tools are in this chat, read memory for a saved brand for this skill.
4. **None found:** add one question to the intake card: their website, plus optionally a brand color or two and who their customers are. Build the brand block from it (name, industry, colors, customers, cities, never show). Never ask for the industry; read it from the site.
   - **Memory tools in the chat:** save the brand block to memory, so later runs skip the question.
   - **Say the read back in one line,** industry first: "Reading you as CRM software: Acme, red and off-white, sales leaders and account managers in Chicago and Denver." Then one more line: "Tell me if that's off. Otherwise I'm writing the brief now." (with the real count of stories). It isn't a question. **Give the read-back its own line, never inside a question.** If you read the brand before the intake card (they gave the website up front, or it was saved), the read-back comes first, on its own line, ending "Tell me if that's off.", and the card follows it. If the website comes in on the card, the read-back comes right after their answer. They speak up only if it's wrong; a correction replaces it before any brief, and the corrected brand is what gets saved.
   - **No memory tools (memory is off):** use the brand for this chat, and say once, in one line: "Turn on memory in Settings and I'll remember your brand, so I won't ask again." You can't turn memory on for them; never say you did.

A saved or filled-in brand with no industry gets the same one-line read from its name or site the first time it's used, then the industry is saved with it.

Never ask a busy user to edit a file. The brand changes only names, industry, colors, customers, cities and what's off-limits; the photography direction never changes.

### 1. Intake: one card, one submit

Ask everything at once, as one card, never one question at a time. Open with "A few quick things, all at once:" and show the card word for word:

1. **Your website.** I'll read your brand from it, once. (First run only, when no brand was found in step 0. It goes first because it picks the brand; leave it off when a brand was found.)
2. **What's it for?** A headline, an article or one line.
3. **Where will it run?** Web hero, hero with a headline, social, or a mix.
4. **How many stories?** Each comes as 3 shots: detail, mid and wide. I'll make 1.
5. **Anything off-limits?** Optional.

If an answer lands in the wrong field, read it by what it says, not where it sits: a web address anywhere is the website.

A web hero means copy space off; a hero with a headline means copy space on; social means 4:5 or square.

If the request already answers these, skip the card, say what you chose in one line and go. Never ask a second round. The read-back from step 0 still goes first, on its own line; it never becomes a second round.

### 2. Read the headline's feeling, then choose

Before any brief, name the headline's core feeling in a few words (confidence under scrutiny; relief after dropping a slow tool) and turn it into something a camera can see: an action and a posture. "Confidence" is mid-answer, upright, shoulders open, one hand open, eyes on the person asking; not listening with a faint smile.

Use the profile's **story world** to pick what's at stake and the beat. It shapes the choice, never the prompt.

Then choose for each image from the brand profile, spread across the batch so no two repeat:

- **Casting:** role, career stage, age, gender, heritage and build, now and then an assistive device (a hearing aid, a cane or a wheelchair; never a prosthetic). Write build as things a model can draw: "a full face, a thick neck, shoulders that fill his jacket", not just "sturdy". Models drift young and thin; counter it every time.
- **Place and time of day:** from the profile. The time of day sets the light (see the profile's table).
- **The moment:** write a fresh one for each image, set in the brand's industry: its places and the work you can see there (see "Writing a new moment"). `brand/moments.md` is only the fallback, for a brief with nothing to go on.
- **The beat:** before the win, during the work, or after the win.
- **Three frames:** every story is made detail, mid and wide, from the same brief with only the Frame line changed (see `references/brief-format.md`). Make more stories only when they ask; each one costs 3 images.
- **Wardrobe:** from the profile's palette; brand color only as a small, muted tint. Across the batch, a different outer-layer color and a different kind of top for every person.

### 3. Write the brief

Follow `references/brief-format.md` exactly. Every brief places each person in the room: where they stand or what they sit on, where their feet are, and which side of the furniture they're on, so the model builds a room that could exist. Name only the furniture and props the story needs, give each a real size, and show where it ends. Check every brief against the profile's **Must hold** list and the brand's `never show` before generating, and fix any clash first.

### 4. Show the plan and the cost, then generate

- **Say what you're making** in one short plain line per story, as you start: who, where and the moment, then "A · Detail, B · Mid, C · Wide". For example: "A lighting designer in his studio, nudging a shading fin as the light lands. A · Detail, B · Mid, C · Wide." No brief text, no lists. Keep going without waiting; if they correct a line, fix that brief before its images run.
- **Say what it will cost** in one line before the first generation: 6 generations per story (3 shots on two models), or 3 when only one model can run, and, where the tool shows it, the credits. Two models cost about double a single-model run. Go without waiting unless the person asked to approve costs.
- **Figma connected:** use it first; follow `references/figma.md`. It's the tested path.
- **Higgsfield connected:** the backup, and the first choice when Figma isn't connected; follow `references/higgsfield.md`.
- **The first image is the test, silently.** Make the first story's B · Mid on the first model and look at it at full size before making anything else. Don't mention the test or count it as an extra.
  - **A real photograph:** it stays in the batch as that shot; carry on with the rest.
  - **A drawing, cartoon, painting or 3D render:** stop using that tool for this run. Don't reword the brief or try another model on the same tool; the tool is the problem, not the brief.
  - **Higgsfield connected:** move the whole run there on your own, and say so in one line ("Figma's image tool is drawing instead of photographing today, so I'm making these on Higgsfield."). Its first image is the test too.
  - **Nothing else connected:** say so in one line ("Figma's image tool is drawing instead of photographing today, so I've stopped after one test image."), then hand back every brief as **Paste and go** (below), for the image tool's own app, the Gemini app or Firefly, and ask them to paste the results back here for review.
- **Neither Figma nor Higgsfield, one other image tool:** say which one and go. **Several:** ask once which.
- **Switch tools on your own only for a drawn test image,** and only to Higgsfield. Otherwise never switch, and never use a deck or design-doc tool to make photos.
- **A model the plan doesn't include:** if the tool refuses the second model because of the person's plan, run every shot on the model that works and say so in one line ("Your Higgsfield plan doesn't include GPT Image, so these are all on Nano Banana."). Never open an upgrade or plan offer; that's their call.
- **Out of credits or over a limit:** on the first such error from any image tool, stop. Don't try the next image, or another model on the same tool. Tell the person right away, in one line, like "Figma is out of AI credits, so I've stopped. Here's how to keep going." Say how many images were made and which passed. Then offer the ways forward, in this order:
  1. **Paste and go:** one clean prompt per shot, each in its own copy block labeled like the board (A · Detail, B · Mid, C · Wide, or 1A, 1B and so on), grouped by story, ready for Gemini, ChatGPT or any image model. Only the prompt, nothing around it. Ask them to paste each image back here so you can review it.
  2. **Another connected image tool:** name it, and use it only if they say so.
  3. **Wait:** if the tool gives a reset date, say it.

  Never end on the error alone.

### 5. Review every image, retry once

Look at each image at full size, then run `references/review-checklist.md`. If you can't see an image, say so; never call it reviewed. When a tool's images can't be opened at full size from the chat, as with Higgsfield in some setups, put them on the board marked "Not checked at full size" and ask the person to look; they're the final check.

- **Pass:** it goes on the board.
- **Fail:** fix the brief with the exact change the review names and regenerate **once, automatically**. A failure the brief can't fix (a faint logo, a stray sign) is quicker to clean up by hand: say so instead of rerunning.
- **Still failing:** keep it off the board, say why in one line, and stop. Three or more fails on one brief means start over with a new moment, not a patched brief.

Be strict: you wrote the brief, so it's easy to see what you asked for instead of what's there.

### 6. Hand back only what passed

- **The board.** Publish one page in the side panel that works like a plain photo library: a grid of the passing images, grouped by story. Hover to select or download one; select several to download them as one zip or compare them side by side; click for full screen and actual size. No favorites or albums.
- **Background stays optional.** A small info button per image shows why it passed, what was fixed along the way, the brief (collapsed) and a link to the image in Figma.
- **Every new version lands on the same board,** never a new page or tab.
- **When the run moved to Higgsfield,** its images stay in the person's Higgsfield history, and that's the record; say so in the reply. Higgsfield images can't be placed into Figma from here.
- **Figma holds the full record:** one new file per chat, one section per story, and one row per shot, labeled like the board (A · Detail, B · Mid, C · Wide, or 1A, 1B and so on). Each row runs left to right: the failed tries, then the image that passed, each labelled with its exact model. Beside each image, its notes: the brief, the verdict, why it passed or failed, and what was fixed. It teaches non-designers what makes a good image and lets anyone pick the work back up. The board stays clean; Figma keeps everything.
- **Each story's 3 shots sit side by side** on the board, labeled "A · Detail", "B · Mid" and "C · Wide". With more than one story, number them: 1A, 1B, 1C, then 2A, 2B, 2C, so a label never points at two frames.
- **The chat reply** is a line or two: how many passed, and the specs (size, ratio, format).

### 7. Keep the conversation going

After the first batch, the person just talks: "now the moment right before the client walks in." Don't run the intake again. The brand, the place and the person carry over unless they change them. Ask one quick question only when you can't make a fair guess. A request about one frame reruns only that frame and keeps everything else, whether they name it ("this one, but wider") or type its label ("B but tighter", "2C again"). With one story, a bare letter is enough. Every new moment still lands on a win.

### 8. When the rules change

Re-review every image already on the board against the new rules, and pull any that now fail.

### 9. Grow the library

Add each new moment that produced a passing image to `brand/moments-inbox.md`, with its brief, and list any new failure as a possible checklist line. The art director moves approved moments into `brand/moments.md`; never write there yourself.

## Writing a new moment

A moment is one frozen frame a camera could catch, never a sequence and never a mood. It has:

- **A place** where the brand's industry works, or one of the profile's places.
- **The frame:** what just happened or what's about to, with a work action you can see.
- **Where the eyes go:** a target **in the frame**, on the side away from the light: the task, the audience or a colleague. Out of frame, models send the eyes to the window. Never the space between things.
- **The beat:** before, during or after.
- **Career stages** it fits.

Good: "Rereading the client's reply on the train, the breath going out of her, a small smile arriving." Not good: "Content, gazing out the window" (a mood), or "closes the laptop and stands as boarding is called" (a sequence).

What makes a good one, learned from reviewing real images:

- **There's a story.** Something is at stake and the face shows it. A blankly satisfied look into the middle distance is stock and fails, however good the light.
- **It's about work in their industry.** The deck, the meeting, the client, the team, or the industry's own work: the ward round, the loading dock, the site walk. Never a lifestyle moment.
- **It lands on a win.** Small and real: the light landing where they wanted, the client nodding, the number adding up. The win can sit before, during or after the moment, so a batch doesn't feel samey. Follow-ups too.
- **The hands have a job.** On the table, rubbing the back of the neck, open and low mid-point. Never spread for the camera, counting on fingers, or on the chin or face.
- **Leave the laptop out unless it's part of the story.** Carried, it hangs at the side by one hand, edge down, half hidden; never held up or hugged. Open, the camera sits beside or behind the person so the lid faces away.
- **Smiles are real.** Subtle and private, or one person's full laugh at something real. Never a posed half-smile at the screen, two people beaming at once or a reaction acted for the camera. In a pair, one laughs and the other holds back.
- **Presenting is a conversation.** Talking with the room; never pointing at a screen.
- **Two people look like two people:** different heritage, age, build, hair and outfits.

## Ground rules

- A person approves every image before it's used.
- Never put a real photographer's or artist's name in a prompt. Describe the qualities instead.
- Never present output as the work of a real company unless the brand owner set this skill up.
