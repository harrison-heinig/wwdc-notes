# WWDC Notes — Agent Context

## What This Project Is

WWDC Notes is a community-maintained documentation site for Apple WWDC session videos. Notes are written in Markdown with Swift-DocC directives, built into a static site, and published at [wwdcnotes.com](https://wwdcnotes.com/).

This is a **documentation repo**, not an app. Most work is writing or improving session notes, adding images, and opening pull requests.

## Repository Layout

```
wwdc-notes/
  Sources/
    WWDCNotes/WWDCNotes.docc/     DocC catalog — session notes live here
      WWDC25/                       Notes grouped by year
      WWDC24/
      Contributing.md               Human-facing contribution guide
      MissingNotes.md               Sessions without notes yet
    Sessions/sessions.json          Session metadata (used by generators)
    generate-metadata/              CI tool — regenerates contributor metadata
    generate-session-stubs/         Yearly tool — creates stub pages for new sessions
  Package.swift                     Swift package + DocC plugin
  NOTES_FORMAT_GUIDE.md             Detailed note-writing format reference
  .agents/                          Agent skills and standards
  .github/workflows/deploy.yml      Builds docs and deploys to GitHub Pages
```

## Session Note Conventions

Session files follow this pattern:

```
Sources/WWDCNotes/WWDCNotes.docc/WWDC{YY}/WWDC{YY}-{number}-{Session-Title}.md
```

Example: `WWDC25-315-Get-started-with-MLX-for-Apple-silicon.md`

Images for a session live in a folder with the **same name** as the note file (without `.md`).

### Placeholder Notes

Many sessions still contain stub content (`"No Overview Available!"`). When completing a note:

1. Remove the placeholder text and hero call-to-action.
2. Replace with real content following `.agents/standards/notes-format.md`.
3. Update `@Contributors` with the author's GitHub handle.

### Reference Notes

Use these completed notes as style examples:

| Session | Why it's a good reference |
|---------|---------------------------|
| `WWDC25-219-Meet-Liquid-Glass.md` | Key Takeaways + image grid, Presenter, `@Image` usage |
| `WWDC24-10068-Bring-your-Live-Activity-to-Apple-Watch.md` | Presenters, code blocks |
| `WWDC24-10121-Meet-the-Contact-Access-Button.md` | Timestamp links, tables, code blocks |
| `WWDC25-315-Get-started-with-MLX-for-Apple-silicon.md` | Recent complete note with structured sections |

## Build and Preview

Requires **macOS 14+** and **Xcode** (or Swift 5.10+ with DocC plugin).

```bash
# Preview a note in Xcode: open Package.swift, find the note, toggle Assistant Editor (⌃⌥⌘⏎)

# Build documentation locally (same as CI)
swift run generate-metadata
swift package --allow-writing-to-directory ./docs \
  generate-documentation --target WWDCNotes \
  --disable-indexing \
  --transform-for-static-hosting \
  --output-path ./docs
```

CI runs `generate-metadata` and `generate-documentation` on every push to `main`, then deploys `./docs` to GitHub Pages.

## Agents

| Resource | Purpose |
|----------|---------|
| `.agents/README.md` | Overview of the agent directory |
| `.agents/standards/notes-format.md` | Required note structure and DocC conventions |
| `.agents/standards/skill-conventions.md` | Shared skill behavior |
| `.agents/skills/create-session-note/SKILL.md` | Create a new note from a placeholder (supports transcript and user notes) |
| `.agents/skills/write-session-notes/SKILL.md` | Write or update an existing session note |

Human contributors should also read `Sources/WWDCNotes/WWDCNotes.docc/Contributing.md`.

## Conventions — Always

- Follow DocC Markdown and directive syntax (see Contributing guide).
- Prefix image filenames with year and session number (e.g. `WWDC25-315-UnifiedMemory.jpeg`).
- Prefer JPEG over high-res PNG; keep width ≤ 1600px.
- Avoid whitespace in image file names.
- Replace `@GitHubUser(<replace this with your GitHub handle>)` with a real handle before opening a PR.
- Link to other sessions with `<doc:WWDC25-219-Meet-Liquid-Glass>` syntax.
- Keep notes concise and useful — paraphrase, don't transcribe long verbatim blocks.

## Conventions — Never

- Never quote large verbatim blocks from session videos.
- Never create picture-book notes dominated by presenter screenshots.
- Never add links inside the Key Takeaways section.
- Never commit generated `./docs` output (it is gitignored; CI builds it).
- Never commit secrets or credentials.

## Pull Requests

- Title format: `Create note '<Session Title>'` or `Update note '<Session Title>'`
- Only commit note content and images — not `generate-metadata` output.
- Check [MissingNotes](https://wwdcnotes.com/documentation/wwdcnotes/missingnotes) before starting work on a session.
- During the first two weeks after WWDC, check [GitHub discussions](https://github.com/WWDCNotes/WWDCNotes/discussions/69) to avoid duplicate work.

## Keeping AGENTS.md Current

After **structural changes** — new generators, changed build steps, new directory layout, or new note conventions — update the nearest `AGENTS.md` and relevant `.agents/standards/*` files. Do not update for routine note additions or small edits within existing patterns.
