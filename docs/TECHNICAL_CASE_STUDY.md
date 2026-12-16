# Technical Case Study: World of Words

Two word puzzles in one app: trace hidden word paths on a grid, or solve crosswords, with daily challenges and endless play. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

World of Words offers two complementary word games: a spatial one where words snake through a grid, and a classic clue-based crossword.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Reproducibility | Daily puzzles match for every player |
| Parity | Ported engines match the originals |
| Offline | Puzzles generate on the device |
| Reach | 15 interface languages |


## 3. Architecture

The main parts, from the interface down: Screens; State; Engines; Services. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Bit-for-bit engine ports

Both puzzle engines existed in JavaScript, and a small difference would produce different grids. So the word-path and crossword engines were ported to Dart and compared with the originals in parity tests. The port keeps the original structure rather than the most idiomatic Dart.

### A shared seeded random generator

Platform random generators do not agree with each other. So a small 32-bit xorshift generator is implemented once and used by both engines. Its quality is enough for puzzle layout, not for security.

### Two games, one shell

Duplicating progress, hints and purchases per mode invites drift. So both modes share the store, hint, achievement and leaderboard features. Shared features must handle the differences between modes.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router`, `google_fonts` |
| Engines | Pure Dart, parity-tested |
| Firebase | Cloud data, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |
| Audio | `audioplayers` |
