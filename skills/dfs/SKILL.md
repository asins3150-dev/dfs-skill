---
name: dfs
description: "Use when a first attempt has failed or there are several competing hypotheses that can be checked cheaply one at a time: debugging with an unclear cause, data that does not reconcile, fitting a choice to hard constraints. Do not use for linear tasks, for comparing options, or for study questions about the DFS algorithm itself."
---

# Depth-first search for working through tasks

Complete the original task in the requested format. Use DFS to organize the work. Do not replace the result with a story about the algorithm. Respect the methods the user specified, the limits of your authority, and the project's constraints.

## Define the goal and the starting state

1. Identify the result, the mandatory conditions, and a way to check each of them. Separate wishes from requirements. If a choice depends on an unknown condition, look for the answer in the available materials. Ask a precise question only when no useful step is possible without the answer.
2. Check the starting state. If the task is already solved, confirm it. Otherwise pick the nearest open question that the result depends on.
3. Distinguish **alternatives** from **mandatory parts**. For alternatives, one suitable path is enough unless a comparison was requested. If quality can only be judged by comparison, as in design, writing, or choosing an architecture, sketch 2–3 options first, pick one by explicit criteria, and go deeper into it. For mandatory parts, finish every one, starting with dependencies. Success in one part does not mean the whole task has succeeded.

## Keep one active branch

Keep a stack of decision points in your working context. For each one, the current state, the remaining options, and a way to return are enough. Record the states you have already checked, along with the conditions that mattered and the outcome. If there are more than two decision points or the task is long, keep a short list in the task plan or a working note: the decision point, what was rejected and why, what was set aside, what remains. Consult it before every return. Otherwise no extra files are needed.

Repeat this cycle.

1. **Choose one move.** At the current point, take the first option not yet checked. Order the options by facts and constraints; other things being equal, prefer a cheap, reversible check. Leave the other options at this decision point. Do not expand every branch in advance. Before entering a branch, set a limit, for example three checks.
2. **Act and check.** Before a trial change, create a restore point: a copy of the file, a separate branch, or a note of the original value. Commit only where that is permitted. Take the smallest meaningful step. Compare the outcome with a specific criterion, such as a test, a primary source, a calculation, a schedule constraint, or a user scenario. If a real check is not available, state the uncertainty.
3. **Go deeper.** If the goal criteria are met, move to the final check. Otherwise continue from the state you reached while valid steps remain and the branch limit is not used up. When a new decision point appears, push it on top of the previous one. When a dependency appears, resolve it first, then return to the interrupted work. One failed check leaves the branch open if the cause can be fixed within the branch and the limit is not used up.
4. **Recognize a dead end.** Reject a path if it breaks a mandatory condition beyond repair, its premise has been disproved, or every valid continuation is exhausted. If only the limit is used up, assess the latest checks. If they narrowed down the cause or moved you closer to the goal, extend the limit once. Otherwise set the branch aside: it has not been disproved and deserves one return with a new limit once no unchecked options remain at any decision point. Skip moves that lead in a circle. Repeat a check only when relevant conditions change or new data appears.
5. **Return to the nearest decision point.** Keep the confirmed facts. Go back to the restore point: undo only your own trial changes from the rejected or set-aside path, and preserve the user's work and shared results. If no alternatives remain here, go up one more level. Try the next option from the restored state. For irreversible actions, test the plan on a copy or a model before carrying it out. Respect permission boundaries and distinguish a simulation from a real result.

## Check the result as a whole

- When you reach the first complete solution, check it against all the requirements together. If you find a conflict, resume the search from the nearest choice that can resolve it.
- If several options are needed, save each suitable result and continue until you have the required number. To choose the best one, compare them by the same criteria. Claim optimality only with a proof or an exhaustive search of the defined set.
- For an open-ended task, set an observable stopping criterion, such as a finished draft that meets all the editor's requirements. If steps stop producing new information, choose a different check or go back. When the available paths or the budget run out, report what was confirmed, what remains unknown, and what data would allow the work to continue. Do not declare a task unsolvable on the basis of a limited search.
- Deliver the result and briefly note the significant checks and limitations if the format allows it. Describe only the decisions that matter to the user and the facts you observed. Leave the internal stack and the list of decision points out of the answer.

## Examples

- **Data analysis.** When two reports disagree, check the period first. Within that hypothesis, compare the date boundaries, then the time zones. If the discrepancy remains after the periods are aligned, keep the comparable period and check for duplicates. After the fix, compare both totals again.
- **Planning.** When building a meeting program, fix the time of a talk and find a room for it. If the first room is taken, check the next one at the same time. Change the time only after the suitable rooms are exhausted. At the end, check the whole program for overlaps.
- **Debugging.** An import loses rows. Hypotheses: file encoding, field conversion, the duplicate filter. Start with the encoding, the cheapest check. The file reads without loss, so the hypothesis is disproved: restore the read settings and go back up to the decision point. Check the conversion on a lost row. The fields are correct, so this branch is closed too. Turn off the duplicate filter on a copy of the data. The row appears, because the filter does not compare all the key fields. Fix the key, then check the original file and the examples that worked before.
