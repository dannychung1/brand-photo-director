# Brand photo director

**Un-slop your brand photography.**

Get candid lifestyle photography for your B2B brand, capturing winning moments at work.

Tell professional stories where **the wins always belong to a real person and the product was merely what made it possible.** Every frame is an idea landing with technology as support.

A Claude skill that art-directs on-brand AI photography, from a plain brief to reviewed images.

![A mosaic of six images made with the skill, each a moment from a working day: working on a café terrace in late sun, walking to a meeting, hands mid-thought on a sofa, reading a screen together, presenting on stage, the final point in the boardroom](docs/gallery/hero-mosaic.jpg)

Built to remove the tells of AI slop: airbrushed faces, posed smiles, the same latte, the same skyline. This skill writes original photo briefs, the kind a great art director gives a photographer. Then it reviews every image against that direction and sharpens the brief for the next round.

Directed by [Danny Chung](https://dannymade.com), built with Claude.

---

## The look

Real places, real light, real people caught mid-moment. The lifestyle look makes the work approachable: someone you recognize, a moment you've lived, a win you'd want for yourself. Relatable and aspirational at once, the way a good campaign feels.

Every image is one moment from a story of success: the held breath just before the win, the flow of doing the work, or the quiet pride right after. Nothing is left to chance. Each image is cast, placed and lit on purpose, then shot like it was found. It celebrates people in the places they work.

## How it works

You do two things: ask for an image, and approve it. The skill runs everything in between. Here's one request, start to finish:

> *"I need a shot of a senior manager at a global logistics company presenting at an all-hands in Austin."*

```mermaid
flowchart LR
    A["<b>You ask</b><br/><i>senior manager,<br/>all-hands, Austin</i>"] --> B["<b>Choices</b><br/><i>Latina, early 50s;<br/>side of the stage;<br/>warm key light;<br/>mid-sentence</i>"]
    B --> C["<b>Photo brief</b><br/><i>short, plain words,<br/>each choice said once</i>"]
    C --> D["<b>Image</b><br/><i>Figma, GPT Image<br/>or Gemini</i>"]
    D --> E["<b>Review</b><br/><i>brand checklist:<br/>slide blank? smile real?</i>"]
    E -.->|needs work| C
    E -->|passes| F["<b>You approve</b>"]
    classDef you fill:#F6E3C8,stroke:#B5651D,color:#3A2410,stroke-width:2px
    classDef skill fill:#EEEEEC,stroke:#8A8A86,color:#2B2B2B
    class A,F you
    class B,C,D,E skill
```

<sub>**Amber:** you. **Grey:** the skill, automatically.</sub>

1. **You ask.** A sentence is enough: who, what for, how many.
2. **The skill makes the choices.** Who we show, where, in what light, wearing what, spread across a batch so no two images repeat.
3. **It writes a brief a person can read.** Every choice is said once, in plain words, the way you'd brief a photographer. Short briefs make more believable images (see "Why it works" below).
4. **It reviews its own work.** Every image is checked against the brand checklist. Misses go back for a sharper brief, without you. (This loop runs on its own with the Figma connector. Without it, you paste each image back for review.)
5. **You approve.** The skill is a first filter, not the final call. When something new slips through, add a line to the checklist, never a longer prompt.

## Install

You need a Claude plan that supports custom skills.

1. **Add the skill.** Download `brand-photo-director.zip` from the [latest release](../../releases/latest). In Claude, click **Plugins** in the left sidebar, then **Add → Upload plugin**, and choose the zip. Leave it zipped.
2. **Connect Figma (recommended).** On the same Plugins page, add the Figma connector. The skill uses Figma first when several image tools are connected. This lets the skill make the images and review them in one go, with no copy and paste. Images use your Figma plan's AI credits.
3. **Ask for an image.** *"I need three images of a sales lead heading into a client pitch, for a slide with a headline."*

No Figma connector? It still works. The skill writes the brief, you paste it into ChatGPT, Gemini or any image tool, then share the image back for review.

## Make it your brand

It works out of the box with the look you see here. To customize it for your brand, pick one:

- **Just tell it.** Start your request with your brand: name, colors, who you serve, cities. *"We're Northwind, a payroll tool for restaurants. Our colors are deep green and cream."* The skill adapts the casting, places and wardrobe for that batch.
- **Set it once in a Claude Project.** Put the same brand notes in a Project's instructions. Every chat in that Project uses them. This is the best route for a team.
- **Edit the files.** For full control, open `brand/brand-profile.md` (fill in the `brand:` block at the top) and `brand/moments.md` (the story moments), then zip the folder and upload it again.

  The `brand:` block, filled in for a made-up brand:

  ```
  brand:
    name:            Northwind
    colors:          #1F4D3A, #F2E8D5
    roles:           restaurant owners, ops managers
    cities:          Chicago, Austin
    never show:      fine dining, white tablecloths
  ```

The template ships with 80 story moments, a starter set that covers most B2B brands: office, home, café, coworking, hotels and travel, plus logistics, construction, healthcare, events, gaming, finance, retail, hospitality, manufacturing, education, real estate, energy and more, before, during and after the win. The skill also writes new moments for each brief. Want more variety, or moments closer to your world? Add your own rows to `moments.md`, or ask Claude to write ten more for your brand and paste them in.

## The worked example: Beautiful.ai

`examples/beautifulai` is a complete version built for the Beautiful.ai brand, with a code engine that makes the casting and story choices, about 400 story moments, and the brand's full checklist. It also powers a web-based builder anyone can use with no setup: [Image prompt builder](https://guides.dannymade.com/beautifulai/prompt-builder.html).

| | Builder | Skill |
|---|---|---|
| For | Anyone on the team | Art directors and designers |
| Needs | A browser | Claude, plus an image tool |
| Does | Writes one brief from a short form | Plans a batch, generates, reviews, grows the library |

## Gallery

Made with the Beautiful.ai example and reviewed against its checklist. No retouching, with one exception: the slide on stage (row 3, left) was composited in, since image models can't render a real slide.

| | |
|---|---|
| ![Woman working on a café terrace in hard late sun](docs/gallery/01-cafe-terrace.jpg) | ![Two women walking to a meeting, talking](docs/gallery/02-walking-pair.jpg) |
| ![Hands on a laptop on a sofa, mid-gesture](docs/gallery/03-sofa-hands.jpg) | ![Two colleagues reading a laptop together in a booth by the window](docs/gallery/04-pair-reading.jpg) |
| ![Woman presenting beside a slide on stage](docs/gallery/05-stage-slide.jpg) | ![Man at a boardroom table making his final point](docs/gallery/06-boardroom.jpg) |

## Why it works

Same scene, same model, two prompts.

![Left: an airbrushed executive portrait from a 5,100-character prompt. Right: a natural, believable portrait from a 1,150-character brief.](docs/before-after.jpg)

The long prompt asked for real skin five different ways and got a waxy, airbrushed face. The short brief described the person, the moment, the light and the camera, and got a real one. Read both: [before](docs/before-prompt.txt) · [after](docs/after-prompt.txt).

Three things testing proved, useful for any image you ask for:

- **Say what you want, not what you don't.** "Never blotchy skin" added blotches. "A matte graphite laptop with a smooth, unmarked lid" removed the logos that "no logo" never did.
- **Give the eyes a target.** Without one, models give you a blank stare.
- **Pride is earned, not forced.** Satisfaction and happiness have to come from the moment. A smile should be subtle and private, or a full laugh, never one aimed at the camera.

## Repo contents

```
template/brand-photo-director/   the skill, ready to use or make your own
examples/beautifulai/            the full Beautiful.ai version
docs/                            gallery and before/after
dist/                            the skill zip, also attached to each release
```

## Disclaimer

The Beautiful.ai example is a portfolio concept by Danny Chung, built from brand guidelines he led as a creative director there. It is not an official Beautiful.ai tool and isn't affiliated with or endorsed by Beautiful.ai. All images are AI-generated; the people in them aren't real.

## License

MIT. See [LICENSE](LICENSE).
