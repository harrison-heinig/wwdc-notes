# Skill Conventions

Shared behaviors for `.agents/skills/*` in this repo.

## Instruction Precedence

1. `.agents/standards/*` — shared policy for note format and workflows
2. Nearest `AGENTS.md` — area-specific rules (if nested files are added later)
3. Root `AGENTS.md` — repo-wide context

If two files conflict, prefer the narrower scope only when it is clearly a local override; otherwise flag the conflict.

## Pre-Flight

Skills that write or edit session notes must:

- Read `.agents/standards/notes-format.md` before drafting.
- Identify whether the target file is a placeholder or an existing note.
- Check reference notes listed in root `AGENTS.md` for style.

## Post-Flight

After editing a note:

- Confirm placeholder text was removed (if completing a stub).
- Confirm `@Contributors` has a real GitHub handle (not the template stub).
- Confirm image references match actual file names (no spaces).
- Prefer Xcode Documentation Preview or a local DocC build when verifying formatting.

Read-only skills (summarize, review) skip verification.

## Documentation Check

| Change | Update |
|--------|--------|
| New note structure convention | `.agents/standards/notes-format.md` and root `AGENTS.md` |
| New build or deploy step | Root `AGENTS.md` |
| Skill behavior change | That skill's `SKILL.md` |

Do not rewrite unrelated documentation for routine note work.
