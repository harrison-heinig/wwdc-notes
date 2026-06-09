---
name: write-session-notes
description: Write or complete WWDC session notes in DocC Markdown format for the WWDC Notes website.
---

# Write Session Notes

Create or improve a WWDC session note in this repo.

For **new notes from placeholder stubs** (especially when a transcript or user notes are provided), prefer the `create-session-note` skill.

## Inputs

Provide one of:

- Session title or number (e.g. `WWDC25-315`, "Get started with MLX")
- Path to an existing note file
- URL to the session on developer.apple.com

## Workflow

1. Read root `AGENTS.md` and `.agents/standards/notes-format.md`.
2. Locate the note file under `Sources/WWDCNotes/WWDCNotes.docc/WWDC{YY}/`.
   - Use `Cmd+Shift+O`-style fuzzy search: omit spaces (e.g. `migrateswift6`).
   - Check [MissingNotes](https://wwdcnotes.com/documentation/wwdcnotes/missingnotes) for sessions without notes.
3. Determine whether the file is a **placeholder** (`"No Overview Available!"`) or an **existing note** to update.
4. Watch or skim the session video (or use an official transcript if available) and draft content following the required sections in `notes-format.md`.
5. Use completed reference notes for style:
   - `WWDC25-219-Meet-Liquid-Glass.md` — Key Takeaways + image grid
   - `WWDC25-315-Get-started-with-MLX-for-Apple-silicon.md` — recent structured note
   - `WWDC24-10121-Meet-the-Contact-Access-Button.md` — timestamp links, tables
6. For placeholders, remove stub text and hero call-to-action before adding real content.
7. Set `@Contributors` to the author's GitHub handle.
8. Add images only when they clarify content — prefix filenames with year and session number.

## Output Checklist

- [ ] Title matches Apple's session title
- [ ] `@Metadata` block has correct year, video URL, and contributor
- [ ] Placeholder content removed (if applicable)
- [ ] Sections follow video order with concise bullets
- [ ] No long verbatim quotes; no presenter-heavy screenshots
- [ ] Key Takeaways have emoji bullets and no links (if included)
- [ ] Image file names have no spaces and use session prefix

## Verification

When possible, preview in Xcode (Assistant Editor → Documentation Preview) or run the local DocC build from root `AGENTS.md`.

## PR Guidance

Suggest title: `Create note '<Session Title>'` or `Update note '<Session Title>'`.

Do not commit generated `./docs` output.
