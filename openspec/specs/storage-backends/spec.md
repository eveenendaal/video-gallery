# Storage Backends Specification

## Purpose

What the application needs from a bucket, whichever cloud it is in: listing, signed links to the media, and safe reads and writes for thumbnails.

## Requirements

### Requirement: Choosing a backend

`STORAGE_BACKEND` SHALL select Google Cloud Storage (`gcs`, the default) or Cloudflare R2 (`r2`). The server MUST refuse to start with any other value.

#### Scenario: A mistyped backend

- **WHEN** the server starts with `STORAGE_BACKEND=s3`
- **THEN** it exits with an error that names the accepted values

### Requirement: One behaviour

Everything outside the backend itself SHALL work the same on both. The bucket layout, pages, feed and admin features MUST NOT depend on which one is used.

#### Scenario: Moving to the other cloud

- **WHEN** the same objects are served from the other backend with the same secret key
- **THEN** the galleries, their addresses and the feed's names are the same

### Requirement: Credentials

The `r2` backend SHALL refuse to start unless the account ID, access key ID and secret access key are all set, naming the missing one. The `gcs` backend SHALL use Application Default Credentials and ignore the R2 settings.

#### Scenario: A missing R2 key

- **WHEN** `STORAGE_BACKEND=r2` and `R2_ACCESS_KEY_ID` is empty
- **THEN** the server exits and names that variable

### Requirement: Media goes straight from the bucket

Pages and the feed SHALL link to media with signed GET URLs that expire after 24 hours. The bucket MUST be able to stay private, and media MUST NOT pass through the application.

#### Scenario: Playing a video

- **WHEN** a visitor opens a video from a gallery page
- **THEN** the browser fetches it from the bucket with the signed URL

### Requirement: Local files stay in one directory

A backend SHALL read and write local files only inside the application's own temporary directory, and MUST refuse any other path.

#### Scenario: A path outside it

- **WHEN** a download is asked to write to a path outside that directory
- **THEN** it fails before touching the disk or the bucket

### Requirement: Uploads are whole

An upload SHALL store a JPEG and replace any object with the same key. A failed upload MUST NOT leave a partial object or damage the previous one.

#### Scenario: The connection drops

- **WHEN** an upload fails halfway
- **THEN** the object that was there before is unchanged
