# Releases: how it is built

## Releasing

`.github/workflows/deploy.yml` tags, builds and pushes, then cleans up.

Its `paths:` include `'*'`, which matches every file at the repository root. A
change to `README.md` or `CLAUDE.md` therefore releases too, and so does a
Dependabot update of `go.mod`. `public/`, `schemas/`, `terraform/`, `openspec/`
and `docs/` don't match: a change to `public/robots.txt` waits for the next
release.

The version is a git tag without a `v`, and nothing else in the repository
holds it (`version` in `package.json` isn't used). `#minor` or `#major` in a
commit message raises that part instead of the patch.

The image is pushed with `provenance: false` and `sbom: false`. With them on,
each tag points at an index whose own manifests are untagged. The cleanup job
deletes untagged versions, and every tag then led to a manifest that was gone.

## Deployment

The owner's instance runs on Cloudflare Workers and Containers and is deployed
from the `terraform-base` repository, which polls the version tags here and
holds the credentials (`.github/workflows/deploy-video-gallery.yml` and
`CLAUDE.md` there). So a new tag here reaches production by itself.

`terraform/gcp-video-gallery-module/` is an example for others: the image on
Google Cloud Run with a generated secret key and the default `gcs` backend. No
workflow here uses or checks it, and it isn't how the owner's instance runs. It
has no settings for R2 or TMDb, and its `ttl` variable is unused.

## The image

`build/Dockerfile` is built from the repository root, in three stages: Node
compiles the stylesheet, Go builds a static binary with the version in
`cmd.Version`, and an Alpine image takes the binary, `assets/` and `public/`
along with `ffmpeg`.

```bash
docker build -f build/Dockerfile -t video-gallery .
```

`build/.dockerignore` has no effect. Docker reads that file from the root of
the build context, or as `Dockerfile.dockerignore` beside the Dockerfile. Don't
simply move it: it leaves out `package.json` and `package-lock.json`, which the
build needs.

## Pull requests

`.github/workflows/test.yml` works out which areas changed and runs `Backend`
(`go build ./...` and `go test ./...`), `Frontend` (`npm ci` and
`npm run build`), both or neither. The `Test` job always runs and collects the
results, because a required check that is skipped can't be relied on. It is the
check that branch protection names, so keep that name.
