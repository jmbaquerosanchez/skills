---
name: jmb-update
description: "Update the kit in this project up to a ready PR: its skills, what `jmb-setup` wrote and the open PRs it leaves behind. Use when asked to update the kit, or to bring its skills up to date."
---

# jmb-update

Walk the human through updating the kit in this project, and do every step yourself except two that are theirs: running `npx skills`, which auto mode blocks, and merging. They should not have to remember what comes next: each time you stop, say what you are waiting for.

Two values run through the steps, and they go **literal** in each command, because a shell variable does not survive from one Bash call to the next and the hook reads the line before the shell expands it:

- `<source>`, the kit's repo: the `source` of the `jmb-setup` entry in the project's `skills-lock.json`.
- `<clone>`, a clone of it to compare against, in a temporary directory outside the project.

## Steps

1. **Place.** `git fetch origin`. If there is an update branch, `chore-update-kit*`, local or on `origin`, whose PR is neither merged nor closed (`gh pr list --state all --head <branch>`; one without a PR counts), an update is under way: go to [Picking it up](#picking-it-up).

   Otherwise: `git branch --show-current` gives `main`, `git status --porcelain` is empty, `git pull --ff-only origin main` works and leaves `main` at the head of `origin/main`, and the kit is installed at project level, with `jmb-setup` in `skills-lock.json` and in `.claude/skills/`. If anything is missing, say what and stop. Done when all of it holds.
2. **What is new.** Clone the kit and find the **installed commit**. The lock has one commit per skill, which only moves when that skill changes, so the installed one is the newest among the kit's entries:

   ```bash
   gh repo clone <source> <clone> -- --quiet
   git show origin/main:skills-lock.json | node -e '
     const { skills } = JSON.parse(require("fs").readFileSync(0, "utf8"));
     for (const s of Object.values(skills)) if (s.source === "<source>" && s.commit) console.log(s.commit);
   ' | git -C <clone> rev-list --topo-order --max-count=1 --stdin
   ```

   Then the **comparison**, which prints nothing when every skill of the kit is installed as it is in `<clone>`, and the commits since, with their whole messages:

   ```bash
   for skill in <clone>/skills/*/; do diff -rq "$skill" ".claude/skills/$(basename "$skill")/"; done
   git -C <clone> log --reverse <installed commit>..HEAD -- ':(glob)skills/*/**'
   ```

   - **Both print nothing**: there is nothing new. Say so and stop here, with no branch and nothing written.
   - **There are commits**: tell the human, one line per change, what is new and what it means for this project: whether it arrives with the skills, `jmb-setup` will write it, or its message asks something more of the projects already set up.
   - **The comparison names a skill that no commit explains**: an earlier update was left halfway, which this one completes, or the skill was edited in this project, which the update overwrites only if the kit changed that skill too. Name it and ask before going on.

   A lock written by `skills` before 1.9.0 has no commits, and one that names a commit no longer in the kit makes `rev-list` fail with `bad object`. In both cases, list the commits since the date of `git log -1 --format=%cI origin/main -- skills-lock.json` instead, and say that the list is approximate. Done when the human knows what is coming, or that nothing is.
3. **Branch.** `git checkout -b chore-update-kit-<short>`, in its own Bash call, with the first seven characters of the head of `<clone>`. Done when you are on it.
4. **The command, for the human.** Hand it over ready to paste in a terminal, with the project's absolute path, and wait:

   ```bash
   cd <project> && npx skills update -p -y --discover --source <source>
   ```

   `--discover` installs the skills that are new in the kit. `-y` is there because without it the CLI asks about each skill that skills.sh flags, with "No" selected, and one "No" leaves the kit half updated; `--source` limits that yes to the kit.

   When the human says it is done, trust the disk and not the message: `git -C <clone> pull --ff-only --quiet`, since the kit may have moved meanwhile (if it did, tell what it adds), and the comparison of step 2 again. If it prints anything the human did not already accept in step 2, stop and say which skills do not match.

   Done when every skill of the kit matches, the new ones included.
5. **`jmb-setup`, from the disk.** What this session loaded is the old kit. Read `.claude/skills/jmb-update/SKILL.md` again and follow that version from here on; then read `.claude/skills/jmb-setup/SKILL.md` and follow its steps from the first one, with its templates read from the same folder. The human confirms its draft and its merge settings, as it asks.

   This PR only updates: an option the project has not chosen yet, such as parallel mode, stays as it is without asking, and goes in the report as a decision for another PR. Done when `jmb-setup` reaches its report, with its changes uncommitted.
6. **What stays behind.** Two things the update does not reach:
   - **The skills the kit has removed or renamed**, which stay in the project. This prints their names, and the human decides about them:

     ```bash
     node -p 'Object.entries(require("./skills-lock.json").skills).filter(([, s]) => s.source === "<source>" && !fs.existsSync("<clone>/" + s.skillPath)).map(([name]) => name).join("\n")'
     ```

   - **The open PRs**: `gh pr list --state open --limit 100 --json number,title,headRefName,isDraft,url`, without this update's. From the messages of step 2 and from what `jmb-setup` wrote (`git diff origin/main`, and the new files in `git status`), say for each one whether the update leaves it behind and what it needs, such as a title in a new form. Edit a PR only once the human confirms that edit; its branch is not touched here.

   Done when the removed skills are named, or there are none, and every open PR has its line, "nothing" included.
7. **Commit and PR**, as the "Sequential flow" section of AGENTS.md says, in the tracker's language.
   - `git status --porcelain` shows only what `npx skills` and `jmb-setup` changed. `git add` it by name, and commit. The message tells what changes **for this project**, between which commits of the kit, and what the diff does not show, such as a merge setting changed on GitHub.
   - `git push -u origin HEAD` and `gh pr create --draft`, titled `chore: update the kit to <short>`, the head of `<clone>` as step 4 left it; if the branch already has an open PR, `gh pr edit` brings that one's title and body up to date instead. The body closes no issue, and carries what step 8 reports besides the PR itself, so that a later session finds it there.
   - `gh pr checks --watch`. Green, `gh pr ready`. Red, fix it on the branch, leaving the installed skills as they came, and push, twice at most; on the third red, leave the PR in draft.

   Done when the PR is ready with green CI, or in draft after the third red.
8. **Report**, and stop: the merge is the human's. It has:
   - the PR and its status, and what changes for this project;
   - the removed skills that are still here, and the decisions left for another PR;
   - the next step of each open PR once this one is merged and `main` is pulled, because its branch keeps the old kit until it syncs. The first that fits:
     1. a ticket's PR, with § Worktree in `docs/agents/flow.md`: one `/jmb-sync` for all of them;
     2. a ticket's PR with a pending review: `/jmb-implement-ticket <n>`, launched from `main`. [pending-review.sh](../jmb-review-pr/pending-review.sh) decides it: `bash .claude/skills/jmb-review-pr/pending-review.sh <pr> >/dev/null` exits `0` if it is pending, `1` if not, and `2` if it could not answer, which goes in the report as it is;
     3. any other: merge `origin/main` into its branch.

   Done when the human has the report, with every open PR in it.

## Picking it up

An update branch is already there: one that a session left halfway, or one created by hand to install this skill. If you are on another branch, switch to it with a clean tree; if something is uncommitted there, say what and stop, because the switch would fail or carry it into the update. **What is uncommitted on the update branch is kept**: it is what `npx skills` and `jmb-setup` wrote. Run the commands of step 2, whose installed commit is still the old one because it is read from `origin/main`, to know again what is new. Then the first case that matches:

1. **Its PR is ready**: step 8.
2. **Its PR is in draft**: step 6.
3. **The comparison prints something**: step 4, which can be run again.
4. **It prints nothing**: step 5. `jmb-setup` is idempotent, so what it had already written stays.

## Limits

- `npx skills` is always the human's to run, even when a command fails halfway: hand over the next one and wait.
- Every commit goes on the update branch. If the git hook blocks you, stop and say so.
