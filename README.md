# cubbystorage/docs

The Cubby developer documentation site: <https://cubbystorage.github.io/docs/>.

GitHub Pages serves the `main` branch as it is. A change is live a minute or
two after it merges, and `main` requires one approving review.

## Pages

| Path | Page | How to update it |
|------|------|------------------|
| `index.html` | Landing page, links to the four pages below | Edit the HTML |
| `api/` | API Reference | Edit `api/_source/`; a workflow renders the page. See [API Reference](#api-reference-api) |
| `data-dictionary/` | Data Warehouse: tables, columns and the change log | See [Data Warehouse](#data-warehouse-data-dictionary) |
| `make-webhooks/` | Make.com Integration | Edit the HTML |
| `storefront-css/` | Storefront CSS | Edit the HTML |

`stylesheets/`, `javascripts/`, `images/` and `fonts/` hold assets that the
pages load. Each file name carries a hash that the pages link to, so do not
rename the files.

## API Reference (`api/`)

Never edit `api/index.html` by hand: the workflow overwrites it. The page is
built from `api/_source/`:

- `external_api.md` — the whole reference.
- `layout.ejs`, `highlight-monokai.css`, `logo.png` — the page template, the
  code colours and the logo.
- `build`, `package.json`, `package-lock.json` — the build. It renders the
  markdown with [Shins](https://github.com/Mermade/shins).

To change the page:

1. Open a pull request that changes the files in `api/_source/`.
2. Wait for the **Render API reference** workflow. It runs `api/_source/build`
   and commits the new `api/index.html` to the pull request branch. If you
   merge before it finishes, the page stays as it was and the workflow's run
   on `main` fails.
3. Check the rendered diff:
   - **Expected:** your content change, plus renumbered heading anchors after
     an inserted heading (`optional-properties-29` → `-30`).
   - **Not expected:** styling or script changes. They mean that the template,
     the CSS or `package-lock.json` changed.
4. Get the pull request approved and merge it.

### Where the content comes from

The reference is written in the
[`cubbystorage/cubby`](https://github.com/cubbystorage/cubby) repo, in
`doc/external-api/external_api.md`. The copy here holds only what is live in
production:

- A change comes over when its release reaches production.
- A docs-only correction comes over on its own.
- Every change is made in `cubby` first. An edit made only here is lost at
  the next release.

### Rules for `api/_source/`

- **Keep the underscore in the folder name.** GitHub Pages does not serve
  folders that start with one.
- **Keep `overrides` in `package.json`.** It forces a newer version of a Shins
  dependency than Shins asks for.

## Data Warehouse (`data-dictionary/`)

`data-dictionary/index.html` renders `data-dictionary/schema.csv`, which sits
next to it in this repo. The CSV is exported from the "Cubby-partner-data -
Schema" Google Sheet, which the `syncSchema()` Apps Script in the schema helper
spreadsheet keeps current.

To publish a schema change:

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
