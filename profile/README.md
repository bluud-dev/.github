# Bluud

The memory layer for your AI agents.

## What Bluud Is

AI coding agents are extraordinary. They're also profoundly forgetful.

Every session starts from zero. Your rules, your architecture decisions, the coding conventions you spent a week establishing — gone at the end of every conversation. The agent that helped you build something complex last Tuesday arrives today as a complete stranger to the project.

That's the problem Bluud fixes. Not by making agents smarter — they're already impressive. By giving them a place to remember.

Bluud is cloud-based agent memory infrastructure. It gives your AI agents a persistent, structured memory of your project that survives across sessions, tools, and machines — and updates itself automatically as you work.

> Before Bluud, every session starts with an *introduction*.
> After Bluud, every session starts with a *continuation*.

## How It Works

Bluud installs a skill into your AI tool — a single `npx bluud` command is all it takes. After that, two things happen on their own:

- At the start of every conversation, your agent automatically pulls your project's memory from Bluud and loads it into context. Before you type your first message, your agent already knows your project.
- When a session produces something worth keeping — a new decision, a resolved ambiguity, a changed rule — the agent pushes a precise update back to Bluud. Silently. In the background. Without asking.

The memory itself is plain Markdown. Human-readable, universally understood by every AI model, and inspectable by you at any time from the Bluud dashboard. You can browse it, edit it, and restore any previous version. Nothing about your project's memory is hidden from you.

## What Bluud Is Built For

Bluud is built for developers who work with AI agents seriously — people who have accumulated project context that matters, who switch between Claude, Cursor, Copilot, Windsurf, or Gemini, and who are quietly tired of re-establishing everything from scratch every time.

It is also built for teams. When multiple people work on the same project, they add contributors to a shared Bluud project. Every member's agent — regardless of which tool they use — reads from and writes to the same memory. One version of project truth, shared across the whole team.

And Bluud hosts a free, community-driven skills repository: a public collection of reusable agent skills, workflow packs, prompt patterns, and memory templates contributed by developers, available to download and use at no cost, with no storage impact on any account.

## Documentation

`docs.bluud.dev` is the central source for everything official about Bluud — not a marketing page, not a help widget, a dedicated documentation domain where every piece of reference material has a clear, stable URL.

| Document | Description |
| --- | --- |
| [About](https://docs.bluud.dev/about) | The purpose, the identity, and how Bluud works. |
| [Changelog](https://docs.bluud.dev/changelog) | A precise record of every meaningful change to Bluud, in reverse-chronological order. |
| [API](https://docs.bluud.dev/api) | The complete reference for Bluud's REST API — authentication, memory operations, project management. |
| [Privacy Policy](https://docs.bluud.dev/privacy) | What data Bluud collects, how it's stored, and what your rights are. |
| [Terms of Service](https://docs.bluud.dev/terms) | The terms that govern your use of Bluud. |

If something about Bluud is official, it lives there.

## A Note on the Name

Bluud is infrastructure. It lives underneath the tools you already use, does its job without asking for attention, and disappears into the background once it's working. The name carries a similar logic — it doesn't explain itself, it doesn't try to sound like a product category. It's just the name, stated plainly, and left to become familiar.

---

Questions? Reach us at [hello@bluud.dev](mailto:hello@bluud.dev).
