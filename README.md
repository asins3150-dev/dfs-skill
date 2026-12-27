# DFS · Depth-first search

A skill for Claude Code and Codex. The agent tests hypotheses one at a time: it follows a branch until it gets an answer, and if the hypothesis fails, it rolls back its trial changes and returns to the nearest decision point.

## When it helps

- the cause of a bug is unclear and there are several plausible explanations;
- two reports or datasets disagree;
- you need an option that fits hard constraints.

You don't need it for linear tasks or for comparing options.

## Why it exists

When the cause is unknown, it is tempting to try everything at once. The changes get mixed up, and you can no longer tell what helped and what broke things. This skill sets an order. The agent holds one hypothesis, checks it, and if it fails, removes its trial changes and takes the next one. A check limit keeps it from getting stuck on a wrong idea.

## How it works

```mermaid
flowchart TD
    A["Define the goal and how to check it"] --> B["Pick one hypothesis, set a limit"]
    B --> C["Create a restore point"]
    C --> D["Take a step and check it"]
    D --> E{"What did the check show?"}
    E -->|"Goal reached"| F["Check the result against all requirements"]
    E -->|"Progress"| D
    E -->|"Disproved or limit used up"| G["Roll back trial changes"]
    G --> H{"Any options left?"}
    H -->|"Yes, at the nearest decision point or above"| B
    H -->|"No"| I["Report what was checked and what is unknown"]
```

If only the limit is used up, the branch does not count as disproved. The agent sets it aside and returns to it once, after the unchecked options run out.

### Example: an import loses rows

The numbers show the order of the search. A dotted line is a return to the decision point.

```mermaid
flowchart TD
    R["Import loses rows"]
    R --> A["1. File encoding<br/>Reads correctly, ruled out"]
    A -.-> R
    R --> B["2. Field conversion<br/>Fields are correct, ruled out"]
    B -.-> R
    R --> C["3. Duplicate filter<br/>Without it the row is there"]
    C --> D["4. Key skips some fields<br/>Cause found"]
    D --> E["5. Fix the key and<br/>check the whole import"]
```

## Where the method comes from

**19th century: mazes.** The French author Charles Pierre Trémaux described a way to get through a maze: mark the passages you have walked and turn back when a path leads nowhere. Wikipedia describes it as a version of depth-first search [[1]](https://en.wikipedia.org/wiki/Depth-first_search) [[2]](https://en.wikipedia.org/wiki/Maze-solving_algorithm).

**1950s: backtracking.** The American mathematician D. H. Lehmer coined the term *backtrack*. A solution is built piece by piece, and a candidate is dropped as soon as it clearly cannot work. The classic example is placing eight queens on a chessboard [[3]](https://en.wikipedia.org/wiki/Backtracking).

**1972: graph algorithms.** Robert Tarjan published *Depth-first search and linear graph algorithms*, one of his most cited papers [[4]](https://en.wikipedia.org/wiki/Robert_Tarjan).

**This skill** applies the same idea to the work of an AI agent:

| In the algorithm | In the skill |
|---|---|
| Graph vertex | Current state of the task |
| Edge | A check or a trial change |
| Stack | List of decision points with their remaining options |
| Visited vertices | Hypotheses already checked |
| Backtracking | Rolling back its own changes and returning to the nearest decision point |

It is not an exact implementation of the algorithm. Classic DFS goes deeper for as long as it can, while here every branch has a limit. The order of hypotheses is not arbitrary either: other things being equal, the cheapest reversible check goes first.

## Installation

### Claude Code

```bash
git clone https://github.com/asins3150-dev/dfs-skill.git
mkdir -p ~/.claude/skills
cp -R dfs-skill/skills/dfs ~/.claude/skills/
```

### Codex

```bash
git clone https://github.com/asins3150-dev/dfs-skill.git
mkdir -p ~/.agents/skills
cp -R dfs-skill/skills/dfs ~/.agents/skills/
```

## Usage

The agent can load the skill on its own when a task fits. To call it yourself:

| Where | Command |
|---|---|
| Claude Code | `/dfs` |
| Codex | `$dfs` |

Example:

```
/dfs The import is losing some rows, find out why
```

## What's inside

- `skills/dfs/SKILL.md`: instructions for the agent
- `skills/dfs/assets/icon.svg`: icon

## License

[MIT](LICENSE)
