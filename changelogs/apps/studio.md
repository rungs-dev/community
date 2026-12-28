# studio

## 1.12.1

- Fix accented and Japanese characters disappearing as you type them in Relay's question box in Firefox

## 1.12.0

- Run a ladder simulation rung by rung: set `Run by` to `Rung` in the I/O panel and see which rung ran last
- Choose the scan period of the simulation in the I/O panel, from 10 to 1000 ms
- The Library now keeps your courses open or closed when you refresh the page, and marks your next exercise only while you are doing courses
- Relay keeps your chat when you open another AOI or exercise
- Improve Relay's help with failed tests and with building your own AOI
- Show solution videos in Studio's Exercise tab, with a short version on phones

## 1.11.0

- Open exercises from the Library, which now lists every course with your progress
- Exercises now open in an Exercise tab in the editor, with more room to read what to build
- Change a routine's language with the arrow on its tab or from the Library menu
- Switch between your own AOI and your exercises without losing your work
- Remove Example AOIs and Instruction Examples from the Library, which now lists the courses instead

## 1.10.3

- The empty branch path warning now says to delete the path, not the whole branch

## 1.10.2

- A potentiometer or ramp in the I/O panel keeps one width, so its row no longer jumps as the value changes
- Dragging a potentiometer moves its value from where it is, instead of jumping to the pointer
- A new potentiometer or ramp gets a range around its value, such as 0 to 10000 for 5000, instead of a fixed range for its data type
- Dragging a ramp shows the new setpoint in its field, and the ramp starts moving only when you let go

## 1.10.1

- Studio examples open with push buttons, selector switches and potentiometers in the I/O panel

## 1.10.0

- Operate Inputs in the I/O Panel as push buttons, emergency stops, selector switches and potentiometers, and watch Outputs as lamps
- `.rungs` files keep the I/O Panel's pilot devices and InOut start values, and rungs.dev/rungs.schema.json describes the format for AI tools and editors
- When an older Rungs Studio opens after a newer one saved your project, it asks you to reload instead of saving over your work
- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 1.9.0

- Paste tag rows copied from the Edit Tags tab of Logix Designer into the Tags table
- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column
- An array tag's usage list offers only Local and InOut, so changing its usage keeps it an array
- Bit Manipulation and register exercises open with their values in Binary, Hex or ASCII
- Ladder rungs on a phone use smaller text and tighter spacing, so more of a rung fits on screen
- Ladder tag lists, instruction lists and error tooltips stay on screen on narrow screens
- Accept more ways to write a number: `-16#FF`, `- 5` and `5.` in ladder, `5.` in a `CPT` or `CMP` expression, and a leading `+` in Structured Text
- A `REAL` smaller than 1.17549435e-38 now counts as 0 in calculations and compares, as it does on a real controller
- Move through the Tags table with the keyboard, resize or hide its columns, and edit a description without stopping the simulation

## 1.8.1

- Studio now warns about empty branch paths, which always pass power
- Ladder errors about an empty or wrongly filled operand now name the field you see and say what it needs, such as `XIC is empty. It needs a BOOL tag.`
- Dragging an empty branch path onto the rung no longer deletes the branch, and the next instruction after Add branch goes after the branch
- Hover the add rung, add branch and add branch level buttons to see what each one does

## 1.8.0

- Open a project in Studio from a link that carries the whole program
- A `.rungs` file Studio can't open now says what to fix in a dialog, with a button to copy the details
- Stop Studio reloading itself on a slow connection, and show Loading… until your program can run

## 1.7.1

- Learners in a group get every exercise unlocked, and the avatar menu now links to your Account page

## 1.7.0

- Import Add-On Instructions from Logix Designer .L5X files, or pick one from a whole project
- Add the `MEQ` (Mask Equal To) ladder instruction, which compares two numbers in only the bits a mask selects
- Export as .L5X now keeps the descriptions on array elements

## 1.6.0

