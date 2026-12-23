# Open Field

Source for the public sports reports site (college football, later the NFL), built by GitHub Pages (Jekyll, `minima` theme).

```text
_posts/<date>-<slug>.md       a published report (front matter: title, date, data_through, project, permalink)
reports/<slug>/figures/       chart images
reports/<slug>/data/          the table behind each chart (CSV)
reports/<slug>/index.md       an unlisted draft preview (only while a report is in draft)
```

- Every report lives at `/reports/<slug>/`.
- The home page and the RSS feed (`feed.xml`) list published reports, newest first. Drafts are reachable by URL only.
- Reports are written and prepared in the research repositories (e.g. `college-football`) and copied here when final.
- Site settings: `_config.yml` (theme: minima 3, `skin: auto` follows the reader's light/dark setting). Report page layout: `_layouts/report.html`. Styles: `_sass/minima/custom-styles.scss`. Footer: `_includes/footer.html`.
