# cubbystorage/docs

The Cubby developer documentation site: <https://cubbystorage.github.io/docs/>.

GitHub Pages serves the `main` branch as it is. A change is live a minute or
two after it merges, and `main` requires one approving review.

## Pages

| Path | Page | How to update it |
|------|------|------------------|
| `index.html` | Landing page, links to the pages below | Edit the HTML |
| `api/` | API Reference | Edit `api/_source/`; a workflow renders the page. See [API Reference](#api-reference-api) |
| `data-dictionary/` | Data Warehouse: tables, columns and the change log | See [Data Warehouse](#data-warehouse-data-dictionary) |
| `connector/` | Cubby Connector: tables, columns and data warehouse differences | See [Cubby Connector](#cubby-connector-connector) |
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
next to it in this repo. The `publish-data-dictionary` script regenerates that
CSV, and the two connector CSVs, from the live systems. There is no
spreadsheet step.

To publish a schema change:

1. Run `publish-data-dictionary`. It reads table and column names, types and
   descriptions straight from BigQuery's own schema tables, using your
   `gcloud` login, and builds the [connector files](#cubby-connector-connector)
   in the same run. It refuses to publish a file with missing columns, and
   opens a pull request with your `gh` login. The PR description lists tables
   and columns added or removed, type changes and how many descriptions
   changed. If an earlier run's PR is still open, it updates that PR instead.
   It does nothing if nothing changed.
2. Get the PR approved and merge it: `main` requires one approving review.
   The page updates a minute or two after the merge.

Options:

- `--dry-run --out <folder>` builds the files and shows the diff without
  touching GitHub.
- `--warehouse-only` updates only `data-dictionary/schema.csv`, for when you
  can't reach the connector database.
- `--branch <branch>` commits to an existing branch instead of opening its
  own PR. To ship a schema update and its change log entry in one PR, push
  the change log branch first, then run
  `publish-data-dictionary --branch <that branch>`. Run `git pull` on the
  branch before pushing anything else to it.

**Before publishing, read the PR description's "Types changed" line.** A
changed type on an existing column breaks customers' queries and needs a
change log entry.

If `bq` or `gcloud` reports an expired login, run `gcloud auth login` and
`gcloud auth application-default login`.

The page's CSV parser reads one line per row, so cells must not contain line
breaks. The script removes them.

### Change log

The **Change log** view in `data-dictionary/index.html` (the `#changelog-wrap`
panel) lists warehouse changes, newest first, on a single page. To record a
change, add a `<section class="cl-entry" id="cl-YYYY-MM-DD">` above the newest
entry and a matching link at the top of the "Jump to" list; the HTML comment at
the top of the panel has the details. Links to `#changelog` or `#cl-YYYY-MM-DD`
open the page on that view and date.

`publish-data-dictionary` drafts the entry for you: new tables and columns,
type changes and removals, dated the day it runs. It lists description changes
in a `REVIEW BEFORE MERGING` comment inside the entry, because only a person can
tell which ones change what a column means. Summarize those as a "Description
changes" list and delete the comment before the PR is approved. Use
`--no-changelog` to skip the draft. It never drafts over an entry the branch
already adds.

## Cubby Connector (`connector/`)

`connector/index.html` renders two CSVs that sit next to it, both written by
`publish-data-dictionary`:

- `connector/schema.csv` — every table and column the connector can query,
  with types from the connector database and descriptions and notes from the
  connector's own schema notes in the `cubby` repo (the same text the
  connector gives the AI assistant). Where a column has no connector
  description, the page shows the data warehouse description for the same
  table and column, marked **Warehouse**.
- `connector/differences.csv` — tables and columns that exist only in the
  warehouse or only in the connector, and columns whose types differ. The
  page's **Data warehouse differences** view lists them with a count per kind.

The script needs `cloud-sql-proxy` and `psql` (`brew install cloud-sql-proxy
libpq`) and read access to the connector database. It starts the proxy if it
isn't already running and stops it afterwards. It also lists connector notes
that name a table or column that no longer exists, so they can be fixed in
`cubby`.

Differences in meaning that the generated list can't show go in the
"Other differences" comment in the `#diff-intro` panel of
`connector/index.html`.
