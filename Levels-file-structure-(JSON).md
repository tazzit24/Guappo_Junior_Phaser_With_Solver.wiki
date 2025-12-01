# Levels JSON

A short, clear description of the `assets/levels/levels.json` format and each key used by the game loader.

---

## Top level
- Root object must contain `levels` (array).
- `levels` is an array where each entry describes one level.

Example:
```json
    {
      "levels": [
        { "level": "1", "detail": { ... } },
        { "level": "2", "detail": { ... } }
      ]
    }
```

**Note that level 0 is the demo level, so it is not meant to be played as is.**

---

## Each level item
- `level` — string representing level id ("0", "1"...). Convert to integer in game code.
- `detail` — object containing the level data (see below).

---

## `detail` properties (simple per-property explanation)

- `wappo`
  - Type: string (cell index)
  - Meaning: player's starting cell.
  - Example: `"20"`
  - Constraints: parseable to an integer in board index range.

- `basescore`
  - Type: string (integer)
  - Meaning: base/target score for the level (how many moves are needed to solve the level).
  - Example: `"7"`

- `traps`
  - Type: array of strings (cell indices)
  - Meaning: cells containing traps.
  - Example: `["19","23"]`
  - Constraint: indices must be in board range (e.g., 0–35).

- `beehives`
  - Type: array of strings (cell indices)
  - Meaning: cells with beehives (goal)
  - Example: `["17","18","32"]`

- `gaps`
  - Type: array of strings (cell indices)
  - Meaning: holes or blocked cells on the board.
  - Example: `["4","10","24","27","31"]`

- `enemies`
  - Type: array of objects
  - Example enemy object:
        {
          "step": "1",
          "cell": "17",
          "axis": "H",
          "dir": "E",
          "order": "0"
        }
  - Fields breakdown:
    - `cell` (string) — starting cell index for this enemy.
    - `step` (string) — number of moves from 1 to 2 (coerce to integer).
    - `axis` (string) — allowed movement axis:
      - `"H"` => horizontal movement only.
      - `"V"` => vertical movement only.
      - `"D"` => diagonal movement only.
    - `dir` (string) — starting direction:
      - If `axis` == `"H"`, allowed dir is `"E"` (east) or `"W"` (west).
      - If `axis` == `"V"`, allowed dir is `"N"` (north) or `"S"` (south).
      - If `axis` == `"D"`, allowed dir is `"NE"` (north-east) or `"SE"` (south-east) or `"NW"` (north-west) or `"NE"` (north-east).
    - `order` (string) — index/order for spawn or processing (coerce to integer).

- `friends`
  - Type: array of objects (similar structure to `enemies` but without `axis/dir`)
  - Example friend object:
        { "step":"1", "cell":"11", "order":"0" }
  - Fields:
    - `cell` — starting cell index.
    - `step` — number of moves from 1 to 2
    - `order` — ordering index.

---

## Board conventions
- The data uses zero-based cell indexes, e.g., 0..35 in practice — this implies a 6 × 6 board (36 cells).
- Indexing positions (0..35) map to tiles left-to-right, top-to-bottom.

---

## Validation checks
- Confirm `levels` is present and is an array.
- For each level:
  - `level`: parseable integer, unique across file.
  - `detail`: object exists.
- For `cell` values (wappo, enemies, friends, arrays):
  - parse to integer and enforce 0 ≤ cell < boardSize (inferred boardSize = 36).
- For `step` and `order`: parse to integers and ensure non-negative.
- Arrays: check duplicate entries

---

## Quick example (concrete)
Level 0 (demo) example:
```json
    {
      "level":"0",
      "detail":{
        "traps":["19","23"],
        "enemies":[{ "step":"1", "cell":"17", "axis":"H", "dir":"E", "order":"0" }],
        "basescore":"5",
        "beehives":["17","18","32"],
        "gaps":["4","10","24","27","31"],
        "friends":[{ "step":"1", "cell":"11", "order":"0" }],
        "wappo":"20"
      }
    }
```