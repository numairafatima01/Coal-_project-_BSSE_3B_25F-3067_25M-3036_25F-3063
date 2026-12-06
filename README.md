# Super Mario DOS (16-Bit x86 Assembly)

A classic 2D side-scrolling platformer built from scratch in **16-bit real-mode x86 Assembly (NASM)** and executed in **DOSBox** as a flat `.COM` binary (`ORG 100h`).

---

## 1. Group & Team Members (Group 14 — BSSE3B)

| Member Name | Roll Number | Assigned Modules | Source Files |
| :--- | :--- | :--- | :--- |
| **Numaira Fatima** | `25F-3067` | **Modules 1–5:** VGA Mode 13h Video & Double Buffering, Clipped Pixel/Rectangle Primitives, 16×16 Transparent Sprite Blitter, 60×12 Level Map & Tile Renderer | `video.asm`, `sprites.asm`, `level.asm` |
| **Ashna Ali** | `25M-3036` | **Modules 6–10:** Fast Horizontal Camera Scroll, Real-Time Keyboard ISR (`INT 09h`), System Timer ISR (`INT 08h`), 8.8 Fixed-Point Physics & Tile Collisions, Enemy Collisions & Flagpole Win | `camera.asm`, `input.asm`, `physics.asm`, `collide.asm` |
| **Noor Fatima** | `25F-3099` | **Modules 11–15:** Goomba & Koopa Enemy AI, Interactive Question Blocks/Coins/Mushrooms & 32-Bit Scoring, Custom 5×7 Thin-Font HUD & Banners, State Machine, PC Speaker Audio & Pause/Time Bonus | `enemies.asm`, `items.asm`, `ui.asm`, `states.asm`, `sound.asm`, `polish.asm` |

---

## 2. Build & Run Steps (DOSBox)

### Prerequisites
- **DOSBox** (v0.74-3 or later)
- **NASM** (Netwide Assembler for DOS/16-bit)

### Step-by-Step Commands
1. Open **DOSBox** and mount your project directory as the `C:` drive, then navigate to the game folder:
   ```bat
   mount c c:/assembly
   c:
   cd mario\mario
   ```
2. *(Optional — to recompile after editing `.asm` files)* Assemble the source files into `mario.com` using the build script or NASM:
   ```bat
   build.bat
   ```
   *(Manual NASM command: `nasm -f bin src\mario.asm -o mario.com`)*
3. Run the game executable:
   ```bat
   mario.com
   ```

---

## 3. Controls

| Key | Action |
| :--- | :--- |
| **Left / Right Arrow** | Accelerate and move Mario left or right |
| **Left Shift** | Hold while moving to sprint (increases max horizontal speed from `1.5` to `2.5` px/frame) |
| **Spacebar** | Variable-height jump (tap for a short hop, hold for a full jump) |
| **P** | Toggle Pause / Resume during active gameplay |
| **Enter** | Start game from Title screen, or start a New Game from Win / Game Over banners |
| **Esc** | Cleanly restore original BIOS `INT 08h`/`09h` vectors, silence PC speaker, restore text mode (`03h`), and exit to DOS |

---

## 4. Memory Architecture & Framebuffer Choices

- **Executable Format (`ORG 100h`):** Assembled as a standard DOS `.COM` file where `CS = DS = ES = SS` within a single 64 KB code/data segment.
- **Off-Screen Framebuffer (`[fb_seg] = CS + 1000h`):** Rather than drawing directly to VGA video memory (`0A000h`)—which causes visible flicker and sprite tearing—the engine reserves an off-screen 64,000-byte (`320 × 200`) framebuffer exactly **64 KB (`1000h` paragraphs) above the program's Code Segment (`CS`)** in conventional DOS RAM.
- **Double-Buffered Page Flipping:** All primitives (`PutPixel`, `FillRect`, `DrawSprite16`, `DrawTile`) write to `[fb_seg]`. Once a frame completes, the engine synchronizes with the VGA vertical retrace port (`03DAh`) and copies `[fb_seg]` to `0A000h` using `rep movsw` (`FlipBackBuffer` copies rows `16..191` for gameplay, while `FlipFullBuffer` copies all `320 × 200` pixels when the top HUD or a state banner updates).
- **Level Map Memory:** The immutable `60 × 12` level blueprint (`map_original`, 720 bytes) is copied into a mutable runtime array (`map_working`, 720 bytes) on every level start/reset so broken bricks and collected coins restore cleanly.