- Add byte-order exercises to the Bit Manipulation course, from swapping a register's bytes to reading a `REAL` from two Modbus registers
- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- Add the Strings and Text course, from cleaning a scanner code to reading hex text and checking a message checksum
- Add `SWPB`, which puts the bytes of an `INT` or `DINT` in a new order, in Ladder and Structured Text
- Editing an array element's value in the Tags table no longer clears its description
- Structured Text accepts a bit number with a leading zero, such as `Word.07`, as ladder does
- A long value in a ladder box, such as a STRING full of `$00`, now ends in "…" and shows whole on hover, instead of stretching the box across the rung
- Typing `.` on a suggested tag completes its name and lists its members, in ladder boxes and in ST, so `Ref_Code.LEN` takes one edit
- The right-click menu in the ST and Tests editors shows its background and border again, in light and dark mode
- A failed test in the Status panel has Explain this test, which asks Relay what the test checks
- Saved and exported files keep backslashes, quotes, `$` and `}` in comments and descriptions exactly as typed
- `FLL` from a `SINT` or `INT` into a `TIMER`, `COUNTER` or `CONTROL` now repeats the source's bytes over the whole structure, as a real PLC does
- A value typed into an InOut in the I/O panel while stopped is saved as its start value, and exercises that read an InOut now start with data
- The I/O panel shows long values in full, such as a 10-digit `DINT`, instead of cutting off their last digits
- Opening another AOI or exercise starts a new Relay chat, so Relay answers about the work you have open
- Renaming a tag changes only its uses in ST, LD and tests, never the same word in a comment or quoted text
- The ST editor suggests every instruction it accepts, such as `UPPER` and `ABS`, and only where it can go, not any word already in the file
- Structured Text reports each syntax error once, and explains a `VAR` block, a time literal such as `T#5s` or a named argument
- The Status panel shows each ladder rung Studio cannot read, by its number and with its text

## 1.5.7

- Exercise tests now say what they check, and catch common mistakes by name
- Errors for instructions Studio doesn't have, such as `R_TRIG`, `MAX` or `ATN`, now say what to use instead
- Ladder now warns when a one-shot's storage bit is an input or output, and explains a rung that ends with `ONS`
- When Studio stops because of an error, it now explains what happened instead of showing a blank page, and lets you reload or save your work to a `.rungs` file

## 1.5.6

- Fix timer and counter edge cases found by testing on a real controller; some test results may change

## 1.5.5

- Improve the context Relay gets about your work
- Trend no longer plots `EnableIn` and `EnableOut`, and autocomplete offers them only once you type `Enab`

## 1.5.4

- Add default input values to exercises, so the simulation shows the logic working from the start
- Type errors now say what an instruction needs and which type your tag is, e.g. "needs a BOOL, but In_A is of type REAL"
- A number on a contact or coil now gets a hint: test it with a compare instruction, or store it with MOVE

## 1.5.3

- Studio now opens on a home screen
- Narrow Studio windows now use the phone layout
- The Tests tab now has Undo and Redo buttons in the toolbar, like the Logic and Tags tabs

## 1.5.2

- Finish a course to get a Certificate of Completion you can add to LinkedIn, share or print

## 1.5.1

- Signing in with an email code on a Plus exercise now opens it straight away

## 1.5.0

- The address bar now shows the open exercise, example or draft, and reloading the page keeps you there

## 1.4.2

- Ladder error messages name the tag or instruction at fault and say how to fix it
- After you delete every rung, the End rung is selected, so you can paste straight away without clicking
- Pasting instructions while the End rung is selected adds them as a new rung instead of doing nothing
- Shift-click the End rung to select every rung from the selected one to the last
- Move Relay, the AI tutor, to the GPT-6 Luna model

## 1.4.1

- A Studio tab left open across an update keeps simulating instead of breaking the editor

## 1.4.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Add the Arrays and Buffers course — storage racks, sensor banks, batch analysis, queues and stacks
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add IsINF and IsNAN to the Compare tab — catch a REAL that has turned into infinity or "not a number"
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Structured Text gains `**` for powers, plus TRUNC, LN, LOG, DEG, RAD and the arc trig functions
- Raise the array size limit to 8192 elements
- Suggest whole-number tags in bit operands once you start typing their name, so `Packed.7` is reachable
- Round a BOOL array size up to the next block of 32 — ask for 24 and you get 32
- Warn when a divisor is typed as zero, including inside an array index, where it stops the scan
- Say why a file will not open instead of loading an empty AOI named ParseError
- Remove the blank line ladder instruction boxes left under an operand with no value to show
- Stop the Next exercise button opening an exercise you do not have access to
- Explain why a tag was refused instead of silently declining to add the row
- Stop a test at its first failing step, so the report names the defect once instead of repeating it for every later step
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®

