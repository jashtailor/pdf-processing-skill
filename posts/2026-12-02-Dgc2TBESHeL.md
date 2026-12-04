# Amazon just released a free trillion-parameter AI model. I tried to run it on my laptop.

- URL: https://www.instagram.com/reel/Dgc2TBESHeL/
- Date: 2026-12-02 07:13:59 (as returned by instagram-cli `created_at`)
- Type: reel
- Media type: video
- Author: @waitwhatdidyoudo (Wait what did you do?) — not an Isaac Flath post; added manually on 2026-12-04 from a reel Jash sent for this library
- Likes / comments at collection (2026-12-04): 7308 / 82

## Caption

Summary: Amazon released a free trillion-parameter model, but it is built for company servers, not laptops. The creator recommends llmfit to check your RAM and GPU and find which open models will actually run on your machine, then run one locally with Ollama, free and offline. Private material (contracts, salaries, client data) goes to the local model; harder work still goes to Claude, with names removed. Viewers are invited to comment AITOOLS for the setup and model fits for 8, 16 and 32 GB.

Hashtags: #localai #opensource #claude #ollama #aitools

## Visual content

A low-poly animated skit between a human character and mascots for Claude and a local model. The human announces Amazon's free 1.1-trillion-parameter model "Ergo" and says he is cancelling Claude, then tries to run it on his laptop. The download needs about 600 GB; the laptop has 16 GB RAM and 41 GB free disk, so it fails. Claude explains the model is meant for company servers, and points him to llmfit to check hardware fit — smaller models such as Qwen 3.5 9B and Gemma 4 12B are shown as fitting 16 GB. The recommended setup is to run those with Ollama, offline, keeping private data local, with fine-tuning via Unsloth as an option, and to send harder tasks to Claude with names redacted. The skit ends with a joke that his Claude cancellation already went through, and the local model cannot tell him how to undo it.

## What it points to (verified 2026-12-04)

- Tool: llmfit — https://github.com/AlexsJones/llmfit — the real repo, not a fork (verified via GitHub: owner AlexsJones, created 2026-02-15, MIT license, Rust, about 39,600 stars at collection). It inspects CPU, system RAM, GPU/VRAM and unified memory, and recommends which open models fit, across quantizations, with fit/speed estimates. It ships a TUI and CLI, supports Ollama, llama.cpp, MLX, LM Studio and Docker Model Runner, and installs via Homebrew, WinGet, Scoop, uv/pip and other routes listed in its README. Starred on Jash's GitHub (jashtailor) on 2026-12-04 and verified after starring.
- Context model: Amazon Ergo — released 2026-12-01, a 1.1-trillion-parameter mixture-of-experts model (55B active per token, 1M-token context) from Amazon Frontier Model Research, weights free on Hugging Face under the Amazon Ergo Open-Weights License, also on Bedrock at $1 / $3 per million input/output tokens. The smallest weights package is about 626 GB, which is why it does not fit a normal laptop — the premise of the reel.
- Relevance to this library: not a PDF parser itself, but a practical way to size a local model for private, offline document work (contracts, client files) before choosing a parser/model pairing — the local-first pattern this skill already favours for sensitive documents.
