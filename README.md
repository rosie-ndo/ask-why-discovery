![Ask why discovery](docs/cover.svg)

# Ask why discovery

A Claude skill for business analysts, product owners and anyone who receives requests. It asks the questions a senior BA would ask before agreeing to build anything, so you solve the real problem, not just the one in the email.

## The problem it solves

Requests arrive as solutions: "we need a report", "add a button", "build us an app". Build exactly what was asked and you often find out later it did not fix the problem. The usual causes:

- the real goal was never asked about,
- the people affected were not all considered,
- the current workaround was not understood,
- nobody agreed how success would be measured.

## What it does

- Separates what was asked for from what the person is trying to achieve.
- Asks three to five open questions at a time, covering goal, people, today's process, cost, rules, success and exceptions.
- Keeps asking why until it reaches a business outcome or a rule, then stops.
- Challenges assumptions politely: assumed solution, scale, cause or data.
- Ends with a discovery summary: the problem, who it affects, why it matters, what success looks like, open questions and broad options.

Two ways to use it:

- **Interview me:** answer its questions yourself, round by round.
- **Prepare me:** get a question list before a meeting with a stakeholder.

See a full before and after in [examples/safety-training-report.md](examples/safety-training-report.md). A request for a report turns into a need for one reliable record and an early warning.

## Works well with

[User story and AC writer](https://github.com/rosie-ndo/user-story-ac-writer). Use this skill to find the need, then that one to write the stories.

## Decisions I made

- **No solutions until the problem is agreed.** Most requests arrive as a solution. Designing too early is the most common reason a build misses the real need.
- **Three to five questions per round.** A long questionnaire gets short answers. A few good questions get real ones.
- **Stop asking why at a business outcome or a rule.** Asking why forever annoys people. Three or four levels is usually enough.
- **"Change the process, not the system" is always an option.** Sometimes the best answer is not to build anything.

## Limits

- It is only as good as the answers it gets. If the person answering does not know, it records an open question rather than guessing.
- It does not replace talking to the people affected. Use "Prepare me" mode to get ready for that conversation.
- It does not write requirements or designs. Hand its summary to the [User story and AC writer](https://github.com/rosie-ndo/user-story-ac-writer) for that.

## Install

### Claude Code

Copy the `skills/ask-why-discovery` folder into your personal skills folder:

- Windows: `C:\Users\<you>\.claude\skills\`
- Mac or Linux: `~/.claude/skills/`

Then tell Claude something like "my manager wants a new dashboard, help me work out what they really need".

### Claude.ai or the Claude desktop app

Zip the `ask-why-discovery` folder, then upload it under **Settings**, **Capabilities**, **Skills**.

## Licence

MIT. Use it, change it, share it.
