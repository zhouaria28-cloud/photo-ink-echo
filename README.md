# Photo Ink Echo

A customized Codex Skill for creating restrained photography-and-watercolor editorial compositions.

This version emphasizes deliberately tiny abstract motifs, expansive negative space, pale fragmented watercolor, simplified visual relationships, quiet typography, and a restrained editorial atmosphere.

## What It Does

The skill transforms a photograph into a vertical composition containing:

- the original photograph
- a minimal abstract watercolor panel
- one poetic English title

The source photograph remains the only visual reference. The abstract panel is derived from its real colors, spatial relationships, silhouette, structural rhythm, and visual hierarchy.

## Visual Direction

- fixed 9:16 vertical format
- strict 1:1 upper and lower split
- original photograph preserved in the upper half
- warm ivory lower panel
- deliberately tiny abstract motif and 75–85% visual emptiness in the lower panel
- transparent watercolor treatment
- only 2–4 visual anchors from the source
- light, fragmented, pale washes with incomplete edges
- simplified subject representation with secondary information removed
- no auxiliary construction lines or perspective guides
- no large opaque color masses
- one very small English title
- quiet and restrained editorial character

## Examples

These completed editorial examples show the intended relationship between the preserved photograph, the restrained watercolor memory panel, and the small poetic title.

| | | |
|---|---|---|
| ![Two at the Water](assets/examples/01-two-at-the-water.jpg) | ![Still Blue Anchorage](assets/examples/02-still-blue-anchorage.jpg) | ![Snow Above the Lake](assets/examples/03-snow-above-the-lake.jpg) |
| ![Autumn on the Wall](assets/examples/04-autumn-on-the-wall.jpg) | ![White Tower Blue Sky](assets/examples/05-white-tower-blue-sky.jpg) | ![Harbor Afterglow](assets/examples/06-harbor-afterglow.jpg) |

The examples are visual references only. Do not reuse their subjects, compositions, colors, or titles when processing a different source photograph.

## Installation

Copy or clone this repository into the Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cd ~/.codex/skills
git clone https://github.com/zhouaria28-cloud/photo-ink-echo.git
```

Open a new Codex session and upload a photograph.

Example request:

```text
Use photo-ink-echo to transform this photograph into a restrained photo and watercolor editorial composition.
```

## Repository Structure

```text
photo-ink-echo/
├── README.md
├── SKILL.md
├── LICENSE
├── .gitignore
├── agents/
│   └── openai.yaml
├── references/
│   ├── photo-abstract-editorial-prompt.zh-CN.md
│   └── photo-abstract-editorial-prompt.en.md
└── assets/
    └── examples/
        ├── 01-two-at-the-water.jpg
        ├── 02-still-blue-anchorage.jpg
        ├── 03-snow-above-the-lake.jpg
        ├── 04-autumn-on-the-wall.jpg
        ├── 05-white-tower-blue-sky.jpg
        └── 06-harbor-afterglow.jpg
```

## Core Principles

1. The uploaded photograph is the only visual source.
2. Keep the photographic region faithful to the original.
3. Make every major abstract element traceable to a real feature in the photograph.
4. Keep the abstract motif small and visually restrained.
5. Treat negative space as part of the composition.
6. Exclude auxiliary lines and diagrammatic guides.
7. Keep the watercolor treatment light and transparent.
8. Keep typography minimal.

## Privacy

Before publishing a public repository, inspect every file and example image for personal information, credentials, private computer paths, private file names, hidden metadata, and EXIF GPS data.

Only include example images when the repository owner has the right to publish them.

The published examples use descriptive filenames and have been re-encoded without EXIF, GPS, or embedded color-profile metadata.

## Credits and License

This project was inspired by [`photo-abstract-editorial`](https://github.com/ZzzLc0405/photo-abstract-editorial) by ZzzLc0405 and adds custom rules for composition, watercolor abstraction, motif scale, negative space, typography, color treatment, and visual restraint.

As of the repository preparation date, the upstream repository does not expose a `LICENSE` file through GitHub. This repository therefore does not redistribute upstream example assets or unchanged source files.

The original material in this repository is released under the [MIT License](LICENSE), copyright 2026 zhouaria28-cloud. The MIT License applies only to content the repository owner has the right to license; it does not grant rights to third-party material.
