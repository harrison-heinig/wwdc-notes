---
name: create-session-note
description: Create a new WWDC session note from a placeholder stub in DocC Markdown. Use when the user asks to create, write, or complete a session note, or when a transcript and/or personal notes are provided for a session that has no overview yet.
---

# Create Session Note

Turn a placeholder stub into a complete session note. Default style: **@harrison-heinig** (see [style-reference.md](style-reference.md)).

## Inputs

Provide at least one identifier:

| Input | Examples |
|-------|----------|
| Session | `WWDC25-315`, "Get started with MLX" |
| Note path | `Sources/WWDCNotes/.../WWDC25-315-Get-started-with-MLX-for-Apple-silicon.md` |
| Video URL | `https://developer.apple.com/videos/play/wwdc2025/315` |

Optional — use when available:

| Input | Purpose |
|-------|---------|
| **Transcript** | File path or pasted text; primary source for structure, quotes, code, and timestamps |
| **User notes** | Highlights, corrections, or emphasis; merge with transcript and take precedence on conflicts |

If neither transcript nor user notes are provided, skim the session video or Apple's session page before drafting.

## Pre-Flight

1. Read root `AGENTS.md`, `.agents/standards/notes-format.md`, and [style-reference.md](style-reference.md).
2. Locate the stub under `Sources/WWDCNotes/WWDCNotes.docc/WWDC{YY}/`.
3. Confirm the file is a **placeholder** (`😱 "No Overview Available!"`). If it already has real content, use the `write-session-notes` skill instead.
4. Check [MissingNotes](https://wwdcnotes.com/documentation/wwdcnotes/missingnotes) and [GitHub discussions](https://github.com/WWDCNotes/WWDCNotes/discussions/69) to avoid duplicate work.

## Workflow

### 1. Gather content

**With transcript:**
- Map major topics to `##` sections in video order.
- Extract presenter names and roles from the opening.
- Pull code samples, API names, and comparisons for bullets and code blocks.
- Note timestamps for optional header links (`?time=120`).

**With user notes:**
- Treat as authoritative for what to emphasize or include.
- Fill gaps from transcript or video; do not drop user highlights.

**Without transcript or notes:**
- Use the stub's intro paragraph (Apple session description) and video URL.
- Draft from the video or official materials; paraphrase — never transcribe long verbatim blocks.

### 2. Remove placeholder content

Delete from the stub:

1. `😱 "No Overview Available!"`
2. The "Be the hero…" paragraph and "Learn More…" link.

Keep the existing `#` title, intro paragraph, and `@Metadata` block (update `@Contributors` and video label if needed).

### 3. Draft the note (harrison-heinig style)

Write sections in this order:

1. **Title + intro** — already in stub; tweak only if inaccurate.
2. **`@Metadata`** — set `@GitHubUser` to the contributor's real handle.
3. **`## Key Takeaways`** — 3–5 emoji bullets, ~250 characters total, **no links**.
4. **`## Presenter` / `## Presenters`** — name and role per line.
5. **Session body** — `##` / `###` / `####` following the video; short bullets, code blocks, tables, `@Image` as appropriate.

See [style-reference.md](style-reference.md) for formatting patterns and which reference note to mirror.

### 4. Images (optional)

Add only when they clarify content — not presenter screenshots.

- Folder name matches the note file (without `.md`).
- Prefix filenames: `WWDC{YY}-{number}-Description.jpeg`
- Reference with `@Image(source: "WWDC25-315-Description")`

A 2×2 `@Row` / `@Column` grid after Key Takeaways is optional (see *Meet Liquid Glass*).

### 5. Post-flight

- [ ] Placeholder text removed
- [ ] `@Contributors` has a real GitHub handle (not the template stub)
- [ ] Key Takeaways have emoji bullets and no links
- [ ] Sections follow video order; bullets are concise
- [ ] No long verbatim quotes from the video
- [ ] Image references match actual filenames (no spaces)
- [ ] DocC session links use `<doc:WWDC25-219-Meet-Liquid-Glass>` syntax

Preview in Xcode (Assistant Editor → Documentation Preview) or run the local DocC build from root `AGENTS.md`.

## PR Guidance

- Title: `Create note '<Session Title>'`
- Commit only the note file and images — not generated `./docs` output.

## Reference Notes

| Session | Use when |
|---------|----------|
| `WWDC25-315-Get-started-with-MLX-for-Apple-silicon.md` | Default template — structured sections, code blocks, no timestamp links |
| `WWDC25-219-Meet-Liquid-Glass.md` | Key Takeaways + 2×2 image grid, `@Image` with bullets |
| `WWDC24-10121-Meet-the-Contact-Access-Button.md` | Timestamp links in headers, tables, Swift code |
| `WWDC24-10068-Bring-your-Live-Activity-to-Apple-Watch.md` | Presenters, environment variables, inline code in bullets |
