# Pages Specification

## Purpose

What the index, gallery and admin pages show and let someone do, on a desktop and on a phone.

## Requirements

### Requirement: Index

The index SHALL list every category with its galleries, each with its name, its number of videos and its first video's thumbnail as a cover, or a plain cover when that video has none.

#### Scenario: Opening a gallery

- **WHEN** a gallery's card is clicked
- **THEN** that gallery's own page opens, at the address that can be shared

### Requirement: Gallery

A gallery page SHALL show its videos as tiles that link to the media itself. A video without a thumbnail MUST still have a tile that plays it. When most thumbnails are taller than wide, the tiles SHALL take the shape of a poster.

#### Scenario: A gallery of films

- **WHEN** most of a gallery's thumbnails are movie posters
- **THEN** its tiles are portrait and the posters aren't cropped

### Requirement: Admin filters

The admin page SHALL filter videos by name, category, gallery and whether they have a thumbnail. The filters MUST be kept in the page's address, so they survive the reload that follows an operation.

#### Scenario: Working through missing thumbnails

- **WHEN** the page is filtered to missing thumbnails and one is generated
- **THEN** the reloaded page has the same filter
- **AND** that video is no longer listed

### Requirement: Admin selection

Selecting all SHALL select only the videos the filters show. Bulk generating and clearing MUST ask for confirmation, and run at most the chosen number of operations at once.

#### Scenario: Select all with a filter

- **WHEN** a filter is active and select all is ticked
- **THEN** the hidden videos are not selected

### Requirement: Choosing a poster

Fetching a poster SHALL show the matching movies first and store nothing until one is chosen.

#### Scenario: The wrong movies

- **WHEN** none of the matches is right and the choice is cancelled
- **THEN** the video keeps its thumbnail

### Requirement: Outside text is never markup

Movie titles, error messages and names from the bucket SHALL be shown as text, and MUST NOT be able to add markup or scripts to a page.

#### Scenario: A title with markup

- **WHEN** a movie's title contains HTML
- **THEN** the page shows it literally
