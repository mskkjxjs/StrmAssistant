# Strm Assistant for Emby

![logo](StrmAssistant/Properties/thumb.png "logo")

[简体中文](README.md)

A maintained fork of the full-featured [sjtuross/StrmAssistant](https://github.com/sjtuross/StrmAssistant), updated for **Emby Server 4.9 / 4.10** compatibility (verified on `4.9.1.90` and `4.10.3.0`).

## Features

1. Faster initial playback start via pre-extracted MediaInfo
2. Enhanced image capture and video preview thumbnails
3. Built-in & playback-behavior-based intro/credits detection (with STRM support)
4. Automatic multi-version merging for movies and TV shows
5. Exclusive MediaInfo extraction mode
6. Standalone external subtitle scanning
7. Custom fallback languages for TMDB / TVDB metadata
8. Alternative TMDB API / image endpoint configuration
9. Enhanced MovieDb / NFO people metadata & original-language posters
10. Enhanced Chinese search and Pinyin sort titles
11. MediaInfo persistence & restore (JSON)
12. HTTP(S) proxy server support
13. TMDB Episode Group scraping

## Installation & Updates

1. Download `StrmAssistant.dll` from [Releases](https://github.com/mskkjxjs/StrmAssistant/releases/latest) and place it into your Emby `plugins` directory.
2. Restart Emby Server and configure the plugin from the dashboard.
3. The built-in scheduled update task checks releases from this repository automatically.

For detailed documentation, see the [Wiki](https://github.com/mskkjxjs/StrmAssistant/wiki).

## Compatibility

- Emby Server `4.9.x` / `4.10.x` (`.NET 8.0`)

## Acknowledgements

Originally created by [sjtuross/StrmAssistant](https://github.com/sjtuross/StrmAssistant).
