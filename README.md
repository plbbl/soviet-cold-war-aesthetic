<div align="center">

# Soviet Cold War Aesthetic

### Art Direction for Codex

<p>
  <img src="https://img.shields.io/badge/Codex%20Skill-soviet--cold--war--aesthetic-163B72?style=flat-square" alt="Codex Skill">
  <img src="https://img.shields.io/badge/period-1957%E2%80%931980s-163B72?style=flat-square" alt="Period">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/status-public%20preview-D9342B?style=flat-square" alt="Public preview">
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">中文</a></p>

<p><strong>Not a red filter or a pile of rockets: a visual system for organizing a society's image of the future.</strong></p>

<img src="examples/showcase/19-lakeside-future-city.png" alt="Lakeside future city in the Soviet Cold War structured-system language" width="540">

</div>

> [!IMPORTANT]
> This is an **art-direction skill** for Codex. It defines historical branch, composition, proportions, palette, print treatment, typography handoff, motion logic, critique criteria, and downstream prompts. When an image is needed, pass the resulting visual contract to GPT Image or another execution workflow.

## Positioning

This repository sits between a creative brief and an image/design execution layer. It turns a vague request for “Soviet style” into a concrete visual contract: what period is being referenced, what social promise the image carries, how the subject occupies the frame, how the color roles interact, and what should be added in post-production.

The skill supports both `NO-IMAGE-DIRECTION` briefs and `IMAGE-DIRECTION` prompts. The GPT Image redraw example below shows the complete handoff from an ordinary landscape photograph to an original poster image.

## What it solves

Many “Soviet-style” images stop at red, a hammer and sickle, a rocket, fake Cyrillic, and retro grain. This skill makes the visual language executable and reviewable:

- identify the approximate period and communication branch before choosing the tone;
- establish the social promise and primary structure before adding people, tools, landmarks, or rockets;
- constrain the frame with subject share, title-zone share, platform count, connector count, and color roles;
- hand Chinese, Russian, English, logos, dates, and QR codes to the post-production typography stage;
- turn a no-image request into a complete visual contract;
- output a downstream `IMAGE-DIRECTION` prompt when a rendering tool is part of the workflow.

## Four Cold War branches

| Branch | Approx. period | Social promise | Primary visual grammar |
|---|---:|---|---|
| `SPACE-SCIENCE` | 1957–1965 | Science, labor, and a shared future | Rockets, orbit, Earth, satellites, ascent lines, deep-blue field |
| `BUILDING-SYSTEM` | 1965–1982 | Education, production, institutions, and public construction | Factories, schools, bridges, metro, sectional platforms, miniature workers |
| `PEACE-NUCLEAR` | Mid-to-late Cold War | Peace, risk awareness, and nuclear anxiety | Black/deep-blue space, one white line or symbol, restrained warning red |
| `TOURISM-Intourist` | 1950s–1980s | Cultural exchange and a modern national image | Landmarks, maps, transport, coastlines, lakes, outward legibility |

Tourism posters can be bright, elegant, and graphic without becoming ideological propaganda. Space posters can be political and social without collapsing into generic NASA science fiction.

## Three layout modes

| Mode | Use it for | Default proportion logic |
|---|---|---|
| `GOLDEN-SYSTEM` | A direct request for the repository's structured reference language | Functional text zone 35–50%; right-side platform system 45–55% |
| `FOCUS-SYSTEM` | Covers, promo art, one subject, or a strong hook | Subject/system 55–70%; title zone only what the real copy needs, usually 15–30% |
| `QUOTE-SYSTEM` | A Marxist classic quotation, long title, or question-led essay | Real text block 35–55%; subject/system 30–50% |

Whitespace is a functional zone, not the goal. When there is no real title, quotation, or subtitle, the layout does not reserve a giant empty panel; the subject silhouette must remain instantly readable as a thumbnail.

## Core workflow

```text
Brief / reference image
        ↓
Classify period, branch, and social promise
        ↓
Choose GOLDEN / FOCUS / QUOTE
        ↓
Write the visual contract: canvas, zones, subject, palette, print, boundaries
        ↓
Hand the contract to GPT Image, another image tool, or a designer
        ↓
Review with the three-glance test and historical-boundary checks
```

### Minimum handoff

Every `NO-IMAGE-DIRECTION` brief should include:

1. branch / period / audience / social promise;
2. layout mode and content priority;
3. one-sentence visual thesis;
4. canvas, aspect ratio, and safe area;
5. zone map and subject/title proportions;
6. primary silhouette, supporting layers, and connectors;
7. shape grammar, density ceiling, and color roles;
8. type and accurate-copy handoff for post-production;
9. material and registration treatment;
10. prohibited drift;
11. thumbnail / three-glance test;
12. handoff checklist.

## Quick start

### Install as a Codex skill

```bash
git clone https://github.com/plbbl/soviet-cold-war-aesthetic.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/soviet-cold-war-aesthetic"
```

Then invoke it in Codex:

```text
Use $soviet-cold-war-aesthetic.
Delivery: NO-IMAGE-DIRECTION.
Topic: “人不应该被工作耗尽”, for a young audience, as a 1965–1982 BUILDING-SYSTEM visual contract.
Give me the canvas, layout, subject, palette, print treatment, boundaries, and post-production type plan.
```

