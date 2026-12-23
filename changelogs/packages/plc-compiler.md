# @repo/plc-compiler

## 0.9.5

- Run a ladder simulation rung by rung: set `Run by` to `Rung` in the I/O panel and see which rung ran last

## 0.9.4

- The empty branch path warning now says to delete the path, not the whole branch

## 0.9.3

- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 0.9.2

- A `REAL` smaller than 1.17549435e-38 now counts as 0 in calculations and compares, as it does on a real controller

## 0.9.1

- Studio now warns about empty branch paths, which always pass power
- Ladder errors about an empty or wrongly filled operand now name the field you see and say what it needs, such as `XIC is empty. It needs a BOOL tag.`

## 0.9.0

- Add the `MEQ` (Mask Equal To) ladder instruction, which compares two numbers in only the bits a mask selects

## 0.8.0

- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- Add `SWPB`, which puts the bytes of an `INT` or `DINT` in a new order, in Ladder and Structured Text
- Structured Text accepts a bit number with a leading zero, such as `Word.07`, as ladder does
- Typing `.` on a suggested tag completes its name and lists its members, in ladder boxes and in ST, so `Ref_Code.LEN` takes one edit
- `FLL` from a `SINT` or `INT` into a `TIMER`, `COUNTER` or `CONTROL` now repeats the source's bytes over the whole structure, as a real PLC does
- Renaming a tag changes only its uses in ST, LD and tests, never the same word in a comment or quoted text
- The ST editor suggests every instruction it accepts, such as `UPPER` and `ABS`, and only where it can go, not any word already in the file
- Structured Text reports each syntax error once, and explains a `VAR` block, a time literal such as `T#5s` or a named argument

## 0.7.4

- Errors for instructions Studio doesn't have, such as `R_TRIG`, `MAX` or `ATN`, now say what to use instead
- Ladder now warns when a one-shot's storage bit is an input or output, and explains a rung that ends with `ONS`

## 0.7.3

- Fix timer and counter edge cases found by testing on a real controller; some test results may change

## 0.7.2

- Type errors now say what an instruction needs and which type your tag is, e.g. "needs a BOOL, but In_A is of type REAL"
- A number on a contact or coil now gets a hint: test it with a compare instruction, or store it with MOVE

## 0.7.1

- Ladder error messages name the tag or instruction at fault and say how to fix it

## 0.7.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Warn when a divisor is typed as zero, including inside an array index, where it stops the scan
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add IsINF and IsNAN to the Compare tab — catch a REAL that has turned into infinity or "not a number"
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Structured Text gains `**` for powers, plus TRUNC, LN, LOG, DEG, RAD and the arc trig functions
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®

## 0.6.4

- Show one Create Tag quick fix for an unknown array or member tag in Structured Text instead of three
- Flag a built-in such as `ABS` written without parentheses in Structured Text instead of compiling it
- Structured Text and the tag editor now agree on which names are reserved, so a tag the editor accepts always compiles

## 0.6.2

- Structured Text timer-reuse warning now fires only when different timer instructions share a tag, and names them

## 0.6.0

- Add OSR and OSF one-shot instructions to the Ladder Diagram
- Add OSRI and OSFI one-shot instructions and the FBD_ONESHOT data type to Structured Text
- Make timers keep accurate time when scans run late, modeled on measured ControlLogix® behavior

## 0.5.0

