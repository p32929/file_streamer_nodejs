# Changelog

What changed in file_streamer_nodejs, newest first. It has no releases or tags (`package.json` still has the starting 1.0.0), so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) and a clearer README.

## 2023-04

### Added

- Settings to deploy the server on Vercel.

## 2023-03

### Added

- First version: `GET /download?url=` fetches a file on the server and sends it back as a download, so CORS and hotlink rules on the other site stop getting in the way.
- `GET /pinterest?url=` finds the direct media links of a Pinterest pin, with a title, a thumbnail and the links by quality.

### Fixed

- The Pinterest finder now uses the pin address you give it instead of a fixed test link.
