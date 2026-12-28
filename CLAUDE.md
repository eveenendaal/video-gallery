# Video Gallery

A Go web server that shows a personal video library kept in one cloud storage
bucket, laid out as `Category/Gallery/Video.ext` with an optional thumbnail of
the same name. Standard library `net/http`, a Cobra CLI, Pug templates. There
is no database: the bucket listing is the source of truth, cached in memory for
5 minutes. This repository is **public**.

## Commands

```bash
make build            # go build ./...
make test             # go test ./...
make frontend-build   # npm install, then SCSS -> public/styles.css
go test ./internal/application -run TestGalleryStubs   # one test
SECRET_KEY=dev BUCKET_NAME=your-bucket go run . serve  # from the repo root
```

Tests need no cloud credentials. `ffmpeg` is needed for thumbnails; its one
test is skipped without it. Every variable and flag is in the
[README](README.md#container-image).

## Layout

- `cmd/`: the CLI; `serve_cmd.go` wires everything and registers the routes.
- `internal/domain/gallery/`: entities, the bucket layout (`media.go`) and the
  interfaces (`repository.go`). Imports nothing from the layers below.
- `internal/application/`: gallery listing, thumbnails, posters.
- `internal/infrastructure/`: `gcs/`, `r2/`, `ffmpeg/`, `tmdb/`.
- `pkg/handlers/`, `pkg/config/`: HTTP handlers, settings from the environment.
- `assets/`, `public/`: templates and SCSS; static files and the compiled CSS.
- `build/`: the Dockerfile. `schemas/`: the feed's JSON Schema, for people
  writing a client. `api/`: a sample request. `terraform/`: an example Cloud
  Run module, not the real infrastructure.

## Specs

Read a part's `spec.md` (what it does) and `design.md` (how it is built and
why) before changing it, and update them in the same commit. New detail goes
there, not here.

| Spec | Read it before |
| --- | --- |
| [gallery-listing](openspec/specs/gallery-listing/) | changing the bucket layout, pairing, sorting, the cache or gallery addresses |
| [storage-backends](openspec/specs/storage-backends/) | touching `gcs/` or `r2/`, signed URLs or temporary files, or adding a backend |
| [routes](openspec/specs/routes/) | adding a route, changing the feed, a security header or a setting |
| [thumbnail-generation](openspec/specs/thumbnail-generation/) | changing frame extraction, movie posters or the admin API |
| [pages](openspec/specs/pages/) | editing a template, its script or the styles |
| [releases](openspec/specs/releases/) | changing a workflow or the Dockerfile, or wondering what a push starts |

## Rules

- The secret key in the address is the only access control. Register anything
  private through `secret(...)` in `newRouter`, and never log or link the key.
- Check every bucket path from a request with `isValidObjectPath`.
- Never fetch an address taken from a request: poster addresses are built from
  TMDb's own answers.
- Changing `galleryHash` breaks every gallery link already shared.
- The JSON tags in `entity.go` are the feed's format, which other apps read.
- Buckets stay private and media goes straight from the bucket to the browser,
  through signed URLs. Never proxy it.
- `public/styles.css` is generated but committed, and every page includes it.
  Rebuild and commit it with an SCSS change.
- A push to `master` that touches code, `assets/` or any file at the root,
  this one and `README.md` included, publishes a version, which is then
  deployed.
- No deploy credentials or deploy steps here: the repository is public, and
  the sibling `terraform-base` repository deploys it.

## Before committing

`gofmt -l .` prints nothing, `go vet ./...` is clean and `make test` passes.
Pull requests need the `Test` check.
