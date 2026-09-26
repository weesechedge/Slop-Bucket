---
name: slop-bucket-publish
description: Publish HTML pages to the Slop-Bucket GitHub Pages repo as a new or existing project. Use for requests such as "push this to the bucket", "slop this", "publish this HTML", or "add a page to this project". Do not use for unrelated HTML work.
---

# Publish to Slop-Bucket

Use this skill when the user invokes `$slop-bucket-publish` or asks to put HTML on the Slop-Bucket site. Work in the `weesechedge/Slop-Bucket` repository. The live site is `https://weesechedge.github.io/Slop-Bucket/`.

## Determine the project

- Identify the supplied HTML files and supporting assets. If a file is only described, locate or create it as the user's request requires.
- Read `projects.json` before deciding whether to add a project or update an existing one. Keep related pages under one `projects/<slug>/` folder.
- Determine the title, kebab-case slug, and page order from the request. Infer descriptions, tags, and the current date from the content when practical. Ask one concise question only if a consequential choice remains unclear.
- A single-page project uses `projects/<slug>/index.html` as its content and has `"pages": []`. A multi-page project has an `index.html` hub plus ordered page files listed in the manifest.

## Preserve the site contract

Before editing, read [references/site-contract.md](references/site-contract.md) and inspect the current `index.html`, `projects.json`, `projects/gerrymandering-dynamics/index.html`, and a page in that project as relevant. The reference explains the manifest, homepage, hub, and fixed navigation strip.

- Copy or adapt the user's HTML and its relative assets into the project folder. Keep the original content intact apart from changes needed for working local links and the Slop-Bucket navigation strip.
- Add the fixed navigation strip just inside `<body>` on every project page, including single-page projects. When the page set changes, refresh the strip on every page in that project and refresh its hub.
- Add or update one entry in the `projects` array of `projects.json`; keep it valid JSON and preserve the ordered `pages` list. The homepage renders from this file; do not hand-edit its cards.
- Keep `.nojekyll`.
- Check relative links, referenced assets, and the manifest paths before publishing.

## Branch, preview, and publish

`main` serves the live site. Build project changes on a branch from the latest `main`, using `dev/<slug>` when possible. Preserve any unrelated local changes; use an isolated worktree or resolve them before switching branches. Use available Git tools or the connected GitHub app rather than assuming `gh` is signed in.

1. Commit the project and manifest changes on the dev branch and push it if access is available.
2. Give the user a working preview. For a pushed commit, a candidate preview URL is `https://raw.githack.com/weesechedge/Slop-Bucket/<commit-sha>/projects/<slug>/index.html`. Use the commit SHA and verify the preview loads. If that service or pushing is unavailable, provide another working preview; do not claim the live site changed.
3. Wait for the user's approval of the preview before merging to `main`. If the user requests changes, update the same branch and preview again.
4. After approval, merge and push `main`, then check the live project URL and at least one inner page when present. Report the live URL. Delete the dev branch only after its changes are merged.

If an auth or network restriction blocks pushing, leave the local branch reviewable and report the precise remaining step.
