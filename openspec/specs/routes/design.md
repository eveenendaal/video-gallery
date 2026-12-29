# Routes: how it is built

- `cmd/serve_cmd.go`: `serveWebsite` wires the services together, `newRouter`
  registers every route, `securityHeaders` wraps them all.
- `cmd/root.go`: the flags. `LoadConfig` writes a flag's value into the
  environment and then loads the configuration from there.
- `pkg/config/config.go`: `Load` and `validate`. The variables are described in
  the [README](../../../README.md#container-image).
- `pkg/handlers/handlers.go`: index, feed and gallery pages.
- `pkg/handlers/admin_handlers.go`: the admin page and its API.

| Route | Method | Answers |
| --- | --- | --- |
| `/` | any | Files from `public/` |
| `/gallery/<hash>` | any | A gallery page |
| `/<key>/index`, `/<key>/feed`, `/<key>/admin` | any | HTML, JSON, HTML |
| `/<key>/admin/api/generate-thumbnail` | GET | Progress events; `videoPath`, `timeMs` |
| `/<key>/admin/api/fetch-movie-poster` | GET | Progress events; `videoPath`, `movieTitle`, `movieId` |
| `/<key>/admin/api/search-movie-poster` | GET | JSON; `movieTitle` |
| `/<key>/admin/api/clear-thumbnail` | POST | JSON; `thumbnailPath` in the body |
| `/<key>/admin/api/bulk-generate-thumbnails` | POST | JSON; `timeMs`, `force` in the body |
| `/<key>/admin/api/bulk-clear-thumbnails` | POST | JSON |

There is no login and no session. What the admin API does is in
[thumbnail-generation](../thumbnail-generation/design.md); how a gallery's hash
is made is in [gallery-listing](../gallery-listing/design.md).

Letters and digits are the safest secret key. The key becomes part of a
`http.ServeMux` pattern, so `patternKey` escapes a part of it that holds a
space, tab or brace, which the mux would otherwise panic on. A `?` or `#` still
gives addresses no browser can reach.

Keep the empty `public/index.html`: without it the file server would answer `/`
with a list of what is in `public/`.

The server has no `WriteTimeout`, because the progress events hold a response
open for as long as a thumbnail takes. The content security policy allows
`unsafe-inline` for scripts and styles because the templates inline both.
Images and media may come from any `https:` host, as signed URLs point at the
bucket and posters at TMDb. Nothing else external loads, fonts included.

## The feed

`FeedHandler` encodes the domain types directly, so the JSON tags in
`internal/domain/gallery/entity.go` are the format, and `json:"-"` is what
keeps `VideoPath`, `ThumbnailPath` and `Stub` out of it. Other applications
read the feed: the README shows an example and names one. Clients should
recognise a video by its gallery and name, since its URL changes with each
listing.

An empty library encodes as `[]`. A bucket that can't be read is a 503 with a
plain text body, never `[]`: clients replace what they hold with the feed, so
an empty one would wipe their library.

`schemas/video-gallery-feed-schema.json` describes the feed for people writing
a client. No code or test reads it, so change it by hand along with the format.
Its two `items` are arrays, which in JSON Schema draft 4 describes elements by
position: a validator checks only the first gallery and its first video.

`api/requests.http` holds one feed request for an editor's HTTP client. It
expects a local server started with `SECRET_KEY=asdf`.
