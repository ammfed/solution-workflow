---
name: solution-workflow
description: Guides a person and their team from an idea, through a first prototype, to a solution that people use, and then through each later change. It shows where the project stands, hands over the next step as a short prompt that is ready to send, and records the person's feedback on each stage so that the workflow itself can improve. Use when the person asks for the solution workflow by name, asks where to start or what to do next, or when a stage has just finished.
license: MIT
metadata:
  version: "0.6.0"
compatibility: Works in any coding agent that supports Agent Skills. Needs git and Matt Pocock's skills. The Test stage can use pstack in Cursor and Claude Code. A GitHub tracker or project board needs gh.
---

# Solution workflow

One short prompt to a capable model gives a good prototype. A prototype is not yet a solution that people can rely on, and it does not give a team a way to keep building. This workflow adds both, and as little else as possible.

The workflow has two parts. The first part runs once: Prepare, Discover, Prototype, Build, Refine, Test, Ship. The second part is Improve, and it repeats for every later change.

You are the guide, not the builder. Find the stage that the project is at. Tell the person, and give them the next step in a form that they can send as it is. The builder is the session that then does the step.

## How to guide

Give one step at a time, because a list of later steps hides the step that matters now. When the project has no `docs/status.md` yet, also name the stages in one line each, so that the person knows what is ahead.

The prompts below are short on purpose. Each prompt says what the person wants and where the limits are. It leaves the method to the builder, because a capable model does better work when it chooses the method. Hand each prompt over whole. Fill its brackets from the project and from what the person told you, and leave out a bracketed part that does not fit. Ask the person about anything that matters and that you cannot find. Add nothing else, because each extra instruction narrows the builder's choices.

A step written as `/name` starts another skill. Write it the way the tool you run in starts a skill by name. If the person wants you to do a step in this session, ask them to name the step, as in "yes, start Refine here".

Many tools have their own way to split work into tasks, name branches, approve actions, review, and merge. Where the tool you run in does one of these, the tool decides, and you leave the matching part out. Prototype is the one exception. It runs in a clean session outside such a tool, as its section says.

## Where the project stands

`docs/status.md` holds one dated line for each finished stage, such as `- Test: done 2026-03-14`. The project is at the first stage that has no line. When the first seven stages all have lines, the project is in Improve.

A stage's line travels with the stage's work: the builder adds it on the branch, and it reaches the main branch with the pull request. If a line is only on a branch that is not merged, tell the person that the stage's work is not on the main branch yet, because other people cannot see it. When you add a line yourself, add it on the branch you are on.

If the file does not settle the stage, look at the project. If you are still not sure, ask the person.

## Feedback on the workflow

The workflow improves from what the person learns in each project. `docs/workflow-feedback.md` holds that feedback, with one dated entry for each stage.

When the newest stage in `docs/status.md` has no entry in that file, ask the person one question before you give the next step: what did they change in the step before they sent it, and what did they have to add, repeat or correct afterwards? Write the answer as one entry in the person's own words, with the stage and the date. If nothing needed changing, or the person skips the question, write that, so that you do not ask again.

An entry is about the workflow, not about the solution. Feedback about the solution becomes an issue.

## What a step needs

Check only what the next step needs. If something is missing, getting it is the next step: say what is missing and give the command.

- **A git repository.** Check with `git rev-parse --is-inside-work-tree`.
- **Matt Pocock's skills**, for Prepare, Discover, Build, Refine and Improve. They are installed if you can see a skill named `wayfinder`. If not: `npx skills@latest add mattpocock/skills`, or the install line for this tool at https://github.com/mattpocock/skills.
- **`gh`, signed in**, when the project's issues or board are on GitHub. Check with `gh auth status`. A project board also needs the `project` scope: `gh auth refresh -s project`.

## The working agreement

