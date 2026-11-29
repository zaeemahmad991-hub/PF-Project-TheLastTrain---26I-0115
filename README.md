# The Last Train - Programming Fundamentals Project

CS-1002: Programming Fundamentals (AI & DS)

**Student:** Zaeem Ahmad (26I-0115)

A turn-based console rescue game. The player moves through a 5-floor building, collects items, rescues an injured passenger and a stranded cat, unlocks a security cabinet with a 3-digit code, and boards the last train before Energy or Time runs out.

## Design Rules
- **No structs, no classes.** All game state lives in primitive variables (`int`, `char`, `bool`) and parallel arrays indexed by `[floor-1][room-1]`.
- Floor and room numbers are **1-based** in every function parameter (floor 1-5, room 1-4). Arrays are 0-based.
- Every array access is bounds-checked.

## Folder Structure
| Folder | Contents |
|---|---|
| `include/` | Header files: `config.h`, `state.h`, `level.h`, `simulator.h`, `physics.h`, `switches.h`, `logger.h`, `util.h`, `viewer_iface.h` |
| `src/core/` | Source files: `main_core.cpp`, `level.cpp`, `simulator.cpp`, `physics.cpp`, `switches.cpp`, `logger.cpp`, `util.cpp`, `viewer_iface_core.cpp` |
| `data/` | `building.txt` (map), `initial-state.txt` (starting values), test inputs `test_win.txt`, `test_lose.txt`, `test_invalid.txt` |
| `out/` | `savegame.txt` and `game_summary.txt` from a completed sample run |
| `docs/` | `Project_Diagram.jpg`, `Flowchart.png`, `ConsoleUI.png` |

## Module Responsibilities
| File | Job |
|---|---|
| `level.cpp` | Parses `building.txt` into the connection and room-item arrays, reads `initial-state.txt`, validates the start room with a BFS reachability check |
| `physics.cpp` | Room connections (doors, windows, stairs, lifts), traversal rules, resource and score updates, inventory helpers |
| `switches.cpp` | Lift rules, locked door, fuse installation, cabinet code check |
| `simulator.cpp` | Game loop, command parsing, command handlers, end conditions |
| `logger.cpp` | Save and load game state, final summary report |
| `viewer_iface_core.cpp` | ASCII map, status dashboard, room details, objectives checklist |
| `util.cpp` | Clamping, string trimming and comparison, headers, screen clearing |

## Build
```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
```
The project compiles with zero warnings.

## Run
Create the output folder once, then start the game:
```bash
mkdir -p out
./last_train
```
1. Choose `1` for a new game or `2` to load `out/savegame.txt`.
2. Enter a start floor and room, for example `4 2`.
3. Type commands at the `>` prompt.

## Commands
| Command | Example | Effect |
|---|---|---|
| `move <floor> <room>` | `move 4 1` | Move to a directly connected room |
| `inspect` | `inspect` | Search the room and discover clue digits |
| `collect <symbol>` | `collect <` | Pick up an item |
| `use <symbol>` | `use %` | Use an item (fuse, medical kit, cat carrier, train key) |
| `unlock <code>` | `unlock 427` | Open the security cabinet in F5-R1 |
| `objectives` | `objectives` | Show the mission checklist |
| `save` | `save` | Save to `out/savegame.txt` |
| `help` | `help` | List commands |
| `quit` | `quit` | End the game |

## Running the Test Inputs
The game reads commands line by line, so a test file can replace the keyboard:
```bash
./last_train < data/test_win.txt      # full winning route from F4-R2
./last_train < data/test_lose.txt     # runs out of Time
./last_train < data/test_invalid.txt  # bad commands and blocked moves
```
Expected result of `test_win.txt`: **MISSION COMPLETE, Score 480/520, Energy 15, Time 8.**

## Verifying Determinism
Run the same input twice and compare both the screen output and the summary file:
```bash
./last_train < data/test_win.txt > run1.txt
cp out/game_summary.txt summary1.txt
./last_train < data/test_win.txt > run2.txt
diff run1.txt run2.txt
diff summary1.txt out/game_summary.txt
```
No output from `diff` means the runs are identical. The game uses no random numbers and no timestamps.

## Design Decisions
- **Lift 1** connects Floor 1 and Floor 2. The shaft sits between R2 and R3, so a ride can enter and exit through either room (for example F1-R2 to F2-R3). Moving between R2 and R3 on the same floor is not possible.
- **Lift 2** stops on Floors 2, 4 and 5 (R4). It works after the fuse is installed and the Lift Pass is collected, or for up to 3 trips with the Emergency Access Card.
- **`MAX_TIME = 100`** and **two energy packs** in F1-R4, as confirmed by the course instructor.
- Instant items (energy pack, toolkit, observation token) charge the pickup cost and then apply their bonus.
- Clue digits are discovered with `inspect`. The Train Key is tracked by an objective flag, not the inventory.
- Every room is a valid start, but a full win is only possible from Floor 4 (R1, R2) and Floor 5. From lower floors Time runs out, which matches the instructor's answer that the mission cannot be completed from every room.
- Failed actions (blocked moves, missing items, wrong room) print a reason and cost nothing.

## Release
The submitted and demonstrated version is tagged **`v1.0.26I-0115`**. To reproduce it:
```bash
git checkout v1.0.26I-0115
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
./last_train < data/test_win.txt
```
