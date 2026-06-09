# Style Reference — @harrison-heinig

Default patterns for new session notes. Read `.agents/standards/notes-format.md` for required structure; this file captures stylistic choices from completed notes.

## Document skeleton

```markdown
# Session Title

Two-to-four sentence summary adapted from Apple's session description.

@Metadata {
   @TitleHeading("WWDC25")
   @PageKind(sampleCode)
   @CallToAction(url: "https://developer.apple.com/videos/play/wwdc2025/315", purpose: link, label: "Watch Video (19 min)")

   @Contributors {
      @GitHubUser(contributor-handle)
   }
}

## Key Takeaways

- 🍎 First takeaway — concise phrase
- ⏳ Second takeaway
- 🔧 Third takeaway
- 🐍 Fourth takeaway (optional)

## Presenter

- Name, Role

## First major topic

- Short bullet
- Another point
- API names and types inline in bullets when helpful

### Subtopic

- Nested detail with 4-space indent for sub-bullets
    - Sub-bullet when needed

## Second major topic

```swift
// Code sample when the session shows API usage
```

| Column A | Column B |
| -------- | -------- |
| Use when… | Use when… |
```

## Section-by-section rules

### Intro paragraph

- Keep the stub's Apple description when accurate; lightly edit for clarity.
- Present tense; what the session covers, not a blow-by-blow.

### Key Takeaways

- Blank line after `## Key Takeaways` heading.
- Start each bullet with one emoji, then a short phrase (not a full sentence).
- Aim for ~250 characters across all bullets (shareable with title + link).
- **Never** put links in this section.
- Optional: 2×2 `@Row` / `@Column` image grid immediately after the list (*Meet Liquid Glass*).

### Presenters

- `## Presenter` (singular) or `## Presenters` (plural).
- One line per person: `- Name, Role` or `- Name, Team`.

### Body sections

- `##` for main topics; `###` / `####` for subtopics — follow the video order.
- **Bullets over prose.** One idea per bullet; keep bullets to one or two lines.
- Use 4-space indent for nested sub-bullets.
- Put `@Image(source: "WWDC25-219-Example")` on its own line before related bullets when a screenshot clarifies the topic.
- Numbered lists for sequential steps (e.g. "Building a network: 1. Subclass… 2. Create layers…").
- **`Learn More`** closing section with links/resources when the session mentions them (*MLX* note).

### Timestamp links

Use when jumping to a section in the video helps the reader (*Contact Access Button*):

```markdown
## [Section name](https://developer.apple.com/videos/play/wwdc2024/10121?time=36)
```

Apply to `##` and `###` headers where timestamps are known (from transcript or user notes).

### Code blocks

- Use the language shown in the session (`swift`, `python`, etc.).
- Include only the relevant snippet — trim boilerplate when the session does.
- Brief comment on non-obvious lines is fine; avoid over-commenting.

### Tables

- Use for comparisons: authorization levels, API options, variant differences.
- Center checkmarks with `:--:` alignment when showing yes/no columns.

### Images

- Content and diagrams over presenter shots.
- `@Image` source matches filename without extension.
- Prefer JPEG; max width ~1600px; no spaces in names.

### DocC layout

- `@Row` / `@Column` for side-by-side images (Key Takeaways grid or comparisons).
- `<doc:WWDC25-315-Get-started-with-MLX-for-Apple-silicon>` for cross-session links.

## Tone and content

- **Paraphrase** the session; short quoted phrases are OK, not paragraph-length quotes.
- Name APIs, types, and frameworks exactly as Apple presents them.
- Call out gotchas, constraints, and "when to use" guidance the presenter emphasizes.
- Do not turn the note into a screenshot gallery or presenter photo album.

## Choosing a reference note

| Session type | Mirror |
|--------------|--------|
| General technical / APIs / code-heavy | `WWDC25-315` (default) |
| Design / visual concepts with diagrams | `WWDC25-219` |
| API walkthrough with timestamps | `WWDC24-10121` |
| Platform feature with Swift samples | `WWDC24-10068` |

When in doubt, follow `WWDC25-315` structure with `WWDC24-10121` timestamp links if a transcript provides times.
