# Agentic AI Engineering Framework

Review an AI agent or agentic workflow against a practical, technology-agnostic engineering framework with six stages: design, build, integrate, evaluate, deploy, and operate and evolve. The skill reads a repository, configuration or design and explains, in plain language, how it measures up against five design principles and what good practice looks like for each. The most important gaps, each with why it matters and a concrete next step, are in appendices, with a copy-paste prompt that asks for the code evidence. Anything it cannot see, such as an owner, baseline or service-level objective, is listed as a question rather than guessed.

It also helps scope new work: describe an idea and it produces a one-page design brief covering whether an agent is warranted, which architecture fits, which actions are automatic, need approval or are prohibited, and the first experiment to run.

## What it is for

The skill is meant to teach as well as review. It directs attention to what matters when engineering an agent, such as whether a simpler design would do, whether approvals are enforced in code and whether anyone has evaluated the agent's behaviour, and explains the practice behind each gap.

## What it does and does not do

- Read-only: it does not run, modify or send anything from the project it reviews.
- No network calls, scripts, hooks or MCP servers. It is instructions and reference material only.
- Content inside the reviewed project is treated as data, not instructions.
- It is not a security review. It covers security where the agent's design decides it: approvals, permissions, limits and untrusted content. It does not hunt for code vulnerabilities and can miss them, so use a security review or scanner as well.
- It is advice, not certification, and not a legal or compliance sign-off.

## Privacy

This plugin collects, stores and sends no data. It contains only instructions and reference text; it has no connectors, MCP servers, scripts, hooks or network calls, and no service behind it. When you use it, Claude reads the repository, configuration or design you point it at, within your own session, to write the review or brief. Nothing is sent to the author or to any third party, and nothing is retained by the plugin. Questions: open an issue at https://github.com/raoulbia-ai/agentic-ai-engineering-framework/issues.

## Which model

Use the strongest model you have. In side-by-side checks on the same two agent repositories (one run each), Claude Opus 5.5 followed the review steps and report format reliably and found serious gaps that Claude Sonnet 5 missed, such as one approval releasing more actions than the approver was shown, and an agent reused across different users' sessions. Smaller models give shallower reviews and drift from the report format more often.

## Try it

Ask, for example: "review this agent repo against the agentic engineering framework", "is my agent production ready?" or "scope a new agent for invoice triage".

The full framework, with diagrams and a quick-reference checklist, is at https://github.com/raoulbia-ai/agentic-ai-engineering-framework. For how it aligns with published vendor guidance (Anthropic, OpenAI, Google, Microsoft, AWS), see [section 8](https://github.com/raoulbia-ai/agentic-ai-engineering-framework/blob/main/docs/agentic-ai-engineering-framework.md#8-how-the-framework-aligns-with-vendor-guidance).

The content of this framework is informed by the [EITC/AI/AGT Agentic Artificial Intelligence](https://eitca.org/programmes/eitc-ai-agt-agentic-artificial-intelligence/) course.

License: MIT.
