# MarvelHeroes

A SwiftUI app to browse Marvel heroes and villains, view character details, and build a personal squad.

## Features

- Browse Marvel characters with infinite scrolling
- Character detail pages
- Build a personal squad; squad state saved in UserDefaults and persists between launches
- Automatic fallback to local mock JSON data when the Marvel API is unavailable

## Tech

- SwiftUI
- Combine for reactive state
- Async/Await
- Alamofire
- Swinject for dependency injection
- UserDefaults for squad persistence
- MVVM, with view models/services resolved through Swinject

## API Configuration

All API keys, base URLs and secrets are managed in `APIConfig.xcconfig` at the repo root. The API manager reads from this config, keeping sensitive info out of the codebase.

## Mock Data Usage

Mock data is used not only for UI testing but also in normal usage because the Marvel API is frequently unavailable. Whenever the API is down, the app falls back to local mock JSON. During UI tests, mock data is always injected.

## Project structure

- `Marvel/` (app source)
- `MarvelTests/` (CharacterPageUnitTests, HomePageUnitTests, MarvelTests.swift)
- `MarvelUITests`
- `Marvel.xcodeproj`
- `APIConfig.xcconfig`

## How to Run

Add Marvel API credentials to `APIConfig.xcconfig`, open `Marvel.xcodeproj`, select a simulator, Run.

## Tests

Unit tests (home and character page suites). UI tests for main flows — home loads, navigating to character pages, adding a hero to a squad. Mock data is loaded automatically during UI tests, launch arguments inject mock data / reset UserDefaults, and key UI elements have accessibility identifiers.
