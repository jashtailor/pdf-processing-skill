# icm-architect: folder structure as agent architecture, no orchestration code

- URL: https://www.instagram.com/p/Dguli-qOKeO/
- Date: 2026-12-09 04:32:30 (as returned by instagram-cli `created_at`)
- Type: post
- Media type: image
- Author: @githubprojects (Github Projects) — not an Isaac Flath post; added manually on 2026-12-13 from a post Jash sent for this library
- Likes / comments at collection (2026-12-13): 1444 / 22

## Caption

Summary: For developers and agent users: organize multi-step work without writing orchestration code. icm-architect is an agent skill that turns a described workflow into numbered folders and markdown files you can open and inspect. The post links out via osp.fyi/icm-architect.

## Visual content

A screenshot of the icm-architect GitHub repository README in dark mode. Below the title sits a square logo (a black snake coiled around a vertical torch with an orange flame) on a beige background. The README describes the project as an agent skill that designs any process, idea, or problem into an ICM (Interpretable Context Methodology) workspace — a folder structure used as agent architecture — or restructures existing folders/repos into one. It notes compatibility with the open Agent Skills format and lists tools that read SKILL.md, such as Codex, Gemini CLI, Hermes Agent, Claude Code, Cursor, and GitHub Copilot. A second paragraph explains that ICM replaces orchestration code with structure: numbered folders for sequencing, hierarchy for context scoping, and markdown files for state. At the bottom are links to the paper "Interpretable Context Methodology: Folder Structure as Agent Architecture" by Van Clief & McDermott, and to a community called "Clief Notes".

## What it points to (verified 2026-12-13)

- Tool: icm-architect — https://github.com/RinDig/icm-architect — the real repo, not a fork (verified via GitHub: owner RinDig, created 2026-07-18, MIT license, Python, 11,881 stars at collection). It is an agent skill in the open Agent Skills format (a SKILL.md any compatible agent can read). Two modes: Build, which turns a described process into an ICM workspace through a short interview, and Restructure, which inventories an existing folder/repo/vault and reorganizes it. The method rests on three primitives — Sequence (numbered folders, each step's output is the next step's input), Shelf (a folder of same-shaped files copied from one template), and Catalog (a small file like AGENTS.md that points down and stores no content) — and ten defaults, including one folder one job, a small stable entry file, numbering encodes order, a CONTEXT.md contract per working folder (inputs, process, outputs, check), and every step ending at a human/script check. Optional Python scripts handle link checks and graph generation. Starred on Jash's GitHub (jashtailor) on 2026-12-13 and verified after starring.
- Method paper: "Interpretable Context Methodology: Folder Structure as Agent Architecture" by Jake Van Clief and David McDermott (arXiv:2603.16021, as cited in the repo) — the paper argues the case for structure over orchestration frameworks; it is an argument, not a benchmark against frameworks.
- Relevance to this library: not a PDF tool, but directly relevant to how Jash's own agent workspaces are organized — the same folder-and-markdown pattern (numbered stages, per-folder contracts, inspectable intermediate files) that his Brain, outreach and document-processing work already uses. A candidate structure for multi-step document pipelines where each stage's output must stay human-checkable.
