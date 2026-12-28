# Routes Specification

## Purpose

Which addresses the server answers, what protects them, what the feed contains, and which settings the server needs before it starts.

## Requirements

### Requirement: The secret key is the only door

The index, the feed, the admin page and every admin API route SHALL exist only under `/<SECRET_KEY>/`. A request with any other prefix MUST get the same 404 as an address that doesn't exist.

#### Scenario: A wrong key

- **WHEN** `/wrong/index` is requested
- **THEN** the answer is 404

### Requirement: Gallery links stand alone

A gallery page SHALL open at its own address without the secret key, and MUST NOT contain the key or a link to the index or another gallery. An unknown gallery address MUST be a 404.

#### Scenario: Sharing one gallery

- **WHEN** someone opens a shared gallery link
- **THEN** they see that gallery
- **AND** nothing on the page leads to the others

### Requirement: The key does not leak

Every response SHALL carry `Referrer-Policy: no-referrer`, because the key is part of the address. The key MUST NOT be printed when the server starts.

#### Scenario: Opening a video from the index

- **WHEN** a visitor follows a link from a page under the secret key to the bucket
- **THEN** the bucket's host doesn't receive the address they came from

### Requirement: Security headers

Every response SHALL carry a content security policy that allows scripts and styles from this server only, and headers against framing, content sniffing and plain HTTP.

#### Scenario: Embedding a page

- **WHEN** another site puts a gallery in a frame
- **THEN** the browser refuses to show it

### Requirement: The feed

The feed SHALL list every gallery with its `name`, `category` and `videos`, and every video with its `name`, `url` and, when it has one, `thumbnail`. It MUST NOT contain bucket paths or gallery addresses.

#### Scenario: A video without a thumbnail

- **WHEN** a video has no thumbnail
- **THEN** its entry has no `thumbnail` key

### Requirement: Settings

The server SHALL refuse to start without `SECRET_KEY` and `BUCKET_NAME`. A command-line flag MUST win over the matching environment variable. The port defaults to 8080.

#### Scenario: Flag and variable both set

- **WHEN** `PORT=8080` is set and the server is started with `--port 9999`
- **THEN** it listens on 9999

### Requirement: Search engines stay out

`/robots.txt` SHALL disallow every path, and `/` MUST NOT reveal anything about the library.

#### Scenario: Visiting the root

- **WHEN** `/` is requested
- **THEN** the answer is an empty page
