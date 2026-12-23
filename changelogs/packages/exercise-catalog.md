# @repo/exercise-catalog

## 0.10.5

- Show solution videos in Studio's Exercise tab, with a short version on phones

## 0.10.4

- Change a routine's language with the arrow on its tab or from the Library menu

## 0.10.3

- Operate Inputs in the I/O Panel as push buttons, emergency stops, selector switches and potentiometers, and watch Outputs as lamps

## 0.10.2

- Bit Manipulation and register exercises open with their values in Binary, Hex or ASCII

## 0.10.1

- The Run Hours exercise now warns that a self-restarting timer loses time, and that some tests scan once a second

## 0.10.0

- Add byte-order exercises to the Bit Manipulation course, from swapping a register's bytes to reading a `REAL` from two Modbus registers
- Add the Strings and Text course, from cleaning a scanner code to reading hex text and checking a message checksum
- A value typed into an InOut in the I/O panel while stopped is saved as its start value, and exercises that read an InOut now start with data

## 0.9.4

- Exercise tests now say what they check, and catch common mistakes by name

## 0.9.3

- Add default input values to exercises, so the simulation shows the logic working from the start

## 0.9.2

- Finish a course to get a Certificate of Completion you can add to LinkedIn, share or print

## 0.9.0

- Add the Arrays and Buffers course — storage racks, sensor banks, batch analysis, queues and stacks
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Check a whole array in one test line — write `Ref_Samples: [0, 0, 0, 0]`, and a mismatch is reported once, not once per element

## 0.8.2

- Finish an exercise and Studio offers the next one in the course, skipping any you have already solved

## 0.8.1

- Reject AOI names that clash with a Logix data type such as `TIMER`, which a controller would refuse
- Every AOI now has EnableIn and EnableOut as built-in parameters

## 0.8.0

- Add Boiler Interlocks and Burner Control exercises

## 0.7.1

- Strengthen exercise vectors so invalid shortcut logic no longer passes

## 0.7.0

- Browse the exercises as ordered courses at rungs.dev/courses, each with its own page, progress and starting point
- The free tier is now the Boolean Logic course
- Add 10 new exercises to the catalog

## 0.6.0

- Fix timed exercise tests rejecting correct solutions; a second scan cadence now catches scan-counted timing
- Add per-case `scanTime` and hold-only steps to tests — timing checks can now run finer than the 100 ms default

## 0.5.0

- Add 20 playable exercises — math, bit logic, masked moves, filters, and sequencers — bringing the catalog to 60
- Reorder the catalog easiest-first and update which 20 exercises are free
- Tighten tests, reference solutions, and behavior notes across existing exercises, with worked binary examples
- Make timers keep accurate time when scans run late, modeled on measured ControlLogix® behavior

## 0.4.1

- CTUD exercise tests observe the enable low before expecting a count, matching controller prescan behavior

## 0.4.0

- Add ten exercises and reorder the catalog so concepts build on each other — 40 exercises now playable
- Add nine exercises spanning XOR logic, edge detection, timer patterns, run-time tracking, and configurable scaling
- Remove unused exercise test-hash helpers; no user-visible change
- Strengthen ten timed exercises with `hold` assertions — outputs must now stay steady through every scan of a phase
- Add `hold` to AOI unit tests — assert outputs keep their value on every scan of a step

## 0.3.0

- Add the One-Scan Delay exercise: one lamp follows a button instantly, another follows it one scan later
- Fix the Hysteresis exercise example to match its behavior: output turns on at the high limit and off at the low limit
- Move Press-Toggle Lamp after Rising Edge, raise it to medium difficulty, and clarify what it teaches

## 0.2.0

- Internal: move the PLC exercise specs into a shared catalog package with runtime validation
- Solve exercises in Ladder Diagram or Structured Text, with progress tracked independently per language
- Add exercise mode: open a practice exercise with its brief and runnable, locked acceptance tests
