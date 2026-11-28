# Ulises Millán

AI engineer in Mexico. I take LLM products from prototype to production: agents, RAG, document pipelines, and the API, UI and infrastructure around them.

[umi008.dev](https://umi008.dev) · [LinkedIn](https://www.linkedin.com/in/umillan) · [Email](mailto:ulises.millanguerrero@gmail.com)

## Work

ML Engineer at Beecker since June 2025. The code belongs to the company and its clients, so below is what I built instead of links to it.

**Operations agent in Slack.** My main project: an on-call operations engineer that lives in Slack, built on [Hermes Agent](https://github.com/NousResearch/hermes-agent). I designed, built and run it end to end.

- Investigates incidents across logs, metrics, cloud resources, CI/CD, tickets, repos and the Slack archive, and answers with the root cause, the evidence and the exact fix. A person applies it.
- Watches the fleet of production bots and agents with a deterministic monitor; the model only writes the readable diagnosis. One live message per agent per day, grouped errors, and alerts for missed SLAs, failure bursts and unexpected silence. Alert latency went from about 5.5 minutes to 15–30 seconds.
- Runs code, browses and builds reports in an isolated sandbox with no credentials, schedules its own cron jobs from chat, and rewrites its own skills when someone corrects it.
- Read-only by design, no inbound ports, secrets only in the vault, all infrastructure in Terraform, and 137 architecture decisions recorded with their reasons.
- Shared memory on PostgreSQL. I measured that 99% of recall time was the reranker and took recall from about 15 seconds to 3–4.

Also at Beecker:

- A process analysis platform where an AI assistant gathers requirements, reads process documents, transcribes calls and writes the deliverables. Main author. Django REST, React, PostgreSQL
- A meeting bot that joins Meet, Zoom and Teams calls and writes the process design document from them. Nearly sole author, including a full rewrite
- The v2 rewrite of a WhatsApp recruiting bot: hexagonal architecture with layer rules checked by AST, and YAML flows where the flow decides and the model only interprets
- A desktop RPA robot for two ERPs, and a headless Playwright server that validates official documents
- The team's engineering standard: one rule ladder and seed templates that pass their own gates from day one

## Research

**Speculative decoding on a 16 GB consumer GPU** (2026). The first systematic test of modern drafters on a single RTX 4060 Ti with llama.cpp: 26 configurations over 1,474 prompts. [Paper](https://huggingface.co/spaces/reyden009/speculative-decoding-paper) · [code and data](https://huggingface.co/reyden009/speculative-decoding-lab)

```text
target       drafter       speedup over no drafter           tok/s
Gemma 4 12B  MTP head      ███████████████████████▉  2.39x   82.7
Gemma 4 12B  DFlash        ██████████████████████▋   2.26x   78.4
Qwen3-8B     DSpark        ████████████████▍         1.64x   87.6
Qwen3-8B     1.7B drafter  ██████████████▏           1.41x   75.5
Qwen3-8B     EAGLE-3       █████████████▉            1.39x   74.4
Qwen3-8B     DFlash        ██████▎                   0.63x   33.4
                           └─────────┼─────────┼────
                           0         1x        2x
```

All rows are Q4. A drafter pays off only when its drafts are cheap next to the target: DFlash on Qwen gets 0.9% of its tokens accepted and ends up slower than no drafter at all.

- **M.Sc. at CENIDET** (2025): a classifier that tells real faces from GAN-generated ones, over 98% accuracy across seven tests. Published at COMIA 2025, Springer ([DOI](https://doi.org/10.1007/978-3-031-97910-1_4))
- **Visiting researcher at Universidade da Coruña** (2025): glaucoma detection from retinal images, from 84% to 90% accuracy

## Projects

- [vibe-coding-antidote](https://github.com/umi008/vibe-coding-antidote): a 5-session course on coding with AI agents with a method instead of blindly. Harness, context, MCP, skills, QA and code review. English and Spanish
- [dev-agent-setup](https://github.com/umi008/dev-agent-setup): the setup I work with. One engineering standard, one MCP list and one pinned skill set for any coding agent
- [hermes-agent-go](https://github.com/umi008/hermes-agent-go): a scoped port of Hermes Agent to a single Go binary
- [clocky-fill](https://github.com/umi008/clocky-fill): syncs Google Calendar, Microsoft 365 or any ICS calendar into Clockify
- [debleed](https://github.com/umi008/debleed): cleans scanned pages of bleed-through, ghosting and uneven light

## Open source

Pull requests to other people's projects, mostly tools I use: oh-my-opencode-slim, GPyTorch, HoloViz Lumen, Kilo Code and others. As of November 2026 that was 94 opened and 26 merged; [the live list](https://github.com/search?q=author%3Aumi008+type%3Apr+-user%3Aumi008&type=pullrequests) has the current count.

## Stack

Python, TypeScript, PyTorch, FastAPI, Django, LangGraph, Next.js, React, PostgreSQL, Docker, Terraform, Azure
