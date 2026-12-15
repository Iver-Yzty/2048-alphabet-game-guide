# 2048 Alphabet Game — Complete A–Z Reference & Strategy Guide

A concise open reference, A–Z tile progression table, keyboard cheatsheet, and strategy handbook for **2048 Alphabet Game** — a zero-dependency browser puzzle where matching letters merge from `A + A = B` up to `K` (2048) and beyond to `Z`.

- **Play Online (Flagship Edition):** https://2048alphabetgame.online/
- **Play Minimalist Color Edition (White / Pink / Purple / Blue 2048):** https://2048alphabetgame.online/white-2048/
- **Full A–Z Tile Value Chart:** https://2048alphabetgame.online/letters/
- **In-Depth Strategy Guide:** https://2048alphabetgame.online/strategy/

---

## A–Z Tile Progression Table

Every letter tile represents a power of 2, starting with `A = 2`. Reaching **`K` (2,048)** wins the classic run; Endless Mode lets you keep merging toward `Z`.

| Letter | Classic 2048 Value | Power of 2 | Milestone |
| :---: | ---: | :---: | :--- |
| **A** | 2 | 2^1 | Base spawn tile |
| **B** | 4 | 2^2 | Occasional spawn tile |
| **C** | 8 | 2^3 | Early opening |
| **D** | 16 | 2^4 | Early opening |
| **E** | 32 | 2^5 | Mid-game builder |
| **F** | 64 | 2^6 | Mid-game builder |
| **G** | 128 | 2^7 | Corner anchor checkpoint |
| **H** | 256 | 2^8 | Mid-to-late transition |
| **I** | 512 | 2^9 | Late-game chain |
| **J** | 1,024 | 2^10 | One merge from victory |
| **K** | **2,048** | **2^11** | **Classic Victory Tile** |
| **L** | 4,096 | 2^12 | Endless Mode Tier 1 |
| **M** | 8,192 | 2^13 | Endless Mode Tier 2 |
| **N** | 16,384 | 2^14 | Expert Tier (4x4 / 5x5) |
| **O** | 32,768 | 2^15 | Master Tier |
| **P–Z** | 65,536 → 67,108,864 | 2^16 → 2^26 | 5x5 Mega Board Endless Challenge |

---

## Core Strategy Summary (4x4 Classic)

1. **Lock your highest tile in one corner** (e.g., bottom-right) and avoid moving it out of that anchor cell.
2. **Build a monotonic snake chain** along your anchor edge (`K → J → I → H`) so smaller merges cascade cleanly into your highest letter.
3. **Restrict yourself to 2–3 primary directions** (e.g., Down and Right, with Left as backup). Only swipe Up when the anchor row is completely full and cannot shift.
4. **Save your 5 Undos for late-game emergencies** (`I + I → J` or `J + J → K`), not early `A/B` misclicks.

---

## Controls & Board Modes

| Control / Mode | Details |
| :--- | :--- |
| **Move Tiles** | `Arrow Keys`, `W A S D`, or touch swipe on mobile/tablet |
| **Undo Move** | `Z` key (up to 5 Undos per run) |
| **Restart Run** | `R` key |
| **Board Sizes** | `3x3 Fast` (quick sprint), `4x4 Classic` (standard), `5x5 Mega` (high-letter Endless runs) |
| **Color Themes** | Classic playful letter palette on [2048 Alphabet Game](https://2048alphabetgame.online/) or porcelain minimalist themes on [White 2048](https://2048alphabetgame.online/white-2048/) |

---

## License

Documentation and reference tables in this repository are released under the MIT License.
