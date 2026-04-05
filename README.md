# SWE Interview Prep Wiki

Welcome to your LLM-powered knowledge base, dedicated to Software Engineer II/III (L4/L5) interview preparation, with a specific focus on Big Tech loops like Google.

This repository is designed to be co-maintained by you and an LLM agent (like Claude). You provide the raw knowledge, and the LLM synthesizes, cross-references, and maintains the wiki.

## Directory Structure

- **`raw/`**: Your immutable source files. Drop your raw notes, problem descriptions, synced repos, and unformatted brain dumps here. Do not edit files here manually after the LLM starts reading them.
- **`wiki/`**: The synthesized knowledge base. **The LLM owns and maintains this layer.**
  - `dsa-patterns/`: Algorithmic patterns (e.g., Sliding Window, DP, Graph Traversal).
  - `problems/`: Specific DSA problems with space/time complexity and linked patterns.
  - `system-design-concepts/`: Building blocks (e.g., Load Balancers, Sharding, CAP Theorem).
  - `behavioral-stories/`: STAR format stories for behavioral questions.
  - `guides/`: Overarching roadmaps, interview loops, and strategic study plans.
- **`outputs/`**: Generated artifacts. This is where the LLM saves answers, analysis reports, Anki flashcard CSVs, and research you request.
- **`index.md`**: The master catalog of all active wiki pages.
- **`FAQ.md`**: A guide on how to interact with the LLM to get the most out of this wiki.
- **`CLAUDE.md`**: The System Schema. This tells the LLM exactly how to maintain the wiki and what workflows to follow.
- **`log.md`**: An append-only chronological log of operations and ingestions.

## Getting Started

1. Drop raw notes into the appropriate folder inside `raw/`.
2. Ask your LLM (Claude) to ingest them.
3. Review `FAQ.md` for ideas on how to test yourself, lint your progress, or generate reports into the `outputs/` folder!