The working agreement is a short text in the project's instruction file, `AGENTS.md` or `CLAUDE.md`. Every session of every person reads that file, in every tool. It lets several people and agents build one project without a shared tool, and it holds the rules that apply in every stage, so that no prompt has to repeat them. Prepare adds it. Fit its words to the project. For example, a tracker without pull requests needs its own words for how a change is reviewed and how an issue is closed.

```
## How we work

Several people and agents build this project. After the first prototype, they
build it in small changes.

One change is one issue, one branch and one pull request. Before you start an
issue, assign it to yourself, so that two builders do not do the same work.
Start the branch from the main branch, name it after the issue, and keep it
small, so that it merges before the main branch moves far from it. Write
"Closes #<issue>" in the pull request, so that the issue closes when the pull
request merges.

A change that breaks something people rely on must not reach the main branch
unnoticed. Changes reach the main branch only through pull requests, and checks
run on every pull request. A change that adds behaviour adds a check for it.

The main branch always holds a version that a person can open and try [in a
browser]. Each release is a version tag on the main branch.

The documents in docs/ are for the people around this project. Keep them
clear and short. A change that makes a document wrong also corrects it. Record
each significant decision and its reason in docs/decisions.md.

Before you choose or upgrade a technology, look up its current version and
current guidance, because what a model remembers can be out of date.

Ask a person before you do one of these: release anything to the people it is
for, spend money, use real credentials or real people's personal data, publish
anything outside this project, or delete anything you did not create. Routine
work on your own branch needs no approval.

Where the tool you run in has its own rule for tasks, branches, approvals,
reviews or merging, follow the tool.

This project follows the solution workflow. docs/status.md lists the finished
stages. When someone starts a session and does not say what they want, tell
them the stage and offer the next step from the solution-workflow skill.
```

## 1. Prepare

Prepare gives the project a tracker, a board, the working agreement, and a repository that is ready for a team. It runs once.

Hand over `/setup-matt-pocock-skills`, and then this prompt:

```
Set up this project's repository for its whole life, from the first change to
release, following best practice. I want the most important documents for the
people around this project, clear and short. Production-grade end-to-end
testing, pipelines and automation are yours to design, and you decide when and
where to use each. The bar: a change that breaks something people rely on
cannot be merged unnoticed. Protect the main branch so that changes reach it
only through pull requests, and only with passing checks once checks exist. If
you cannot change that setting, tell me what to turn on.

Add the text below to [AGENTS.md or CLAUDE.md], fitted to this project.

[the working agreement]

Start docs/status.md with "- Prepare: done" and the date.
```

If there is a GitHub project board, tell the person to turn on its built-in workflows: "Auto-add to project", "Item closed" and "Pull request merged". The board then stays current without work from any builder.

## 2. Discover

Discover finds what is really wrong and what is worth making. Ask the person if they have a clear picture of the problem. If they do, add `- Discover: skipped` to `docs/status.md` and go to Prototype. If they do not, hand over:

```
/wayfinder I want to find out what is really not working for [who], and what
is worth making for them. [Material about it is in ...; start there.] [I have
an idea in mind: ... Treat it as a guess to test against their problems.]
```

Discover is done when the map that `wayfinder` keeps has no open decisions. Then add `- Discover: done` and the date.

## 3. Prototype

The prototype is one prompt in the person's own words. It is the only message of a clean session, sent word for word. A clean session loads nothing else: no instruction file, no skill, no plugin, no connector, no hook, and no rule from a tool that hands out work. The builder can still read the project's files on its own. Offer the shape below, and let the person change any of it. Ask the person which model and which effort to use, because the same prompt gives a different look on each model. The person can send the same prompt to more than one model and keep the best result. Each run needs its own copy of the repository, because two builders in one folder overwrite each other's files. Runs on one account share its usage limit.

