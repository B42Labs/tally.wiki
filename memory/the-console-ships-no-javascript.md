<!-- planwerk-agent: captured from b42labs/tally#126 -->

# Console pages use no JavaScript and keep their state in the URL

**Summary**: Console pages are server-rendered HTML with no script, inline style or external asset, so build interaction from links, forms and `<details>`, put identifiers and table state in query parameters, and take every colour from a `:root` token in `console.css`.

Issue #124 set the rule together with "no second build toolchain". The console loads one embedded stylesheet, `/static/console.css`, and its charts are SVG that the server writes.

## How interaction works without a script

- Sorting is a link and filtering is a form. Both reload the page with `<table>.sort` or `<table>.q` in the query string. The filter form carries every other parameter along as hidden inputs.
- Any other `GET` form carries the page's other parameters the same way (`hiddenFields` in `fleet.go`). Without them, submitting the form drops the page's identifiers, its cursor and the state of every table.
- Folding is `<details>`. A link that has to open one block names it in the `open` query parameter and in the fragment, and the server renders `<details open>` (`openLink` in `bill.go`). PR #126 kept this on the server so that it behaves the same in every browser.
- The theme switch is a form that posts to `/theme`.

## A new table

A listing table can be sorted and filtered. Declare its columns once (`textCol`, `numberCol`, `countCol`, `plainCol` in `table.go`), pass the rows through `tabulate` or `tabulateBy` under a name no other table of the page has, and render the `tableTools` and `tableHead` partials of `layout.gohtml`. Add the name to the table list in `docs/reference/command-line/tally-console.md`, which is hand-written.

Tables inside a fold differ. The metric table of a bill's item sorts through its headings and has no filter form: the summary above the blocks carries the filter, and each block follows it.

[[console-filters-cover-only-the-rows-it-read]] says which rows a sort or filter covers.

## Colours and the theme

Colours are tokens in the `:root` block of `console.css`, each a `light-dark()` pair. `--label`, the white text on timeline lanes, is the one token with a single value. A rule uses `var()`, and an SVG element takes a class.

The theme switch sets a cookie. The page renders that choice as `data-theme` on its root element, and `:root[data-theme]` sets `color-scheme`, which every `light-dark()` pair follows.

`light-dark()` needs a browser from 2024 or later, and the stylesheet has no fallback. PR #126 accepted that when the console ran on a developer's laptop. A cluster deploys it now.

## What enforces it

The console sends `Content-Security-Policy: default-src 'none'; style-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'`. A browser therefore ignores an inline `style` attribute, a `<style>` element, an event handler or a script. Style with a class in `console.css`.

`TestEveryRouteRendersWithoutScripts` looks for `<script` and for extra or external assets. It does not look for inline styles or event handlers, and no test checks that a new colour is a token. It walks `pagePaths()` in `httpui_test.go`, so add a new page route there.

## Identifiers are query parameters

A cloud name, a resource id and a statement key may each carry a slash. A path segment would split such a value, or hide it behind an escape that a proxy may normalize away. Write `/resource?cloud=&type=&id=`, not a path with segments, and build hrefs in Go through `url.Values` (the `link` helper in `router.go`).