When rendering is part of the next step, hand the contract to an image tool:

```text
Use $soviet-cold-war-aesthetic to write the visual contract and downstream image prompt.
Then use that prompt to redraw the supplied landscape photo as an original Soviet Cold War Intourist poster.
Preserve the landmark's spatial relationship, keep the subject content-first, and add all accurate copy in post-production.
```

## GPT Image redraw: landscape photo → poster

This is the concrete redraw path: an ordinary West Lake landscape photograph is used as the input reference, the `TOURISM-Intourist` branch supplies the art direction, and GPT Image produces an original poster translation. The pagoda remains on the right, the hills remain on the left, and the lake and boats remain in the lower field; the photograph becomes a limited-ink, hard-edged, tactile print system.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="examples/gpt-image-redraw/input-leifeng-pagoda.jpg" alt="Original West Lake landscape photograph with Leifeng Pagoda" width="100%"><br>
      <sub><strong>INPUT</strong> · ordinary landscape photograph</sub>
    </td>
    <td width="50%" align="center">
      <img src="examples/gpt-image-redraw/output-leifeng-pagoda-gpt-image.png" alt="GPT Image redraw of the West Lake landscape as a Soviet Cold War travel poster" width="100%"><br>
      <sub><strong>OUTPUT</strong> · GPT Image + TOURISM-Intourist</sub>
    </td>
  </tr>
</table>

Read the [`visual contract and prompt`](examples/gpt-image-redraw/prompt.md) and the [`photo attribution record`](examples/gpt-image-redraw/attribution.md). Accurate Chinese, English, or Russian copy is intentionally added in post-production.

## Showcase gallery

These are original generated samples from the latest visual tests. They demonstrate the branches and layout modes; they are not reproductions of historical originals. Accurate titles belong in the post-production type stage.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="examples/showcase/01-structured-learning-center.png" alt="Structured learning center" width="100%"><br>
      <sub><strong>FOCUS-SYSTEM</strong> · learning-center structure</sub>
    </td>
    <td width="50%" align="center">
      <img src="examples/showcase/05-industrial-education-system.png" alt="Industrial education system" width="100%"><br>
      <sub><strong>BUILDING-SYSTEM</strong> · industry, bridge, and technical education</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="examples/showcase/06-space-science-rocket.png" alt="Space science poster" width="100%"><br>
      <sub><strong>SPACE-SCIENCE</strong> · red hand, rocket, Earth, and orbit</sub>
    </td>
    <td align="center">
      <img src="examples/showcase/09-book-to-reality.png" alt="From book to reality" width="100%"><br>
      <sub><strong>QUOTE-SYSTEM</strong> · from page to bridge, factory, and civic space</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="examples/showcase/11-public-library-section.png" alt="Public library section" width="100%"><br>
      <sub><strong>STRUCTURED-SYSTEM</strong> · library, laboratory, and public education</sub>
    </td>
    <td align="center">
      <img src="examples/showcase/20-print-workshop.png" alt="Poster print workshop" width="100%"><br>
      <sub><strong>PROCESS POSTER</strong> · print, design, and collective making</sub>
    </td>
  </tr>
</table>

More samples live in [`examples/showcase/`](examples/showcase/), including the lakeside future city, the structured-system golden reference, and two rounds of validation images.

## Golden reference: structured building system

![Golden reference for the structured building system](assets/golden-reference-structured-system.png)

This image provides composition and print grammar; it is a reference system, not a requirement to reproduce the same whitespace in every image:

- warm cream paper and a thin border;
- a multi-level public system rising through the right side;
- miniature people, desks, tools, and education/production relationships on the platforms;
- blue-gray mountains, water, roads, trees, or terraces as the real-world base;
- deep navy, blue-gray, olive, and ochre as the main roles, with red reserved for action;
- hard-edge fills, limited ink separation, paper fiber, halftone, and restrained registration wear;
- `GOLDEN-SYSTEM` uses a large text zone only when real copy needs it; switch to `FOCUS-SYSTEM` when the subject needs more weight.

## Repository

```text
soviet-cold-war-aesthetic/
├── SKILL.md                         # Core art-direction rules read by Codex
├── agents/openai.yaml               # Skill-list metadata
├── assets/                          # Golden reference resources
├── examples/
│   ├── showcase/                    # Original generated showcase images
│   ├── generated/                   # Two-round validation samples
│   ├── gpt-image-redraw/            # Landscape photo → GPT Image poster redraw
│   ├── structured-system-reference.md
│   ├── reference-study.md
│   ├── prompt-v1.md / prompt-v2.md
│   └── iteration-log.md
├── LICENSE
├── README.md                        # English default landing page
└── README.zh-CN.md                  # Chinese version
```

The repository does not distribute user-provided historical reference images with unverified rights. The redraw demo includes a separately attributed CC BY 2.0 input photograph; all other public showcase images are original generated samples. Check the downstream model, typeface, and asset permissions before publishing a finished work.

## License

MIT © 2026 plbbl
