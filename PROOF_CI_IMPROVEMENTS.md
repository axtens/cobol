# Potential Improvements to `proof.ci.cob` Files

Review scope: all 46 files matching `exercises/practice/**/.meta/proof.ci.cob`.

This report distinguishes definite implementation risks from maintainability and testability improvements. It is a candidate backlog, not a claim that every suggested change is required.

## Executive summary

1. Add overflow and range checks to numeric operations, especially arithmetic, array indexes, and table capacities.
2. Replace fixed-size working-storage fields and variables where exercise inputs may be larger than the current limits.
3. Remove or finish ad hoc debugging comments and commented-out `DISPLAY` statements.
4. Standardize names, indentation, paragraph flow, and error handling across exercises.
5. Initialize every value on entry and restore `WS-RESULT`, status fields, counters, and tables between invocations.
6. Prefer explicit data structures and bounded loops over repeated string slicing and `OCCURS` tables with dependent sizes.
7. Normalize the `WS-ERROR`/exit convention and ensure every caller gets an explicit result for success and failure.
8. Add a small set of boundary tests for empty input, maximum lengths, invalid values, and arithmetic overflow.

## High-priority implementation checks

### Circular buffer

- `BUF-END` is decremented on every read, but is incremented on writes. It is not a conventional circular-buffer pointer and appears to allow invalid/reversed offsets after reads and wraps.
- `BUFFER(2:OCCUPIED)` is unsafe and leaves the implementation dependent on exact PIC lengths and occupancy values.
- `CREATE-BUFFER` should reset both occupancy and the head/tail state consistently.
- Recommend a table-backed implementation with explicit head, tail, and occupied fields, plus modulo indexing.

### All-your-base

- Error checks occur after `MOVE-TO-TABLE` and `BASE10`, so malformed or invalid input can cause conversion or table parsing before validation.
- The parsing logic uses `NUM2 PIC ZZ9` with positional slicing. Use `NUMVAL` or a clearer digit-table conversion.
- The table is variable with `OCCURS 1 TO 10 DEPENDING ON IDX`, but `IDX` is also reused for the table offset. This is confusing and fragile.
- Add explicit overflow checking for `NUM`, exponentiation, and output-base conversion.
- The result formatting leaves a trailing comma in the `WS-RESULT`/`WS-DIGITS` flow and should be verified against the longest valid output.

### Binary search

- The initial `IF L IS LESS THAN 1 OR R IS GREATER THAN IDX` runs before `L` and `R` are initialized. It is not a reliable bounds check.
- The parser stores signed/trimmed values in a fixed table and reverses it. Validate the array length and sorting assumption before searching.
- The same paragraph uses `EXIT PROGRAM`, `EXIT PARAGRAPH`, and a final error string inconsistently; prefer one exit point.
- `IDX` is reused as both a table declaration dependency and the logical array length, which is easily corrupted.

### Pig Latin

- This is the longest and most complex proof, but the algorithm is spread across 22 paragraphs and many reused counters.
- Numerous fixed slices such as `STR(2:55)` and `STR(4:55)` rely on pre-padding and can create stale trailing characters.
- Multiple-word parsing allows at most 10 words and 60 characters; add bounded constants and explicit truncation or overflow behavior.
- `RULE-2` and `RULE-4` have complicated counter arithmetic and should be split into parser, consonant-cluster, and output phases.
- Several variables and paragraphs have Finnish/non-descriptive names (`Teibel`, `Taulukko`, `A`, `B`, `C`); rename them.

### Knapsack

- The dynamic table can address up to weight 9999 and item count 20, but the algorithm does not document or guard those limits.
- `SORT TABLEROW DESCENDING WS-VALUE WS-WEIGHT` adds sorting that may change item indices and is unnecessary for the 0/1 knapsack recurrence.
- The recurrence has an under-specified zero-item and zero-weight edge path. Test these explicitly.
- The `C > 0 AND B > 0` and table initialization branches should be simplified to avoid negative or stale table indexes.

### Yacht

- Category matching is a long `EVALUATE` block with repeated score paragraphs. A single frequency-table implementation would reduce duplicated logic.
- `SCORE-CHOICE-ROLL` has a loop ending at `WS-TEMP = 6`; because the loop starts at 1, it correctly processes five dice for this implementation, but the boundary is not obvious.
- Full-house scoring relies on only the first and last sorted dice. This works for sorted five-dice input, but should state that dependency clearly.
- Replace the bubble sort with a frequency/count array or single-pass counting for simpler validation.

