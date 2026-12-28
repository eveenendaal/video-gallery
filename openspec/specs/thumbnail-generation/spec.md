# Thumbnail Generation Specification

## Purpose

How a video gets a thumbnail, from one of its own frames or from a movie poster, and what the admin API may and may not do to the bucket.

## Requirements

### Requirement: Thumbnail from a frame

Generating a thumbnail SHALL extract a frame from around the requested time and store it beside the video as `<video name>.jpg`, whatever the video's own extension.

#### Scenario: A home movie

- **WHEN** a thumbnail is generated for `Home/Alice/Clip.mov`
- **THEN** it is stored as `Home/Alice/Clip.jpg`
- **AND** the next listing shows it

### Requirement: Blank frames are refused

A frame that is one solid colour MUST be refused, with an error that says so.

#### Scenario: A black opening

- **WHEN** the frame at the requested time is black
- **THEN** generation fails and nothing is stored

### Requirement: The old thumbnail survives a failure

An existing thumbnail SHALL be replaced only once the new image has been produced and checked.

#### Scenario: Extraction fails

- **WHEN** a thumbnail is regenerated and any step before the upload fails
- **THEN** the existing thumbnail is still there

### Requirement: Movie posters

A poster SHALL be looked up at TMDb by the chosen movie's ID, or by title when none is given, and stored like any other thumbnail. The search MUST drop everything from the first `(` or `[` in the title.

#### Scenario: A title with a year

- **WHEN** a poster is searched for `Alien (1979) [4K]`
- **THEN** the search is for `Alien`

### Requirement: Posters come from TMDb only

The server SHALL build a poster's address itself from TMDb's answer, never from the request. It MUST download only over HTTPS from TMDb's image host, and refuse an image over 25 MiB.

#### Scenario: Another host

- **WHEN** an image address points at any other host
- **THEN** nothing is downloaded

### Requirement: The TMDb key is optional and private

Without `TMDB_API_KEY` the server SHALL run, and poster lookups fail with an error that names the variable. The key MUST NOT appear in an error or a log line.

#### Scenario: TMDb can't be reached

- **WHEN** a request to TMDb fails on the network
- **THEN** the reported error doesn't contain the request's address or the key

### Requirement: Only media paths

The admin API SHALL accept a path only when it has the `Category/Gallery/File` shape and the right kind of extension: a video to generate from, an image to clear. Anything else MUST be refused with 400 before storage is touched.

#### Scenario: Clearing a video

- **WHEN** a request asks to clear `Movies/Classics/Film.mp4`
- **THEN** the answer is 400 and the video is still there

### Requirement: Progress

Generating one thumbnail and fetching a poster SHALL report each step as it starts, and end with progress 100, or with an error and progress -1.

#### Scenario: A failure halfway

- **WHEN** the video can't be downloaded
- **THEN** the last event carries the error and progress -1

### Requirement: Whole-library runs

The bulk API SHALL generate for every video without a thumbnail, or for every video when forced, and carry on past a failure. It reports how many succeeded and how many failed.

#### Scenario: One broken video

- **WHEN** one of ten videos can't be read
- **THEN** the other nine get a thumbnail
- **AND** the answer counts nine processed and one error
