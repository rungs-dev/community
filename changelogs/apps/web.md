# web

## 1.14.3

- Exercise pages now have one Open in Studio button; choose Ladder Diagram or Structured Text in Studio

## 1.14.2

- Add a counters video to the counter docs and a solution video to the Select Between exercise
- Run a ladder simulation rung by rung: set `Run by` to `Rung` in the I/O panel and see which rung ran last
- Choose the scan period of the simulation in the I/O panel, from 10 to 1000 ms
- Show solution videos in Studio's Exercise tab, with a short version on phones

## 1.14.1

- Add a pilot devices video to the I/O Panel docs and a solution video to the Voting Lamp exercise
- Switch between your own AOI and your exercises without losing your work

## 1.14.0

- Add a guide to how Plus groups work, linked from the Pricing page, and call group plans Plus groups everywhere

## 1.13.2

- The home page now leads with courses and practice exercises, with a Start learning button and a new video of a learner solving an exercise
- Show YouTube tutorial videos on the docs pages they explain
- The empty branch path warning now says to delete the path, not the whole branch
- Show a solution video on exercises that have one

## 1.13.1

- Dragging a potentiometer moves its value from where it is, instead of jumping to the pointer
- A new potentiometer or ramp gets a range around its value, such as 0 to 10000 for 5000, instead of a fixed range for its data type
- Dragging a ramp shows the new setpoint in its field, and the ramp starts moving only when you let go

## 1.13.0

- Operate Inputs in the I/O Panel as push buttons, emergency stops, selector switches and potentiometers, and watch Outputs as lamps
- `.rungs` files keep the I/O Panel's pilot devices and InOut start values, and rungs.dev/rungs.schema.json describes the format for AI tools and editors
- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 1.12.2

- Paste tag rows copied from the Edit Tags tab of Logix Designer into the Tags table
- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column

## 1.12.1

- Explain how to build and edit branches in the ladder editor, in the docs and in Relay

## 1.12.0

- Document the `.rungs` file format, so you or an AI tool can write a project by hand and open it in Studio

## 1.11.1

- Group managers who can't leave or delete their account now see why straight away, and leaving a group asks you to type leave to confirm

## 1.11.0

- Delete your account from the new Account page
- Add group plans: buy seats on the pricing page, invite learners, follow their progress and reuse seats for each new class

## 1.10.1

- The Run Hours exercise now warns that a self-restarting timer loses time, and that some tests scan once a second

## 1.10.0

- Add the `MEQ` (Mask Equal To) ladder instruction, which compares two numbers in only the bits a mask selects
- Import Add-On Instructions from Logix Designer .L5X files, or pick one from a whole project, and finish in Studio any logic it can't run yet

## 1.9.0

- Add byte-order exercises to the Bit Manipulation course, from swapping a register's bytes to reading a `REAL` from two Modbus registers
- Document `STRING` tags and the string and conversion instructions for Ladder and Structured Text
- Add the Strings and Text course, from cleaning a scanner code to reading hex text and checking a message checksum
- Document `SWPB` for Ladder and Structured Text

## 1.8.1

- Exercise tests now say what they check, and catch common mistakes by name

## 1.8.0

- Add a blog post on Rungs Studio's first year in numbers
- Stop a page that doesn't exist from reloading over and over while you are signed in

## 1.7.1

- Add default input values to exercises, so the simulation shows the logic working from the start
- Type errors now say what an instruction needs and which type your tag is, e.g. "needs a BOOL, but In_A is of type REAL"

## 1.7.0

- Finish a course to get a Certificate of Completion you can add to LinkedIn, share or print
- The header links to Courses and Exercises on every page

## 1.6.1

- Document the emails Learn Plus holders get when new courses are added to their access pass

## 1.6.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Add the Arrays and Buffers course — storage racks, sensor banks, batch analysis, queues and stacks
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add IsINF and IsNAN to the Compare tab — catch a REAL that has turned into infinity or "not a number"
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Structured Text gains `**` for powers, plus TRUNC, LN, LOG, DEG, RAD and the arc trig functions
- Group the instruction reference into the same families as the ladder toolbar
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®

## 1.5.0

- Add a Studio docs page on saving `.rungs` files, exporting `.L5X` for Logix Designer, and sharing links

## 1.4.0

- Add Boiler Interlocks and Burner Control exercises

## 1.3.0

- Browse the exercises as ordered courses at rungs.dev/courses, each with its own page, progress and starting point
- The free tier is now the Boolean Logic course
- Add 10 new exercises to the catalog

## 1.2.1

- Progress made before signing in now follows you into your account more reliably, with a safer hand-over behind the scenes

## 1.2.0

- Show Studio links on phones and add a closing call-to-action to the landing page

## 1.1.0

- Exercises, pricing, and sign-in now live on rungs.dev; learn.rungs.dev redirects there
- Your account and exercise progress carry over unchanged
- The documentation intro moves from /docs/intro to /docs

## 1.0.0

- New rungs.dev website, migrated from the Docusaurus site in `apps/docs` — landing page, documentation, and blog now run on Next.js with Fumadocs, at the same URLs
- Add site-wide search across documentation, blog posts, and the exercise catalog in one dialog
- Publish `/llms.txt`, `/llms-full.txt`, and per-page Markdown behind a Copy Markdown control on every documentation page and blog post

## Previously released as `docs`

rungs.dev ran on Docusaurus until this app replaced it at the same URLs.
Those releases are kept here so the history survives that app's removal.

### 1.10.3

- Allow sharing individual Plus exercise AOIs while prohibiting catalog-scale redistribution.
- Update the Privacy Policy to cover email code sign-in and the bot check that protects it

### 1.10.1

- Stop the docs site and Studio from loading blank right after a new version ships

### 1.10.0

