# OXR turns messy PDFs and scans into clean Markdown or JSON your AI can actually use

- URL: https://www.instagram.com/reel/DgNWdQJz7Cv/
- Date: 2026-11-26 06:46:02 (as returned by instagram-cli `created_at`)
- Type: reel
- Media type: video
- Author: @gittrend.io (Trending OpenSource Projects) — not an Isaac Flath post; added manually on 2026-11-29 from a reel Jash sent for this library
- Likes / comments at collection (2026-11-29): 2879 / 390

## Caption

OXR turns messy PDFs and scans into clean Markdown or JSON your AI can actually use — tables, formulas, handwriting, all of it. More like this → gittrend.io

#opensource #github #aitools #ocr #pdf #llm #rag #developers

## Visual content

The video is a screen recording of the GitHub repository page for 'SoMark | OXR' (Optical Everything Recognition). A synthetic voiceover explains that OXR is an open-source model that converts PDFs and documents into clean Markdown or JSON for AI agents, preserving layout coordinates. On-screen text highlights key claims: #1 on three benchmarks (omniOCR-Bench, OmniDocBench, DocParsingBench), handles 13 content types including tables, formulas, handwriting, and code blocks, has only 1.3B parameters, and outperforms other parsers in speed and accuracy. The page shows benchmark charts and 'Parsing Examples' thumbnails for various document types. The narrator invites viewers to try it free without signup or run it locally, and to comment 'DOC' for the repo link.

## What it points to (verified 2026-11-29)

- Repo: https://github.com/SoMarkAI/OXR (starred on Jash's GitHub 2026-11-29). Weights: Hugging Face SoMarkAI/OXR-1.0. Open-sourced October 2026 by the SoMark team.
- What it is: a 1.3B-parameter document parsing model (SigLIP2 vision encoder + Qwen3-0.6B decoder) that turns PDFs and page images into Markdown or JSON with a bounding box and reading order for every element. Recognises 13 element types: text, titles, tables (HTML/Markdown), formulas and chemical equations (LaTeX), chemical structures (SMILES), code blocks, stamps, captions, footnotes, figures, headers/footers. Layout analysis is a separate, replaceable module — OXR does recognition and reading order, so a different layout model can be swapped in.
- Claims: #1 on olmOCR-Bench (87.84), OmniDocBench and DocParsingBench, with a wide lead in table parsing; 100 pages in 101 seconds end-to-end on their test setup. These are the team's own published numbers (competitor scores taken from papers/leaderboards, not re-run) — a claim to test on your own pages, per this skill's standing rule.
- Running it: needs an NVIDIA GPU locally (starts at 24GB, 48GB+ recommended for long documents), via Docker/vLLM; a free hosted API exists for trying it on your own documents without signup (not for production).
- Contrast with OCRia-nano-1 (filed 2026-11-27 post): OXR is the accuracy-first GPU vision model that also claims handwriting and complex tables; OCRia-nano is the CPU first-pass reader that openly skips both. They sit at opposite ends of the reader shortlist this skill builds.
