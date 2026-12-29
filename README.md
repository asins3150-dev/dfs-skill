**English** | [Русский](README.ru.md)

# Pathfind

**One change, one check, a clean way back.**

A skill for Claude Code and Codex. It treats a task as a search: define the goal, try one change at a time, estimate whether it brings you closer, and go back when it doesn't. Depth-first search is the default, and the agent switches to another strategy when the task calls for it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/cube-search-dark.svg">
  <img alt="Solving a cube as a search: from the start, one turn leads to neighboring states, wrong turns are undone, and the right turns lead to the goal" src="docs/cube-search-light.svg">
</picture>

Each arrow is one turn of the cube, and the numbers show the order of the search. Turns that don't help are undone, and the search continues from the last decision point.

## When it helps

- the cause of a bug is unclear and there are several plausible explanations;
- two reports or datasets disagree;
- you need an option that fits hard constraints;
- you are exploring design or architecture options.

You don't need it for linear tasks where the next step is known.

## Why it exists

When the answer is unknown, it is tempting to try everything at once. The changes get mixed up, and you can no longer tell what helped and what broke things. This skill sets an order: one change, one check, and a clean way back.

## How it works

First, the agent describes the task as a search:

| Term | Meaning | Cube | Bug fix |
|---|---|---|---|
| Start | The state you have now | Scrambled cube | The failing import |
| Goal | The state you need | Solved cube | No rows are lost |
| Change | One step | One turn | One edit or check |
| Neighbors | States one change away | Cubes one turn away | Hypotheses you can test next |
| Heuristic | A cheap test of what looks closer | Stickers in place | Rows still missing |

Then it picks a strategy:

| Situation | Strategy | What the agent does |
|---|---|---|
| Few options, cheap checks | [Depth-first](https://en.wikipedia.org/wiki/Depth-first_search) (default) | Follows one branch up to a limit, then goes back |
| The smallest change matters | [Breadth-first](https://en.wikipedia.org/wiki/Breadth-first_search) | Tries all single changes, then pairs |
| You want options to compare | [Beam search](https://en.wikipedia.org/wiki/Beam_search) | Keeps the best three and develops them |
| Many options, expensive checks | [A*](https://en.wikipedia.org/wiki/A*_search_algorithm) | Develops the candidate with the lowest score: changes made + estimated changes left |

And repeats one cycle:

```mermaid
flowchart TD
    A["Define the start, goal, and heuristic"] --> B["Choose a strategy"]
    B --> C["Pick one candidate"]
    C --> D["Create a restore point"]
    D --> E["Make one change and check it"]
    E --> F{"What did the check show?"}
    F -->|"Goal reached"| G["Check the result against all requirements"]
    F -->|"Closer"| C
    F -->|"Not closer"| H["Roll back trial changes"]
    H --> I{"Any candidates left?"}
    I -->|"Yes"| C
    I -->|"No"| J["Report what was checked and what is unknown"]
```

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

**2026: design as search.** In [Design is a search problem](https://mattstromawn.com/writing/design-is-a-search-problem/), Matt Ström-Awn uses a Rubik's cube to explain search and compares depth-first, breadth-first, beam search, and A* as ways to look for a design solution. He finds A* closest to how he works: explore selectively and return to an earlier idea when the current one leads away from the goal. The choice of strategies and the role of the heuristic in this skill are based on that essay. The cube diagram above was drawn for this repository.

**This skill** applies these ideas to the work of an AI agent:

| In the algorithm | In the skill |
|---|---|
| Graph vertex | Current state of the task |
| Edge | A check or a trial change |
| Stack | List of decision points with their remaining options |
| Visited vertices | Hypotheses already checked |
| Backtracking | Rolling back its own changes and returning to the nearest decision point |

It is not an exact implementation of these algorithms. Classic depth-first search goes deeper for as long as it can, while here every branch has a limit. Scores are rough estimates, so the skill does not promise the best possible answer.

## Installation

### Claude Code

```bash
git clone https://github.com/asins3150-dev/pathfind.git
mkdir -p ~/.claude/skills
cp -R pathfind/skills/pathfind ~/.claude/skills/
```

### Codex

```bash
git clone https://github.com/asins3150-dev/pathfind.git
mkdir -p ~/.agents/skills
cp -R pathfind/skills/pathfind ~/.agents/skills/
```

## Usage

The agent can load the skill on its own when a task fits. To call it yourself:

| Where | Command |
|---|---|
| Claude Code | `/pathfind` |
| Codex | `$pathfind` |

Example:

```
/pathfind The import is losing some rows, find out why
```

## What's inside

- `skills/pathfind/SKILL.md`: instructions for the agent
- `skills/pathfind/assets/icon.svg`: icon
- `ru/pathfind/`: the Russian version of the skill
- `docs/`: the cube diagram for light and dark themes, in both languages

## License

[MIT](LICENSE)
