# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[State]
    L2[Engines]
    L3[Services]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Store And Ads]
    L3 --> X2[Bundled]
```

## 2. Main flow

```mermaid
flowchart LR
    M[Mode] --> S[Seed]
    S --> G[Engine]
    W[Word lists] --> G
    G --> P[Puzzle]
    P --> R[Progress and leaderboard]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | Word path, crossword, daily, endless, store |
| State | Riverpod providers and go_router navigation |
| Engines | Word-path and crossword generators, seeded RNG |
| Services | Audio, hints, purchases, ads |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Cloud progress, Leaderboard, Analytics and crash reports |
| Store And Ads | Play Billing purchases, Ad mediation |
| Bundled | Word lists and clues |
