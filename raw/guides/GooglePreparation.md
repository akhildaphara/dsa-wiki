### 1. The Interview Process
Google’s process typically takes **6–10 weeks** from the first recruiter call to an offer.

| Stage | SDE 2 (L4) | SDE 3 (L5) |
| :--- | :--- | :--- |
| **Phone Screen** | 1 Coding Round (45m) | 1–2 Coding Rounds (45m) |
| **Onsite: Coding** | 3 Rounds (DSA focus) | 2–3 Rounds (Harder DSA) |
| **Onsite: Design** | 0–1 Round (Design & Architecture) | 1–2 Rounds (Full System Design) |
| **Onsite: Behavioral** | 1 Round (Googlyness & Leadership) | 1 Round (Heavy Leadership focus) |
| **Final Review** | Hiring Committee (HC) | Hiring Committee (HC) |

---

### 2. What You Need to Prepare

#### **A. Coding (DSA)**
In 2026, Google has shifted away from "puzzle" questions toward **practical, evolving problems**. They often start with a simple premise and add constraints every 15 minutes.
* **Must-Know Patterns:** Monotonic Stacks (very common in 2026), Sliding Window, Graph Traversals (DFS/BFS), and DP (specifically for optimization).
* **The "Google Standard":** They don't just want the correct output; they grade heavily on **code readability**, **variable naming**, and **dry-running edge cases** (nulls, empty inputs, large integers) before you even finish.

#### **B. System Design**
* **For SDE 2 (L4):** Focus on "Design and Architecture." You’ll be asked to design a specific component (e.g., "Design a rate limiter" or "Design a leaderboard").
* **For SDE 3 (L5):** Focus on "High-Level Scalability." You must handle millions of users, data consistency, and **trade-off analysis**. You need to justify *why* you chose NoSQL over SQL or Kafka over Pub/Sub.

#### **C. Googlyness & Leadership (G&L)**
This is not a "throwaway" round. In 2026, failing G&L is a common reason for "No Hire" decisions.
* **Key Values:** Comfort with ambiguity, bias for action, and "disagree and commit."
* **Strategy:** Prepare 5-7 core stories using the **STAR method** (Situation, Task, Action, Result). Ensure your "Action" section highlights **your** specific contribution, not just the team's.

---

### 3. Preparation Timeline (Your 8-Week Plan)

Since you are 4 days in, you are at the "Fundamentals Refresh" stage.

#### **Weeks 1–3: The DSA Sprint**
* **Goal:** Master 75-100 high-frequency LeetCode (Medium/Hard) tagged for Google.
* **Action:** Spend 70% of your time on Graphs, Trees, and Heaps. Practice writing code in a plain text editor (like Google Docs) to simulate the interview environment.

#### **Weeks 4–5: Design & Architecture**
* **Goal:** Understand the "building blocks."
* **Action:** Study Load Balancers, Caching (Redis), Databases (Sharding/Replication), and Messaging Queues. For SDE 3, read the *Google File System* and *Spanner* whitepapers—they love candidates who know their internal tech.

#### **Week 6: Googlyness & Mock Interviews**
* **Goal:** Polish your "Persona."
* **Action:** Finalize your STAR stories. Record yourself speaking—ensure you sound collaborative, not just technical. Start doing peer-to-peer mock interviews (using platforms like Pramp or interviewing.io).

#### **Weeks 7–8: The "Refine" Phase**
* **Goal:** Speed and Edge Cases.
* **Action:** Re-solve the problems you struggled with in Week 1. Focus on optimizing your time—you should be able to reach a "clean" solution in under 35 minutes to leave room for the interviewer’s follow-up questions.