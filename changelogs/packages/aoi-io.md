# @repo/aoi-io

## 0.8.0

- `.rungs` files keep the I/O Panel's pilot devices and InOut start values, and rungs.dev/rungs.schema.json describes the format for AI tools and editors
- Operate Inputs in the I/O Panel as push buttons, emergency stops, selector switches and potentiometers, and watch Outputs as lamps
- Tag and AOI names can no longer end with an underscore or have two in a row, as in Logix Designer; Studio renames them in older projects and tells you which

## 0.7.2

- Show and type tag values in Hex, Binary, Octal, ASCII or Exponential, chosen per tag in the Tags table's new Style column

## 0.7.1

- A `.rungs` file Studio can't open now says what to fix in a dialog, with a button to copy the details

## 0.7.0

- Import Add-On Instructions from Logix Designer .L5X files, or pick one from a whole project, and finish in Studio any logic it can't run yet
- Export as .L5X now keeps the descriptions on array elements

## 0.6.0

- Add `STRING` tags, text in quotes, and the string instructions, such as `CONCAT`, `FIND`, `MID`, `DTOS` and `STOD`
- Saved and exported files keep backslashes, quotes, `$` and `}` in comments and descriptions exactly as typed
- A value typed into an InOut in the I/O panel while stopped is saved as its start value, and exercises that read an InOut now start with data

## 0.5.0

- Add the Array tab — shift registers, FIFO and LIFO buffers, and whole-array copy, fill, sort, average and search
- Add CPT and CMP — write a whole formula in one ladder box instead of chaining math instructions
- Say why a file will not open instead of loading an empty AOI named ParseError
- Add InOut parameters — arrays and structured tags like TIMER can now be passed to your instruction
- Add SINT and INT tags — 8-bit and 16-bit whole numbers for device registers and byte data
- Timer and counter rungs now read `TON(MyTimer,?,?)`, not `TON(MyTimer)`, matching Logix Designer®
- Fix importing an AOI text file: keep descriptions intact and name the real problem when a tag is rejected
- Fix exported REAL values under the Exponential style to match the value a controller stores

## 0.4.0

- Save an AOI as an .L5X file you can import into Logix Designer®
- Every AOI now has EnableIn and EnableOut as built-in parameters

## 0.3.4

- Allow instruction mnemonics like TON or OSR as tag names and stop AOI names from shadowing built-in instructions

## 0.3.0

- Introduce YAML-based test vectors foir AOIs

## 0.2.2

- Add rung comments

## 0.2.0

- Enhance tag value parsing and validation
- Improve AOI file import/export functionality
- Enhance AOI schema and validation

## 0.1.1

- Fix AOI import/export parser and serializer to support default values for local tags and array elements
- Fix DSL parser logic indentation handling
- Fix DSL import for local tags and numeric defaults

## 0.1.0

- Initial release
