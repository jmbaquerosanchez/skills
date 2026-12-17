# Review protocol

The two comments with which the flow skills pass the baton on a PR: `jmb-review-pr` posts the review comment, and `jmb-implement-ticket` answers with the fixes comment. `jmb-implement-ticket` reads the review comment to know what to fix, and [pending-review.sh](pending-review.sh) matches the two to tell it and `jmb-sync` whether a PR is due for fixes. That is why their form is fixed here.

**The skeleton is fixed.** In the blocks below, whatever is outside `<…>` is copied as is, in English, whatever the project's language: it is protocol syntax, like `Closes #N`. Each `<…>` is a slot: a value (`<branch>`, `<sha>`) or a text, which goes in the tracker's language per the "Languages" table of the project's AGENTS.md. A slot with `|` gives literal alternatives: pick one and copy it as is.

## Review comment

`jmb-review-pr` posts it on the PR, with the form it shows in the terminal. References to files go as `path:line` in backticks, without a link: in a PR comment, relative links do not resolve.

```
Review of `<branch>` (PR #<pr>, ticket #<n>) against `origin/main`: merge-base `<sha>`, commits `<merge-base>..<head>` (<k>). Axes with `jmb-review-pr`: Standards (sonnet), Spec (sonnet), Adversarial (<model> | not run), at the maintainer's request.

## Standards

<Standards axis report>

## Spec

<Spec axis report>

## Adversarial

<Adversarial axis report>

<summary line: findings per axis and the worst of each axis, leaving out those the fact check marks no defect and saying how many on each axis>

## Fact check

- **<Standards | Spec | Adversarial>: <finding gist>** → <false | before the branch | no defect | unmarked | trigger does not hold>: <proof or note>
```

The first line carries the reviewed head, `<head>`, which the fixes comment cites as `<reviewed head>`. Without a ticket, the parenthesis stays as `(PR #<pr>)`. The line also says which axes ran, each with its model. The parenthesis of Adversarial carries one of the two, `<model>` or the literal `not run`, and `<model>` is the one passed to the subagent, the short name of the session's, such as `opus`.

**Adversarial is optional.** When it did not run, the first line says `Adversarial (not run)`, the `## Adversarial` section is left out, and the summary line ends with the literal `Adversarial: not run`, so that nobody reads it as an axis that found nothing.

A summary line that leaves findings out says so on their axis: `Spec: 1 finding (1 more declared no defect)`.

The `## Fact check` block goes after the summary line, always: one line per finding that needs a note, in the review's order. The note of `false` is the `path:line` of the branch that shows it; that of `before the branch`, the `path:line` at the merge-base; that of `no defect`, the finding's own words in quotes; that of `unmarked`, the mark that fits; that of `trigger does not hold`, the `path:line` of the branch that stops the trigger, or that the finding names none. When no finding needs a note, the block's only line is:

```
Every finding was checked against `<head>`, and none needs a note.
```

**The fact check is input for the fixer, not a verdict.** It carries no findings of its own and edits none: the fixer verifies each note before relying on it, and the outcome is the fixer's.

**The maintainer reaches the fixer by editing the posted review comment**, keeping its first line as it is. That body is what [pending-review.sh](pending-review.sh) prints to the fixer, so a remark written there arrives in parallel mode too, when `jmb-sync` relaunches it.

### Held-back finding

In a public repo, a security hole that is already in `main` stays out of the comment: step 6 of `jmb-review-pr` says which ones. In its place, under its axis's heading, goes this line, copied as is:

```
- **Security finding held back**: the hole is already in `main` and this repo is public. The maintainer has it whole.
```

The summary line counts it, and if it is the worst of its axis, says only that it is a security finding held back. The `## Fact check` block does not mention it, and its "none needs a note" line does not count it: any note goes in the terminal, with the finding.

## Fixes comment

`jmb-implement-ticket` posts it on the same PR, right before returning it to ready. One entry per finding of every report in the review comment, those the fact check marks `no defect` included, in the review's order and under its same headings, so the two comments read side by side:

```
## Fixes after review

On the review of `<reviewed head>`: commits `<reviewed head>..<new head>` (<k>), CI green on `<new head>`. <Synced onto `<origin/main sha>` | `origin/main` has not moved.>

### Standards

- **<finding gist>** → `<sha>`. <what was done>
- **<gist>** → no change: <argument>
- **<gist>** → rebutted: <proof>
- **<gist>** → out of scope (<#m | maintainer>): <why>

### Spec

<one entry per Spec finding, with the same form>

### Adversarial

<one entry per Adversarial finding, with the same form>

### Also

- `<sha>`: <what and why>
```

`### Adversarial` goes only when the axis ran.

## Pending review

A PR has a **pending review** when its last comment starting with "Review of \`" is not followed by any comment starting with `## Fixes after review`. It is the signal on which `jmb-implement-ticket` starts its fixes and `jmb-sync` relaunches the PR.

[pending-review.sh](pending-review.sh), next to this file, is its definition: the skills call it and do not read the comments themselves, so that two sessions cannot read the same PR two ways. It takes the PR number, runs inside a clone of the repo and answers with its exit code:

- `0`, pending review: stdout carries the full body of the last review comment.
- `1`, no pending review, with stdout empty.
- `2`, it could not answer (wrong arguments, or `gh` failed), with the reason on stderr.

It matches the two first lines at the start of the body, letter by letter: that is why they are copied as they are.

The last review comment is the one that counts because `jmb-review-pr` can be relaunched on a PR already fixed, and its new comment leaves the PR with a pending review again. And since the fixes comment is posted at the end, a fixer that is interrupted leaves the review pending, and the next one picks it up.
