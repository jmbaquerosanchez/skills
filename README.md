# skills

A flow kit for Claude Code that takes a project's tickets to a reviewed PR from day one.

## Status

I built it mainly for my own use, and it makes no promise of stability: skill names and files may change. `skills-lock.json` pins the commit each skill was installed from, so each project decides when to update. Issues are open to everyone; pull requests, to collaborators only.

## What it carries

- **Seven own skills**, in the order of the cycle:
  - `jmb-implement-ticket` takes a ticket to a green PR, ready for review, and fixes its review afterwards.
  - `jmb-review-pr` reviews a PR and leaves its report on it.
  - `jmb-adversarial-review` reviews a branch by trying to break it, in the terminal; `jmb-review-pr` can add the same review as a third axis.
  - `jmb-implement-frontier` launches a batch of tickets in parallel, each in its worktree and with its own PR.
  - `jmb-sync` brings what is running up to date after each merge.
  - `jmb-setup` sets the flow up in a project, or brings it up to date.
  - `jmb-update` updates the kit in a project, `jmb-setup` included, and takes the update to a PR.
- **The git hook**, inside `jmb-setup`: it blocks destructive commands and every commit or push that lands on `main`, which only advances through a squash-merge of a PR.
- **Copies of [Matt Pocock's skills](https://github.com/mattpocock/skills)**, pinned to the commit the flow was built against; the own skills call them. [skills/UPSTREAM.md](skills/UPSTREAM.md) says which they are, the commit each one came from and what the kit changed in it.

Every skill carries the `jmb-` prefix, the copies too, so that a name does not change when a copy is replaced or modified ([why](docs/adr/0006-jmb-prefix-on-every-skill.md)). The other whys this README leaves out are in [docs/adr/](docs/adr/).

## Installing in a project

You need Claude Code, Node.js for `npx`, `gh` authenticated, and a git repo with its remote on GitHub and at least one commit on `main`. A repo created on GitHub with a README or a license already has it; one created empty gets it with these commands, in the clone:

```bash
git commit --allow-empty -m "chore: initial commit"
git branch -M main
git push -u origin main
```

The commit is empty so that everything else reaches `main` through a PR, and `git branch -M main` names the branch whatever git's default is.

Then, at the root of the project:

1. **The kit**, at project level and whole:

   ```bash
   npx skills add jmbaquerosanchez/skills -y
   ```

   It installs every skill in `.agents/skills/`, with a symlink to each one in `.claude/skills/`, where Claude Code finds them, and records in `skills-lock.json` the commit each one came from: one per skill, which only moves when that skill changes. It goes without `-g` because the project's `.claude/settings.json` hooks the hook from the project's `.claude/skills/`, and `jmb-setup` stops if it is not there. And it is the whole kit, not a subset, because the own skills call the copies and read their files.

2. **`/jmb-setup`**, in Claude Code. It explores the project, asks what it does not find and shows what it will write before writing it:
   - in `docs/agents/`, `flow.md`, with the project's data that the flow skills read (which tickets, the spec, the verification, the test seams), and `issue-tracker.md`, `triage-labels.md` and `domain.md`;
   - in `AGENTS.md`, the flow block with the "Languages" table, and the cross-cutting criteria;
   - in `.claude/settings.json`, the hook and `attribution`;
   - on GitHub, if you confirm, the repo on squash-merge only, with the branch deleted on merge.

Everything stays uncommitted and reaches `main` through a branch and its PR, like any change.

What the kit installs arrives in English. The project's "Languages" table governs only what the agent writes for the project: code, documentation, tickets, PRs and commits. So a project in another language has some mixed files, like the flow block of its AGENTS.md ([why](docs/adr/0005-the-kit-is-in-english.md)).

## Updating

In Claude Code, on an up-to-date `main`, type `/jmb-update` or ask to update the kit. It says what is new, hands you the `npx skills` command to run, follows the new `/jmb-setup`, looks at which open PRs fall behind and leaves the update in a PR for you to merge. If you launch it again halfway, it continues from where it was.

A project that does not have `jmb-update` yet gets it with that same command, on a branch:

```bash
git checkout -b chore-update-kit
npx skills update -p -y --discover --source jmbaquerosanchez/skills
```

Then, in a new session, `/jmb-update` recognizes the branch and does the rest. `--discover`, which `skills` 1.9.0 does not have yet, installs the skills that are new in the kit, and without `-y` the CLI asks about each skill that skills.sh flags, with "No" selected.

The command alone is half an update: it brings the skills and the hook up to date, but not what `jmb-setup` wrote in the project's files, and the new skills would read an old `docs/agents/`.

## User preferences

My user preferences, which the kit does not need, live in [user/](user/); [user/README.md](user/README.md) tells how to install them.

## License

MIT. The own skills and the rest of the repo carry the root [LICENSE](LICENSE); the copies, Matt Pocock's MIT notice. Each skill folder carries its own `LICENSE`, so that the notice travels with the install, and `jmb-setup`'s carries both, because its hook and three of its templates derive from Matt's.
