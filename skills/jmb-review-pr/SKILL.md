---
name: jmb-review-pr
description: "Review a ticket's PR along the Standards and Spec axes, and the Adversarial one if you add it, and post the report as a comment on it. Use when asked to review a PR, by its number or by its ticket's."
disable-model-invocation: true
---

# jmb-review-pr `<n> [adversarial]`

Review the PR of ticket `<n>` and leave the report as a comment on the PR. Two axes always run, those of `jmb-code-review`: Standards and Spec, which compare the change with a document. A third one is optional, with the brief of `jmb-adversarial-review`: Adversarial, which tries to break it. It is **the flow's only review**, sequential and parallel alike, and the human launches it after the ready.

Orchestrate from any checkout, and **the working tree stays as it is**: everything is read from `origin/<branch>`. That is why the ticket's worktree is not needed, which may also be half done if a fixer lives in it.

What is specific to the project comes from `docs/agents/flow.md`: each § is one of its headings, and each *italic* is the label of one of its fields. If the project does not have it, stop and ask for `jmb-setup` to be run.

## Steps

1. **The PR.** GitHub shares the number space, so `<n>` works as a PR and as a ticket: `gh pr view <n>` succeeds → that PR; it fails → the open PR whose branch starts with `<n>-` (`gh pr list --state open --json number,headRefName,isDraft`). Without a PR, stop and say so. With a `Closes #<t>` in its body, look at that ticket's labels (`gh issue view <t> --json labels`): with `wayfinder:map`, the ticket is a map and the PR is a **spec PR**, the one `jmb-to-spec` opens to land a spec. Done when you have the PR number, the branch, the ticket of the `Closes #<t>` in its body, if it has one, and whether the PR is a spec PR.
2. **Guards.** In draft: stop, "come back when it is ready". CI pending or red (`gh pr checks`): stop. Reviewing a branch that is still going to change is wasted quota; the human decides whether to wait for green or take it out of draft. Done when the PR is ready and green.
3. **The fixed point.** `git fetch origin`, and from there:

   ```bash
   git merge-base origin/main origin/<branch>      # the fixed point
   git diff origin/main...origin/<branch>          # the diff (three dots: against the merge-base)
   git log origin/main..origin/<branch> --oneline  # the commits
   ```

   A ref that does not resolve or an empty diff stops here, not inside the subagents. Done when you have the merge-base, the head (`git rev-parse origin/<branch>`) and the list of commits.
4. **Adversarial, or not.** The first case that matches:
   - **A spec PR**: the axis does not apply, since there is no behaviour to break. Do not offer it, and if the arguments ask for it, say so and go on with the other two.
   - **`adversarial` in the arguments**: it runs, without asking.
   - **Neither**: ask one yes/no question, whether to add it, saying that it costs one more subagent, on the session's model. Before asking, run `bash <this skill's base directory>/pending-review.sh <pr>`, because the fixer only sees the last review comment:
     - exit `0`, and what it printed has an `## Adversarial` section: the question also says that the PR has Adversarial findings without an outcome, and that a review without the axis buries them;
     - exit `2`, it could not answer: stop and say so;
     - anything else: the question goes as it is.

   Done when you know whether it runs.
