---
name: pathfind
description: "Use when a task is a search among several possible solutions: debugging with competing hypotheses, data that does not reconcile, fitting a choice to hard constraints, exploring design or architecture options, or a first attempt that has failed. Do not use for linear tasks with a known next step or for study questions about search algorithms."
---

# Solve the task as a search

Complete the original task in the requested format. Use search to organize the work, and do not replace the result with a story about algorithms. Respect the methods the user specified, the limits of your authority, and the project's constraints.

## Frame the search

Before the first move, settle five things.

| Element | Question to answer |
|---|---|
| **Start** | What is the state now? If the task is already solved, confirm it and stop. |
| **Goal** | What result is required, and how will each mandatory condition be checked? Keep wishes separate. |
| **Change** | What is one step: an edit, a check, a swapped option? |
| **Neighbors** | Which states are one change away from the current one? |
| **Heuristic** | Which cheap test suggests that a candidate is closer to the goal? |

A heuristic is a guess, so choose it deliberately: a quick one is often wrong, an accurate one costs more. Good defaults are the number of mandatory conditions still unmet or the size of the remaining discrepancy.

If a condition is unknown, look for it in the available materials. Ask a precise question only when no useful step is possible without the answer.

Split off **mandatory parts**. Alternatives need one suitable path, but every mandatory part must be finished, starting with dependencies.

## Choose a strategy

| Situation | Strategy | How to move |
|---|---|---|
| Few options, cheap checks, one solution is enough | **Depth-first (default)** | Follow one branch up to its limit, then return to the nearest decision point |
| Cheap checks, and the smallest possible change matters | **Breadth-first** | Check every single change first, then combinations of two, and so on |
| The user wants options, or quality shows only in comparison | **Beam** | Score all neighbors, keep the best three, develop those, repeat |
| Many options, expensive checks, and a usable heuristic | **A\*** | Always develop the open candidate with the lowest score: changes made + estimated changes left |

- **Depth-first.** Before entering a branch, set a limit, for example three checks. If they narrowed down the cause, extend the limit once. Otherwise set the branch aside: it is not disproved and deserves one more visit when unchecked options run out.
- **Beam.** A narrow beam is fast but can drop the branch that leads to the best answer. Note what you dropped and why. If all three candidates stall, go back to that list.
- **A\*.** Keep every open candidate in one list, including earlier ones. When the score of the current path rises above an earlier candidate, move to that candidate even if it is not a neighbor. Rough estimates are enough.

Switch strategy when the situation changes. For example, if two branches in a row reach their limits, stop going deeper, define a better heuristic, and continue with A\*.

## Repeat the cycle

1. **Pick one candidate** by the chosen strategy. Other things being equal, prefer the cheap, reversible check. Do not expand every option in advance.
2. **Create a restore point** before a trial change: a copy of the file, a separate branch, or a note of the original value. Commit only where that is permitted.
3. **Make one change and check it** against a specific criterion, such as a test, a primary source, a calculation, or a user scenario. If a real check is not available, state the uncertainty.
4. **Update the picture.** Record the state, the outcome, and the new neighbors. Correct the heuristic if the check contradicted it. Reject a path only if it breaks a mandatory condition beyond repair, its premise is disproved, or its valid continuations are exhausted.
5. **Continue or go back.** If you go back, undo only your own trial changes and preserve the user's work and the confirmed facts. Do not visit the same state twice unless conditions or data have changed.

For irreversible actions, test the plan on a copy or a model first, and distinguish a simulation from a real result.

If there are more than two decision points or the task is long, keep a short list in the task plan or a working note: open candidates with scores, what was rejected and why, what was set aside. Consult it before every return.

## Check the result as a whole

- Check the first complete solution against all the requirements together. If they conflict, resume from the nearest choice that can resolve the conflict.
- Compare several options by the same criteria. Claim that a solution is the best only with a proof or an exhaustive search of the defined set.
- For an open-ended task, set an observable stopping criterion, such as a draft that meets all the editor's requirements.
- If the paths or the budget run out, report what was confirmed, what remains unknown, and what data would allow the work to continue. A limited search does not prove that a task is unsolvable.
- Deliver the result with the significant checks and limitations. Leave the internal list of candidates out of the answer unless the user asked for options.

## Examples

- **Debugging, depth-first.** An import loses rows. Hypotheses: file encoding, field conversion, the duplicate filter. Encoding is the cheapest check: the file reads without loss, so restore the read settings and go back. Conversion of a lost row is correct, so go back again. With the duplicate filter off on a copy of the data, the row appears: the filter skips some key fields. Fix the key, then check the original file and the examples that worked before.
- **Configuration, breadth-first.** A build broke after several settings changed. Revert each setting on its own first. Only if no single revert helps, try pairs. The first success is the smallest fix.
- **Design options, beam.** The user asks for a few directions for a pricing page. Sketch several, score each by the same criteria, such as clarity of the plan choice, fit with the design system, and mobile layout. Develop the best three and present them with their trade-offs.
- **Interface redesign, A\*.** A form must become shorter without losing required data. Score each version by edits made plus requirements still unmet. Merging steps looked promising, but each fix adds new problems, so its score rises above the earlier version with optional fields hidden. Return to that version and finish it.
