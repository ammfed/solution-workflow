# Changelog

Each entry says what changed and what a project that already uses the workflow has to do.

## 0.5.0

Cause: a person filled in the Prototype prompt for a project and asked for five things that the prompt did not say. The changes follow Anthropic's prompting guidance for Claude Fable 5.2 and Claude Opus 5.6.

### What changed

Changes 1 to 5 are in the Prototype prompt. Changes 6 to 8 also reach other stages.

1. **Earlier attempts stay out.** The builder learns from the resources how the people work. It carries over nothing from an earlier design, prototype or plan, unless the prompt names that work and its use, such as a visual reference. The rule holds its own exception, because the guidance found that a model follows an exception better when it is part of the rule.
2. **ISO standards.** The builder finds the ISO standards that apply, applies them to the part that people use, and designs the boundary so that the rest can meet them later. It lists each standard in `docs/decisions.md`. It does not call the solution compliant or certified.
3. **A look made for its people.** The prompt asks for design choices that come from the people's work. It also names a few looks that mark a generated app. The guidance found that a general request such as "do not look generic" only moves a model from one default look to another, and that a list of named patterns works.
4. **Plain words in the solution.** A new paragraph says how the labels, the messages and the agent's replies read: plain words, the people's own terms, one word for one thing, the main point first. The paragraph covers the solution only. It is not a style rule for the builder's own messages or for the documents, because the guidance found that such a rule makes writing stiff when it has no scope.
5. **The builder checks its work against the prompt** before it finishes, and saves the paragraphs about the look and the words in `docs/experience.md`.
6. **Later stages follow the same choices.** The research prompt in Build takes the standards from `docs/decisions.md` into account. The Refine prompt and the working agreement say that `docs/experience.md` covers how the solution looks, feels and reads.
7. **Official guidelines are named, and a conflict has an answer.** The Prototype prompt has a bracket that names the official guidelines. Where a guideline and the prompt differ, the builder follows the guideline and records the difference. The person can name an exception. The guide reads the guidelines first and shows the person each difference, because the builder cannot ask. Cause: an official guideline and the person's prompt asked for different things, and the prompt did not say which one wins.
8. **The people who approve the release come in early.** The guide asks before Prototype who must approve the solution, such as a security team or an IT department, and gets their requirements form into the resources. The question about limits now names sign-in and the place where the data and the AI model run. The research prompt in Build and the Ship prompt each have a bracket for these people and their requirements. After the research, the guide tells the person to request what takes time, such as hosting and sign-in. Cause: a colleague's account of a security and IT review, and a security form that shapes the design.

The guide asks four more questions before Prototype: which earlier work the builder may use, which standards and guidelines apply, who must approve the release, and in which languages people read the solution.

### Also in this version

Cause: an audit of version 0.3.0 and of a Prototype prompt that a person filled in and extended.

1. **Install check.** The guide now also looks for the skill file, and then asks the person. Some tools hide a skill that only a person can start, so the old check reported "not installed" in Claude Code. The same check now applies to pstack. The guide also says that the person types each `/name` step.
2. **The person's taste is kept.** The Prototype builder saves the person's words in `docs/experience.md`. The working agreement and the Refine prompt point to that file.
3. **Discover feeds Prototype.** The Prototype prompt has a bracket for the map that Discover produced.
4. **Approval in advance.** The working agreement allows an action that the person approved in advance for the task. The guide asks for that approval when a prompt says "I will be away".
5. **Status lines from the guide.** A line that the guide adds gets its own small pull request, because the main branch is protected.
6. **`docs/status.md` holds only stage lines.** Test now creates an issue for each thing that it could not check.
7. **The board is optional.** Prepare creates a board only if the team wants one.
8. **Splitting a large gap.** The builder reads the issue before `/to-spec`, because `/to-spec` works only from the current conversation.
9. **Facts and methods.** The guide adds facts that the builder cannot find. It does not add methods.

Two changes to the Prototype prompt go beyond the nine above. Both come from text that the person had to add by hand:

- The prompt states the scope: a first version to build on, not throwaway code, with thin parts allowed behind a real experience.
- The builder uses the solution itself before it finishes, and reports which parts run on sample data.

One more change divides the technical choices between Prototype and Build:

- The Prototype builder chooses the stack of the part that people use, for real use, and records it in `docs/decisions.md`. It keeps everything else thin behind one clear boundary.
- The research prompt in Build covers what is behind that boundary. It checks the prototype's choice and does not decide it again.
- The guide asks for known limits on the technology before Prototype, because a limit that the builder learns later can force a rebuild.

### What a project that already uses the workflow has to do

- In `AGENTS.md` or `CLAUDE.md`, add "unless that person approved it in advance for the task" to the sentence that starts with "Ask a person before you do one of these".
- In the same file, add the paragraph about `docs/experience.md` from the working agreement.
- Create `docs/experience.md` from the Prototype prompt that was sent, in the person's own words. Include how the solution should look and how its words should read.
- Add to `docs/decisions.md` the standards that the solution must follow, with what it already does for each and what waits for later.
- Move any free text out of `docs/status.md` into issues.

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
