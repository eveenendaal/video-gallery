# Storage backends: how it is built

`StorageRepository` in `internal/domain/gallery/repository.go` is the contract:
`ListObjects`, `GetSignedURL`, `DeleteObject`, `DownloadObject`,
`UploadObject`. Two packages implement it, `internal/infrastructure/gcs/` and
`internal/infrastructure/r2/`, and `newStorageRepository` in `cmd/serve_cmd.go`
picks one. What to set for each is in the README under
[Storage Backends](../../../README.md#storage-backends).

To add a backend, implement the interface, add a case in
`newStorageRepository`, and add its settings to `Load` and `validate` in
`pkg/config/config.go`. `Load` accepts any `STORAGE_BACKEND`; an unknown one is
refused by `newStorageRepository`.

## Google Cloud Storage

`GetSignedURL` passes no signing key, so the client library works out a service
account from the credentials. Service account keys, impersonated and external
credentials and Google's own metadata server work. A person's own credentials
(`gcloud auth login --update-adc`) list the bucket but can't sign, and every
video is then left out: an empty library, with "Error creating signed URL" in
the log for each object.

`UploadObject` cancels its context when the copy fails, because closing the
writer would commit what had been written so far.

## Cloudflare R2

R2's S3-compatible API, through the AWS SDK with region `auto`, the account's
own endpoint and static credentials. Listing uses the paginator, since a page
of results is limited. The tests in `internal/infrastructure/r2/` run the
repository against a fake S3 server.

## The work directory

`WorkDir` is `video-gallery-thumbnails` under the system's temporary directory.
`ValidateWorkPath` guards it, and both backends call it first in
`DownloadObject` and `UploadObject`. A download is the whole video, so the
machine needs that much free temporary space for each one processed at once.
