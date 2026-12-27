# Changelog

Each entry says what changed and what a project that already uses the workflow has to do.

## 0.6.0

This version builds on 0.4.0. Version 0.5.0 was withdrawn, and its number is not used again.

Cause: a clean Prototype session that used the tested settings of 0.4.0 could push, because it reached the saved GitHub sign-in through the desktop's key store. The sandbox also showed empty stand-in files in the project folder, which a builder could commit.

- The Claude Code settings for the Prototype session now close the way to the key store, the SSH agent, token variables and git's saved sign-ins, and break pushes to GitHub.
- `~/.config/gh` is no longer in the example of readable folders, because it can hold a token.
- The settings give git an ignore file for the sandbox's stand-in files.
- The short session before the real run now also checks that a push fails and that `git status` shows no stand-in file.

Projects that already use the workflow: make the settings file for the next clean session again from this version.

## 0.4.0

- The Prototype prompt is now the only message of a clean session, which loads nothing else. The stage says how to start that session and how to resume it after a usage limit.
- The guide asks for the model and the effort, and gives each parallel run its own copy of the repository.
- The stage says to limit what the clean session can read, and to test the limit before the real run. It gives tested settings for Claude Code.

Cause: the same prompt gave a generic look as a task inside a tool that adds its own rules, and a better look in a clean session.

Projects that already use the workflow: change nothing.

## 0.3.0

- Build now starts with technical research. A builder answers three questions with reasons and sources: which stack, which architecture and which system design. It writes the answers in `docs/architecture.md`. The person can name a source that they like as an inspiration.
- The gap list now compares the prototype with `docs/architecture.md` as well.
- The working agreement has one new sentence: look up the current version and current guidance before you choose or upgrade a technology.

Cause: the prototype's stack and design were chosen in one go, and nothing checked them before the solution was built on them.

Projects that already use the workflow: add the new sentence to "How we work" in the project's instruction file. A project that is in Build or later can run the research prompt once to get `docs/architecture.md`.

## 0.2.0

- New stage, Build, between Prototype and Refine. A builder lists what the prototype fakes or lacks, the person chooses the gaps for the first release, and each gap is built as one issue, one branch and one pull request.
- Improve now reuses the issue prompt from Build and starts with the issues that Build left open.
- The stages after Prototype have new numbers: Refine is 5, Test is 6, Ship is 7, Improve is 8.

Cause: the first release was only a hardened prototype, because no stage before Ship built what the prototype left out.

Projects that already use the workflow: a project that has not started Refine needs no change, and the guide takes it to Build. A project that is past Build's place adds `- Build: done` and the date to `docs/status.md`, or runs the Build stage first.

## 0.1.0

First version.

- Seven stages: Prepare, Discover, Prototype, Refine, Test, Ship, Improve.
- A working agreement that Prepare adds to `AGENTS.md` or `CLAUDE.md`.
- `docs/status.md` records each finished stage.
- `docs/workflow-feedback.md` records the person's feedback on each stage. After Ship, the guide turns it into a proposed update of the skill.

The version stays below 1.0.0 until the workflow has run on a real project from Prepare to Ship.
