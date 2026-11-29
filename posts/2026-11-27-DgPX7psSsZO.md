# This OCR model reads a full PDF page in half a second, using just a CPU.

- URL: https://www.instagram.com/reel/DgPX7psSsZO/
- Date: 2026-11-27 01:37:44 (as returned by instagram-cli `created_at`)
- Type: reel
- Media type: video
- Author: @100xengineers (100xEngineers) — not an Isaac Flath post; added manually on 2026-11-29 from a reel Jash sent for this library
- Likes / comments at collection (2026-11-29): 6402 / 67

## Caption

This OCR model reads a full PDF page in half a second, using just a CPU.

OCRia-nano-1 by LlamaIndex turns invoices and reports into clean Markdown or JSON, fully offline. Link in the pinned comment.

[AI OCR, PDF to Markdown, document parsing, offline AI, LlamaIndex]

#AI #OCR #LlamaIndex #AIAgents #LocalAI

## Visual content

A man in a purple hoodie presents OCRia-nano-1, a new small AI model from LlamaIndex for fast document parsing. He explains it can read a full page of a PDF in under a second — specifically 426 ms — on a CPU alone, without needing a GPU. The model has 8.1 million parameters, which he states is about 500 times smaller than the original 4-billion-parameter OCRia-1. A screenshot of a tweet confirms it runs on a single CPU core at 27.8 pages per second with 16 workers. The video demonstrates its function: dropping an invoice, contract, or scan into an app produces clean Markdown or JSON output with correct text, tables, and layout. It also reads multiple languages including Chinese, Japanese, Korean, Arabic, and Hebrew. Benchmark graphics claim it outperforms Tesseract, running 2 to 5 times faster while staying accurate. Key benefits highlighted are local processing for privacy, so documents never leave your system. Limitations noted are that it does not handle handwriting, charts, or complex tables, and it is free for personal use and small companies. The presenter directs viewers to a link in the pinned comment.

## What it points to (verified 2026-11-29)

- Model: llamaindex/OCRia-nano-1 on Hugging Face — https://huggingface.co/llamaindex/OCRia-nano-1 — released 2026-11-23. 8.1M parameters across seven ONNX models (line detector, script router, four recognizers, LayoutNet for tables/layout), distilled from the 4B OCRia-1. Scores 59.2 on ParseBench-2 vs 48.7 for LiteParse with Tesseract; 426 ms per page on one core, 27.8 pages/s on 16 vCPUs. Weights under an Open RAIL-M variant license.
- It runs inside LiteParse, LlamaIndex's open-source local parser (Apache 2.0): `pip install liteparse`, `lit models pull ocria-nano`, `lit parse doc.pdf --format markdown`. Repo: https://github.com/run-llama/liteparse (starred on Jash's GitHub 2026-11-29).
- Vendor-reported limits: not for handwriting, charts-to-tables, or the hardest tables — LlamaIndex points those at OCRia-1 or GPU models. Commenters on the reel were mixed: some reported weak results on their own test documents, so treat the benchmark as a claim to test on your own pages, per this skill's standing rule.
