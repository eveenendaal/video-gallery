# Pages: how it is built

- `assets/templates/`: `index.pug`, `gallery.pug`, `admin.pug`. The scripts are
  inside the templates; there is no JavaScript build.
- `assets/scss/styles.scss`: all the styles.
- `public/`: what the server hands out as files, `styles.css` included.
- `renderTemplate` in `pkg/handlers/handlers.go`.

## Rendering

Templates are Pug, compiled to Go's `html/template`, which escapes what is put
into them. They are compiled on every request, so an edit shows without a
restart. The paths `./assets/templates` and `./public` are relative: run the
server from the repository root. The handler tests change to the root for the
same reason (`TestMain` in `pkg/handlers/handlers_test.go`).

Pug's Go expressions are checked only when a template runs, so
`pkg/handlers/templates_test.go` renders all three. Add to it when a template
uses a new field.

## Styles

Each page includes `public/styles.css` in a `style` element, so every page
carries the whole stylesheet, and no page renders without the file.

`public/styles.css` and its source map are generated, and committed. The tests
render the templates and CI's backend job doesn't run npm, so both need the
committed file, and nothing compares it with the SCSS. After a change in
`assets/scss/`, run `make frontend-build` and commit the result. `make clean`
deletes the committed stylesheet; build it again, or restore it with git. The
container image compiles its own copy.

The design is dark only: tokens named `--vg-*` and classes named `vg-*`, over
Bulma. Bulma stays for what the admin script builds itself (the poster cards,
the progress bars, `is-hidden`), and the pages set `data-theme="dark"` so those
match. Fonts are the system's, because the content security policy blocks
external ones.

## Gallery page

A small script counts the thumbnails that load taller than wide and puts
`is-posters` on the grid when they are more than half of those loaded so far.

## Admin page

Each row carries its paths and names in hidden inputs, and one click handler on
the table serves every row. A row's operation opens an `EventSource` or sends a
`fetch` to the API in [thumbnail-generation](../thumbnail-generation/design.md),
shows the progress in the row, and reloads the page two seconds after it
succeeds.

The bulk buttons do the same for each selected row, in batches: a batch waits
for its slowest member before the next starts. Bulk generation takes frames
only, never posters.

`extractMovieTitle` drops the year and turns dots and underscores into spaces
before the server does its own trimming.

Build elements with `textContent`, as `setStatusProgress` and the poster picker
do. `innerHTML` is only for fixed strings.
