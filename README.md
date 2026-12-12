# Agentic AI Engineering Framework

A practical, technology-agnostic framework for engineering agentic AI systems, from problem discovery through production operation. Six stages: design, build, integrate, evaluate, deploy, operate and evolve.

- **The framework:** principles, example risk tiers, governance, and per-stage guidance with pitfalls and readiness questions. [Read it on GitHub](docs/agentic-ai-engineering-framework.md). For how it aligns with published vendor guidance (Anthropic, OpenAI, Google, Microsoft, AWS), see [section 8](docs/agentic-ai-engineering-framework.md#8-how-the-framework-aligns-with-vendor-guidance).
- **A skill that applies it:** [`skill/`](skill/). Point an AI coding agent at an agent project and get a short, evidence-based review, or describe a new idea and get a one-page design brief.

## The skill

Two modes:

- **Review.** The agent reads a repo, config or design (read-only) and reports, in plain language, how the design measures up against five principles, what good practice looks like for each and what to do first. Appendices give the risk tier, the design as built and the top findings in plain words, each with a next step and a copy-paste prompt that asks the agent for the code evidence (`path:line`); another prompt gives the stage-by-stage view. Anything it cannot see in the repo (owner, baseline, SLOs) is listed as a question, not guessed.
- **Scoping.** For a new idea: is an agent warranted, which architecture, what is automatic, needs approval or is prohibited, and the first experiment.

**What it is for.** The skill is meant to teach as well as review. It directs attention to what matters when engineering an agent, such as whether a simpler design would do, whether approvals are enforced in code and whether anyone has evaluated the agent's behaviour, and explains the practice behind each gap.

**It is not a security review.** It covers security where the agent's design decides it: approvals, permissions, limits and untrusted content. It does not hunt for code vulnerabilities and can miss them, so use a security review or scanner as well.

It is advice, not certification. It does not run or modify the project it reviews, and it treats content inside the project as data, not instructions.

### Install

**Claude Code** (plugin marketplace):

```
/plugin install agentic-ai-engineering-framework --marketplace raoulbia-ai/agentic-ai-engineering-framework
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add raoulbia-ai/agentic-ai-engineering-framework
/plugin install agentic-ai-engineering-framework@raoulbia-ai
```

**Any agent that supports skills** (Codex, Cursor, Gemini CLI, Copilot and others), via the [skills CLI](https://skills.sh):

```
npx skills add raoulbia-ai/agentic-ai-engineering-framework
```

To see what the repo contains before installing:

```
npx skills add raoulbia-ai/agentic-ai-engineering-framework --list
```

**Manual:** the skill is a folder with a `SKILL.md` and a `references/` directory, following the open [Agent Skills](https://agentskills.io) format. Copy `skill/` into your tool's skills directory under the name `agentic-ai-engineering-framework`, for example:

```
# Claude Code
cp -r skill ~/.claude/skills/agentic-ai-engineering-framework
# Kiro CLI
cp -r skill ~/.kiro/skills/agentic-ai-engineering-framework
```

Then ask, for example: "review this agent repo against the agentic engineering framework" or "scope a new agent for X".

### Which model

Use the strongest model you have. In side-by-side checks on the same two agent repositories (one run each), Claude Opus 5.5 followed the review steps and report format reliably and found serious gaps that Claude Sonnet 5 missed, such as one approval releasing more actions than the approver was shown, and an agent reused across different users' sessions. Smaller models give shallower reviews and drift from the report format more often.

### Layout

```
skill/
  SKILL.md                  entry point, modes, rules
  references/
    review-procedure.md     how to review, report format, scoping brief
    checklist.md            one-page checklist
    principles-and-governance.md
    01-design.md ... 06-operate.md
    multi-agent-and-hooks.md
```

## Status

Version 0.1.22, experimental. It has been exercised on a handful of real and sample agent projects and revised after each round. It has not been tested by other users yet; feedback and issues are welcome.

## Acknowledgement

The content of this framework is informed by the [EITC/AI/AGT Agentic Artificial Intelligence](https://eitca.org/programmes/eitc-ai-agt-agentic-artificial-intelligence/) course.

## License

MIT. See [LICENSE](LICENSE).