5. **The axes.** Read [../jmb-code-review/SKILL.md](../jmb-code-review/SKILL.md) and, if Adversarial runs, [../jmb-adversarial-review/BRIEF.md](../jmb-adversarial-review/BRIEF.md) (installed with the kit: they are read, not edited or copied) and paste into each prompt what belongs to it, since the subagent has no other way to see it: Fowler's smell baseline and the Standards brief in one, the Spec brief in another, the whole of `BRIEF.md` in the third, each with its 400-word cap. One `general-purpose` subagent per axis, in parallel: Standards and Spec with `model: "sonnet"`; Adversarial with `model` set to the short name of the session's, such as `opus`, because the fact check can discard a false finding, but nothing recovers a bug the reviewer missed. Name it even though it is your own model: without `model`, a default subagent model configured in Claude Code would run instead, and the comment would name one that did not. In every prompt:
   - The three commands of step 3, literal, and the rule that goes with them: **every file is read in the branch's version** (`git show origin/<branch>:<path>`, `git grep -n <pattern> origin/<branch> -- <path>`). The working tree is another commit, and reading it would give `main`'s spec.
   - The report in the tracker's language per the "Languages" table of AGENTS.md, with references as `path:line` in backticks; the kit's briefs are in English.
   - **Standards**, its sources: `AGENTS.md`, the glossary and the ADRs (where they live, in `docs/agents/domain.md`) **in the branch's version** (a PR can change them), the PR's title and body (`gh pr view <pr> --json title,body`) and the commit messages: conventional commit, `Closes #<t>` in the PR body, in the tracker's language, without attribution. And, next to the kit's brief, its mark: each finding starts with `**hard**` or `**judgement call**`, literal and in English whatever the report's language, since it is protocol syntax like `Closes #N`. A baseline smell is always a judgement call; a breach of a documented standard is hard, unless the standard leaves room for interpretation.
   - **Spec**, its source: the ticket with its comments (`gh issue view <t> --comments`) and the spec sections (*Path* of § Spec) that its `Spec:` line cites, read from the branch. Without a ticket, the spec is the PR body. And three rules that the kit's brief does not bring:
     1. **The spec follows reasoned code**: the code is compared with the spec **of the branch**, not with `main`'s; each hunk of the spec carries its why in a commit message or in the PR body, and one that does not is a finding.
     2. What the branch resolves **by analogy** goes to *Analogies* of § Spec, not to `AGENTS.md`.
     3. An edit to the spec **is checked against the sections that cite it**.

     On a **spec PR**, the source is instead the map's resolutions, as step 2 of [Reading a map](../jmb-to-spec/SKILL.md#reading-a-map) in `jmb-to-spec` reads them: paste that step into the prompt, with the map's number. The kit's brief stays as it is, and its three items read as resolutions missing from the spec, spec decisions that no resolution backs, and resolutions the spec misrepresents. Rule 1 reads as: the why of each hunk of the spec is the resolution it comes from. Rule 3 still applies when the spec replaces sections already on `main`.

   - **Adversarial**, its source: none. Its prompt carries the brief and the two points above that go in every prompt, without the ticket, the spec or the standards: a reviewer that knows what was asked for takes it for right.

   Done when every axis that runs has returned its report.
6. **Fact check and comment.** Before posting, check every finding of every report against the code yourself, as a second reader with the whole diff and all the reports in view. Each check that fails gives the finding a note, with its label:
   - `false`: a fact it cites is not what the branch has (`git show origin/<branch>:<path>`);
   - `before the branch`: what it credits to the branch was already there at the merge-base (`git show <merge-base>:<path>`);
   - `no defect`: its own text concludes that there is no defect;
   - `unmarked`: on Standards, it does not start with its mark; the note says which mark fits;
   - `trigger does not hold`: on Adversarial, following the code from its trigger does not lead to the result it states, or it names no trigger. A reviewer asked to break the change will find something whether or not it is there, so follow every trigger to its end.

   **In a public repo, a security hole that is already in `main` is held back from the comment**, which would tell anyone how to exploit code in use. It is a security finding, of any axis, whose trigger also holds in `origin/main` (`git show origin/main:<path>`), when `gh repo view --json visibility --jq .visibility` answers `PUBLIC`. The comment carries the fixed line of [Held-back finding](protocol.md#held-back-finding) in its place, and nothing else in it hints at the hole, the summary line and the fact check included. The terminal shows the finding whole, with its note if it has one, and you tell the maintainer that it is the only copy and that how the hole gets fixed is theirs to decide. Every other security finding is posted like the rest, the hole that the branch itself introduces included.

   The comment carries the reports under `## Standards`, `## Spec` and, if it ran, `## Adversarial`, as they are but for what is held back, without editing them or mixing or reordering findings between axes (the separation is what keeps one axis from covering up the other). Then the kit's summary line, which leaves out of its count only the `no defect` findings, and says how many it left out on each axis: a `false` or a `trigger does not hold` one still counts until the fixer has checked it. If Adversarial did not run, the line says so. After it, always, the `## Fact check` block with the notes, or with the line that says none was needed, so that it shows the check ran. The block is input for the fixer, not a verdict, and carries no findings of your own. The first line and the exact format are in [protocol.md](protocol.md). Post it with `gh pr comment <pr> --body-file` and show the report in the terminal too. Done when every finding of every report has been checked in each way that applies to its axis and the comment, with its fact check, is on the PR.

## Limits

- **No state between reviews.** Relaunched on a PR already reviewed and fixed, it reviews the whole PR against the same merge-base and without passing the earlier comments to the axes: what was fixed disappears by itself, what was not reappears if its axis runs again (step 4 warns when Adversarial has something to lose), and the earlier context would bias the reviewer toward confirming what it already saw. The human compares the two comments.
- The fixes belong to `jmb-implement-ticket <n>`, which recognizes this comment and makes them on the branch. You fix nothing, push nothing and merge nothing.