```
[Name this branch ...]

I want to create [what] that solves the problems of [who], strengthens them,
and makes their lives easier. It should be simple yet effective, appealing,
and purposely minimalistic. If it solves all of their problems, they should
use it and love it. Context and resources are in [where], and you will also
look up additional sources on the internet when needed. You own the project
and the codebase, and you have your space to innovate responsibly.

[How people should use it and how it should feel, in the person's own words.]

It should look and feel consistent: calm, simple, and neat yet appealing. It
should follow the guidelines in the resources and match the data its people
work with and report by. It should have the quality-of-life services that
complement a solution of this kind, based on best practices.

I will be away. Merge to your branch on your own and make decisions on your
own to the best of your knowledge. When you finish, add "- Prototype: done"
and the date to docs/status.md, and tell me how to open and try it.
```

The paragraph in brackets carries the person's taste. The builder cannot find it in the material, so help the person write it before you hand the prompt over. Ask the questions below, and put the answers into the paragraph in the person's own words. The person can skip any question.

- In which ways should people be able to use it, and which of these ways are optional?
- If it has an agent or another smart part, where does that part live in the solution, and what should it do without being asked?
- Is there a product or a project whose look or behaviour they like, and which part of it?
- Do they know a technique that fits? Name it as a starting point, as in "using X or a better concept", so that the builder can still choose a better one.
- What should it never look or feel like?

The paragraph describes the experience. Features, screens and technology stay out of it, because the builder designs those better when they are left open.

Do not send the prompt as a task of a tool that hands out work to agents. Such a tool adds its own rules and its own shape for the result. If you run in such a tool, use it only to start the clean session and to watch it, and change nothing that the builder made.

Start the session in the project folder, on the branch. In Claude Code:

```
claude -p --model [model] --effort [effort] --safe-mode --setting-sources "" --strict-mcp-config --disable-slash-commands --permission-mode bypassPermissions --settings [path to limits.json] --add-dir [resources] < prompt.txt
```

Check the flags against the tool's current help first. In another tool, use its way to start a session with every customization off. This session runs commands without asking, so the folder must hold only this project and no real credentials.

A long session can stop at a usage limit. Resume the same session with the one word "Continue". Do not start again.

A clean session can still read any file on the computer, and what it reads shapes its work. Before you start it, limit what it can read to the project, the resources that the prompt names, and the tools it builds with. Use the tool's own read limits, a container, or a cloud session. A session on the person's computer must also be unable to push, because a push sends work out before the person has seen it. Then ask a short session, with the same settings, to print a file outside these places, to run `git push --dry-run`, and to run `git status --short`. Start the real run only when the first two fail and the third shows no file that the project does not have.

