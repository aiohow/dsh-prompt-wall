# 库11 — pixb/moss-image-diagram-skill (attribution notice)

- Upstream: https://github.com/pixb/moss-image-diagram-skill (v0.4.3, cloned 2026-12-13)
  and the author's lcz.me posts (3820/3656/3730) for the cover skeleton noted below.
- License: MIT, declared in the upstream README "License" section and license badge.
  The repository carries no standalone LICENSE file at the cloned commit; the
  written grant in the README is the license notice retained here.
- Contributed: 6 entries (lib marked 自制), as adapted derivatives of upstream
  prompt scaffolds:
  - 封面T1 ← assets/prompts/illustrated_data_card.txt
  - 封面T2 ← assets/prompts/stylized_thumbnail.txt
  - 封面T3 ← assets/prompts/dark_green_infographic.txt
  - 封面T4 ← assets/prompts/flat_tech_illustration.txt
  - 封面T5 ← the LINUX-cover skeleton from the author's lcz.me post 3820
    (same author as the skill above)
  - 流程T9 ← assets/prompts/flowchart.txt
  The shared negative-prompt tail ("no gibberish text, no misspelled words,
  no random letters") derives from assets/negatives/hybrid.txt.
- Changes made: content slots rewritten (Chinese tech topics), palette values
  replaced with the 7-slot theme scheme, model-specific sections removed,
  prompts re-validated on four local image models.

MIT License

Copyright (c) pixb

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
