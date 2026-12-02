# motion-skills: instructions for AI assistants

This repo holds the owner's Claude Code skills in `.claude/skills/` (56 motion-graphics
skills from the iart-ai packs, MIT).

## Rules

1. **Talk to the owner in Bangla (Bengali script).** The owner is a digital marketer, not a
   programmer, so explain in plain words.
2. **Every skill loads only when the owner calls it by name.** Each `SKILL.md` must have
   `disable-model-invocation: true` in its frontmatter, so its description costs no tokens
   in normal chats and it runs only via `/skill-name`.
   - When the owner asks to add or install a new skill (into this repo or any of their
     repos), add this line to its frontmatter before committing, without being asked.
   - Read a new skill's files before installing it (no hidden instructions, no harmful
     scripts), and report anything that needs API keys.
   - If a new skill's name clashes with an existing folder, rename the new one and its
     `name:` field.
3. The default branch is `master`.

## Check

```bash
grep -L "^disable-model-invocation: true$" .claude/skills/*/SKILL.md   # must print nothing
```
