# cubbystorage/docs

Published static documentation site, served via GitHub Pages.

Most of this repository is rendered output. The API reference is the exception:
its source is here and a workflow renders it.

## Contents

- `api/index.html` — the external API documentation. This page is **self-contained**
  (CSS and JS are inlined), so it does not depend on the shared asset folders.
- `api/_source/` — the sources and build of `api/index.html`.
- `stylesheets/`, `javascripts/`, `images/`, `fonts/` — shared, fingerprinted
  assets referenced by the other rendered pages.
- `data-dictionary/`, `make-webhooks/`, `storefront-css/`, `index.html` — other
  published pages/assets.

## Updating the API docs (`api/index.html`)

Never edit `api/index.html` by hand. Edit the sources in `api/_source/`:

- `external_api.md` — the whole reference, as published.
- `layout.ejs`, `highlight-monokai.css`, `logo.png` — the page template, the
  code colours and the logo.

Open a pull request with the change. The **Render API reference** workflow runs
`api/_source/build` and commits the new `api/index.html` to the pull request
branch. Wait for the workflow to finish before you merge, or the page stays as
it was. Merging publishes it. Nobody needs Node.js or Shins on their own machine.

The reference is written in the
[`cubbystorage/cubby`](https://github.com/cubbystorage/cubby) repo, in
`doc/external-api/external_api.md`. The copy here holds only what is live in
production, so it trails that file: a change comes over when its release
reaches production, and a docs-only correction comes over on its own. Every
change lands in `cubby` first: an edit made only here is lost at the next
release.

Check the rendered diff in the pull request:

- **Expected:** your content change, plus renumbered heading anchors after an
  inserted heading (`optional-properties-29` → `-30`).
- **Not expected:** styling or script changes. They mean that the template,
  the CSS or `package-lock.json` changed.

`api/_source/` starts with an underscore so that GitHub Pages does not serve it.
[Shins](https://github.com/Mermade/shins) is pinned in `package.json` and
`package-lock.json`. It is no longer maintained, so `overrides` holds the
dependency versions that had to be forced.

## Updating the data dictionary (`data-dictionary/`)

`data-dictionary/index.html` renders `data-dictionary/schema.csv`, which sits
next to it in this repo. The CSV is exported from the "Cubby-partner-data -
Schema" Google Sheet, which the `syncSchema()` Apps Script in the schema helper
spreadsheet keeps current.

The page used to fetch that sheet straight from Google. That stopped working
when a Workspace sharing policy change blocked anonymous access to the sheet,
so the CSV is now committed here instead. To publish a schema change:

1. Run `syncSchema()` in the helper spreadsheet.
2. Run the `publish-data-dictionary` script. It downloads the sheet with your
   own Google login (one-time setup: `gcloud auth login --enable-gdrive-access`),
   refuses to publish anything missing the `Table_Name`, `Column_Name`,
   `Data_Type` and `Description` columns, and opens a pull request that
   updates `schema.csv`, using your `gh` login. The PR description lists the
   tables added or removed. If an earlier run's PR is still open, it updates
   that PR instead. It does nothing if the CSV hasn't changed; `--dry-run`
   shows what it would do.
3. Get the PR approved and merge it: `main` requires one approving review.
   The page updates a minute or two after the merge.

To ship a schema update and its change log entry in one PR, push the change
log branch first, then run `publish-data-dictionary --branch <that branch>`.
It commits `schema.csv` to that branch instead of opening its own PR. Run
`git pull` on the branch before pushing anything else to it.

If gcloud stops downloading the sheet (HTTP 401), sign in again with
`gcloud auth login --enable-gdrive-access`. A plain `gcloud auth login`
replaces that login with one that can't read Drive.

The page's CSV parser reads one line per row, so cells must not contain line
breaks.

### Change log

The **Change log** view in `data-dictionary/index.html` (the `#changelog-wrap`
panel) lists warehouse changes, newest first, on a single page. To record a
change, add a `<section class="cl-entry" id="cl-YYYY-MM-DD">` above the newest
entry and a matching link at the top of the "Jump to" list; the HTML comment at
the top of the panel has the details. Links to `#changelog` or `#cl-YYYY-MM-DD`
open the page on that view and date.