### Complex numbers

- Division and multiplication have no overflow or divide-by-zero handling.
- Division by zero should set or return an exercise-defined error if the harness supports one.
- `TEMP PIC S99999` may overflow when the real and imaginary parts are squared.
- Use more decimal places and explicit rounding/truncation policy for every result.

### Meetup

- The leap-year logic is manually implemented and could be reused from a central date helper if the project has one.
- Date and weekday arithmetic should have explicit range checks for malformed month, day-of-week, and year inputs.
- The 88-level flags and many counters should be initialized on each call.

### Pangram

- The implementation assumes a 60-character sentence and a 99-character counter is not present.
- `CHAR-INDEX` starts at 0 and is then varied from 1; reset behavior should be explicit.
- It copies the alphabet repeatedly using `INSPECT`; count/boolean processing over 26 letters would be clearer.

### Roman numerals

- The table encoding is clever but relies on private letter codes and positional slicing.
- Rename pattern values and document the lookup algorithm.
- Add range and overflow checks for numbers below 1 or above 3999.

### Pig Latin and related string exercises

Apply these shared improvements to acronym, atbash-cipher, isogram, matching-brackets, nucleotide-count, palindrome-like string operations, rna-transcription, reverse-string, rotational-cipher, scrabble-score, secret-handshake, and similar files:

- Replace fixed source buffers with an explicit length variable.
- Ignore or reject non-valid characters according to the exercise contract.
- Clear the entire result buffer before each invocation.
- Use 88-level flags for repeated boolean state.
- Add comment-only boundaries around paragraph phases.

## Cross-cutting portability issues

### Fixed PIC sizes

The following files contain unusually small or exercise-specific limits that may reject valid test data or truncate output:

- `acronym`, `atbash-cipher`, `isogram`, `matching-brackets`, `nucleotide-count`, `pangram`, `pig-latin`, `protein-translation`, `reverse-string`, `rna-transcription`, `roman-numerals`, `rotational-cipher`, `secret-handshake`, and `two-fer` use fixed `PIC X` buffers, usually 60-128 characters.
- `binary-search`, `knapsack`, `all-your-base`, `meetup`, `pascals-triangle`, `queen-attack`, `robot-simulator`, and `sieve` use fixed numeric tables or counters.
- `complex-numbers` uses integer-only input fields and limited decimal result fields.
- `yacht` has fixed category and dice fields but is comparatively isolated from external storage.

Define constants or named limits for these values instead of repeating literals such as 60, 100, or 999.

### Arithmetic and intrinsic functions

- Several files use `FUNCTION MOD`, exponentiation, `SQRT`, or division without `ON SIZE ERROR`.
- Add overflow guards for `all-your-base`, `armstrong-numbers`, `binary`, `collatz-conjecture`, `complex-numbers`, `darts`, `knapsack`, `pascals-triangle`, `sieve`, `square-root`, and `triangle`.
- Use an explicit decimal scale and rounding mode for division.
- Guard against division by zero in complex-number division and any percentage or ratio calculation.

### State initialization

The following files should explicitly initialize every result and scratch field in their entry paragraph rather than relying on COBOL defaults or a previous call:

`acronym`, `anagram`, `atbash-cipher`, `binary`, `bob`, `collatz-conjecture`, `diamond`, `difference-of-squares`, `darts`, `hamming`, `high-scores`, `isogram`, `leap`, `luhn`, `matching-brackets`, `nucleotide-count`, `pangram`, `pig-latin`, `protein-translation`, `raindrops`, `reverse-string`, `rna-transcription`, `scrabble-score`, `secret-handshake`, `sieve`, `square-root`, `triangle`, `two-fer`, and `yacht`.

### Error handling

- Some paragraphs use `GOBACK`, others use `EXIT PROGRAM`, `EXIT PARAGRAPH`, or fall through with no status.
- Use one convention per exercise and document `WS-ERROR`/result semantics.
- Remove unreachable or conflicting branches.
- Add a final `OTHER`/default branch to `EVALUATE` statements.

## Exercise-by-exercise backlog

