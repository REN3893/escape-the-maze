# ESCAPE THE MAZE: How to Play

A terminal maze game. You are lost inside a 32 x 32 maze and you can only see what is directly around you. Find the exit.

---

## 1. Goal

Reach the exit at the **back of the maze** (the top edge). The exit is the only opening in the outer wall.

You start at the **front of the maze** (the bottom), facing **NORTH**, which is the direction of the exit.

There is **no map**. You must find your way using only what the game tells you about your four neighbouring cells.

---

## 2. Starting the game

There are two easy ways to start. Both need only Python 3.10 or newer.

**Option A: the single file (easiest).** Run `main.py` from the repo root, next to the `escape-the-maze` folder. It contains the whole game, so nothing else is needed:

```
python main.py
```

**Option B: the package.** Go into the `escape-the-maze` folder, then into the `escape_the_maze` folder (the one that contains `cli.py`), and run `cli.py`:

```
cd escape-the-maze
cd escape_the_maze
python cli.py
```

Both start the same game. You can also run them by double-clicking or with your editor's Run button.

> `python -m escape-the-maze` (with hyphens) does not work, because Python module names can't contain `-`. Use `python cli.py` as above, or `python -m escape_the_maze` (with underscores) from the `escape-the-maze` folder.

1. Enter a **player name**.
2. If a saved game exists for that name, you are asked `Resume? (y/n)`.
   - `y` loads your saved position, direction and move count.
   - `n` starts a fresh game from the beginning.

### Valid names

A name is used as the save file name, so some characters are not allowed:

| Not allowed | Examples |
|---|---|
| Empty or only spaces | `""`, `"   "` |
| A dot | `a.b`, `..` |
| Slashes and path characters | `/` `\` `:` |
| Special characters | `*` `?` `"` `<` `>` `|` |
| Control characters | tab, newline |

Leading and trailing spaces are removed automatically (`"  Ann  "` becomes `Ann`).

---

## 3. Controls

Type a letter and press Enter. Letters are **not case-sensitive** and extra spaces are ignored.

| Key | Action | Costs a move? |
|:---:|---|:---:|
| `L` | Turn left (90°) | No |
| `R` | Turn right (90°) | No |
| `B` | Turn back (180°) | No |
| `F` | Move forward one cell | **Yes**, if it succeeds |
| `S` | Save the game | No |
| `Q` | Quit | No |

Anything else prints `Invalid command` and nothing happens.

---

## 4. What you see

Before every command the game shows what is around you, relative to the way you are facing:

```
You are facing NORTH.
  FRONT: Empty
  LEFT:  Wall
  RIGHT: Wall
  BACK:  Empty
Moves: 0
```

(This is an illustrative example, not the real starting view.)

- **Empty**: you can walk there.
- **Wall**: it's blocked.
- **FRONT / BACK / LEFT / RIGHT** change as you turn. If you face **EAST**, "front" is east, "right" is south, "left" is north and "back" is west.

> The view is **relative to you**, not to the map. Turning changes which side is "left".

---

## 5. Game mechanics

### Moving
`F` moves you one cell in the direction you are facing.
- If the cell is **empty**, you move and `Moves` goes up by 1.
- If it is a **wall**, you stay put, you see `A wall is blocking your way.`, and `Moves` does **not** change.

### Turning
Turning is free. It only changes the direction you face and never changes the move counter. You can turn as much as you like to look around.

### Walls
Everything outside the maze counts as a wall, so you cannot walk off the edge. The only way out is the exit.

### Move counter
`Moves` counts only **successful forward steps**. Turning, bumping into walls and saving do not count. The shortest possible route from the start to the exit is **56 moves**, so that is the best score you can get.

### Winning
You win the moment you step onto the exit cell. The game then prints how many moves it took, and your save file is deleted.

---

## 6. Saving and resuming

- Press `S` at any time to save. A save stores your **name, position, facing direction and move count**.
- Press `Q` to quit. Quitting does **not** save automatically, so press `S` first if you want to keep your progress.
- Next time, enter the same name and answer `y` to resume.
- There is **one save slot per name**. Saving again overwrites the previous save.
- Save files are in a `json/` folder inside the directory you ran the game from, for example `json/Ann.json`.
- Finishing the maze removes that save file.

If a save file is damaged or has been edited into something impossible (for example a position inside a wall), the game says `Unable to start the game` instead of crashing.

---

## 7. Tips

- **Keep track of where you are.** There is no map, so a sheet of paper helps. Note each turn and step.
- **Wall-follower trick:** keep one hand on a wall. Always try to turn to the same side first (say, right), and if that side is a wall, go forward, then left, then back. This is a good way to explore, but this maze has a few loops and small open areas, so it is not guaranteed to reach the exit. If you notice you are going in circles, change your plan.
- **Save often** before risky detours.
- **Dead ends:** if front, left and right are all `Wall`, press `B` and go back.
- **Don't trust "front" after turning.** Always read the facing direction line first.

Good luck!
