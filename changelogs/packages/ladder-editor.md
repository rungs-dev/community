# @repo/ladder-editor

## 0.15.4

- Run a ladder simulation rung by rung: set `Run by` to `Rung` in the I/O panel and see which rung ran last

## 0.15.3

- Change a routine's language with the arrow on its tab or from the Library menu

## 0.15.2

- Ladder rungs on a phone use smaller text and tighter spacing, so more of a rung fits on screen
- Ladder tag lists, instruction lists and error tooltips stay on screen on narrow screens
- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column

## 0.15.1

- Dragging an empty branch path onto the rung no longer deletes the branch, and the next instruction after Add branch goes after the branch
- Hover the add rung, add branch and add branch level buttons to see what each one does

## 0.15.0

- Add the `MEQ` (Mask Equal To) ladder instruction, which compares two numbers in only the bits a mask selects
- The Lamp Follow guide shows the icons to look for, asks phones to tap instead of drag, and hides its Test hint once you have tested

## 0.14.0

- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- Add `SWPB`, which puts the bytes of an `INT` or `DINT` in a new order, in Ladder and Structured Text
- A long value in a ladder box, such as a STRING full of `$00`, now ends in "…" and shows whole on hover, instead of stretching the box across the rung
- Typing `.` on a suggested tag completes its name and lists its members, in ladder boxes and in ST, so `Ref_Code.LEN` takes one edit
- The Status panel shows each ladder rung Studio cannot read, by its number and with its text

## 0.13.1

- After you delete every rung, the End rung is selected, so you can paste straight away without clicking
- Pasting instructions while the End rung is selected adds them as a new rung instead of doing nothing
- Shift-click the End rung to select every rung from the selected one to the last

## 0.13.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Add IsINF and IsNAN to the Compare tab — catch a REAL that has turned into infinity or "not a number"
- Remove the blank line ladder instruction boxes left under an operand with no value to show
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®

## 0.12.1

- Fix ladder copy and cut failing behind a stalled clipboard write, and warn instead of silently discarding them

## 0.12.0

- Add optional in-rung guidance support to the ladder editor

## 0.11.2

- Copy ladder selections more reliably and warn in the status panel when a clipboard write fails, instead of failing silently

## 0.11.1

- Align rung numbers with their wires, reposition diagnostic badges, and improve the End rung label

## 0.11.0

- Add drag-and-drop editing for ladder branches and multi-instruction selections.
- Add a draggable branch-level tool; toolbar drags preview the real rung, branch, and level shapes
- Hold ⌥ (macOS) or Ctrl to copy instead of move while dragging ladder elements
- On touch, a long-press starts a drag when moved and opens the context menu when released in place
- Remove dead code and merge duplicated instruction editing logic; no user-visible change
- Use Studio on phones and tablets: sidebars fold into drawers and the ladder editor supports touch editing

## 0.10.1

- Complete instruction and direct tag suggestions without interrupting keyboard navigation.
- Improve Tab and arrow-key editing across nested ladder instructions, and focus the first operand after insertion.
- Scope tag actions to the operand that opened the menu, restore ladder focus after tag creation, and hide diagnostics while inline controls are active.
- Remove the F2 shortcut for single-operand editing. Use Enter or type directly to edit an operand.

## 0.10.0

- Swap one ladder instruction for another in place — double-click it, then pick the new one from the list

## 0.9.0

- StaticLadderDiagram accepts tagValues to show preset and accumulator values inside static diagrams
- Show preset and accumulator values inside the timer and counter blocks on the ladder instruction pages

## 0.8.0

- Add OSR and OSF one-shot instructions to the Ladder Diagram

## 0.7.0

- New Ladder Diagram one-input math instructions: ABS, SQRT, and NEG (Math tab), with emulator-verified edge cases
- Add Ladder Logic AND, OR, XOR, NOT bitwise blocks and a Move/Logical toolbar tab
- Add Ladder Logic MVM, CLR, and BTD blocks to the Move/Logical tab
- Add NOP, AFI, and MOD ladder instructions
- Radix numeric literals in ST and Ladder: 16#, 2#, and 8# DINT bit patterns with underscore grouping

## 0.6.0

- Support array index expression operands like `BoolArray[(I + 1) * 2]` in ladder instructions, with caret-preserving input and no mid-expression wrapping.
- Edit tag defaults from block instructions
- Improve tag autocomplete in the ladder and structured text editors.
- Add ladder-editor region-tier keyboard editing
- Internal cleanup of ladder context menu and instruction tooltip components; no user-visible change.
- Print AOIs from the toolbar (or Ctrl/Cmd+P): tags, ladder routines with defaults and error highlights, ST, and tests.
- Accept negative scientific REAL literals (`-1.5e1`) in ladder block operands; reject `.5e2` and `+1.5e0`

## 0.5.0

- Add tooltip to toolbar instructions

## 0.4.0

- Introduce YAML-based test vectors foir AOIs
- Add yellow color for paused state visualization in ladder-editor

## 0.3.1

- Fix undo/redo functionality in Ladder editor

## 0.3.0

- Implement theme support
- Add static ladder diagram components
- Improve ladder simulation interface

## 0.2.4

- Add LIMIT to ladder-editor toolbar

## 0.2.3

- Add rung comments

## 0.2.2

- Add LIMIT instruction
- Auto-select next element after deletion
- Extend LD parser syntax support
- Add type aware create tag dialog in ladder-editor
- Improve ladder copy-paste functionality

## 0.2.1

- Fix dragged ladder element display
  Implement undo/redo
- Add tag autocomplete
- Implement copy/paste

## 0.2.0

- Add Ladder Diagram (LD) programming language
  - Ladder editor with drag-and-drop editing, branch support, and inline parameter editing
  - Full instruction set: bit (XIC, XIO, ONS, OTE, OTL, OTU), timer (TON, TOF, RTO), counter (CTU, CTD), math (ADD, SUB, MUL, DIV), compare (EQ, NE, GT, GE, LT, LE), move (MOV), reset (RES)
  - LD compiler pipeline: lexer, parser, semantic analysis, and JS code generation
  - DSL parser/serializer for ladder diagram persistence
  - Simulation integration with runtime energization highlighting and diagnostics
  - Shared ladder UI component library
  - Example LD AOIs: MotorControl, TrafficLight, TankLevel, Cylinder
