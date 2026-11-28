# GORILLAS — Portable Core Specification (pseudocode)

Status: DRAFT — realises docs/design-spec.md section by section; the Ace
Forth implementation cites the core-spec section each word realises.
Confidence marks: [C] confirmed, [S] supposition, [TBD] open (see
design-spec §8 for the probe that retires each).

## 0. Output and world model (normative)

```
World  = Grid(64 x 48 cells)            # the Ace's chunky PLOT grid [C]
Cell   = { lit: bool }                  # screen store IS the world; no shadow buffer [C]
Layer  = text glyphs over the grid      # score line, prompts (platform text layer)
```

- All positions, physics and collisions live in grid units; no pixel
  work. y grows DOWNWARD, row 0 at the top (matches the Ace grid).
- Drawing primitives the platform must supply (Ace names TBD probe 1.2):
  `PLOT(x,y)` set cell lit, `UNPLOT(x,y)` clear cell, `TEST(x,y)` read
  cell state (the Ace reads the screen-store bit; exact word TBD).
- Text overlay: row 0 = score/status line; prompts print at the text
  layer without disturbing the grid [S].

## 1. Data model

All state is 16-bit signed cells (Forth word size). The whole game state
fits in a handful of variables; no arrays beyond the screen itself.

```
GameState:
  seed      : int          # RNG state (2.0)
  scores    : (p1, p2)     # rounds won
  round     : int
  turn      : 0|1          # whose throw
  wind      : -9..9        # per-throw signed wind
  gorillas  : G1, G2
  banana    : {x, y, vx, vy, active}
G = { gx, gy }             # top-left of the 2x2 sprite; gy is its base row [S]
```

- SPRITE half-width 2 cells: `GORILLA_CELLS(g) = {(gx,gy),(gx+1,gy),(gx,gy+1),(gx+1,gy+1)}` [S]
  (sprite shape TBD design-spec §8; a redefined glyph is the polish path).
- Constants: `GRAVITY g = 1`, `WIND_DIV N = 4` (wind applies every Nth
  step) [S], `MAX_POWER = 100`, `EXPLOSION_RADIUS = 2`,
  `FALL_SHATTER_ROWS = 4`.

## 2. Randomness (TBD probe 1.5: ROM RND family vs own LCG)

Preferred: the stock ROM's random word if it exists and is deterministic
when seeded. Fallback, normative for cross-platform determinism:

```
rng_next():                     # 16-bit LCG, all values signed 16-bit
  seed = low16(seed * 25173 + 13849)
  return seed
rng_range(lo, hi):              # inclusive
  return lo + mod(rng_next(), hi - lo + 1)   # careful with signed mod
```

- [TBD] exact constants and the signed-mod word; the acceptance lever is
  that seed + round must regenerate an identical skyline on demand.

## 3. Skyline generation (design-spec §2)

```
SKY_ROWS = 12                            # bottom band [S]
generate_skyline(rng):
  for x = 0 .. 63:
    if rng_range(0,7) == 0 and run in progress: column gap of width 1-3
    else:
      h = rng_range(2, SKY_ROWS)        # building height
      for y = 47 downto 47-h+1: PLOT(x,y)
```

- Columns are independent; a visible gap every few columns keeps the
  skyline readable [S]. Exact law is a Phase-2 visual decision from
  screenshots.
- Building cells are ordinary lit cells; destruction is just UNPLOT.
  There is no separate terrain layer.

## 4. Gorilla placement

```
place_gorillas(rng):
  G1.gx = rng_range(2, 10)              # left band
  G2.gx = rng_range(53, 61)             # right band
  for each G in {G1, G2}:
    G.gy = topmost lit cell of column G.gx, minus 2   # stand on rooftop
    draw(G)
  G2 faces left, G1 faces right (if the sprite distinguishes) [S]
```

- The gorilla's base row sits ON the building top cell (gy+2 = first lit
  cell of the column). A 2-wide sprite needs both columns' tops checked;
  use the higher (smaller y) of the two, with the lower cell filled
  under the sprite foot if ragged [S].

## 5. Sun (design-spec §2)

```
draw_sun(): plot a small lit disc at (32, 4) via a hard-coded cell list
sun_flinch(): swap in alternate cell list for ~8 frames, then restore
```

- Sun cells are NOT destructible: explosion skips them, and a
  passing banana erases then the sun redraws [S].

## 6. Turn flow (design-spec §3)

```
prompt_turn(p):
  wind = rng_range(-9, 9); show wind
  angle = read_number("A?")            # 0..90  [TBD: 0..359 under/over]
  power = read_number("P?")            # 1..100
  [TBD: aiming preview — dotted first N steps, redrawn per input; cuttable]
  throw(p, angle, power)
```

```
read_number(prompt):                    # TBD probe 1.4: ROM key-capture pattern
  print prompt; acc = 0
  loop:
    k = wait_key()                     # STATIN/QUERY mechanism [S]
    if k = ENTER: return acc (0 allowed? no: re-prompt if invalid)
    if k = digit d: acc = acc*10 + d; echo d
    if k = delete: acc = acc/10; echo erase
    range-clamp on ENTER; invalid input re-prompts
```

## 7. Ballistics (design-spec §4)

