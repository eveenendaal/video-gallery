# Releases Specification

## Purpose

How a change on `master` becomes a published container image, which tags it gets, and what a pull request has to pass.

## Requirements

### Requirement: Every release is a new version

A push to `master` that changes Go code, `assets/`, the Dockerfile, the release workflow or any file at the repository root SHALL publish a release: a new version tag, a patch higher unless the commit message asks for more, and an image built from that commit.

#### Scenario: A template changed

- **WHEN** a change to a template reaches `master`
- **THEN** a new version is tagged and its image pushed

#### Scenario: Only a spec changed

- **WHEN** a push changes only files under `openspec/` or `docs/`
- **THEN** nothing is released

### Requirement: Image tags

A release SHALL push one image to `ghcr.io/eveenendaal/video-gallery` tagged with its full version, its major.minor, its major and `latest`. The image MUST report that version with `--version`.

#### Scenario: Pinning a series

- **WHEN** a user runs the image tagged `2.0`
- **THEN** they get the latest `2.0.x` release

### Requirement: Published tags stay pullable

Cleaning up old images SHALL delete only untagged versions, and MUST NOT make a tagged one unusable.

#### Scenario: After the cleanup

- **WHEN** a release's cleanup has run
- **THEN** every published tag can still be pulled

### Requirement: This repository does not deploy

The workflows here SHALL stop at the published image. They MUST NOT hold credentials for a running deployment, since the repository is public.

#### Scenario: A release finishes

- **WHEN** the image has been pushed
- **THEN** no server has been changed by this repository

### Requirement: A small, unprivileged container

The image SHALL contain everything the application needs, `ffmpeg` included, and run as a user other than root.

#### Scenario: Running it

- **WHEN** the image is started with only the required settings
- **THEN** the server runs, and can generate thumbnails

### Requirement: One check to require

The `Test` check SHALL report on every pull request, whatever it changes. It MUST fail when a suite that ran failed or was cancelled, or when finding out what changed failed.

#### Scenario: A documentation change

- **WHEN** a pull request changes only documentation
- **THEN** the backend and frontend jobs are skipped and `Test` passes
