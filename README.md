# Brand photo director

**Un-slop your brand photography.**

A Claude skill that art-directs candid, on-brand photos of people at work, for B2B brands. It writes the brief a good art director would give a photographer, makes the images, reviews every one against your brand, and hands back only the ones that pass.

![Brand photo director, a Claude skill: creative direction for documentary style photography that captures real wins at work. Beside the title, six photos of people at work: a woman on a café terrace, a man laughing in a meeting room, two women walking to a meeting, two people reviewing a slide, hands mid-gesture on a sofa, and a woman talking by a high window.](docs/cover.jpg)

Directed by [Danny Chung](https://dannymade.com), built with Claude.

## How it works

You ask, and you approve. The skill does everything in between.

1. **You ask.** A sentence is enough: *"Please make me an image of a sales lead heading into a client pitch, for a slide with a headline."*
2. **It reads your brand.** Paste your website once. It sums up your brand in one sentence for you to check, such as *"Acme: a CRM for sales teams, brand color is red."* Then it keeps that summary for every request after, so you only do this once.
3. **It writes the brief.** Who, where, what light, what moment, each said once in plain words. It tells you the plan in a line per story and keeps going; correct it if something's off.
4. **It makes and reviews the images.** Every image is checked against the art direction and your brand checklist. An image that doesn't measure up is rerun once with a sharper brief.
5. **You approve.** The skill is the first filter, not the final call.

![What you see in Claude: you ask for an image, Claude asks five quick questions on one card, ending with your website. You answer with acme.com. Claude reads the brand back in one line and starts writing the brief. Acme is a made-up brand.](docs/brand-setup.png)

## The look

Real places, real light, real people caught mid-moment. Every image is one moment from a story of success: just before the win, in the flow of the work, or the quiet pride right after.

Every shot answers one question: where are they, and why are they here? The tools of the job and the work in progress tell you before you look at the face. An empty room fails, however good the light. So does a pose or expression that looks staged, the way stock photos do.

| | |
|---|---|
| ![Woman working on a café terrace in hard late sun](docs/gallery/01-cafe-terrace.jpg) | ![A woman working on her laptop on a commuter train, a quiet smile at the screen, the city passing outside](docs/gallery/07-train-commute.jpg) |
| ![A man in the back of a taxi, laptop closed on his knees, a small smile out the window](docs/gallery/09-taxi.jpg) | ![A man laughing at a meeting-room table, a colleague across the table laughing too, seen past a shoulder](docs/gallery/10-meeting-laugh.jpg) |
| ![A woman with grey hair at her laptop in a corner of brick and wood paneling, hard sun across her hands, a small smile at the screen](docs/gallery/08-hard-sun-brick.jpg) | ![Three colleagues walking to a meeting on a city street, one man with a laptop under his arm, smiling mid-conversation](docs/gallery/11-street-pair.jpg) |

<sub>Made with the skill and reviewed against its checklist. No retouching.</sub>

## One story, three ways

Every story comes back as three shots. Same person, same moment, same light. Only the frame changes.

- **A · Detail:** the hands and the work.
- **B · Mid:** the person in the moment.
- **C · Wide:** the place around them.

The letters make changes quick: *"B, but tighter."*

## Set it up

You need a Claude plan that supports custom skills.

1. **Add the skill.** Download `brand-photo-director.zip` from the [latest release](../../releases/latest). In Claude, open **Plugins** in the left sidebar, choose **Add → Upload plugin** and pick the zip. Leave it zipped.
2. **Connect Figma (recommended).** Add the Figma connector on the same page. The skill then makes and reviews images in one go, using your Figma plan's AI credits. Add Higgsfield too as a backup: if Figma's image tool draws instead of photographing, the skill moves the run there on its own. Without either, the skill hands you each prompt to paste into any image tool, then reviews what you paste back.
3. **Start.** Ask in plain words:

   ![The Claude message box with a request typed: Please make me an image of a sales lead heading into a client pitch, for a slide with a headline.](docs/ask-in-words.png)

   Or type `/brand-photo-director` to start it directly:

   ![The Claude message box with /brand typed and brand-photo-director in the list](docs/slash-shortcut.png)

**Your brand.** Paste your website on the first run, or start any request with it: *"We're Acme, a CRM for sales teams. Our color is red."* For a team, put the same notes in a Claude Project's instructions. For full control, fill in the `brand:` block in `brand/brand-profile.md` and upload the zip again.

The skill writes a fresh moment for every photo, set in your industry. A CRM brand gets client meetings and pipeline reviews; a hospital gets ward rounds and the lab.

## Shorter, targeted briefs win

Same scene, same model, two prompts.

![Left: an airbrushed executive portrait from a 5,100-character prompt. Right: a natural, believable portrait from a 1,150-character brief.](docs/before-after.jpg)

The long prompt asked for real skin five ways and got a waxy face. The short brief described the person, the moment and the light, and got a real one. Read both: [before](docs/before-prompt.txt) · [after](docs/after-prompt.txt).

- **Say what you want, not what you don't.** "No logo" kept the logos. "A smooth, unmarked lid" removed them.
- **Give the eyes a target.** Without one, you get a blank stare.
- **Describe the frame, not the lens.** Models ignore lens and distance, but they follow what fills the picture.

## Repo contents

```
template/brand-photo-director/   the skill, ready to use or make your own
docs/                            images for this page
dist/                            the skill zip, also attached to each release
```

## License

MIT. See [LICENSE](LICENSE).
