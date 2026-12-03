# @repo/test-runner

## 0.7.2

- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 0.7.1

- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column

## 0.7.0

- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- A value typed into an InOut in the I/O panel while stopped is saved as its start value, and exercises that read an InOut now start with data
- Renaming a tag changes only its uses in ST, LD and tests, never the same word in a comment or quoted text

## 0.6.2

- Type errors now say what an instruction needs and which type your tag is, e.g. "needs a BOOL, but In_A is of type REAL"

## 0.6.0

- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Check a whole array in one test line — write `Ref_Samples: [0, 0, 0, 0]`, and a mismatch is reported once, not once per element
- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Stop a test at its first failing step, so the report names the defect once instead of repeating it for every later step

## 0.5.0

- Show clearer test failure messages with the failing scan's time, carried inputs, and the previous scan's value
- Add per-case `scanTime` and hold-only steps to tests — timing checks can now run finer than the 100 ms default
- Accept minute and hour units in test time values, so an hour-long wait reads `time: 1h` instead of `3600000ms`
- Explain test file mistakes better: typo suggestions, specific `advance` errors, and impossible BOOL or DINT values flagged

## 0.4.0

- Make timers keep accurate time when scans run late, modeled on measured ControlLogix® behavior
- Add OSRI and OSFI one-shot instructions and the FBD_ONESHOT data type to Structured Text

## 0.3.0

- Run a Logix-style prescan pass before the first scan; setting EnableIn to 0 now skips Logic and clears EnableOut

## 0.2.0

- Add `hold` to AOI unit tests — assert outputs keep their value on every scan of a step
- Run AOI tests through one shared runner everywhere — `runTestVectors` is now async with a pluggable executor

## 0.1.4

- Internal: move the PLC exercise specs into a shared catalog package with runtime validation

## 0.1.1

- @repo/runtime@0.1.1