- New Ladder Diagram one-input math instructions: ABS, SQRT, and NEG (Math tab), with emulator-verified edge cases
- Add Ladder Logic AND, OR, XOR, NOT bitwise blocks and a Move/Logical toolbar tab
- Add Ladder Logic MVM, CLR, and BTD blocks to the Move/Logical tab
- Major faults now stop the scan: array subscript errors and negative timer presets abort at the faulting instruction
- Add NOP, AFI, and MOD ladder instructions
- Add Logix-style prescan scan mode; ONS and counter edges arm and timers reset so first-scan pulses match the controller
- ST no longer accepts TRUE/FALSE literals, matching Logix®: BOOL values are 1 or 0
- ST AND/OR/XOR/NOT are bitwise on numeric operands, matching Logix®; & synonym pinned; bitwise legal in subscripts
- CTUD baselines its edge memory on first execution, so an enable already high never counts as a rise
- Centralize data-type categories, ranges, and promotion rules in one registry
- Fix DINT math to wrap at 32 bits like a real controller, including MUL overflow and mid-expression results
- Analyzers and codegen read instruction operands from the per-language registry forms
- Show an error when a ladder timer (TON, TOF, RTO) runs with a negative PRE or ACC
- Runaway ST loops (WHILE/REPEAT/FOR) now stop after 1,000,000 iterations per scan with a clear diagnostic
- Radix numeric literals in ST and Ladder: 16#, 2#, and 8# DINT bit patterns with underscore grouping
- Derive ladder timer, counter, and coil mnemonic sets from the instruction registry
- Move timer and counter instruction semantics into one shared library used by both LD and ST
- Fix EXIT in Structured Text to stop only the innermost loop instead of ending the whole routine
- Catch mistakes in Structured Text math functions like ABS and SIN as you type them instead of when the program runs
- ST `MOD` by zero now returns 0 and `MOD` accepts REAL operands, matching observed Logix controller behavior
- Structured Text timers and counters ignore runtime .ACC writes, matching Logix
- Ladder timer negative-preset fault fires only when the timer times (TON/RTO true rung, TOF false); ACC never faults

## 0.4.2

- Fix ladder Timer Off Delay (TOF) so its output turns off exactly at the preset instead of one scan late
- Run Structured Text timers and counter whenever they are called; setting EnableIn to 0 no longer disables them
- Show the Timer Off Delay with Reset (TOFR) .ACC value counting up to the preset instead of down

## 0.4.0

- Warn when an OTE coil and another coil target the same tag in ladder routines.
- Flag every place a timer is reused in a routine, not just the second occurrence.

## 0.3.0

- Show errors in ladder and structured text when an array tag like `PhaseTimer.ACC` is used without an index.
- Studio now shows accurate live values for ladder array indexes that use expressions, such as `DintArray[I-1]`.
- Model numeric semantics on Studio 5000 Logix Designer (banker rounding, destination-driven division, 32-bit REAL precision; removes MIN/MAX).
- Unified ST/LD array subscript grammar: shared index-expression form, runtime bounds-fault
- Extract ladder syntax into dedicated package
- LD diagnostic attribution: walker-driven analysis with operand-level nodeId/span and per-rung lexer/parser gate; new compileLDProgram(ast | parseResult) API
- Align LD runtime fault messages with the editor's 0-based rung numbering. Previously `Array subscript fault` and similar runtime logs reported `Rung N+1` while the ladder editor displays the same rung as `N`, making it harder to locate the offending rung.
- Accept negative scientific REAL literals (`-1.5e1`) in ladder block operands; reject `.5e2` and `+1.5e0`

## 0.2.4

- Enforce LD rungs end with output instruction

## 0.2.2

- Add rung comments

## 0.2.1

- Add LIMIT instruction
- Implement warnings for repeated timer
- Extend LD parser syntax support
- Move ST/LD compile to a timeout-backed worker to prevent UI freezes

## 0.2.0

- Add Ladder Diagram (LD) programming language
  - Ladder editor with drag-and-drop editing, branch support, and inline parameter editing
  - Full instruction set: bit (XIC, XIO, ONS, OTE, OTL, OTU), timer (TON, TOF, RTO), counter (CTU, CTD), math (ADD, SUB, MUL, DIV), compare (EQ, NE, GT, GE, LT, LE), move (MOV), reset (RES)
  - LD compiler pipeline: lexer, parser, semantic analysis, and JS code generation
  - DSL parser/serializer for ladder diagram persistence
  - Simulation integration with runtime energization highlighting and diagnostics
  - Shared ladder UI component library
  - Example LD AOIs: MotorControl, TrafficLight, TankLevel, Cylinder

## 0.1.0

- Initial release
