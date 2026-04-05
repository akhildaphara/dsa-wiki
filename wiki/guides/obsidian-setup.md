# Obsidian Setup & Dataview Dashboard

To turn this folder of markdown files into a powerful, automated interview dashboard, you need to set up a few plugins. 

## Required Plugins
1. Open Obsidian Settings (Gear icon) -> **Community Plugins**.
2. Turn off "Safe Mode" to allow community plugins.
3. Browse and install:
   - **Dataview** (Essential for dynamic querying)
   - **Excalidraw** (Essential for System Design whiteboarding)
   - **Advanced Tables** (For clean trade-off matrices)
4. **Enable** them in the Community Plugins tab.

---

## Your Interactive Dashboard
Copy and paste the code blocks below into any note (e.g., you can paste them directly into your `index.md` file or create a new `dashboard.md` file). Once Dataview is enabled, these blocks will transform into live, auto-updating tables!

### 1. DSA Problem Tracker
This query automatically finds every problem in your `wiki/problems` folder and builds a table showing its pattern and Big O complexities.

```dataview
TABLE pattern as "Pattern", time_complexity as "Time", space_complexity as "Space"
FROM "wiki/problems"
SORT pattern ASC, file.name ASC
```

### 2. Recent Study Activity
This query shows the last 10 files you (or the LLM) modified, so you can easily pick up where you left off.

```dataview
TABLE file.mtime as "Last Modified"
FROM "wiki"
SORT file.mtime DESC
LIMIT 10
```

### 3. System Design Concepts Index
As we build out your architecture notes, this query will track them and display their primary "Trade-offs".

```dataview
TABLE tags as "Tags", key_tradeoff as "Key Trade-off"
FROM "wiki/system-design-concepts"
SORT file.name ASC
```

### 4. Behavioral Stories Matrix (Googlyness)
This query organizes your STAR stories by the Amazon/Google leadership principles they demonstrate.

```dataview
TABLE leadership_principles as "Signals", impact_metric as "Quantifiable Result"
FROM "wiki/behavioral-stories"
SORT file.name ASC
```

---

## How it works (The YAML Magic)
For Dataview to work, pages need **YAML Frontmatter** (metadata at the very top of the file). I have updated the wiki's internal schema (`CLAUDE.md`) so that from now on, whenever I ingest a new problem, story, or concept, I will automatically add the correct YAML at the top.

*Example of what I will add to the top of new problem pages:*
```yaml
---
type: problem
pattern: Arrays & Hashing
time_complexity: O(N)
space_complexity: O(N)
---
```