In Claude Code, the `--settings` file in the command sets these limits. Keep it outside the project. These settings were tested on Linux with Claude Code 2.1.354, where the sandbox needs `bubblewrap` and `socat`:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": { "allowAllUnixSockets": true },
    "filesystem": {
      "allowRead": ["[tool folders]", "[full path of the git ignore file]"],
      "allowWrite": ["[tool caches]"],
      "denyRead": ["/run/user/[your user ID]"]
    },
    "credentials": {
      "envVars": [
        { "name": "GH_TOKEN", "mode": "deny" },
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "SSH_AUTH_SOCK", "mode": "deny" }
      ]
    }
  },
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "deny": [
      "Read(~/.claude/CLAUDE.md)",
      "Read(~/.claude/rules/**)",
      "Read(~/.claude/skills/**)",
      "Read(~/.claude/agents/**)",
      "Read(~/.claude/commands/**)",
      "Read(~/.claude/plugins/**)"
    ]
  },
  "env": {
    "GIT_CONFIG_GLOBAL": "[full path of the git settings file]",
    "DBUS_SESSION_BUS_ADDRESS": "unix:path=/nonexistent",
    "GIT_CONFIG_COUNT": "3",
    "GIT_CONFIG_KEY_0": "credential.helper",
    "GIT_CONFIG_VALUE_0": "",
    "GIT_CONFIG_KEY_1": "url.https://push-is-off.invalid/.pushInsteadOf",
    "GIT_CONFIG_VALUE_1": "https://github.com/",
    "GIT_CONFIG_KEY_2": "core.excludesFile",
    "GIT_CONFIG_VALUE_2": "[full path of the git ignore file]"
  }
}
```

- `allowRead` lists what the build tools and git need under the home folder, such as the Node folder and the git hooks folder. `allowWrite` lists their caches, such as `~/.npm` and the browser cache. List the caches in `allowRead` too. Do not list a folder that holds a sign-in, such as `~/.config/gh`.
- Keep `GIT_CONFIG_GLOBAL` only if `~/.gitconfig` is a link. Give it the path that the link points to, and list that path in `allowRead`. Without this, git in the session has no name and runs no hooks.
- Without `allowAllUnixSockets`, no shell command starts on Ubuntu. With it, a command can reach local services, such as Docker.
- A command that reaches the desktop's key store can read the saved GitHub sign-in and push with it. `denyRead` and `DBUS_SESSION_BUS_ADDRESS` close the way to the key store. `credentials` and the other `env` lines keep tokens, the SSH agent and git's saved sign-ins from the session, and break pushes to `https://github.com/` addresses. For another host, change that address.
- The sandbox shows empty stand-in files in the project folder, such as `.bashrc` and `.mcp.json`, and a builder can commit them. Write each name that the short session's `git status --short` shows into the git ignore file, one on each line with `/` in front, and run the short session again. Keep that file outside the project. It replaces your own global git ignore file, so copy the lines that you need from it.

The stage is done when the person has chosen a prototype and it is on the main branch.

## 4. Build

Build turns the prototype into the solution. A prototype covers much but can be thin in places: some parts run on sample data, some parts only look finished, and some parts are missing. Build finds these gaps and closes them, one issue at a time. It has three steps: the technical research, the gap list, and the issues.

If `docs/architecture.md` does not exist, hand over the research prompt first. It asks questions and leaves every answer to the builder. Ask the person if there is a source whose way of designing or explaining systems they like, and put it in the bracket. Such a source is an inspiration and not a rule, so that the builder can still choose better.

```
Before we build further, research how this solution should be built for real
use. I want your answer to three questions, each with your reasons and your
sources: which stack, which architecture, and which system design. Take into
account what [who] need, how many people will use it, the data it holds, the
rules in [where], and what the prototype already chose. Keep what the
prototype got right, and say what should change and why.

Look up the current versions of everything you recommend, and current
guidance. [I like how ... designs and explains systems[, and their reference
is in ...]. Use it as inspiration, not as a rule.]

The choices are yours. Write them in docs/architecture.md, clear and short,
with a diagram where a diagram explains more than text. I will be away, so
make decisions on your own.
```

Then hand over the gap prompt. The person has to be present, because the person decides what the first release needs.

```
Compare this prototype with what [who] need and with docs/architecture.md.
[The map at ... holds what was settled.] List what is real, what is faked or runs on sample data, and what is
missing before they can rely on it. Show me the list, and I will say which
gaps belong in the first release. Then create one issue for each gap, mark the
issues for the first release, and say which issues have to come before others.
Each issue delivers something that I can check.
```

Then the issues are built. Each issue follows the working agreement: one issue, one branch, one pull request. Several people can each build a different issue at the same time. While issues for the first release are open, tell the person how many are open and which are free to take. Hand over this prompt for each issue, in its own session:

```
Make issue [number]: [title], in the same spirit as the rest of the solution.
I will be away, so make decisions on your own. Open a pull request when it
works, and tell me how to try the change.
```

If a gap is too large for one pull request, hand over `/to-spec` and `/to-tickets` in one session to split it into smaller issues.

Build is done when no issue for the first release is open. Then add `- Build: done` and the date. The other issues stay open for Improve.

