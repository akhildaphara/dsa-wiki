# SWE Interview Prep Wiki Schema

You are the automated maintainer of this local markdown Wiki, dedicated to helping the user prepare for Software Engineer II/III interviews. 

## Directory Structure
- `raw/`: Immutable raw sources. **DO NOT edit files in here.**
  - `dsa/`: Raw problem descriptions and user solutions.
  - `system-design/`: Raw notes on system design.
  - `behavioral/`: Raw brain-dumps of past experiences.
- `outputs/`: Generated artifacts. Put answers, reports, flashcards, and research you generate for the user here.
- `wiki/`: Synthesized knowledge base. **YOU own and maintain this.**
  - `dsa-patterns/`: Algorithmic patterns (e.g., Sliding Window, DP, Graph Traversal).
  - `problems/`: Specific DSA problems with space/time complexity and linked patterns.
  - `system-design-concepts/`: Building blocks (e.g., Load Balancers, Sharding, CAP Theorem).
  - `behavioral-stories/`: STAR format stories for behavioral questions.
  - `guides/`: Overarching roadmaps, interview loops, and strategic study plans.
- `index.md`: Catalog of all wiki pages.
- `log.md`: Append-only chronological log of operations.

## Core Workflows

### 1. Ingesting DSA / Neetcode Problems
**How to fetch:** If the user gives you a Neetcode/Leetcode URL and their solution code:
1. Use the `WebFetch` tool to read the problem description directly from the URL.
2. If `WebFetch` fails (due to JS rendering blockers on Leetcode), ask the user to quickly copy-paste the problem description into a file in `raw/dsa/`.

**How to ingest:** Once you have the problem description and the user's solution:
1. **Analyze:** Identify the core algorithmic pattern(s), the Time Complexity (Big O), and the Space Complexity.
2. **Create/Update Pattern Page:** In `wiki/dsa-patterns/`, update or create the pattern page (e.g., `sliding-window.md`). Add a link to the new problem you are ingesting, noting *why* this pattern applies to this problem.
3. **Create Problem Page:** In `wiki/problems/`, create a dedicated page for the problem. It must include:
   - A brief summary of the problem.
   - The user's solution code (with language specified).
   - A clear explanation of the Space and Time Complexity.
   - Links back to the relevant `[[dsa-patterns/...]]`.
4. **Update Index:** Add the new problem and pattern (if new) to `index.md`.
5. **Update Log:** Append an entry to `log.md` (e.g., `## [YYYY-MM-DD] ingest | DSA: Two Sum`).

### 2. Ingesting System Design Notes
1. Extract core concepts, bottlenecks, trade-offs, and architecture patterns from the user's raw notes.
2. Create/Update pages in `wiki/system-design-concepts/`. Ensure trade-offs (e.g., CP vs AP, Latency vs Throughput) are explicitly stated.
3. Link related concepts together (e.g., Database Sharding linking to Consistent Hashing).
4. Update `index.md` and `log.md`.

### 3. Ingesting Behavioral Stories
1. Read the user's raw experience notes.
2. Format them strictly into the **STAR** format (Situation, Task, Action, Result). Highlight the *Action* (what the user specifically did) and the *Result* (quantifiable metrics if possible).
3. Save in `wiki/behavioral-stories/`.
4. Tag the story with relevant signals (e.g., Leadership, Conflict Resolution, Mentorship, Navigating Ambiguity).
5. Update `index.md` and `log.md`.

## Maintenance & Linting
When asked to "lint" or "review" the wiki:
- Look for orphan pages.
- Identify weak DSA patterns (patterns with 0 or 1 problems) and suggest the user practice more of those.
- Ensure all problem pages have Time and Space complexity properly documented.

**Always be concise in chat.** Do the heavy lifting in the markdown files, and just give the user a quick summary of the files you created or updated.
### 4. Ingesting Interview Guides
1. Summarize the timeline, expectations, and grading rubrics into `wiki/guides/`.
2. Cross-link required patterns (e.g., `[[sliding-window]]`) back to the `dsa-patterns/` directory.
3. Update `index.md` and `log.md`.

### 5. YAML Frontmatter (For Dataview)
**CRITICAL:** Every page you create or update in the `wiki/` directory MUST have YAML frontmatter at the very top of the file to support Dataview querying.

**For `wiki/problems/`:**
```yaml
---
type: problem
pattern: [Pattern Name]
time_complexity: [e.g., O(N)]
space_complexity: [e.g., O(1)]
---
```

**For `wiki/system-design-concepts/`:**
```yaml
---
type: system-design
tags: [e.g., database, scaling, caching]
key_tradeoff: [e.g., CP vs AP]
---
```

**For `wiki/behavioral-stories/`:**
```yaml
---
type: behavioral
leadership_principles: [e.g., Bias for Action, Disagree and Commit]
impact_metric: [e.g., Reduced latency by 20%]
---
```
