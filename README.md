# Solution Workflow

**Version 0.5.0.** [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

One short prompt to a capable model gives a good prototype. A prototype is not yet a solution that people can rely on, and it does not give a team a way to keep building. This workflow adds both, and as little else as possible.

It is one skill for AI coding agents such as Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot. You ask it where the project stands. It tells you the stage and gives you the next step as a short prompt that you can send as it is.

## The idea

Most of the workflow is not in the skill. It is in two places that every tool already reads:

- **The project's instruction file**, `AGENTS.md` or `CLAUDE.md`. The Prepare stage adds a short working agreement to it. Every session of every person reads that file, so the rules reach everyone without a shared tool.
- **GitHub.** One change is one issue, one branch and one pull request. Checks run on every pull request. The pull request closes its issue, and the project board moves the card.

The skill only tells you which step is next and hands you the prompt.

## The stages

| Stage | What it does | How often |
|---|---|---|
| 1. Prepare | Sets up the tracker, the working agreement and the repository, and a board if the team wants one | Once |
| 2. Discover | Finds what is really wrong and what is worth making. Skip it if you already know | Once |
| 3. Prototype | One prompt in your own words, in a clean session that loads nothing else | Once |
| 4. Build | Researches the stack, the architecture and the system design, lists what the prototype fakes or lacks, and closes each gap as one issue, one branch and one pull request | Once |
| 5. Refine | Makes the visuals better, and the structure of the code | After visible changes |
| 6. Test | Proves that the solution works end to end, and leaves checks that run on every pull request | Once, then automatic |
| 7. Ship | Hardens the solution for release and stops for your approval | Before each release |
| 8. Improve | One issue, one branch, one pull request for each later change | Every change |

## What you need

- An agent that supports [Agent Skills](https://agentskills.io).
- `git`.
- [Matt Pocock's skills](https://github.com/mattpocock/skills). The workflow uses five of them: `setup-matt-pocock-skills`, `wayfinder`, `to-spec`, `to-tickets` and `improve-codebase-architecture`.
- `gh`, signed in, if your issues or your board are on GitHub.
- Optional: [pstack](https://github.com/cursor/plugins/tree/main/pstack), for the Test stage in Cursor or Claude Code. The workflow uses one of its skills, `create-verification-skill`. In other tools the Test stage uses a plain prompt.

## Install

```bash
npx skills@latest add ammfed/solution-workflow
```

Or copy `skills/solution-workflow/` into your agent's skills folder, which is `.claude/skills/` for Claude Code and `.agents/skills/` for most other agents.

## Use

In your project folder, type `/solution-workflow`, or ask "what is my next step in the solution workflow?". Do the step, then ask again.

To have the guide do a step in the same session, name the step, as in "yes, start Refine here".

## Work with a team

The working agreement makes this possible. It says that each builder assigns an issue to themselves before they start, works on one branch, and opens one pull request. Several people can each build a different issue at the same time, with different tools.

If the team uses a GitHub project board, turn on three of its built-in workflows: "Auto-add to project", "Item closed" and "Pull request merged". The board then stays current, and no builder has to update it.

## What it writes in your project

- A section "How we work" in `AGENTS.md` or `CLAUDE.md`.
- `docs/status.md`, with one dated line for each finished stage.
- `docs/decisions.md`, with each significant decision and its reason, and the standards that the solution follows.
- `docs/experience.md`, with how the solution should look, feel and read, in your own words.
- `docs/architecture.md`, with the stack, the architecture and the system design, and the reasons and sources for each.
- `docs/release-checklist.md`, with the release actions that need your approval.
- `docs/workflow-feedback.md`, with your feedback on each stage of the workflow.
- The documents that the builder writes for the people around the project.

## How the workflow improves

The workflow learns from each project, and you decide what it learns.

1. **After each stage**, the guide asks one question: what did you change in the step before you sent it, and what did you have to add, repeat or correct afterwards? It writes your answer in `docs/workflow-feedback.md`. You can skip the question.
2. **After Ship**, the guide offers to turn those entries into a new version of the skill. An entry that is only true for your project goes into your project's instruction file. An entry that would help the next project becomes a change to the skill.
3. **You approve each change.** The guide shows each change next to the entry that caused it. It prefers to reword or remove text before it adds text, so that the prompts stay short.
4. **The approved changes become a version.** The guide raises the version number and adds a changelog entry that names the feedback behind each change. You publish it with a git tag.

Do step 4 in the skill's own repository. From a project that only holds an installed copy, the guide writes the proposal as text that you can send to the maintainer.

## How it behaves

- **The prompts are short.** Each prompt says what you want and where the limits are. The builder chooses the method.
- **It follows the tool it runs in.** Some tools split work into tasks, name branches, approve actions, review and merge in their own way. Where your tool does, the tool decides. Prototype is the one exception: it runs in a clean session outside the tool.
- **It names the actions that need you.** Unless you approved an action in advance for the task, the builder asks before it releases to the people the solution is for, spends money, uses real credentials or real people's personal data, publishes outside the project, or deletes what it did not create. A prompt is a request and not a guarantee, so keep your tool's own confirmation step for these actions.
- **It names no model.** Choose the model in your tool. The author uses a model that is strong at planning and engineering for most stages, and a model that is strong at design for Prototype and Refine. For Prototype, the guide asks you for the model and the effort.

## Versions

The skill's version is in the `metadata.version` field at the top of `SKILL.md` and in the first line of this page. Each release has a git tag with the same number, as in `v0.3.0`. [CHANGELOG.md](CHANGELOG.md) lists what changed.

The number has three parts, and each part tells you what an update means for a project that already uses the workflow:

| Part | Changes when | What you do |
|---|---|---|
| First (1.0.0) | The stages, `docs/status.md` or the working agreement change shape. Below 1.0.0, the second part changes instead | Read the changelog. It says how to update your project |
| Second (0.1.0) | A stage's prompt changes, or a stage gains a step | Nothing. The next step you ask for uses the new prompt |
| Third (0.0.1) | Wording only | Nothing |

To stay on one version, install from its tag. To follow updates, install from the main branch.

## Change it

Everything is in `skills/solution-workflow/SKILL.md`. Each stage is one short section with the same parts: what the stage is for, what to hand over, and when it is done. Edit a prompt to change what a stage asks for. To add a stage, add a section in the same shape, and give it a line in `docs/status.md`. When you change something, raise the version and add a line to the changelog.

## Licence

MIT. See [LICENSE](LICENSE).
