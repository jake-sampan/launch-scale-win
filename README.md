# Launch Scale Win: static copy

Static HTML export made from the WordPress backup dated January 30, 2026. It contains no PHP and no database.

## Preview locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Differences from the WordPress site

- Forms are turned off and show a notice when submitted.
- Every page shows a small "Static preview copy" label.
- Pages are marked `noindex` so search engines skip this copy.
- Google Tag Manager and other tracking scripts were removed.
- WordPress search, login and editing do not exist in a static site.
- A few files referenced by the pages were not in the backup (for example `post-3406.css` and three icons), and the `/brand-identify/` link has no page.