- New post "What Data Taught Me About Testing Time-Based PLC Logic"
- Show preset and accumulator values inside the timer and counter blocks on the ladder instruction pages
- Teach the timer transition-window idiom in test guidance so generated tests accept every correct implementation
- Add per-case `scanTime` and hold-only steps to tests — timing checks can now run finer than the 100 ms default

### 1.9.0

- Add a blog post GPT-5.6 Luna is my new favorite model for Ladder Logic

### 1.8.0

- Add OSR and OSF one-shot instructions to the Ladder Diagram
- Add OSRI and OSFI one-shot instructions and the FBD_ONESHOT data type to Structured Text
- Make timers keep accurate time when scans run late, modeled on measured ControlLogix® behavior

### 1.7.0

- New Ladder Diagram one-input math instructions: ABS, SQRT, and NEG (Math tab), with emulator-verified edge cases
- Add Ladder Logic AND, OR, XOR, NOT bitwise blocks and a Move/Logical toolbar tab
- Add Ladder Logic MVM, CLR, and BTD blocks to the Move/Logical tab
- Major faults now stop the scan: array subscript errors and negative timer presets abort at the faulting instruction
- Add NOP, AFI, and MOD ladder instructions
- Run a Logix-style prescan pass before the first scan; setting EnableIn to 0 now skips Logic and clears EnableOut
- Radix numeric literals in ST and Ladder: 16#, 2#, and 8# DINT bit patterns with underscore grouping
- ST AND/OR/XOR/NOT are bitwise on numeric operands, matching Logix®; & synonym pinned; bitwise legal in subscripts
- Structured Text timers and counters ignore runtime .ACC writes, matching Logix

### 1.6.0

- Add blog post on which AI models write the best Ladder Logic and Structured Text, and why Relay runs on Gemini

### 1.5.0

- Add 'Why Relay reads your PLC logic better than ChatGPT' blog post

### 1.4.1

- Add `hold` to AOI unit tests — assert outputs keep their value on every scan of a step

### 1.4.0

- Add Scan Cycle docs and teach Relay to explain the one-scan delay from rung and statement order
- Measure usage anonymously without cookies when you decline analytics
- Point the Exercises link to the new Learn site and Community to GitHub Discussions
- Add Practice links from Ladder instruction docs to matching exercises in Learn
- Clarify in the Privacy Policy and Terms that we may read exercise snapshots only to fix Service issues

### 1.3.0

- Show a cookie banner so you can accept or reject product analytics

### 1.2.0

- Add 'AI-assisted PLC learning' blog post.
- Add a Relay AI assistant guide to the docs covering what context Relay reads, common prompts, and an FAQ.
- Feature Relay AI assistant on the rungs.dev homepage
- Update privacy and terms to cover the Relay AI assistant: what's sent, where it goes, and how prompts are retained.

### 1.1.0

- Model numeric semantics on Studio 5000 Logix Designer (banker rounding, destination-driven division, 32-bit REAL).
- Document array index expression rules: which forms are allowed (integer literals, DINT tags/members, arithmetic) and which are rejected (REAL, BOOL, whole-array, bit access, non-integer math).
- Publish 0.7.0 release notes blog post

### 1.0.0

- Add Tags and Ladder Logic documentation.

### 0.4.1

- Add links to exercises.rungs.dev

### 0.4.0

- Add documentation for AOI unit tests

### 0.3.0

- Add Privacy Policy and Terms and Conditions
- Introduce feature showcase

### 0.2.0

- Introduce Ladder Logic editor post

### 0.1.1

- Add Algolia search

### 0.1.0

- Initial release

## Previously released as `learn`

The exercise catalog, pricing, and sign-in shipped as a separate app at
learn.rungs.dev until they moved onto rungs.dev. Its releases are kept here
so that history is not lost when the app is removed.

### 0.7.4

- Sign in with a one-time code emailed to you, alongside Google and GitHub

### 0.7.0

- Add 20 playable exercises — math, bit logic, masked moves, filters, and sequencers — bringing the catalog to 60
- Reorder the catalog easiest-first and update which 20 exercises are free
- Tighten tests, reference solutions, and behavior notes across existing exercises, with worked binary examples

### 0.6.0

- Add a Groups option on Pricing to request custom plans for classes, teams, and hiring

### 0.5.1

- Edit hero section

### 0.5.0

- Add Paddle-powered Plus checkout for the exercise paywall
- Add ten exercises and reorder the catalog so concepts build on each other — 40 exercises now playable
- Add nine exercises spanning XOR logic, edge detection, timer patterns, run-time tracking, and configurable scaling

### 0.4.0

- Add the One-Scan Delay exercise: one lamp follows a button instantly, another follows it one scan later
- Measure usage anonymously without cookies when you decline analytics
- Fix the Hysteresis exercise example to match its behavior: output turns on at the high limit and off at the low limit
- Move Press-Toggle Lamp after Rising Edge, raise it to medium difficulty, and clarify what it teaches

### 0.3.0

- Groundwork for the upcoming Rungs Learn launch: sign-in with saved progress, plus Ladder and Structured Text solving
- Add new edge-detection, timer, and flasher exercises with reference solutions to the catalog

### 0.2.0

- Launch the new Learn site at learn.rungs.dev with 100 PLC programming exercises spanning bit logic to batch reactors.

## Previously released as `exercises`

The original exercise site at exercises.rungs.dev, whose routes now redirect to
rungs.dev/exercises. Kept here so the history survives that app's removal.

### 0.2.11

### 0.2.4

- Add a cookie-consent banner to the exercises site

### 0.2.3

- Show a notice on the old exercise pages pointing learners to the new catalog at learn.rungs.dev

### 0.2.0

- Add FAQ

### 0.1.1

- Add sitemap

### 0.1.0

- Initial release