---

## 5. Game States & Debug Keys

### Game States (`[game_state]`)
- **`STATE_TITLE (0)`:** Displays the level preview with `"SUPER MARIO DOS / PRESS ENTER TO START"` centered on screen; waits for `Enter`.
- **`STATE_PLAYING (1)`:** Active gameplay loop running 30 FPS physics, enemy AI, AABB collision checks, camera scrolling, HUD countdown, and non-blocking audio.
- **`STATE_PAUSED (2)`:** Edge-triggered via the `P` key; halts physics, freezes the 300-second timer, silences PC speaker output, and renders `"PAUSED - PRESS P TO RESUME"` until `P` is pressed again.
- **`STATE_WIN (5)`:** Triggered when Mario touches the flagpole (`TILE_FLAG` at column 55); awards `+2,000` flagpole points plus `time_left × 50` time bonus, plays the victory fanfare, and displays `"YOU WIN! / ENTER: NEW GAME  ESC: EXIT"`.
- **`STATE_GAMEOVER (7)`:** Triggered when Mario loses all 3 lives (via enemy side-hit as Small Mario, falling below `PIT_Y = 192`, or timer expiration); displays `"GAME OVER / ENTER: NEW GAME  ESC: EXIT"`.

### Debug Keys
- **None:** No cheat or debug hotkeys are active in the release build; all gameplay rules, collisions, power-ups, and level transitions run under normal engine constraints.

---

## 6. Deviations, Bonus Features & Known Limitations

### Deviations & Bonus Features
- **Instant Super Mario Transformation:** Bumping a Mushroom Question Block (`TILE_QMUSH`) immediately powers up Small Mario into 32px Super Mario (`form = 1`, `hp = 2`) with `+1,000` points and sound feedback, rather than spawning a separate walking mushroom entity.
- **Dirty-Flagged Incremental Rendering:** Instead of redrawing all 231 visible tiles and copying 64 KB every frame, the engine uses `ScrollScreenLeft` (RAM scanline shifting via `rep movsb`), `EraseMarioTrail` (`2×3` tile restore), `EraseEnemies` (`2×2` tile restore), and `hud_dirty` gating to keep frame pacing smooth in DOSBox.
- **Consecutive Air-Stomp Combos & Custom 5×7 Font:** Includes escalating mid-air stomp multipliers (`100` to `8,000` points) and a custom bit-shifted `5×7` bitmap font renderer.

### Known Limitations
1. **Single Level Course:** Only one `60 × 12`-tile stage is built into `map_original`. *Fix:* Load external binary level files sequentially via DOS `INT 21h` (`3Dh`/`3Fh`) upon clearing each flagpole.
2. **Immediate Koopa Defeat (No Kickable Shell Projectile):** Although constants (`ENEMY_SHELL`, `SHELL_SPEED`) are defined in `mario.asm`, stomping a Koopa currently defeats it immediately rather than leaving a stationary/sliding shell. *Fix:* Transition stomped Koopas into `ENS_SHELL_STILL`/`ENS_SHELL_SLIDE` states in `collide.asm`.
3. **Monophonic PC Speaker Audio:** PIT Channel 2 generates single-channel square waves, so new sound effects interrupt active notes and there is no background music. *Fix:* Add AdLib/OPL2 FM synthesis (`388h`/`389h`) or software timer mixing.
