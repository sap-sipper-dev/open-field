# Open Field

Source for the public sports reports site (college football, later the NFL), built by GitHub Pages (Jekyll, `minima` theme).

```text
reports/<YYYY-MM-slug>/
├── index.md      the report (front matter: title, date, status, data_through, project)
├── figures/      chart images
└── data/         the table behind each chart (CSV)
```

- The home page lists every report with `status: published`, newest first.
- Reports are written and prepared in the research repositories (e.g. `college-football`) and copied here when final.
- Site settings: `_config.yml`. Report page layout: `_layouts/report.html`. Styles: `assets/main.scss`.
