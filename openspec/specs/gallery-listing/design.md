# Gallery listing: how it is built

- `internal/domain/gallery/media.go`: the bucket layout. `ParseObjectPath`,
  `IsVideo`, `IsImage`, `StripExt`, `ThumbnailPathFor`, and the extension lists
  `videoExtensions` and `imageExtensions`.
- `internal/domain/gallery/entity.go`: `Category`, `Gallery`, `Video`.
- `internal/application/gallery_service.go`: `GalleryService`, which lists,
  pairs, sorts and caches.

There is no database. The README's
[Storage Bucket](../../../README.md#storage-bucket) section shows the layout
for users.

`GetVideos` is the only method that reaches storage. `GetGalleries` groups its
result, `GetCategories` groups that, and `GetGallery` searches it for a stub.
All of them are worked out again on each call; only the videos are cached, for
`videoCacheTTL`.

The cached videos carry signed URLs made when the bucket was listed, valid for
`signedURLExpiry` (24 hours). Keep the cache far shorter than that, or pages
hand out expired links.

`GetVideos` holds its mutex while it lists the bucket (30 seconds at most), so
requests that arrive during a listing wait for it instead of starting another.
A failed listing returns `ErrStorageUnavailable` and isn't cached, and so does a
listing whose media can't be signed at all. The index, admin, gallery pages and
feed answer it with a 503; the cause is only in the log.

`galleryHash` is the first 16 base64url characters (about 96 bits) of the
SHA-256 of the gallery's name followed by the secret key. It leaves the
category out because links already shared depend on it, and that is why
same-named galleries merge. Changing the hash breaks every shared link. It was
4 characters once, which could be guessed by trying them all.

`buildVideos` keys on the path without its extension, which has effects worth
knowing:

- An image without a video becomes an entry with a thumbnail and an empty URL.
- `Film.mp4` and `Film.mov` in one folder are two videos that share
  `Film.jpg`: generating or clearing the thumbnail of one does it for both.
  The last by path keeps the name `Film`, the one it had while the two were
  listed as one, because players keep watch history by name. Adding a file
  that sorts after it moves the plain name to the new one.
- A `.png` beside a `.jpg` of the same name wins, because it is listed later.
  Generated thumbnails are always `.jpg` (see
  [thumbnail-generation](../thumbnail-generation/design.md)), so a hand-placed
  `.png` hides them.

`naturalLess` ignores whitespace and compares digit runs without parsing them,
so a long number can't overflow. It compares bytes otherwise, so capitals sort
before small letters.

The tests use the in-memory fakes in `internal/application/fakes_test.go` and
need no cloud credentials. `main_test.go` beside it gives the package its own
`TMPDIR`: packages are tested in parallel, and the check for leaked temporary
files counts what is in the shared work directory.
