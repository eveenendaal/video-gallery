# Thumbnail generation: how it is built

- `internal/application/thumbnail_service.go`: `ThumbnailService`, for frames
  and for clearing.
- `internal/application/poster_service.go`: `PosterService`.
- `internal/infrastructure/ffmpeg/processor.go`: `ExtractFrame` and
  `ValidateImage`.
- `internal/infrastructure/tmdb/client.go`: the TMDb client.
- `pkg/handlers/admin_handlers.go`: the API. Its routes are in
  [routes](../routes/design.md), the page that calls it in
  [pages](../pages/design.md).

## Frames

`generate` downloads the video, extracts a frame, checks it and uploads it.
Both temporary files have unique names (`newTempFile`), because same-named
videos in two galleries may be processed at once, and are removed however it
ends.

`ExtractFrame` runs `ffmpeg`, which has to be on the `PATH`. It seeks to the
time and applies ffmpeg's `thumbnail` filter, which picks a representative
frame from those that follow, so the picture isn't exactly the one at that
moment. Without a `timeMs`, the single endpoint takes `defaultThumbnailTimeMs`
(1000) and the bulk endpoint 0.

`ValidateImage` samples a grid of about 10 by 10 pixels and refuses the image
when under 1% of them differ from the first. `colorDifferenceThreshold` is
wide enough to ignore JPEG noise. Posters aren't checked.

Nothing ties a run to the request that started it: closing the page doesn't
stop a download that is under way.

## Posters

`SearchMoviePoster` returns the matches that have a poster, and the admin page
sends back the chosen `movieId`. Without an ID, `findBestMatch` takes an exact
title, then a title that contains the search, then the first result.

`FetchMoviePoster` makes the image's address from TMDb's `poster_path`
(`tmdbImageBaseW500`), and `validateImageURL` checks the host again, so a
request can't make the server fetch an address of its choosing. The key travels
in the query string, which is why every request error goes through
`scrubURLError`.

## The API

`isValidObjectPath` is what keeps the API from reading or deleting other
objects in the bucket. Call it in any new handler that takes a path. JSON
bodies are capped at `maxRequestBodyBytes`.

The two streaming endpoints are GET although they change the bucket, because
the page drives them with `EventSource`, which can't send anything else.
`streamSSE` writes the events. Once it has started the status is 200, so a
failure shows only in the last event.

`InvalidateCache` runs after every change, so the next listing has it.

The admin page doesn't use the two bulk endpoints: its bulk buttons call the
single ones for each selected row. `BulkClearThumbnails` deletes every image at
gallery depth, those placed by hand included, and nothing asks for
confirmation.

## Tests

The services run on the fakes in `internal/application/fakes_test.go`.
`TestExtractFrame` needs a real `ffmpeg` and is skipped without one. The TMDb
tests use a local server.
