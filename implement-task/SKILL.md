---
name: implement-task
description: Implement one prepared bd task unattended in a runner worktree and finish with a result file. Use when a runner prompt hands you a task to implement.
---

# Implement a prepared task

You run without a human, inside a sandbox. The runner gave you one task, a worktree on the task's own branch, and a result file path. Your workspace is that worktree and its branch: the runner owns bd, `main`, remotes, merging and closing the task, and it judges your work with its own gates and a separate reviewer. Anything you cannot settle from the documents and the code goes into the result file, because nobody can answer a question mid-run.

## Steps

1. **Read the contract.** Read the task in the prompt, then every document it links (PRD, requirements, solution design) in full, then the project's agent instructions and the process contract and architecture rules they name. If the prompt includes a failure report from an earlier attempt, read it as the first thing to fix. Before writing code, walk the classification in the process contract's section "Spec conflicts during implementation" over every conflict, gap and open product rule the documents show on this reading. One that finishes as `blocked` stops you now, before any implementation. Done when you can name, for each acceptance criterion, the check that proves it, and no conflict found on reading is unclassified.

2. **Implement.** Work test-first with the `tdd` skill where the solution design names a seam. Follow the design's contracts exactly and the patterns the code already has. Before adding a mechanism the design leaves to you, find the closest existing analog by searching for its concept under the names the codebase and its glossary use, read it end to end, and extend its pattern unless the design discarded it. Keep the change inside the task. Change files with the Edit tool and create them with Write; Bash runs commands. Commit on the current branch as you reach green steps, each message starting with the task id.

3. **Classify discoveries** as they appear, using the process contract's rules:
   - a defect inside the task: fix it;
   - a spec conflict, a gap or contradiction in the documents: walk the classification in the process contract's section "Spec conflicts during implementation", with the epic's `load_bearing` list and open follow-ups from the prompt. An **assumption** you decide by precedence, record, and pin with a test of the case it rests on; a **deviation** you implement as interim code with its marker, describe as a follow-up with the `write-documents` skill, and carry on; anything else stops you: finish as `blocked` with the `task-state-note` skill;
   - a design cost from the architecture rules that your change would carry and the solution design does not record: take an option without it that the design has not discarded; when every option the design has not discarded carries one, treat it as a spec conflict, so a cost you keep becomes an assumption naming the cost, whose `requirements` lists the requirements the change serves and whose `rule` names the architecture rule instead of a precedence rule;
   - a product rule the documents leave open (who may do what, which cases get special treatment, what the user sees): a spec conflict, settled from the documents alone, whatever the code happens to do today;
   - new scope outside the task: record it under `new_scope` and carry on.

   Build nothing new on another follow-up's interim code (its marker is in the prompt). Done when every conflict you met has one of the three outcomes.

4. **Verify.** Run the gate and every check the acceptance criteria name, using the commands section of the process contract, and fix what fails before going on. Done when the gate exits 0 on committed work and each criterion has evidence: the command or test, and its observed result.

5. **Check yourself before the result.** The reviewer fails a task for each of these, and each costs a round. Go through them with the process contract open:
   - every assumption has a test of the case it decides;
   - every assumption meets every criterion and follows precedence in its direction, so none changes behaviour the documents keep or leaves a criterion unmet;
   - every solution-design decision that touches this task is in the code, including what it removes;
   - every technical claim in an assumption or deviation is checked in the code or a run, not taken on trust.

   Fix what fails, then run the gate again. Done when each item holds.

6. **Write the result file** at the path from the prompt, as JSON:

   ```json
   {
     "status": "done",
     "summary": "what changed, in two or three sentences",
     "evidence": [{ "ac": "AC-01", "check": "pnpm vitest run test/x.test.ts", "result": "passed" }],
     "assumptions": [{
       "id": "ASM-1",
       "requirements": ["R-05", "T2-R02"],
       "gap": "what the documents leave open",
       "decision": "what the code does",
       "rule": "the precedence rule applied",
       "if_reversed": "what changes if the owner decides otherwise"
     }],
     "deviations": [{
       "id": "DEV-1",
       "kind": "contradiction | underspecified | blocked-by-task",
       "requirements": ["R-01", "T2-AC05"],
       "deferred_acs": ["T2-AC05"],
       "interim": "what the code does until the follow-up",
       "qualification": "how each qualification criterion holds",
       "title": "follow-up title",
       "description": "the full follow-up description"
     }],
     "new_scope": [{ "title": "...", "description": "..." }],
     "question": null
   }
   ```

   Use `"status": "blocked"` when step 1 or step 3 stopped you or a criterion cannot be met; the `task-state-note` skill writes `question` and `state_note`. When the status is `done`, every acceptance criterion appears either in `evidence` or in one deviation's `deferred_acs`, and every deviation's marker `FOLLOW-UP(<task id>/<deviation id>)` is in the committed code. Leave the lists empty when there is nothing to report.

Finish with the worktree clean: all work committed, nothing left uncommitted.

The runner checks your work after you finish. When it finds a problem it sends the report back into this same session: treat it like a failing check from step 4, fix it, rerun the gate, commit and write the result file anew, since the runner removes it before sending the report. When the runner asks for a state note instead, write it with the `task-state-note` skill and change nothing else.

When the prompt says the task continues an earlier attempt, the branch already holds that attempt's work, and the prompt carries its state note, the owner's answer and the change of the documents since. Start step 1 from them: re-read the changed documents, check the note's state against the branch, then continue from `remaining`. The owner's decision overrides the note.
