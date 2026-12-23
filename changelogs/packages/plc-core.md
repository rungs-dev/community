# @repo/plc-core

## 0.18.1

- Run a ladder simulation rung by rung: set `Run by` to `Rung` in the I/O panel and see which rung ran last

## 0.18.0

- Change a routine's language with the arrow on its tab or from the Library menu

## 0.17.0

- A new potentiometer or ramp gets a range around its value, such as 0 to 10000 for 5000, instead of a fixed range for its data type

## 0.16.1

- Studio examples open with push buttons, selector switches and potentiometers in the I/O panel

## 0.16.0

- Operate Inputs in the I/O Panel as push buttons, emergency stops, selector switches and potentiometers, and watch Outputs as lamps
- `.rungs` files keep the I/O Panel's pilot devices and InOut start values, and rungs.dev/rungs.schema.json describes the format for AI tools and editors
- When an older Rungs Studio opens after a newer one saved your project, it asks you to reload instead of saving over your work
- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 0.15.0

- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column
- An array tag's usage list offers only Local and InOut, so changing its usage keeps it an array
- Accept more ways to write a number: `-16#FF`, `- 5` and `5.` in ladder, `5.` in a `CPT` or `CMP` expression, and a leading `+` in Structured Text

## 0.14.1

- Ladder errors about an empty or wrongly filled operand now name the field you see and say what it needs, such as `XIC is empty. It needs a BOOL tag.`

## 0.14.0

- Add the `MEQ` (Mask Equal To) ladder instruction, which compares two numbers in only the bits a mask selects

## 0.13.0

- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- Add `SWPB`, which puts the bytes of an `INT` or `DINT` in a new order, in Ladder and Structured Text
- Structured Text accepts a bit number with a leading zero, such as `Word.07`, as ladder does
- Typing `.` on a suggested tag completes its name and lists its members, in ladder boxes and in ST, so `Ref_Code.LEN` takes one edit
- A value typed into an InOut in the I/O panel while stopped is saved as its start value, and exercises that read an InOut now start with data
- The ST editor suggests every instruction it accepts, such as `UPPER` and `ABS`, and only where it can go, not any word already in the file

## 0.12.2

- Errors for instructions Studio doesn't have, such as `R_TRIG`, `MAX` or `ATN`, now say what to use instead

## 0.12.1

- Trend no longer plots `EnableIn` and `EnableOut`, and autocomplete offers them only once you type `Enab`

## 0.12.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Raise the array size limit to 8192 elements
- Round a BOOL array size up to the next block of 32 — ask for 24 and you get 32
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add IsINF and IsNAN to the Compare tab — catch a REAL that has turned into infinity or "not a number"
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Structured Text gains `**` for powers, plus TRUNC, LN, LOG, DEG, RAD and the arc trig functions
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®
- Suggest whole-number tags in bit operands once you start typing their name, so `Packed.7` is reachable
- Say why a file will not open instead of loading an empty AOI named ParseError

## 0.11.0

- Reject AOI names that clash with a Logix data type such as `TIMER`, which a controller would refuse
- Every AOI now has EnableIn and EnableOut as built-in parameters

## 0.10.0

- Swap one ladder instruction for another in place — double-click it, then pick the new one from the list

## 0.9.0

- Point deprecated ladder mnemonics at their current name, so `GEQ` now says to use `GE`, and `MOV` to use `MOVE`
- Tell real ladder instructions rungs.dev does not support apart from names that are not instructions at all

## 0.8.0

- Add OSR and OSF one-shot instructions to the Ladder Diagram
- Add OSRI and OSFI one-shot instructions and the FBD_ONESHOT data type to Structured Text
- Allow instruction mnemonics like TON or OSR as tag names and stop AOI names from shadowing built-in instructions

## 0.7.0

- Centralize data-type categories, ranges, and promotion rules in one registry
- Instruction registry rows now carry per-language forms (st/ld), each with its own operands and docs link
- New Ladder Diagram one-input math instructions: ABS, SQRT, and NEG (Math tab), with emulator-verified edge cases
- Add Ladder Logic AND, OR, XOR, NOT bitwise blocks and a Move/Logical toolbar tab
- Add Ladder Logic MVM, CLR, and BTD blocks to the Move/Logical tab
- Add NOP, AFI, and MOD ladder instructions
- Radix numeric literals in ST and Ladder: 16#, 2#, and 8# DINT bit patterns with underscore grouping
- Derive ladder timer, counter, and coil mnemonic sets from the instruction registry
- Catch mistakes in Structured Text math functions like ABS and SIN as you type them instead of when the program runs

## 0.6.0

- Add exercise mode: open a practice exercise with its brief and runnable, locked acceptance tests

## 0.5.0

- Show errors in ladder and structured text when an array tag like `PhaseTimer.ACC` is used without an index.
- Edit tag defaults from block instructions
- Accept negative scientific REAL literals (`-1.5e1`) in ladder block operands; reject `.5e2` and `+1.5e0`
- Improve tag autocomplete in the ladder and structured text editors.
- Accept data type names like `DINT`, `BOOL`, `TIMER`, `FBD_TIMER`, and `FBD_COUNTER` as tag names, matching Studio 5000 Logix Designer®.
- New `FBD_TIMER` and `FBD_COUNTER` tags now default `.EnableIn` to 1, matching Studio 5000 Logix Designer®.

## 0.4.0

- Introduce YAML-based test vectors for AOIs

## 0.3.0

- Add Ladder Diagram (LD) programming language
  - Ladder editor with drag-and-drop editing, branch support, and inline parameter editing
  - Full instruction set: bit (XIC, XIO, ONS, OTE, OTL, OTU), timer (TON, TOF, RTO), counter (CTU, CTD), math (ADD, SUB, MUL, DIV), compare (EQ, NE, GT, GE, LT, LE), move (MOV), reset (RES)
  - LD compiler pipeline: lexer, parser, semantic analysis, and JS code generation
  - DSL parser/serializer for ladder diagram persistence
  - Simulation integration with runtime energization highlighting and diagnostics
  - Shared ladder UI component library
  - Example LD AOIs: MotorControl, TrafficLight, TankLevel, Cylinder

## 0.2.0

- Enhance tag value parsing and validation
- Enhance AOI schema and validation
- Integrate Zod for AOI validation

## 0.1.1

- Fix AOI import/export parser and serializer to support default values for local tags and array elements

## 0.1.0

- Initial release
