# Gallery Listing Specification

## Purpose

How the objects in one bucket become categories, galleries and videos, in what order, at which addresses, and how fresh the result is.

## Requirements

### Requirement: The bucket is the library

The library SHALL be exactly what the bucket holds. An object counts only at `Category/Gallery/File` with a supported video or image extension, in any case. Objects at another depth, with an empty part or with another extension MUST be ignored.

#### Scenario: A video at the wrong depth

- **WHEN** the bucket holds `Movies/film.mp4`
- **THEN** it appears nowhere

### Requirement: Thumbnail pairing

A video's thumbnail SHALL be the image in the same folder with the same name apart from the extension. A video without one MUST still be listed.

Videos in one folder that differ only in extension SHALL each be listed, sharing that thumbnail. The last by path keeps the name; each other one MUST add its extension, as in `Film (mov)`.

#### Scenario: Two formats of one video

- **WHEN** a gallery holds `Film.mov`, `Film.mp4` and `Film.jpg`
- **THEN** `Film` plays the `.mp4` and `Film (mov)` plays the `.mov`
- **AND** both show the thumbnail

#### Scenario: Same name in another gallery

- **WHEN** two galleries each have `Birthday.mp4` and only one has `Birthday.jpg`
- **THEN** only that gallery's video has a thumbnail

### Requirement: Natural order

Categories, galleries and videos SHALL be sorted by name with runs of digits compared as numbers.

#### Scenario: Numbered parts

- **WHEN** a gallery holds `Part 10` and `Part 2`
- **THEN** `Part 2` comes first

### Requirement: Galleries are named, not placed

A gallery SHALL be identified by its name alone. Folders with the same name in different categories MUST appear as one gallery, under the category of the video that sorts first.

#### Scenario: One name in two categories

- **WHEN** `Home/Shared/A.mp4` and `Movies/Shared/B.mp4` exist
- **THEN** there is one gallery `Shared` with both videos, under Home

### Requirement: Gallery addresses

A gallery's address SHALL depend only on its name and the secret key, so a shared link keeps working. With a long, random key it MUST be infeasible to guess, and MUST NOT help anyone find another gallery's address.

#### Scenario: New videos

- **WHEN** videos are added to a gallery whose link was shared
- **THEN** the link still opens it, with the new videos

#### Scenario: A new secret key

- **WHEN** the secret key changes
- **THEN** every gallery's address changes

### Requirement: Freshness

A listing SHALL be reused for 5 minutes. A thumbnail change made through the admin API MUST show on the next request.

#### Scenario: Uploading to the bucket directly

- **WHEN** a video is added to the bucket outside the application
- **THEN** it appears within 5 minutes

### Requirement: Storage failures

When the bucket can't be listed, or it holds media and no URL can be signed, the application SHALL answer 503 rather than as if the library were empty, and try again on the next request. A single object whose URL can't be signed MUST be left out without affecting the others.

#### Scenario: A short outage

- **WHEN** one listing fails and the next request's succeeds
- **THEN** the first request gets a 503 and the next shows the whole library

#### Scenario: An empty bucket

- **WHEN** the bucket can be listed and holds no media
- **THEN** the library is shown as empty, with status 200
