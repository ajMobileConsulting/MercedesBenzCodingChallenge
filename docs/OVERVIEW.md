# MercedesBenzCodingChallenge - Overview

Repo owner: ajMobileConsulting (Lou, Digital Done 4 You). Last updated 2026-12-05 by Claude.

## Status

Portfolio / done. Two commits on 2024-12-18.

Lou (2026-12-04) asked to keep old and practice repos, not archive them: "some projects we can finish and polish together for iOS review when needed". If this one is picked up, the same iOS standards as the active apps apply (tests, zero warnings, HIG, App Review rules).

## What it is

An iOS coding challenge: a GitHub users list and a profile screen, using the public GitHub REST API.

| Question | Answer |
|---|---|
| Who it's for | Portfolio piece for Lou (job coding challenge, 2024-12-18). |
| Why it exists | Portfolio: shows MVVM + repositories, image cache, view states, error view and mocked unit tests. |
| Tech | Swift, UIKit, XCTest. |
| Services / data | GitHub REST API (`api.github.com/users`), no key. |
| Where it runs live | Nowhere. |

## File map

| Path | What |
|---|---|
| `MercedesBenzCodingChallenge/Network/` | Endpoints, network manager, decoder, errors |
| `MercedesBenzCodingChallenge/Repository/` | User + profile repositories |
| `MercedesBenzCodingChallenge/ViewModel/` | View models + view states |
| `MercedesBenzCodingChallenge/View/` | Controllers, cells, profile + error views |
| `MercedesBenzCodingChallenge/ImageStorage/` | Image cache |
| `MercedesBenzCodingChallengeTests/` | Repository + view model tests with mocks |

## More

- [ROADMAP.md](ROADMAP.md) - what is next (no active work)
