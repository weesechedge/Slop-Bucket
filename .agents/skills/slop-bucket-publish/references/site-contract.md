# Slop-Bucket site contract

## Files and manifest

The root `index.html` is the searchable bucket homepage and reads `projects.json`. Projects live at `projects/<slug>/`; each has an `index.html` landing page. A one-page project's landing page is its content. A multi-page project's landing page is a hub linking to its pages. Keep `.nojekyll`.

An entry in the manifest's `projects` array has this shape:

```json
{
  "slug": "kebab-case-id",
  "title": "Human Readable Title",
  "description": "One-sentence summary for search and the homepage card.",
  "tags": ["topic", "keywords"],
  "date": "YYYY-MM-DD",
  "path": "projects/kebab-case-id/",
  "pages": [
    { "title": "Page One", "file": "page-a.html", "description": "What it shows." }
  ]
}
```

Use `"pages": []` for a one-page project. The homepage sorts projects newest first by `date`. It renders one card per project with title, description, tags, date, and a page-count badge and direct page chips for multi-page projects. Its sticky search filters project and page titles/descriptions and tags, highlights matches, and shows an `X of Y projects` count. Preserve these behaviors if the homepage itself must change.

## Project navigation

Put the navigation strip immediately after the opening `<body>` tag on every project page. It is inline styled and fixed to the viewport's top edge; `position:sticky` can drift on centered flex layouts. Escape inserted titles and labels for HTML. Leave enough space above page content so the fixed strip does not cover it.

For a one-page project, show the bucket link and current project title, with no sibling list:

```html
<nav style="position:fixed;top:0;left:0;right:0;z-index:9999;display:flex;flex-wrap:wrap;align-items:center;gap:6px 12px;padding:9px 18px;background:#15171c;border-bottom:1px solid #2c313c;font-family:'IBM Plex Mono',ui-monospace,monospace;font-size:12px"><a href="../../" style="color:#9aa0ab;text-decoration:none">Slop-Bucket</a><span style="color:#3a4150">/</span><span style="color:#e0903f;font-weight:600">PROJECT TITLE</span></nav>
```

For a multi-page project, link the bucket and hub, then list sibling pages in manifest order. Render the current page's label as a bold `<span>` and other labels as links to their files. Separate sibling links with `&#183;`. Match the existing pages in `projects/gerrymandering-dynamics/` for exact styling. Replace an existing Slop-Bucket strip when refreshing; do not insert a duplicate.

## Multi-page hub

Match `projects/gerrymandering-dynamics/index.html`: its dark palette and fonts, breadcrumb, kicker, title, intro, numbered list of pages in manifest order with one-line descriptions, and link back to `../../`. Update this list when pages are added, removed, or reordered.
