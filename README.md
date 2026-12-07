# What2Watch for tvOS (earlier EntInfoTV snapshot)

A tvOS app for Apple TV that shows trending films and series across streaming services. It is inspired by the browse experience of Apple TV+ and Prime Video but is not tied to any single service: trends and recommendations come from The Movie Database (TMDB), and each title shows where it can be watched.

This repository is an earlier snapshot of EntInfoTV: it has the same code and history up to the "Add navbar brand overlay" commit (February 2026). Development continued in [EntInfoTV](https://github.com/bluehawana/EntInfoTV), which adds the EntInfo logo assets, navigation bar branding and higher-quality TMDB images. Use that repository for the current version. The Xcode project and target are still named `EntInfoTV` here. A cross-platform mobile app with the same purpose is in [ReactNative-EntInfo](https://github.com/bluehawana/ReactNative-EntInfo).

## Why this app

Finding something to watch usually means switching between several services without knowing what is actually popular. EntInfoTV puts TMDB's trending data first, so you can see what people are watching without being limited to one provider.

## Features

- Home, Movies, Series, Global and Search tabs
- Apple TV-style hero carousel and poster rows, with focus sections for remote navigation
- Detail pages with overview, rating, metadata and watch providers
- TMDB-powered trends and discovery

## Tech stack

Swift, SwiftUI, MVVM (one view model per screen), async networking to the TMDB API. Target: tvOS 26.1.

## Setup

1. Provide a TMDB API key (v3 key or v4 read access token). The app looks for `TMDB_API_KEY` in this order: the Xcode scheme environment, a local `EntInfoTV/.env` file (gitignored), then `Info.plist`.

   ```
   TMDB_API_KEY=YOUR_TMDB_V4_TOKEN
   ```

2. Build and run on the tvOS simulator:

   ```
   xcodebuild build -project EntInfoTV.xcodeproj -scheme EntInfoTV -destination 'platform=tvOS Simulator,OS=26.1,name=Apple TV'
   ```

   Or open `EntInfoTV.xcodeproj` in Xcode and run the Apple TV simulator.

## Credentials

- `.env` is gitignored and must not be committed.
- Never push API keys or tokens to git.

## Notes

- Watch-provider links come from TMDB's watch-providers endpoint.
- This product uses the TMDB API but is not endorsed or certified by TMDB.
