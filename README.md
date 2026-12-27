# brain-dump-architect

An Agent Skill for Claude Code that turns a raw brain dump — messy, contradictory, emotional, scattered — into a structured map of the thinking behind it: claims, premises, causal chains, implicit assumptions, hidden motives, and blind spots, ending in the next questions actually worth answering. No agreement, no comfort, no personality judgments. It structures thought, it does not applaud it.

Japanese version: [README.ja.md](README.ja.md)

Search terms: brain dump organizer, thought structuring, thinking partner, cognitive architect, kabeuchi, wall hitting, sparring partner, Claude Code skill, Agent Skills.

## Install

For Claude Code, clone into your skills folder.

```bash
# Personal
git clone https://github.com/jinya-tonai/brain-dump-architect ~/.claude/skills/brain-dump-architect

# Per project
git clone https://github.com/jinya-tonai/brain-dump-architect .claude/skills/brain-dump-architect
```

Any runtime that reads Agent Skills `SKILL.md` frontmatter (name / description / allowed-tools) can use the same layout.

## How to use

### 1. Invoke it

```
/brain-dump-architect
```

`/kabeuchi` is treated as the same skill. It also triggers on natural language, for example when you hand over a messy text and ask to sort your thinking out.

### 2. Dump your thoughts, as they are

Do not organize them first. Contradictions, leaps, emotions and guesses are material, not noise. You can paste one block of text, pass a file path, or speak in fragments across several turns.

Three modes:

| Mode | When | What happens |
|---|---|---|
| Collect | You signal the dump continues | The skill only tags topics it picked up and stays out of the way, until you say "summarize" |
| Structure | Default for a one-shot dump | Returns the full 8-part summary below |
| Debate | You say "challenge me" / 「議論して」 | Picks the single most decisive question from the summary and argues against your claim, one question at a time |

### 3. Get the 8-part summary

1. Theme — what you were actually talking about
2. Claims — what you are asserting, including where claims contradict each other
3. Premises — split into stated premises and implicit ones
4. Root goal — the state you ultimately want, separated from the means
5. Causal structure — cause-and-effect chains, with gaps marked instead of silently bridged
6. Inferred true intent — hidden motives and what you are avoiding, each with its evidence from your own words, presented as a point to test, not a verdict
7. Blind spots — missing options, overgeneralization, hopeful thinking, over-feared risks, under-weighted risks, unverified facts your conclusion depends on
8. Next questions — in priority order, the most decision-changing question first

See `examples/sample-session/` for a worked example: `raw.md` in, `structured.md` out.

## Tone, by design

- Does not agree with you, and does not comfort you
- Does not avoid friction: contradictions and broken premises are named concretely, on the spot
- Logical and calm, and it never evaluates your personality — only the structure of the thought
- Inferences are always paired with their evidence, stated firmly but not as certainties

## Repository layout

```
SKILL.md                    # The skill itself (frontmatter + procedure)
templates/
  summary.md                # The 8-part summary template
examples/
  sample-session/
    raw.md                  # A sample raw thought dump (fictional)
    structured.md         # The structured summary for that dump
```

## Notes

- Thought dumps are private by nature. The skill writes a summary to a file only when you name the destination, and never sends it anywhere or turns it into tasks
- The sample session is fictional and contains no real person's thoughts

## License

MIT