## 1.3.4

- Explain a compiler error with Relay straight from the Status panel
- Finish an exercise and Studio offers the next one in the course, skipping any you have already solved

## 1.3.3

- Show the lamp-follow guide to all new Ladder Diagram users

## 1.3.2

- Improve Relay guidance for timer outputs and tag editing

## 1.3.1

- Hide EnableIn and EnableOut from the simulation panel, so the inputs you can toggle are your own

## 1.3.0

- Save an AOI as an .L5X file you can import into Logix Designer®
- Fix ladder copy and cut failing behind a stalled clipboard write, and warn instead of silently discarding them
- Keep Studio usable when Relay fails to load after an update instead of showing a blank page
- Open Studio when the browser blocks site storage, such as in private browsing
- Every AOI now has EnableIn and EnableOut as built-in parameters
- Reject AOI names that clash with a Logix data type such as `TIMER`, which a controller would refuse
- Show one Create Tag quick fix for an unknown array or member tag in Structured Text instead of three
- Flag a built-in such as `ABS` written without parentheses in Structured Text instead of compiling it
- Structured Text and the tag editor now agree on which names are reserved, so a tag the editor accepts always compiles
- Stop Safari reloading Studio when you leave while a panel is still loading

## 1.2.1

- Show the compiler errors when you run tests on Logic that does not compile
- Reload a tab left open across a deploy instead of failing to load

## 1.2.0

- Add Boiler Interlocks and Burner Control exercises
- Add optional in-rung guidance support to the ladder editor

## 1.1.1

- Strengthen exercise vectors so invalid shortcut logic no longer passes
- Copy ladder selections more reliably and warn in the status panel when a clipboard write fails, instead of failing silently
- Fix a crash on startup when a saved project restored open editor tabs that no longer matched the saved AOI
- Save exercise progress for anonymous users when Studio is opened directly, not just from a rungs.dev page

## 1.1.0

- Add 10 new exercises to the catalog
- Align rung numbers with their wires, reposition diagnostic badges, and improve the End rung label
- Replace the sidebar Practice link with Courses

## 1.0.1

- Progress made before signing in now follows you into your account more reliably, with a safer hand-over behind the scenes
- Watch Dylan's Tutorial, a community video walkthrough of Studio, linked from the sidebar next to Documentation

## 1.0.0

- Graduate Studio out of beta: the ladder editor, Structured Text, and simulation are stable at 1.0
- Use Studio on phones and tablets: sidebars fold into drawers and the ladder editor supports touch editing
- Add drag-and-drop editing for ladder branches and multi-instruction selections.
- Add a draggable branch-level tool; toolbar drags preview the real rung, branch, and level shapes
- Hold ⌥ (macOS) or Ctrl to copy instead of move while dragging ladder elements
- On touch, a long-press starts a drag when moved and opens the context menu when released in place

## 0.11.3

- Complete instruction and direct tag suggestions without interrupting keyboard navigation.
- Improve Tab and arrow-key editing across nested ladder instructions, and focus the first operand after insertion.
- Sign in with a one-time code emailed to you, alongside Google and GitHub
- Scope tag actions to the operand that opened the menu, restore ladder focus after tag creation, and hide diagnostics while inline controls are active.

## 0.11.2

- Swap one ladder instruction for another in place — double-click it, then pick the new one from the list

## 0.11.1

- Stop the docs site and Studio from loading blank right after a new version ships

## 0.11.0

- Show clearer test failure messages with the failing scan's time, carried inputs, and the previous scan's value
- Add per-case `scanTime` and hold-only steps to tests — timing checks can now run finer than the 100 ms default
- Accept minute and hour units in test time values, so an hour-long wait reads `time: 1h` instead of `3600000ms`
- Fix test editor autocomplete: right suggestions at every indent and correct indentation when pressing Enter
- Explain test file mistakes better: typo suggestions, specific `advance` errors, and impossible BOOL or DINT values flagged
- Structured Text timer-reuse warning now fires only when different timer instructions share a tag, and names them

## 0.10.1

- Point deprecated ladder mnemonics at their current name, so `GEQ` now says to use `GE`, and `MOV` to use `MOVE`
- Speed up Relay replies by moving the AI tutor to GPT-5.6-Luna model
- Tell real ladder instructions rungs.dev does not support apart from names that are not instructions at all

