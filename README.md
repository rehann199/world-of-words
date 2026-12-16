<div align="center">

<img src="assets/branding/app-icon.png" alt="World of Words app icon" width="110" />

# World of Words

**Two word puzzles in one app: trace hidden word paths on a grid, or solve crosswords, with daily challenges and endless play.**

**Android**<br/>
Flutter · Dart · Riverpod · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<table>
  <tr>
    <td><img src="assets/screenshots/world-of-words-word-path.webp" width="250" alt="Letter grid with found words highlighted in colour" /></td>
    <td><img src="assets/screenshots/world-of-words-crossword.webp" width="250" alt="Crossword with a clue and on-screen keyboard" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Live App

<p>
  <a href="https://play.google.com/store/apps/details?id=com.futurewatch.wordverse"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

On Google Play as **World of Words: Search Puzzle**.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying World of Words](https://futurewatch.co/contact?type=product&ref=world-of-words) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co). |
<!-- fw-sale:end -->

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A word-puzzle app with word-path and crossword modes |
| **Platform** | Android (Flutter) |
| **Modes** | Levels, daily challenges and endless play |
| **Help** | Letter and word hints, and undo |
| **Progress** | Leaderboard, achievements and an in-app store |
| **Languages** | 15 interface languages |
| **Code size** | About 37k lines of Dart, with 45 test files |


## Live Product Showcase

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/world-of-words-word-path.webp" width="220" alt="Letter grid with found words highlighted in colour"/><br/><sub><b>Word path</b><br/>Trace words to clear the grid</sub></td>
    <td align="center"><img src="assets/screenshots/world-of-words-crossword.webp" width="220" alt="Crossword with a clue and on-screen keyboard"/><br/><sub><b>Crossword</b><br/>Clues and keyboard</sub></td>
    <td align="center"><img src="assets/screenshots/world-of-words-daily-path.webp" width="220" alt="Daily word path challenge"/><br/><sub><b>Daily word path</b><br/>A new grid each day</sub></td>
    <td align="center"><img src="assets/screenshots/world-of-words-daily-crossword.webp" width="220" alt="Daily crossword in progress"/><br/><sub><b>Daily crossword</b><br/>Letter and word hints</sub></td>
  </tr>
</table>

## Key Features

- **Word path.** Drag through adjacent letters to remove each hidden word.
- **Crossword.** Clue-based grids with a built-in keyboard.
- **Daily.** Date-based challenges in both modes.
- **Endless.** Generated puzzles beyond the level list.
- **Progress.** Leaderboard and achievements.

## Engineering Highlights

### Bit-for-bit engine ports
- **Problem:** both puzzle engines existed in JavaScript, and a small difference would produce different grids.
- **Approach:** the word-path and crossword engines were ported to Dart and compared with the originals in parity tests.
- **Outcome:** the same seed gives the same puzzle.

### A shared seeded random generator
- **Problem:** platform random generators do not agree with each other.
- **Approach:** a small 32-bit xorshift generator is implemented once and used by both engines.
- **Outcome:** daily and endless puzzles are reproducible.

### Two games, one shell
- **Problem:** duplicating progress, hints and purchases per mode invites drift.
- **Approach:** both modes share the store, hint, achievement and leaderboard features.
- **Outcome:** a change to hints or progress applies everywhere.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="World of Words system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    M[Mode] --> S[Seed]
    S --> G[Engine]
    W[Word lists] --> G
    G --> P[Puzzle]
    P --> R[Progress and leaderboard]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router`, `google_fonts` |
| Engines | Pure Dart, parity-tested |
| Firebase | Cloud data, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |
| Audio | `audioplayers` |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
