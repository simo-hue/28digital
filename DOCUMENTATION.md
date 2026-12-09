- [2026-12-09 15:46 CET] Fix GitHub Pages image loading
  - *Details* — The Pages workflow now publishes the existing `images/` directory alongside the presentation. Three photo references now match the uppercase `.JPG` extensions of their files.
  - *Tech Notes* — The workflow includes `images/` in its sparse checkout and redeploys when images change. Presentation URLs remain relative to the published page, so they resolve under the GitHub Pages project path.

- [2026-12-09 16:00 CET] Loop presentation navigation
  - *Details* — Advancing past “Questions?” returns to the opening slide. The final slide offers a “Back to start” button.
  - *Tech Notes* — The button and forward keyboard shortcuts share the same slide wrapping logic. The existing render path resets the counter and progress bar.
