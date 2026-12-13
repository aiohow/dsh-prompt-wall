# Upstream Sources & Attribution

This project distributes prompt templates from ten public GitHub repositories
(1077 upstream entries), plus 6 in-house entries derived from an eleventh
repository (库11, see below). A tenth repository was collected but is not redistributed
because its claimed license file is missing; see the 库2 row below.
All upstream license texts are archived under [`licenses/upstream/`](licenses/upstream/).

| # | Repo | License | Contributed | License file |
|---|------|---------|-------------|--------------|
| 库1 | [gpt-image2/awesome-gptimage2-prompts](https://github.com/gpt-image2/awesome-gptimage2-prompts) | no LICENSE file; README states it adapts material from YouMind (CC BY 4.0) | 34 entries | [upstream notice](licenses/upstream/lib1-gpt-image2-ATTRIBUTION.md), [YouMind CC BY](licenses/upstream/lib1-source-youmind-CC-BY-4.0.txt) |
| 库2 | [0aicoder0/Ultimate-ChatGPT-Image-and-Nano-Banana-Pro-Collection](https://github.com/0aicoder0/Ultimate-ChatGPT-Image-and-Nano-Banana-Pro-Collection) | README badge claims MIT but LICENSE file is missing (404) | 0 entries (removed 2026-11-21) | [upstream notice](licenses/upstream/lib2-0aicoder0-MISSING-LICENSE.md) |
| 库3 | [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | MIT | 40 entries | [MIT](licenses/upstream/lib3-wuyoscar-MIT.txt) |
| 库4 | [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | CC BY 4.0 | 52 entries | [CC BY 4.0](licenses/upstream/lib4-youmind-nbp-CC-BY-4.0.txt) |
| 库5 | [jamez-bondos/awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images) | CC BY 4.0 (some subdirs overridden, see NOTICE) | 46 entries | [CC BY 4.0](licenses/upstream/lib5-jamez-bondos-CC-BY-4.0.txt), [NOTICE-openai](licenses/upstream/lib5-subdir-NOTICE-openai.md) |
| 库6 | [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | MIT | 297 entries | [MIT](licenses/upstream/lib6-freestylefly-MIT.txt) |
| 库7 | [PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images) | Apache-2.0 | 54 entries | [Apache-2.0](licenses/upstream/lib7-picotrex-Apache-2.0.txt) |
| 库8 | [ZeroLu/awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro) | MIT | 36 entries | [MIT](licenses/upstream/lib8-zerolu-nanobanana-pro-MIT.txt) |
| 库9 | [ZeroLu/awesome-gpt-image](https://github.com/ZeroLu/awesome-gpt-image) | MIT | 11 entries | [MIT](licenses/upstream/lib9-zerolu-gpt-image-MIT.txt) |
| 库10 | [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | CC0 1.0 | 507 entries | [CC0](licenses/upstream/lib10-evolink-CC0.txt) |
| 库11 | [pixb/moss-image-diagram-skill](https://github.com/pixb/moss-image-diagram-skill) | MIT (declared in README; no standalone LICENSE file at the cloned commit) | 6 entries (in-house derivatives, `lib` marked 自制) | [upstream notice](licenses/upstream/lib11-pixb-ATTRIBUTION.md) |

## Attribution notices

- **CC BY 4.0 material** (库4, 库5, and the YouMind-derived portion of 库1):
  Copyright (c) YouMind OpenLab; Copyright (c) Jamez Bondos.
  Adapted from the repositories listed above under CC BY 4.0; changes were made
  (translation of titles, re-categorization, prompt normalization, thumbnail resizing).
- **MIT material** (库3, 库6, 库8, 库9): the copyright notices and permission
  notices above are retained as required.
- **Apache-2.0 material** (库7): the license text is retained; modified files are
  noted here rather than per-file headers.
- **MIT material, in-house derivatives** (库11): 6 entries written by us as
  adaptations of upstream prompt scaffolds; the per-entry derivation map and
  the retained MIT notice are in
  [lib11-pixb-ATTRIBUTION.md](licenses/upstream/lib11-pixb-ATTRIBUTION.md).
- **CC0 material** (库10): dedicated to public domain, no conditions.

## Sample images

All preview images (`img/`) are AI-generated outputs (GPT-Image / Nano Banana /
similar models) produced while adapting the upstream prompts. Trademarks, brand
names and public-figure likenesses that appear in some samples belong to their
respective owners; samples are for template illustration only.

## Disclaimer

THE MATERIALS ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED. CHECK EACH UPSTREAM LICENSE IN licenses/upstream/ BEFORE REDISTRIBUTION.
