---
name: jmb-adversarial-review
description: "Look for bugs in the current branch with a reviewer briefed to break the change, and show its report, checked against the code, in the terminal."
disable-model-invocation: true
---

# jmb-adversarial-review `[<fixed point>]`

One reviewer tries to **break** what the current branch changes, and you check each thing it finds before showing it. It ends in the terminal: it posts no comment and changes no file, so it leaves no pending review, and `jmb-review-pr`, which can add this same brief as its third axis, is still the flow's only review.

## Steps

1. **The two ends.** Resolve each to a SHA, which goes literal in every command from here on: `HEAD` moves if somebody commits or switches branch in this checkout while the reviewer works.
   - `<head>`: `git rev-parse HEAD`.
   - `<fixed point>`, after `git fetch origin`, with an argument or without one:
     - no argument: `git merge-base <head> origin/main`;
     - a branch: `git merge-base <head> <branch> origin/<branch>`, with only the one that exists if the other does not. Git takes the closer of the two: a local copy that is behind would blame the current branch for work already merged;
     - a commit or a tag: `git merge-base <head> <argument>`.

   ```bash
   git diff <fixed point>...<head>          # the diff (three dots: against the merge-base)
   git log <fixed point>..<head> --oneline  # the commits
   ```

   An end that does not resolve or an empty diff stops here, not inside the subagent. What is under review is what is committed: if `git status --porcelain` shows anything, say that it stays out. Done when both commands give something.
2. **The reviewer.** One `general-purpose` subagent with a fresh context window, with `model` set to the short name of the session's, such as `opus`: step 3 can discard a false finding, but nothing recovers a bug the reviewer missed. Its prompt is [BRIEF.md](BRIEF.md) whole, since the subagent has no other way to see it, and after it:
   - The two commands of step 1, literal, and the rule that goes with them: every file is read as it is in `<head>` (`git show <head>:<path>`, `git grep -n <pattern> <head> -- <path>`).
   - The report in the conversation's language per the "Languages" table of AGENTS.md, or the one you are speaking if there is no table.

   Nothing else goes in: no ticket, no spec and no account of what the change is for, because a reviewer that knows what was asked for takes it for right. Done when it has returned its report.
3. **The check.** Each finding is a claim until you have followed it in the code. Check it as the fact check of [jmb-review-pr](../jmb-review-pr/SKILL.md) does in its last step, against `<head>` and with the labels that apply to Adversarial: `false`, `before the branch`, `no defect` and `trigger does not hold`. Done when every finding has been checked in the four ways.
4. **The report**, in the terminal: the range reviewed, `<fixed point>..<head>`, the reviewer's report as it came, and below it one line per finding that needs a note, with its label and the proof, or one that says none does. What to do about it is the human's call. Done when all of it is on screen.
