---
name: jmb-adversarial-review
description: "Look for bugs in the current branch with a reviewer briefed to break the change, and show its report, checked against the code, in the terminal."
disable-model-invocation: true
---

# jmb-adversarial-review `[<fixed point>]`

One reviewer tries to **break** what the current branch changes, and you check each thing it finds before showing it. It ends in the terminal: it posts no comment and changes no file, so it leaves no pending review, and `jmb-review-pr`, which can add this same brief as its third axis, is still the flow's only review.

## Steps

1. **The fixed point.** The commit, branch or tag of the argument; without one, `git fetch origin` and `git merge-base origin/main HEAD`. From there:

   ```bash
   git diff <fixed point>...HEAD          # the diff (three dots: against the merge-base)
   git log <fixed point>..HEAD --oneline  # the commits
   ```

   A fixed point that does not resolve or an empty diff stops here, not inside the subagent. What is under review is what is committed: if `git status --porcelain` shows anything, say that it stays out. Done when both commands give something.
2. **The reviewer.** One `general-purpose` subagent with a fresh context window, on your own model (no `model` override): step 3 can discard a false finding, but nothing recovers a bug the reviewer missed. Its prompt is [BRIEF.md](BRIEF.md) whole, since the subagent has no other way to see it, and after it:
   - The two commands of step 1, literal, and the rule that goes with them: every file is read as it is in `HEAD` (`git show HEAD:<path>`, `git grep -n <pattern> HEAD -- <path>`).
   - The report in the conversation's language per the "Languages" table of AGENTS.md, or the one you are speaking if there is no table.

   Nothing else goes in: no ticket, no spec and no account of what the change is for, because a reviewer that knows what was asked for takes it for right. Done when it has returned its report.
3. **The check.** Each finding is a claim until you have followed it in the code. Check it as the fact check of [jmb-review-pr](../jmb-review-pr/SKILL.md) does in its last step, against `HEAD` and with the labels that apply to Adversarial: `false`, `before the branch`, `no defect` and `trigger does not hold`. Done when every finding has been checked in the four ways.
4. **The report**, in the terminal: the reviewer's, as it came, and below it one line per finding that needs a note, with its label and the proof, or one that says none does. What to do about it is the human's call. Done when both are on screen.