## 0.10.0

- Add OSR and OSF one-shot instructions to the Ladder Diagram
- Add OSRI and OSFI one-shot instructions and the FBD_ONESHOT data type to Structured Text
- Pause the simulation while Studio sits in a background tab, and resume it when you come back
- Make timers keep accurate time when scans run late, modeled on measured ControlLogix® behavior
- Remove the What you'll learn section from the exercise panel
- Allow instruction mnemonics like TON or OSR as tag names and stop AOI names from shadowing built-in instructions

## 0.9.0

- New Ladder Diagram one-input math instructions: ABS, SQRT, and NEG (Math tab), with emulator-verified edge cases
- Add Ladder Logic AND, OR, XOR, NOT bitwise blocks and a Move/Logical toolbar tab
- Add Ladder Logic MVM, CLR, and BTD blocks to the Move/Logical tab
- Major faults now stop the scan: array subscript errors and negative timer presets abort at the faulting instruction
- Add NOP, AFI, and MOD ladder instructions
- Radix numeric literals in ST and Ladder: 16#, 2#, and 8# DINT bit patterns with underscore grouping
- ST AND/OR/XOR/NOT are bitwise on numeric operands, matching Control Logix®; & synonym pinned; bitwise legal in subscripts
- Stop suggesting an invalid tag type when you create a tag for the SIZE or reset (RES) instructions
- Fix DINT math to wrap at 32 bits like a real controller, including MUL overflow and mid-expression results
- Show an error when a ladder timer (TON, TOF, RTO) runs with a negative PRE or ACC
- ST no longer accepts TRUE/FALSE literals, matching Logix®: BOOL values are 1 or 0
- Fix EXIT in Structured Text to stop only the innermost loop instead of ending the whole routine
- Catch mistakes in Structured Text math functions like ABS and SIN as you type them instead of when the program runs
- ST `MOD` by zero now returns 0 and `MOD` accepts REAL operands, matching observed Logix controller behavior
- Structured Text timers and counters ignore runtime .ACC writes, matching Logix

## 0.8.5

- Show Relay's thinking while it prepares an answer, with full thoughts on click

## 0.8.4

- Improve Relay chat: explain ladder logic in plain terms, and suggest a new AOI when your goal doesn't fit the exercise

## 0.8.3

- Add `hold` to AOI unit tests — assert outputs keep their value on every scan of a step

## 0.8.2

- Fix ladder Timer Off Delay (TOF) so its output turns off exactly at the preset instead of one scan late
- Stop Relay replying with raw ladder DSL — it now describes rung changes in plain words
- Stop Relay flagging valid Ladder rungs as errors and telling you to delete semicolons
- Add Scan Cycle docs and teach Relay to explain the one-scan delay from rung and statement order
- Run Structured Text timers and counter whenever they are called; setting EnableIn to 0 no longer disables them
- Show the Timer Off Delay with Reset (TOFR) .ACC value counting up to the preset instead of down

## 0.8.1

- Rename Studio's Exercises sidebar link to Learn and point it to the new learn.rungs.dev catalog
- Patch Relay giving inaccurate guidance on Studio's simulation timing, compiler errors, and ladder edits

## 0.8.0

- Show a cookie banner so you can accept or reject product analytics
- Sort the Tags table by clicking the Name, Data Type, or Usage column header
- Sign in to Studio with your Google or GitHub account
- Groundwork for the upcoming Rungs Learn launch: exercise mode

## 0.7.2

- Add an optional Description to your AOI — shown in the print header and surfaced to Relay.
- Relay improvements.

## 0.7.1

- Warn when an OTE coil and another coil target the same tag in ladder routines.
- Fix thumbs up/down feedback on Relay replies.
- Relay chat improvements
- Flag every place a timer is reused in a routine, not just the second occurrence.

## 0.7.0

