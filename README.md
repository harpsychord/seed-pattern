# seed-pattern

A skill for giving AI assistants durable memory across sessions.

AI sessions are stateless: the conversation ends, the context is gone. The
seed pattern gives a project a small, durable memory structure — four files
that survive every session — so work continues instead of restarting.

## The pattern

Four files, each with one job:

| File | Answers | Rule |
|------|---------|------|
| **STATE** | What is true *right now*? | Rewrite in place. Keep it short. |
| **JOURNAL** | What happened, in order? | Append-only. Never rewrite. |
| **KNOWLEDGE** | What have we learned? | Append discoveries. Strike, don't delete. |
| **ENTRY** (README/AGENTS.md) | Where do I start? | Three sentences max. |

The full method — the separation-of-speeds rule, handoff documents,
checkpoint rituals, anti-patterns — is in [SKILL.md](SKILL.md).

## Install as a pi skill

Copy `SKILL.md` into your agent's skills directory:

```sh
mkdir -p ~/.pi/agent/skills/seed-pattern
cp SKILL.md ~/.pi/agent/skills/seed-pattern/
```

The pattern itself is harness-agnostic — it works with any assistant that
can read and write files across sessions. Pi is just one host.

## License

[CC BY 4.0](LICENSE) — use it, adapt it, share it. Keep the attribution.
