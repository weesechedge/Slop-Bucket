# Slop-Bucket repository guidance

- The homepage reads `projects.json`. Update the manifest when projects or pages change; do not hand-edit the project cards in `index.html`.
- Keep `.nojekyll` and the `projects/<slug>/` layout intact.
- For requests to publish HTML here, use the repo skill at `.agents/skills/slop-bucket-publish/SKILL.md`. Build changes on a branch and give the user a working preview before merging to the live `main` branch. Merge only after the user approves that preview.
