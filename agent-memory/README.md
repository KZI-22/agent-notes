# How Mainstream Agents Design Memory: Muse, Hermes, and Claude Code

<div align="center">

**English** | [简体中文](README.zh-CN.md)

</div>

This post rounds up my recent reading on how the major agents design their memory, plus a few thoughts of my own from building agents. The three I'll cover are Muse, Hermes, and Claude Code.

## Muse

First, Muse — the personal agent that's been everywhere lately. Meta released it on September 8, 2026, built around a personal agent with a 7×24 cloud computer for every user. Ten days after launch it hit #1 on the US App Store free chart, passing ChatGPT, and kicked off a wave of personal-agent products. In China, ByteDance has Xiaodou, and JD and Ant Group reportedly have their own in the works.

Muse's memory is a three-layer pyramid. The top layer is the conclusion layer, MEMORY.md: only durable facts, preferences, and decisions, injected into context as a snapshot at the start of every conversation, alongside standing files like SOUL.md, IDENTITY.md, and USER.md, plus an alignment synthesis. When Muse decides something in a conversation is worth remembering, it writes it directly into MEMORY.md with file tools. The middle layer is daily notes, ~/memory/YYYY-MM-DD.md, which store the full story and claim metadata so nothing is lost. The bottom layer is the raw conversation record — the finest-grained source, and what background consolidation and memory tracing actually read.

Background consolidation runs on two tracks, both reading the raw record and updating the daily notes and MEMORY.md together, generally leaving SOUL.md alone. One is an hourly check: it consolidates only when there's a new signal, otherwise it skips. Its job is to backstop long conversations, so transcripts don't pile up and memory doesn't go stale. The other is a silent-period wrap-up: after a substantial conversation goes quiet, it does one episode-level consolidation, at most a few times a day, so short conversations still land in memory promptly. Together they cover both cases — you never chat so long that nothing gets recorded, and you never wait forever for a quiet moment. There are also relationship pages and similar files for archiving.

On top of that there's Dreaming, which runs nightly. It writes a daily review (~/dreams/YYYY-MM-DD.md), maintains the alignment synthesis (ALIGNMENT_SYNTHESIS.md), and tracks repair threads. It distills relationships and state rather than facts, so it doesn't write MEMORY.md directly, but it's injected at the start of the next conversation and shapes how Muse works with you. When recall is needed, Muse retrieves through memory_search (locate), memory_get (expand), and memory_explain (trace the source); results come back as fragments, which is how it controls cost. Background writes don't take effect in the current conversation — they only come in with the next injection.

## Hermes

Next, Hermes, the open-source personal agent built around self-evolution, which came out much earlier. Its memory design is far more minimal. Hermes gets a memory-management tool, and during a conversation, if it decides something is worth recording, it writes it synchronously into memory.md in real time. Alongside MEMORY.md sits USER.md, which stores the user profile — identity, preferences, communication style — capped at 1,375 characters. The two files are budgeted independently, and any given fact goes into exactly one of them. Within a session, once the conversation reaches 10 or more turns, a background memory-consolidation task also fires, writing into memory.md. On the self-evolution side, it's rule-based too: once tool iterations reach 15 or more, Hermes forks a thread to review its skills, which may update an existing skill or write a new one.

Worth noting: to keep memory.md from growing without bound and blowing up the context, Hermes caps it at roughly 2,200 characters — about 800 tokens in Latin text, and since Chinese runs roughly one token per character, around 2,200 tokens for pure Chinese. If a write would exceed the cap, it returns the current memory.md and its character count and lets Hermes decide what stays and what goes.

## Anthropic / Claude Code

Finally, the memory architecture Anthropic published on November 6, 2026. It's a pyramid like Muse's, but with one more layer. The bottom layer is transcripts: the full conversation, tool execution traces, and results, kept for the agent to reference. Above that are memory notes, essentially a distillation of the raw conversations. Above that — second from the top — are memory representations, mainly a wiki: a set of interlinked pages that organize scattered notes into a navigable knowledge map. The topmost, most refined layer is memory.md, injected into the agent's context as injected context.

The most interesting part of Anthropic's write-up is how it gets the agent to write memory. Anthropic argues that as models improve, we no longer need heavy, redundant memory-writing rules that "constrain" the model. Give the model eyes and a manual — let it see the memory files and what each is for — and it will decide for itself what to write and what to discard. The results are actually better.

## The common thread

Reading across these mainstream agents, one common thread is hard to miss: no matter how complex and refined the memory design, what gets injected into context is always the most distilled, and relatively smallest, slice. On top of that, both Hermes and Claude Code cap the length of the injected memory.md. For Muse, so far, no public statistics suggest its memory has a hard size limit.

---

[← Back to all notes](../README.md)
