Welcome to the **Enjoy Player** wiki — a native Flutter language-learning media player for Android, iOS, macOS, Windows, and Linux. Flutter web is intentionally unsupported.

Enjoy Player combines local and YouTube playback with interactive transcripts, dictionary lookup, vocabulary review, pronunciation assessment, and line-bounded shadow-reading practice. Optional account sync and configurable AI providers extend the local-first experience.

## Quick links

- [[Getting Started]] — prerequisites, setup, run, and verification
- [[Architecture]] — feature-first layout, state, routing, and data flow
- [[Player]] — playback engines and permanent media surface
- [[Transcripts]] — subtitle sources, translation, and lookup
- [[Echo Mode]] — shadow reading and pronunciation scoring
- [[Library]] — local and cloud media navigation
- [[Persistence]] — Drift schema, migrations, and recovery
- [[Release and CI]] — quality gates and platform packaging

## Technology

| Concern | Choice |
|---|---|
| UI | Flutter and Material 3 |
| State | Riverpod 3 |
| Playback | `media_kit`; WebView for YouTube |
| Persistence | Drift and native SQLite |
| Navigation | `go_router` |
| AI | `ai_sdk_dart` provider ecosystem |
| Logging | `package:logging` through `logNamed()` |

The repository is currently version **0.8.0+9**. Contributor requirements and quality gates are defined in [AGENTS.md](https://github.com/baizhiheizi/enjoy_player/blob/main/AGENTS.md).
