# Session Note Format

Standards for WWDC session notes in this repo. For the full guide with examples, see `NOTES_FORMAT_GUIDE.md` at the repo root and `Sources/WWDCNotes/WWDCNotes.docc/Contributing.md`.

## File Location and Naming

```
Sources/WWDCNotes/WWDCNotes.docc/WWDC{YY}/WWDC{YY}-{number}-{Session-Title}.md
```

Images go in a sibling folder named like the note file (without `.md`):

```
WWDC25/WWDC25-315-Get-started-with-MLX-for-Apple-silicon/
  WWDC25-315-UnifiedMemory.jpeg
```

## Required Sections (Complete Notes)

Replace placeholder content (`"No Overview Available!"`) with:

1. **Title** — `# Session Title` (matches Apple's session title)
2. **Intro** — 2–4 sentence summary (adapt from the official session description)
3. **`@Metadata` block** — year, video URL, contributor handle
4. **Key Takeaways** (optional but encouraged) — emoji bullets, ~250 chars total, no links
5. **Presenter(s)** — names and roles
6. **Session content** — `##` / `###` sections following the video

## Metadata Block

```markdown
@Metadata {
   @TitleHeading("WWDC25")
   @PageKind(sampleCode)
   @CallToAction(url: "https://developer.apple.com/videos/play/wwdc2025/315", purpose: link, label: "Watch Video (19 min)")

   @Contributors {
      @GitHubUser(your-github-handle)
   }
}
```

Replace the placeholder `@GitHubUser(<replace this with your GitHub handle>)` with a real handle.

## Key Takeaways

- Start each bullet with an emoji, then a concise phrase.
- Keep the list short enough to share on social (~250 characters for bullets alone).
- No links in this section.
- Optionally follow with a 2×2 `@Row` / `@Column` image grid.

## Content Style

- Short bullets under each section; follow the video order.
- Use ` ```swift ` blocks for code samples.
- Use tables when comparing options or API choices.
- Optional timestamp links in headers: `## [Section](https://developer.apple.com/videos/play/wwdc2025/315?time=120)`
- Paraphrase; avoid long verbatim quotes from the video.
- Focus screenshots on content, not presenters.

## DocC Directives

| Directive | Use for |
|-----------|---------|
| `@Image(source: "WWDC25-315-Name")` | Screenshots and diagrams |
| `@Row` / `@Column` | Side-by-side layout, image grids |
| `@TabNavigator` / `@Tab` | Comparing variants |
| `@Video(source: "...")` | Short animations |
| `@Comment { ... }` | Hidden notes (not rendered) |
| `<doc:WWDC25-219-Meet-Liquid-Glass>` | Links to other session notes |

## Images

- Prefix with year and session number: `WWDC25-315-ImageName.jpeg`
- No spaces in file names.
- Prefer JPEG; avoid high-res PNG; max width ~1600px.
- Place in the folder named like the session note file.

## What To Remove From Placeholders

When completing a stub note, delete:

1. `😱 "No Overview Available!"`
2. The "Be the hero…" paragraph and "Learn More…" link.