| Exercise | Approx. lines | Findings |
|---|---:|---|
| [acronym](exercises/practice/acronym/.meta/proof.ci.cob) | 50 | Use one bounded string-index loop; clear result and counters first; add punctuation/space edge tests. |
| [all-your-base](exercises/practice/all-your-base/.meta/proof.ci.cob) | 144 | Validate before conversion; rename table variables; simplify digit parsing; guard exponent/overflow. |
| [allergies](exercises/practice/allergies/.meta/proof.ci.cob) | 58 | Replace the filler-padded name table with named allergen entries; initialize and trim the result list. |
| [anagram](exercises/practice/anagram/.meta/proof.ci.cob) | 178 | Factor repeated case and character-frequency logic; document candidate bounds and result delimiters. |
| [armstrong-numbers](exercises/practice/armstrong-numbers/.meta/proof.ci.cob) | 35 | Remove or replace weak `NUMVAL` conversion; guard exponent overflow; clear the result first. |
| [atbash-cipher](exercises/practice/atbash-cipher/.meta/proof.ci.cob) | 79 | Remove duplicated encode/decode setup; normalize input; define behavior for ignored characters. |
| [binary](exercises/practice/binary/.meta/proof.ci.cob) | 53 | Validate all characters before conversion; guard overflow and exponent limits. |
| [binary-search](exercises/practice/binary-search/.meta/proof.ci.cob) | 106 | Fix bounds initialization; separate parsing and search; use one not-found path. |
| [bob](exercises/practice/bob/.meta/proof.ci.cob) | 87 | Centralize trim/case checks; make whitespace and empty-input behavior explicit. |
| [circular-buffer](exercises/practice/circular-buffer/.meta/proof.ci.cob) | 62 | Replace end-offset shifting with circular head/tail; reset all pointers; test wrap-around and empty/full states. |
| [collatz-conjecture](exercises/practice/collatz-conjecture/.meta/proof.ci.cob) | 30 | Validate positive input; detect overflow/cycle; stop without stale step count. |
| [complex-numbers](exercises/practice/complex-numbers/.meta/proof.ci.cob) | 61 | Add division-zero/overflow checks; improve decimal precision; remove commented debug `DISPLAY`. |
| [darts](exercises/practice/darts/.meta/proof.ci.cob) | 21 | Guard `SQRT` and large-coordinate arithmetic; initialize result and distance fields. |
| [diamond](exercises/practice/diamond/.meta/proof.ci.cob) | 77 | Replace fixed 60-column assumptions with the computed size; centralize padding. |
| [difference-of-squares](exercises/practice/difference-of-squares/.meta/proof.ci.cob) | 31 | Add integer/overflow limits and initialize square/sum scratch fields. |
| [eliuds-eggs](exercises/practice/eliuds-eggs/.meta/proof.ci.cob) | 24 | Define invalid-number behavior; simplify count implementation and initialization. |
| [grade-school](exercises/practice/grade-school/.meta/proof.ci.cob) | 76 | Add table bounds; remove or document sorting assumptions; reset roster between calls. |
| [hamming](exercises/practice/hamming/.meta/proof.ci.cob) | 39 | Verify equal lengths before indexing; clear error/result fields; add a bounds-safe loop. |
| [hello-world](exercises/practice/hello-world/.meta/proof.ci.cob) | 10 | Add a short entry paragraph initialization, and expand prose/comments without adding unnecessary complexity. |
| [high-scores](exercises/practice/high-scores/.meta/proof.ci.cob) | 55 | Remove duplicate table logic; document ordering and table capacity; guard invalid/empty input. |
| [isogram](exercises/practice/isogram/.meta/proof.ci.cob) | 34 | Ignore only the exercise-defined separators; explicitly reset frequency state. |
| [knapsack](exercises/practice/knapsack/.meta/proof.ci.cob) | 85 | Simplify recurrence; validate weight/item limits; make zero-item/zero-weight cases explicit. |
| [leap](exercises/practice/leap/.meta/proof.ci.cob) | 24 | Extract leap-year decision; validate year range and initialize result. |
| [luhn](exercises/practice/luhn/.meta/proof.ci.cob) | 63 | Validate characters before arithmetic; state the fixed length requirements; clear counters. |
| [matching-brackets](exercises/practice/matching-brackets/.meta/proof.ci.cob) | 87 | Replace or bound the stack; validate all bracket types; initialize stack/index first. |
| [meetup](exercises/practice/meetup/.meta/proof.ci.cob) | 123 | Centralize date arithmetic; validate month/week/date values; document leap-year behavior. |
| [nucleotide-count](exercises/practice/nucleotide-count/.meta/proof.ci.cob) | 41 | Validate the DNA alphabet before counting; initialize all four counters. |
| [pangram](exercises/practice/pangram/.meta/proof.ci.cob) | 45 | Replace string-comparison loops with a 26-element presence table; bound sentence length. |
| [pascals-triangle](exercises/practice/pascals-triangle/.meta/proof.ci.cob) | 153 | Split row generation/formatting; validate row count; replace repeated scratch fields with local state. |
| [pig-latin](exercises/practice/pig-latin/.meta/proof.ci.cob) | 257 | Reduce paragraph/counter reuse; cap words; replace string slicing with explicit word/rule phases. |
| [protein-translation](exercises/practice/protein-translation/.meta/proof.ci.cob) | 96 | Standardize stop/unknown-codon handling; remove mixed exit conventions; validate codon length. |
| [queen-attack](exercises/practice/queen-attack/.meta/proof.ci.cob) | 56 | Centralize board bounds and legal-position checks; initialize the result. |
| [raindrops](exercises/practice/raindrops/.meta/proof.ci.cob) | 30 | Clear and trim the result consistently; validate positive or supported input range. |
| [reverse-string](exercises/practice/reverse-string/.meta/proof.ci.cob) | 16 | Replace leading-trim behavior with explicit length tracking; clear trailing stale characters. |
| [rna-transcription](exercises/practice/rna-transcription/.meta/proof.ci.cob) | 15 | Validate input alphabet; reset output; simplify lookup through a table or `INSPECT`. |
| [robot-simulator](exercises/practice/robot-simulator/.meta/proof.ci.cob) | 68 | Validate direction/command characters; normalize turn/advance logic; guard position overflow. |
| [roman-numerals](exercises/practice/roman-numerals/.meta/proof.ci.cob) | 73 | Document the pattern table; validate 1-3999; replace private letter codes with clearer data. |
| [rotational-cipher](exercises/practice/rotational-cipher/.meta/proof.ci.cob) | 37 | Validate shift range; preserve nonletters explicitly; reset output. |
| [scrabble-score](exercises/practice/scrabble-score/.meta/proof.ci.cob) | 62 | Replace repeated letter groups with a 26-entry score table; make invalid characters explicit. |
| [secret-handshake](exercises/practice/secret-handshake/.meta/proof.ci.cob) | 90 | Simplify bit decoding; cap output length; use one delimiter formatter. |
| [sieve](exercises/practice/sieve/.meta/proof.ci.cob) | 50 | Validate limit range; bound table allocation; guard `SQRT` and table indices. |
| [space-age](exercises/practice/space-age/.meta/proof.ci.cob) | 37 | Validate planet names and division scale; centralize orbital-period constants. |
| [square-root](exercises/practice/square-root/.meta/proof.ci.cob) | 10 | Reject negative input; define decimal precision/rounding; guard iteration bounds. |
| [triangle](exercises/practice/triangle/.meta/proof.ci.cob) | 75 | Centralize side validation; handle overflow and degenerate/invalid sides before type checks. |
| [two-fer](exercises/practice/two-fer/.meta/proof.ci.cob) | 17 | Trim only the exercise-defined boundaries; initialize result and handle spaces clearly. |
| [yacht](exercises/practice/yacht/.meta/proof.ci.cob) | 229 | Reduce repeated score paragraphs; prefer counting/frequency logic; document sorted-dice dependencies. |

## Recommended cleanup pattern

For each proof file, use this sequence:

1. Name the entry paragraph and document its input/output fields.
2. Initialize all mutable fields and tables.
3. Validate input size, alphabet, numeric range, and table capacity.
4. Perform the core algorithm.
5. Format/trim the output.
6. Set exactly one success/error state.
7. Provide boundary tests before adding style-only changes.

## Suggested priority order

**Immediate:** circular-buffer, all-your-base, binary-search, complex-numbers, knapsack, and pig-latin.

**Next:** meetup, meetups' date/weekday arithmetic, pascal's-triangle formatting, roman-numerals ranges, yacht duplication, and parser validation across string exercises.

**Last:** naming-only cleanup, comments, and formatting, after correctness and boundary coverage are stable.
