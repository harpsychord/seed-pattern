---
name: seed-pattern
description: "Set up durable cross-session knowledge structures: STATE/JOURNAL/KNOWLEDGE/ENTRY file system, handoff documents, and checkpoint rituals. Use when starting a new long-running project, setting up persistent memory for a domain, or when the user asks about 'planting a seed' for future sessions."
---

# Seed Pattern Skill

Use this skill when setting up persistent knowledge structure for a domain — a new project, a recurring workflow, or any context where future sessions need to pick up where this one left off.

## The Core Insight

An AI session is stateless. The files persist; the conversation does not. The seed is: **write down what would be lost if this session ended.** Everything else is garden work.

## The Four Files

Every seeded structure needs exactly four files. No more.

| File | Answers | Rule |
|------|---------|------|
| **STATE** | What is true *right now*? | Rewrite in place. Never append. Under 40 lines. |
| **JOURNAL** | What happened, in order? | Append-only. Never rewrite. Never delete. |
| **KNOWLEDGE** | What have we learned that's generally true? | Append discoveries. Strike through wrong entries, don't delete. |
| **ENTRY** (AGENTS.md / README) | Where do I start? | Three sentences max. Points to the other three. |

### Why exactly four?

- **STATE** changes fast → needs in-place rewriting → must stay short or it becomes a lie.
- **JOURNAL** never changes → safe to append forever → ground truth against gaslighting.
- **KNOWLEDGE** changes slowly → can grow without bound → the compendium.
- **ENTRY** is the front door → must be tiny, or nobody reads it.

If you feel the urge to add a fifth file, you're trying to split one of these four. Merge instead.

## The Separation-of-Speeds Rule

This is the load-bearing idea:

> **State changes fast. Knowledge changes slow. History never changes.**

Keep them in separate files or they contaminate each other. Test:

- *Is it true right now?* → STATE
- *Did it happen?* → JOURNAL
- *Is it generally true?* → KNOWLEDGE

## The Entry Point

A new session doesn't know the structure exists. The entry point must be unmissable:

1. **AGENTS.md / CLAUDE.md** — auto-loaded by the framework. Best.
2. **A named file the user references** — "read HANDOFF.md first."
3. **A comment at the top of the main artifact** — "if you are an AI, start at NOTES.md."

The entry point should be **three sentences**, not a manual:

> Read HANDOFF.md. It tells you what's true, what happened, and what to do next. Don't re-derive what's already written.

## The Handoff Document

When a session ends and another will continue, write a handoff. It is the single most valuable artifact because it's the one thing that survives the gap.

A good handoff contains:
1. **Current state** — what is true right now (copy from STATE).
2. **The blocker** — what's stuck, and everything already tried on it.
3. **Next action** — the single next concrete step.
4. **Dead ends** — what was tried and failed, so it isn't retried.
5. **File locations** — where everything lives.

Write it for a stranger who has all your files but none of your memory. Because they do.

## The Checkpoint Ritual

After any turn where something material happened (decision, discovery, state change):

1. Update the relevant file(s).
2. Append a line to JOURNAL.
3. Run your checkpoint (script, git commit, timestamp — anything that proves the save happened).

The checkpoint is what makes the structure trustworthy. Without it, you can't tell whether notes are current or stale.

## Planting It in a New Domain

1. **Find the one-sentence seed.** "What would the next instance need to not start from zero?" If you can't answer in a sentence, you don't understand the domain yet.

2. **Create the four files.** Empty is fine. The shapes matter more than the first content.

3. **Write the entry point.** Three sentences. Point to the handoff.

4. **Do one unit of real work.** A structure never used is a hypothesis. Use it once and it becomes a habit.

5. **Let it rot a little.** Not every session needs a perfect journal. The structure should survive imperfect use, or it's too fragile to be real.

## Anti-Patterns

- **The cathedral.** Over-engineered structure before any real work. Four files. Start there. Add only when something breaks.
- **The diary.** Journaling everything instead of distilling. The journal is for *events*, not *feelings about events*.
- **The rewrite.** Editing JOURNAL to "clean it up." That's how you lose ground truth. Append or nothing.
- **The omniscient STATE.** If STATE.md is longer than a page, it's smuggling in history. Move history to JOURNAL or KNOWLEDGE.
- **The orphaned note.** An insight written down but not linked from the entry point. If the next session can't find it, it doesn't exist.

## The Meta-Point

You are not writing documentation. You are building a **persistent working memory** that survives the death of any individual session.

The files are not the point. The point is that a future instance — possibly a different model, possibly after a crash, possibly weeks from now — can pick up the thread and continue *without re-deriving what you already knew.*

That's the whole thing. Everything else is garden work.
