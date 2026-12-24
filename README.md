# Murdoku Helper

A small, single-page scratchpad for playing [Murdoku](https://en.wikipedia.org/wiki/Murdoku) puzzles.

![The full Murdoku Helper: grid on the left, tools on the right](screenshot1.png)

*An 8×8 puzzle mid-solve: room walls, obstacles, a colour tag (orange), placed letters with their rows and columns greyed out, and tool options on the right.*

## What it is (and isn't)

This is **not a solver and not a cheat.** It does not know the answer to any puzzle and will never tell you where a letter goes. The fun of Murdoku is working out the clues and deciding where everyone, and the victim, belongs, and that is still entirely up to you.

What it *does* do is replace the paper. When the puzzle book runs out of room for your thinking, or you are tired of rubbing out and redrawing the same grid, you can rebuild the puzzle here and experiment as much as you like. The only deduction it does is the basic row-and-column rule: place a letter and the rest of its row and column are greyed out so you can see the pattern.

## Running it

There is nothing to install. Open a terminal in this folder and run:

```
python3 -m http.server
```

Then open <http://localhost:8000> in your browser. (Any other static file server works too.)

Your work is saved automatically in your browser (local storage), so a refresh will not lose anything. Note that saves belong to the exact address, so `localhost:8000` and `localhost:8001` have separate boards.

## How to use it

### 1. Setup
Open the **Setup** panel and choose:
- **Rows / Columns**: set them independently, so non-square grids (e.g. 9×10) work.
- **Letters A to**: the last letter the puzzle uses. **V (the victim) is always added**, so "A to H" gives you A-H plus V.

Click **Set size (resets)**. The panel then folds away; click it to reopen.

### 2. Build the layout
Pick a tool in the **Tool** card:
- **Walls**: click or click-and-drag along grid lines to draw the thick room walls. Starting a drag on an existing wall erases instead.
- **Obstacles**: mark cells that can never hold a letter (tables, plant pots...). Click or drag; same erase behaviour.
- **Colours**: define your own colour tags with labels (e.g. "Chair") and paint cells with them. They are just notes for you and have no effect on the rules.

### 3. Try letters
Switch to **Letters** and pick a letter, then click a cell to place it (click again to remove).
- Greyed-out cells are blocked by the row/column rule. A dropdown lets you choose whether *any* placed letter blocks its row and column, or only the *selected* letter.
- A red cell means a conflict (a letter placed where the rule says it cannot go). You are free to place it anyway, which is handy for testing theories.
- The palette turns green as letters are placed, and a "Left to place" line shows what remains.
- **✕ note** places a red cross: your own "this space cannot be taken, based on the clues" marker. It does not block anything else.
- **Eraser** removes a letter or ✕ note.
- Keyboard: press a letter key to select that letter, `X` for the ✕ note, Backspace/Delete for the eraser.

### 4. Checkpoints
Once you are sure of a few letters, click **Save checkpoint**. Add more letters and try things out; if it goes wrong, click **Restore** to jump back to the saved letters and ✕ notes. You can keep several and rename them. Walls, obstacles and colours are not affected by restoring.

### Suspected rows and columns
In the Letters tool, click in the faint space above a column or beside a row to tag it with the selected letter, for example when the puzzle tells you "D is in this column". The cells in that line get a blue hatch: a softer "probably not available" marker that is only a hint and never blocks anything for real. It also shows over colour-tagged cells.

The same works for a whole room: in the Letters tool, hover along the inside of a room's walls (the whole room lights up), then click to mark it with the selected letter. Every cell in that room gets the blue hatch and a small letter in its corner. Click again with the same letter to remove it. Room hints follow the walls, so draw the walls first.

![Close-up of the grid, showing the hinted D column hatch and a G tag beside a row](screenshot2.png)

### Clearing things
The **Clear** panel (collapsed by default so you do not hit it by accident) clears walls, obstacles, tag colours, letters or ✕ notes individually.

## Notes
- Works on phones too: the layout stacks (grid on top, tools below) and you can drag a finger to draw walls, obstacles and colours.
- It is one file (`index.html`) with no dependencies.
