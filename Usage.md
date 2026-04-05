# How to Use Your Interview Prep Wiki?

Here are the best ways to use this LLM-powered knowledge base to prepare for your SWE II/III (L4/L5) interviews, specifically tailored to the 8-week Google prep roadmap:

### 1. Perform a "Linting" / Health Check
You can ask me to evaluate your wiki to find weak spots in your preparation based on the Big 5 patterns and Google-specific focus areas.
- *"Lint my wiki and tell me which patterns I haven't practiced enough."*
*(Looking at your current files, you need heavily increased focus on Graphs (DFS/BFS), Trees, and Dynamic Programming, as well as Monotonic Stacks which are very common at Google right now.)*

### 2. Generate Spaced Repetition / Flashcards
You can have me extract all the problems and compile them into study materials. Since Google focuses heavily on time constraints, this builds your pattern recognition speed.
- *"Turn my Arrays & Hashing problems into a CSV for Anki flashcards, formatted as Problem Name -> Time/Space Complexity."*
- *"Quiz me: Give me a problem description from my wiki, and I'll tell you the pattern and time complexity."*
- *"Give me a Google-style follow-up constraint for my Two Sum solution."*

### 3. Identify and Document Trade-offs (Crucial for L4/L5)
As an L4/L5 candidate, you must explain *why* you chose a specific approach.
- *"Look at my two-integer-sum and two-integer-sum-ii solutions. Write a new page in wiki/dsa-patterns/ comparing when to use a Hash Map vs. Two Pointers based on memory constraints."*
- *"Review my code for 'cleanliness' and 'readability' according to Google's grading standards."*

### 4. Build a System Design "Cheat Sheet"
When you start dropping raw notes about System Design into `raw/system-design/`, I can synthesize them for both Component Design (L4) and High-Level Scalability (L5).
- *"I just pasted notes from 3 different Grokking chapters. Build a comparison table of SQL vs NoSQL, and link it to the CAP Theorem page."*
- *"Generate an architectural overview for a Rate Limiter focusing on Trade-offs (e.g., Redis vs Local In-Memory)."*

### 5. Generate Behavioral Interview "Grids" (Googlyness)
When you add your raw experience stories to `raw/behavioral/`, I will format them into STAR. Googlyness is a heavy filter for L4/L5.
- *"Create a matrix page indexing my stories against Google's core values (Navigating ambiguity, bias for action, disagree and commit)."*
- *"Which of my stories is best if the interviewer asks: 'Tell me about a time you disagreed with a senior engineer?'"*
- *"Review my STAR story and ensure the 'Action' section clearly highlights my specific technical contributions, not just the team's."*

### 6. Fill in the Gaps Automatically
Right now, the 41 problems we batch-ingested have a placeholder for Complexity Analysis. You could say:
- *"Go through all 5 of my Two Pointer problems, read my code, and fill in the Time and Space complexity for all of them."*
- *"Review my solutions and flag any where I haven't handled edge cases like nulls or empty inputs."*