- Show errors in ladder and structured text when an array tag like `PhaseTimer.ACC` is used without an index.
- Support array index expression operands like `BoolArray[(I + 1) * 2]` in ladder instructions, with caret-preserving input and no mid-expression wrapping.
- Accept data type names like `DINT`, `BOOL`, `TIMER`, `FBD_TIMER`, `FBD_COUNTER` as tag names, matching Logix Designer®.
- Studio now shows accurate live values for ladder array indexes that use expressions, such as `DintArray[I-1]`.
- New `FBD_TIMER` and `FBD_COUNTER` tags now default `.EnableIn` to 1, matching Studio 5000 Logix Designer®.
- Model numeric semantics on Studio 5000 Logix Designer (banker rounding, destination-driven division, 32-bit REAL).
- Print AOIs from the toolbar (or Ctrl/Cmd+P): tags, ladder routines with defaults and error highlights, ST, and tests.
- Status panel logs now reset on each test or simulation run, so output reflects the latest action.
- Improve tag autocomplete in the ladder and structured text editors.
- Edit tag defaults from block instructions
- Fix the `FOR_DO` instruction example to iterate `0 to storageCount - 1`, avoiding an out-of-bounds read each scan.
- Add ladder-editor region-tier keyboard editing
- Improve Relay chat error messages so rate-limit and connectivity failures explain the cause and suggest a fix.
- Accept negative scientific REAL literals (`-1.5e1`) in ladder block operands; reject `.5e2` and `+1.5e0`
- Improve Relay agent

## 0.6.3

- Fix ladder-editor rendering issue

## 0.6.2

- Add tooltip to ladder toolbar

## 0.6.1

- Relay assistant improvements

## 0.6.0

- Add Relay AI Chat
- Add links to exercises.rungs.dev

## 0.5.1

- Minor bug fixes

## 0.5.0

- Introduce YAML-based test vectors for AOIs
- Implement quick fix functionality for tag creation
- Unify status panel into terminal-style log stream
- Add yellow color for paused state visualization in ladder-editor

## 0.4.7

- Add pause and step controls to simulation
- Change library AOI items to open on single click instead of double click
- Fix undo/redo functionality in Ladder editor
- Fix tag editor creating unnecessary undo steps when selecting rows or saving without changes
- Renaming a tag now updates its name in all editors

## 0.4.6

- Add dark mode
- Improve ladder simulation interface

## 0.4.5

- Add LIMIT to ladder-editor toolbar

## 0.4.4

- Add rung comments

## 0.4.3

- UI improvements
- Rebuilt tag editor with undo/redo and row selection

## 0.4.2

- Fix Monaco init
- Reset editor state on example AOI load
- Add LIMIT instruction
- Auto-select next element after deletion
- Implement warnings for repeated timer
- Extend LD parser syntax support
- Move ST/LD compile to a timeout-backed worker to prevent UI freezes
- Add type aware create tag dialog in ladder-editor
- Improve ladder copy-paste functionality

## 0.4.1

- Fix dragged ladder element display
  Implement undo/redo
- Add tag autocomplete
- Implement copy/paste

## 0.4.0

- Add Ladder Diagram (LD) programming language
  - Ladder editor with drag-and-drop editing, branch support, and inline parameter editing
  - Full instruction set: bit (XIC, XIO, ONS, OTE, OTL, OTU), timer (TON, TOF, RTO), counter (CTU, CTD), math (ADD, SUB, MUL, DIV), compare (EQ, NE, GT, GE, LT, LE), move (MOV), reset (RES)
  - LD compiler pipeline: lexer, parser, semantic analysis, and JS code generation
  - DSL parser/serializer for ladder diagram persistence
  - Simulation integration with runtime energization highlighting and diagnostics
  - Shared ladder UI component library
  - Example LD AOIs: MotorControl, TrafficLight, TankLevel, Cylinder

## 0.3.5

- Add Example AOIs to the library

## 0.3.4

- Replace onboarding UI with automatic AOI bootstrap
- Open AOI trend when starting simulation only for new users

## 0.3.3

- Add PostHog React error tracking
- Open AOI trend when starting simulation

## 0.3.2

- Add PostHog custom events

## 0.3.1

- Implement gate screen for mobile devices

## 0.3.0

- Implement AOI sharing functionality
- Add dialog for creating AOIs with user-defined names

## 0.2.0

- Enhance tag value parsing and validation
- Migrate state management from Redux to Zustand
- Improve AOI file import/export functionality
- Enhance AOI schema and validation
- Integrate Zod for AOI validation

## 0.1.1

- Fix trend's tooltip and markers positioning
- Add version info
- Temporarily disable the local "My AOIs"

## 0.1.0

- Initial release