```
throw(p, angle, power):
  (gx,gy) = arm cell of gorilla p       # above the sprite, facing side
  rad = angle scaled to a fixed-point sin/cos table   # 0..90 -> table lookup
  banana.vx =  power * cos(angle) / SCALE
  banana.vy =  power * sin(angle) / SCALE
  banana.x = gx; banana.y = gy - 1; active = true
  BEEP_throw()
  flight_loop()

flight_loop():
  while banana.active:
    for i = 1 .. SUBSTEPS:              # SUBSTEPS = 1 default [TBD granularity]
      step()
      if hit or impact or out: banana.active = false; break
    delay_to_frame_rate()              # probe 1.3 sets the pacing law

step():                                 # integer only; y grows downward
  banana.x  = banana.x + banana.vx
  banana.y  = banana.y - banana.vy
  if step_count mod WIND_DIV == 0: banana.vx = banana.vx + sign(wind)
  banana.vy = banana.vy - GRAVITY
  PLOT(trail cell at old position)      # trail persists until next throw [S]
  resolve()
```

- Fixed-point scale: velocities are stored multiplied by a power of two
  (e.g. 16) if whole-cell motion is too coarse; then x/y carry the same
  scale and PLOT uses the shifted value [TBD probe 1.3 visuals].
- sin/cos: a quarter-wave table of ~24-46 entries for 0-90 degrees, in
  the chosen fixed-point scale; over-hand shots (angle > 90) reuse
  cos's sign, only if the angle-range TBD resolves to 0-359 [TBD].

```
resolve():
  if banana cell ∈ GORILLA_CELLS(other):  win_round(p)
  elif x < 0 or x > 63:                    miss (NO wrap) [S]; end turn
  elif y < 0:                              above screen: keep flying (no ceiling)
  elif y > 47:                             ground miss: small ground crater? [S TBD]
  elif TEST(x,y) is lit:                   impact -> explode(x,y)
```

- Top-of-screen flight is allowed (y < 0 continues); the only ceiling is
  leaving x-bounds or hitting lit cells [S].

## 8. Explosion and destruction (design-spec §5)

```
explode(cx, cy):
  BEEP_explosion()
  for each cell (x,y) with manhattan-in-disc: x in cx-2..cx+2, y in cy-2..cy+2,
      (x-cx)^2 + (y-cy)^2 <= 4:            # radius-2 disc [S]
    if (x,y) ∈ GORILLA_CELLS(G1 or G2): win_round(thrower)
    elif (x,y) is sun cell: skip
    else: UNPLOT(x,y)
  fall_settle()

fall_settle():                            # one pass per animation frame
  changed = false
  for x = 0..63, for y = 45 downto skyline_top:   # bottom-up columns
    if TEST(x,y) lit and TEST(x,y+1) clear:
      move cell down one row; changed = true
  while changed: repeat next frame
  # shatter rule: a cell that ends up falling > FALL_SHATTER_ROWS
  # total is removed instead of landing [S] — track per-column fall distance
```

- [S] Fall animation: run fall_settle one pass per frame so collapse is
  visible; cells falling more than 4 rows total shatter (removed).
- Hit detection is the disc intersecting gorilla cells (a banana landing
  ON the gorilla via §7 resolve counts too; both paths call win_round).

## 9. Round and game loop (design-spec §1, §3)

```
game():
  scores = (0,0); round = 1
  while round <= 6:
    generate_skyline(); place_gorillas(); clear trail
    loop:                                # one round
      prompt_turn(turn);                 # ends via win_round or miss
      turn = 1 - turn
    # win_round increments scores, flashes winner, BEEP_fanfare,
    # clears the grid, continues to next round
  declare champion of the 6 rounds; BEEP_fanfare(); loop to title [S]
```

## 10. Audio events (design-spec §6)

```
BEEP_throw():      two short rising notes        # m n BEEP law: period = 8*m us [C]
BEEP_explosion():  one long low note
BEEP_fanfare():    three ascending notes
```

- All through the ROM's own BEEP; the emulator's speaker-event capture
  asserts them in acceptance target 5 [C pipeline].

## 11. Platform binding (Ace Forth)

Each core section maps to planned Forth words (~30 total, design-spec
§7). Draft dictionary layout (names preliminary until probes fix the
conventions):

```
% RNG (2): RNG  RNGRANGE          % scene (3-5): SKYLINE  GORILLA-DRAW  SUN
% input (2-3): NUMIN  KEY?         % flight (3): STEP  FLIGHT  RESOLVE
% destruction (3): BOOM  FALL     % game (4): ROUND  GAME  WIN  MISS
% audio (3): THROW-SFX BOOM-SFX WIN-SFX
```

- 1 KB user RAM budget: variables only + the dictionary itself; the
  screen store is the only world storage [C].
- Performance law: probe 1.3 must measure >= 25 physics steps/s
  interpreted; only STEP (and possibly TEST) may become an ASSEMBLER
  code word if the measurement says so [S].

## 12. Verifiers (map to acceptance targets, design-spec §9)

1. Each Phase-1 probe: headless emulator run + SVG screenshot.
2. Tape round trip: SAVE via the GUI blank-tape recorder → cold boot →
   `LOAD GORILLAS` → `Dict: GORILLAS OK` → `P` starts the game.
3. Scripted two-throw round ending in a gorilla hit, headless +
   screenshots; keystrokes injected through the emulator's key matrix.
4. All of the above on the stock 3 KB configuration.
5. Speaker-event capture asserts BEEP bursts after throw and impact.

## 13. Open TBDs carried from the design spec

- RNG source (probe 1.5) — §2 here.
- PLOT/UNPLOT/TEST word names (probe 1.2) — §0.
- Key-capture pattern (probe 1.4) — §6.
- Sprite shape (probe 2.2 screenshots) — §1.
- Angle range 0-90 vs 0-359; sub-cell granularity; aiming preview
  keep/cut (RAM trade) — §6-7.
- Interpreter speed (probe 1.3) — §11.
