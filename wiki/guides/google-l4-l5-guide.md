# Google Interview Prep Guide (L4 / L5)

Google's interview process typically takes **6–10 weeks**. In 2026, they focus heavily on **practical, evolving problems** over "puzzle" questions, grading heavily on readability and edge-case handling.

## The Interview Loop

| Stage | SDE 2 (L4) | SDE 3 (L5) |
| :--- | :--- | :--- |
| **Phone Screen** | 1 Coding Round (45m) | 1–2 Coding Rounds (45m) |
| **Onsite: Coding** | 3 Rounds (DSA focus) | 2–3 Rounds (Harder DSA) |
| **Onsite: Design** | 0–1 Round (Component Design) | 1–2 Rounds (Full System/Scalability) |
| **Onsite: Behavioral** | 1 Round (Googlyness & Leadership) | 1 Round (Heavy Leadership focus) |

## Key Grading Rubrics

### A. Coding (DSA)
- **High-Frequency Patterns:** Monotonic Stacks, [[sliding-window]], Graph Traversals (DFS/BFS), and Dynamic Programming.
- **The "Google Standard":** Clean code readability, excellent variable naming, and mandatory dry-running of edge cases (nulls, empty inputs, large integers) *before* finishing. Problems often start simple and add constraints every 15 minutes. Speed is essential (aim for clean solutions under 35 mins).

### B. System Design
- **L4 (SDE 2):** Focus on Component Design and Architecture (e.g., "Design a rate limiter" or "Design a leaderboard").
- **L5 (SDE 3):** Focus on High-Level Scalability. Must handle millions of users, data consistency, and strict **trade-off analysis** (e.g., why Kafka over Pub/Sub). *Tip:* Read Google whitepapers (GFS, Spanner).

### C. Googlyness & Leadership
Failing Googlyness is a common reason for a "No Hire" in 2026.
- **Core Values:** Comfort with ambiguity, bias for action, and "disagree and commit".
- **Strategy:** Prepare 5-7 STAR stories. The **Action** section must highlight *your* specific contribution, not the team's.

## Google-Specific 8-Week Sprint
- **Weeks 1–3 (DSA Sprint):** Master 75-100 high-frequency Google tags. Spend 70% of time on Graphs, Trees, and Heaps. Practice in plain text editors (Google Docs).
- **Weeks 4–5 (Design & Arch):** Master building blocks: Load Balancers, Caching (Redis), DB Sharding/Replication, Message Queues.
- **Week 6 (Googlyness):** Finalize STAR stories. Do peer mock interviews focusing on collaborative communication.
- **Weeks 7–8 (Refine):** Re-solve struggled problems. Focus on speed and edge case verbalization.

*See also: [[general-sde-roadmap]] for the broader baseline schedule.*