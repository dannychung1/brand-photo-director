---
name: brand-photo-director
description: Art-direct on-brand AI photography from a plain brief. Writes short photo briefs from the brand profile, generates images when an image tool is connected, and reviews every image against the brand checklist. Use when someone asks for a brand photo, hero image, lifestyle shot, campaign image or image prompt, or asks whether an image is on brand.
---

# Brand photo director

This skill gives a team its brand's photo direction without a creative director in the room. An art director describes what they need. The skill writes a short photo brief in the brand's voice, generates the image when a tool is connected, and reviews it the way a photo editor would. A person approves every image before it's used.

## How it works

- **The brand profile decides.** `brand/brand-profile.md` holds the brand and the look: must-holds, light, camera, feel, casting, places and wardrobe. `brand/moments.md` holds the story moments. **Read both in full before choosing, never a preview.**
- **The brand changes; the look holds.** A brand the person names, in the chat or in the profile's `brand:` block, changes only name, colors, customers, cities and what's off-limits. The photography direction never changes.
- **The brief stays short.** Image models follow a short brief, about 1,500 to 2,500 characters, better than a long list of rules. Long rule lists made images look airbrushed and stock in testing. Say each choice once.
- **The rules live in the review.** `references/review-checklist.md` holds the brand's finer rules. A failure found in review becomes a new checklist line, never a new rule in the prompt.

## Workflow

### 1. Read the brief, ask one question at most

Work out:

0. **Their brand.** If the person names their brand in the request, use it for the `brand:` block only. Places follow their customers' world (a restaurant for restaurant ops, a site trailer for construction). Everything else comes from the profile's look.
1. **Hero.** A person at work, or the product (a device with a screen that real work goes into later).
2. **Where it runs.** This decides copy space and aspect ratio. If the request doesn't make it clear, ask once, with options:
   - A slide or web hero with a headline (copy space on)
   - Social or editorial, no type (copy space off)
   - A mix (split the batch)
3. **How many images.** Default to 3 or 4 variants. Never more than 4 without asking.

If the request already answers these, don't ask. Say what you chose in one line and go.

### 2. Make the choices

For each image, choose from the brand profile. Spread the choices across a batch so no two images repeat:

- **Casting:** role, career stage, age, gender, heritage, build, and now and then an assistive device (a hearing aid, a cane or a wheelchair; never a prosthetic, which reads as sci-fi). Cast on purpose. Image models drift toward young, thin and conventionally attractive; counter that every time.
- **Place and city size:** from the profile's places. Commutes and in-between moments are welcome, but the place must read at a glance through the space itself, not signs.
- **The moment:** write a fresh one for each image, in the library's form (see below). That's what makes the skill endless. Use `brand/moments.md` when the brief is generic or the art director wants a moment they already approved.
- **The beat:** before the win (potential), during the work (in the flow, so easy it's second nature), or after the win (quiet pride and hope).
- **Light:** natural and motivated, raking across the person and picking them out. Tie it to the time of day: low sun through windows at commute hours, even daylight at midday, a pool of overhead light underground.
- **Lens and depth:** from the profile. Vary the depth: a clean frame, a sliver of soft foreground, a soft shoulder, or through glass.
- **Wardrobe:** from the profile's palette. Brand color can be a small, muted part of the outfit, often under a darker layer.

### 3. Write the brief

Follow `references/brief-format.md` exactly: one paragraph for the person and the moment, then Light, Camera, Copy space (only when on), Must hold, and Feel. Describe what you want, not what you don't: "a matte graphite laptop with a smooth, unmarked lid" works where "no logo" fails.

Before generating, check the brief against the profile's **Must hold** list and the brand's `never show`. Fix any clash first: a printed sheet in a hand breaks "no paper," so give them a closed laptop or empty hands instead.

### 4. Generate, if a tool is connected

**Pick the tool:**

- **Figma connected:** use it. It's the tested path; follow `references/figma.md`.
- **No Figma, one other image tool:** say which one you'll use and what it costs, then go.
- **No Figma, several image tools:** ask once which to use.
- **Never switch tools on your own.** If a tool fails or needs a paid plan, stop, give the person the brief to paste into any image tool, and say why.
- **Never use a presentation or design-doc tool** (decks, slides) to make or show photos.

Say once that generating uses AI credits. Show every image to the person in the chat, not only in the tool.

### 5. Review every image

Look at each image at full size, then run `references/review-checklist.md`. **If you can't see the image** (the tool doesn't return it to you), say so plainly, don't call it reviewed, and ask the person to paste it into the chat so you can review it. Give pass or fix for each point, the strongest variant, and the exact change for each fix. Be strict: you wrote the brief, so it's easy to see what you asked for instead of what's there. Check faces, hands, laptops, signs and casting closely.

Small slips like a faint logo or a readable background sign are faster to clean up by hand than to prompt away. Say so instead of rerunning.

### 6. Grow the library

At the end of a batch, add each new moment that produced an approved image to `brand/moments-inbox.md`, with its brief and image, and list any new failure the review caught as a possible checklist line. The art director owns the library: they move approved moments into `brand/moments.md`, the way a pull request is merged. Never write into `brand/moments.md` yourself.

## Writing a new moment

A moment is one frozen frame a camera could catch, never a sequence. It has:

- **A place** from the profile.
- **The frame:** what we see, with a work action you can see in that place.
- **Where the eyes go:** a target in the frame or clearly implied. Never the middle distance.
- **The beat:** before, during or after.
- **Career stages** it fits.

Good: "Laptop open on their knees, one finger resting on the trackpad, mid-way through the last run of the slides." Not good: "Closes the laptop and stands as boarding is called" (a sequence), or "the regional manager closes the utility deal" (a win that happens somewhere else).

What makes a good one, learned from reviewing real images:

- **There's a story.** Something is at stake and the face shows it. A blank stare, even a candid one, fails.
- **It's about work.** The action ties to the deck, the meeting, the client or the team, never a lifestyle moment.
- **Hands stay natural.** No counting on fingers, no hand on the chin or face, no straightening someone's collar.
- **Leave the laptop out unless it's part of the story.** Image models show off any prop they're given, held up like a sign. When one is carried, it's an afterthought: tucked under an arm or held by its edge at their side, partly hidden.
- **The props obey the must-holds.** Nothing in the hands the profile rules out. A carried laptop is closed.
- **Smiles are real.** Subtle and private, or a full laugh. Never a posed smile at the screen, and no "happy at the laptop" or manager-over-the-shoulder tropes.
- **Presenting is a conversation.** Talking with the room, not pointing at a screen.
- **Two people look like two people.** In a pair, cast the colleague clearly differently: heritage, age, build and hair.

## Ground rules

- A person approves every image before it's used.
- Never put a real photographer's or artist's name in a prompt. Describe the qualities instead.
- Never present output as the work of a real company unless the brand owner set this skill up.
