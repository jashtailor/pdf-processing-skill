# Five public cybersecurity projects: Maigret, Shodan, Holehe, HexStrike AI, Shannon

- URL: https://www.instagram.com/reel/Dhib1ORqMUM/
- Date: 2026-12-29 07:49:39 (as returned by instagram-cli `created_at`)
- Type: reel
- Media type: video
- Author: @remy.engineering — not an Isaac Flath post; added manually on 2026-12-30 from a reel Jash sent for this library

## Caption

"some of the most powerful cybersecurity tools on the internet are completely public. from open-source intelligence (osint) and internet-connected device discovery to ai-powered security testing and vulnerability research, github is full of projects most people have never heard of. the crazy part is that many of them are freely accessible, publicly documented, and developed by independent security researchers." Hashtags: #cybersecurity #hackers #github #opensource #hacking

## Visual content

A speaker with a pixelated face in a dim wooden room warns about "dangerous cybersecurity projects on the internet" that threaten digital privacy and are all publicly accessible, then screen-recordings walk through five GitHub profiles/projects: Soxoj and Maigret (dossier-by-username across 6K websites); John Matherly and Shodan ("Google for internet-connected devices"); Megadose and Holehe (which accounts are linked to an email address, via forgotten-password flows); 0x4m4 (Muhammad Osama) and HexStrike AI MCP Agents (an MCP server letting AI agents run 150+ security tools); and KeygraphHQ's Shannon (an AI pentester for web apps and APIs). Closing line: the projects, documentation, and mostly the source are all public — "absolutely shameless."

## What it points to (verified 2026-12-30)

- **Maigret** — soxoj/maigret — https://github.com/soxoj/maigret — real repo, not a fork (created 2020-06-27, Python, 42,401 stars at collection, no license file detected by GitHub). Collects a dossier on a person by username from ~6,000 websites. Starred on Jash's GitHub (jashtailor) 2026-12-30, verified.
- **Shodan** — https://www.shodan.io — a hosted search engine for internet-connected devices by John Matherly; not an open-source repo, so nothing to star. The reel's "Google for devices" framing is accurate.
- **Holehe** — megadose/holehe — https://github.com/megadose/holehe — real repo, not a fork (created 2020-06-25, Python, 16,226 stars at collection). Checks whether an email is registered on sites like Twitter/Instagram via their forgotten-password functions. Starred 2026-12-30, verified.
- **HexStrike AI** — 0x4m4/hexstrike-ai — https://github.com/0x4m4/hexstrike-ai — real repo, not a fork (created 2025-07-10, Python, 17,353 stars at collection). An MCP server that lets AI agents (Claude, GPT, Copilot) autonomously run 150+ cybersecurity tools for pentesting and bug-bounty automation. Starred 2026-12-30, verified.
- **Shannon** — KeygraphHQ/shannon — https://github.com/KeygraphHQ/shannon — real repo, not a fork (created 2025-09-27, TypeScript, 55,513 stars at collection). An AI pentester that reads your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before production. Starred 2026-12-30, verified.
- Relevance to this library: none of these parse PDFs. They belong here as the security counterpart to the agent tooling this library tracks — HexStrike and Shannon are agent harnesses pointed at offensive security (MCP tool orchestration, source-code-aware exploit generation), and Maigret/Holehe/Shodan are the OSINT layer that shows how much identity and infrastructure data is publicly queryable. For Jash's document-agent work the practical takeaway is defensive: anything an extraction agent can reach, tools like these can also reach, which is an argument for the sandbox/approval patterns filed elsewhere in this library.