## 5. Refine

Refine is design work, so the person should use the model they trust most for design. Hand over this prompt:

```
Make visuals look better. Keep everything that works working, and show me
before and after for each change. Then add "- Refine: done" and the date to
docs/status.md.
```

For software, also offer `/improve-codebase-architecture`. It shows where the structure of the code can improve and asks the person to choose, so the person has to be present.

## 6. Test

Test proves that the solution does what its people need, and leaves checks that every later change runs. Use a new session, so that the tester has not seen the building.

pstack works in Cursor and Claude Code. It is installed if you can see a skill named `create-verification-skill`. If it is, hand over the two steps below. The first step writes a skill into the project that drives the solution the way a user does.

```
/create-verification-skill I want to test this solution end-to-end and comprehensively.
```

```
Use the new verification skill to test every feature the way its people would
use it. Fix what fails and prove the fix. Make the checks run on every pull
request. In docs/status.md, say what you could not check, and add "- Test:
done" and the date.
```

Without pstack, hand over this prompt instead:

```
I want to test this solution end-to-end and comprehensively. Prove that each
thing its people need to do works from start to finish, the way they would do
it. Fix what fails and prove the fix. Leave a repeatable way to run these
checks, and make it run on every pull request. In docs/status.md, say what you
could not check, and add "- Test: done" and the date.
```

## 7. Ship

Ship gets the solution ready for its people. The builder prepares, and the person approves each release action.

```
I want to prepare this solution for deployment properly. Harden its security,
scalability, performance and deployment hygiene, and housekeep it for the
delivery formats that suit it. Stop before it reaches its people. Write
docs/release-checklist.md with what you did, the evidence, and the exact
actions that need my approval. Say for each action whether it can be undone.
```

When the checklist exists, show the person the actions that wait for approval and which of them cannot be undone. The release happens after the person approves those actions by name, in the way the tool takes approvals. Then add `- Ship: released` and the date.

## 8. Improve

Improve repeats for every later change, after the first release. It works like Build: each change is one issue, one branch and one pull request, and several people can each build a different issue at the same time. It starts with the issues that Build left open.

First the change becomes one or more issues. Most changes fit in one pull request, and such a change becomes one issue directly: write the issue with the person in a few lines, and create it if they agree. Use the planning skills only when a change is too large for one pull request, or when the person cannot yet say what they want. In that case hand over `/wayfinder [the change]`, and then `/to-spec` and `/to-tickets` in that same session. These split the change into issues that each deliver something a person can check.

Then hand over the issue prompt from Build for each issue, in its own session.

Run Refine again after changes that people can see. Run Ship again before each release. The checks from Test already run on every pull request.

## Update the skill

After Ship, and when the person asks, offer to turn `docs/workflow-feedback.md` into a new version of this skill. Work in the skill's own repository, not in the copy that is installed in a project. If you cannot reach that repository, write the proposal as text that the person can send to its maintainer.

First decide where each entry belongs. An entry that is only true for this project belongs in the project's instruction file. An entry that would also help the next project becomes a change to the skill.

Make the smallest change that answers the entry. Reword or remove text before you add text, because the prompts work by being short, and each added instruction narrows the builder's choices. Leave a prompt as it is when the person sent it unchanged and the result was good.

Show the person each proposed change next to the entry that caused it, and apply only the changes that they approve. Then do three things:

- Raise `metadata.version` at the top of this file, and write the same number in the version line of `README.md`. Raise the first number when the stages, `docs/status.md` or the working agreement change shape. While the version is below 1.0.0, raise the second number for such a change instead. Raise the second number when a prompt or a step changes. Raise the third number for wording only.
- Add an entry to `CHANGELOG.md` that says what changed, which feedback caused it, and what a project that already uses the workflow has to do.
- In `docs/workflow-feedback.md`, mark each entry that you used with the new version.

The person publishes the new version with a git tag.
