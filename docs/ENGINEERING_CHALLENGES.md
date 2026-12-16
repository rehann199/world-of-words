# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Bit-for-bit engine ports

**Problem**
Both puzzle engines existed in JavaScript, and a small difference would produce different grids.

**Engineering approach**
The word-path and crossword engines were ported to Dart and compared with the originals in parity tests.

**Trade-offs**
The port keeps the original structure rather than the most idiomatic Dart.

**Outcome**
The same seed gives the same puzzle.

---

## 2. A shared seeded random generator

**Problem**
Platform random generators do not agree with each other.

**Engineering approach**
A small 32-bit xorshift generator is implemented once and used by both engines.

**Trade-offs**
Its quality is enough for puzzle layout, not for security.

**Outcome**
Daily and endless puzzles are reproducible.

---

## 3. Two games, one shell

**Problem**
Duplicating progress, hints and purchases per mode invites drift.

**Engineering approach**
Both modes share the store, hint, achievement and leaderboard features.

**Trade-offs**
Shared features must handle the differences between modes.

**Outcome**
A change to hints or progress applies everywhere.
