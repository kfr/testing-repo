# Spec: Add a text statistics report

Spec for #12, written by Software Factory for task `01a29a24-bb2d-71f9-a56c-ea038b0e696b`.

# Spec: text statistics report (issue #12)

## Problem

We want simple statistics about a text, to be shown by a CLI later: the number of words, sentences and paragraphs, and the average word length, plus a way to render them as a small markdown table. Today `TextTools` can only count words (`WordCount.Of`).

## What changes

New public API in `src/TextTools` (namespace `TextTools`), each with xUnit tests in `tests/TextTools.Tests`:

| Type | Member | Purpose |
| --- | --- | --- |
| `SentenceCount` (static class) | `int Of(string text)` | Counts sentences. |
| `ParagraphCount` (static class) | `int Of(string text)` | Counts paragraphs. |
| `TextReport` (sealed record) | `Words`, `Sentences`, `Paragraphs`, `AverageWordLength`, `string ToMarkdown()` | Holds the numbers and renders them. |
| `TextStats` (static class) | `TextReport Analyze(string text)` | Builds a report from a text. |

`SentenceCount` and `ParagraphCount` follow the shape of the existing `WordCount` (static class, `Of` method, XML doc comment that states the rule). Making them public lets each rule be reviewed and tested on its own, and they may be useful to the CLI too.

## What does not change

- `WordCount`, `Slug`, `Truncate`, `WordWrap` stay as they are.
- No CLI is added; that is later work.
- No new packages. Nothing under `.factory/`, `.github/`, `global.json` or `Directory.*.props` is touched.

## Design

All methods throw `ArgumentNullException` for `null`, like the existing API. Empty or whitespace-only text never throws; it gives zero.

### Words

Exactly `WordCount.Of(text)`: a word is a maximal run of characters that are not white space (`char.IsWhiteSpace`); punctuation belongs to the word it touches. `TextStats` must call `WordCount.Of` rather than re-implement it.

### Sentences — `SentenceCount.Of`

- A sentence ends with `.`, `!` or `?`. A run of these characters (for example `...`, `?!`) ends one sentence, not several.
- A terminator only ends a sentence if the sentence has some content before it, i.e. at least one character that is not white space and not a terminator. So `"..."` or `"!"` alone is 0 sentences.
- Text after the last terminator that contains at least one non-white-space character counts as one more (unfinished) sentence. So `"Hello"` is 1 sentence and `"Hello. World"` is 2.
- Known limitation, accepted for now: abbreviations and decimals split sentences (`"Mr. Smith"` is 2, `"3.14"` is 2).

Examples: `"Hello world."` → 1; `"Hi! How are you? Fine."` → 3; `"Wait... what?!"` → 2; `""`, `"  "` → 0.

### Paragraphs — `ParagraphCount.Of`

- Split the text into lines at `\n`; a trailing `\r` on a line is ignored (so `\r\n` works).
- A line is blank when it is empty or white space only.
- A paragraph is a maximal run of non-blank lines. One or more blank lines separate paragraphs. Leading and trailing blank lines add no paragraphs.

Examples: `"one"` → 1; `"one\ntwo"` → 1; `"one\n\ntwo"` → 2; `"one\n \n\t\n\ntwo\r\n\r\nthree"` → 3; `"\n\none\n\n"` → 1; `""`, `" \n \n"` → 0.

### Average word length

- Total number of characters (UTF-16 `char`s, i.e. `string.Length`) in all words, divided by the number of words, as a `double`, not rounded.
- Words are the same runs as `WordCount`, so punctuation that touches a word counts toward its length (`"Hello, world!"` → words `Hello,` and `world!` → 6.0). See open questions.
- Zero words gives `0`, not `NaN`.

### `TextReport`

```csharp
public sealed record TextReport(int Words, int Sentences, int Paragraphs, double AverageWordLength)
{
    public string ToMarkdown();
}
```

`ToMarkdown()` returns exactly this shape, lines joined with `\n` and ending with a final `\n`:

```markdown
| Statistic | Value |
| --- | --- |
| Words | 12 |
| Sentences | 3 |
| Paragraphs | 2 |
| Average word length | 4.25 |
```

Counts are written as plain integers. The average is written with exactly two decimals using the invariant culture (`ToString("0.00", CultureInfo.InvariantCulture)`), so the output never depends on the machine's culture (`4.25`, never `4,25`). A report of zeros renders `0` for the counts and `0.00` for the average.

### `TextStats.Analyze`

Returns `new TextReport(WordCount.Of(text), SentenceCount.Of(text), ParagraphCount.Of(text), average)`. It is the only place that computes the average word length.

## Testing

xUnit tests, named after the behavior (e.g. `A_run_of_terminators_ends_one_sentence`), one test file per new type:

- `SentenceCountTests`: the examples above, runs of terminators, terminators without content, unfinished last sentence, empty/whitespace, null.
- `ParagraphCountTests`: single and multiple blank lines, whitespace-only blank lines, `\r\n`, leading/trailing blank lines, empty/whitespace, null.
- `TextReportTests`: exact markdown string for a typical report and a zero report; the average is rounded to two decimals; output is the same under a non-invariant culture such as `de-DE`.
- `TextStatsTests`: a multi-paragraph sample gives the expected report; words match `WordCount.Of`; average word length is computed correctly; empty and whitespace-only text give `new TextReport(0, 0, 0, 0)`; null throws.

Done when `dotnet build`, `dotnet test` and `dotnet format --verify-no-changes` on `TextTools.slnx` all pass.

## Open questions

These are decided above with a reasonable default; reviewers should confirm or change them before implementation:

1. **Average word length and punctuation.** The issue says words are counted like `WordCount`, which keeps punctuation in words. This spec counts that punctuation toward length too (`"Hello,"` is 6). The alternative is counting only letters and digits.
2. **Unfinished last sentence.** The issue says "a sentence ends with `.`, `!` or `?`". This spec still counts trailing text without a terminator as a sentence, so `"Hello"` is 1, not 0.
3. **Rounding in the markdown.** Two decimals is a choice; the issue does not say.
4. **Public helpers.** `SentenceCount` and `ParagraphCount` are public here. If only `TextStats` should be public, they can be `internal` and tested through `TextStats` instead (or via `InternalsVisibleTo`).

## Proposed tasks

Each task becomes its own implementation issue once the spec is approved.

### 1. Add SentenceCount.Of to count sentences in text

Part of #12 (text statistics report). First of four tasks.

Add `src/TextTools/SentenceCount.cs`: `public static class SentenceCount` with `public static int Of(string text)`, shaped like the existing `WordCount` (XML doc comment that states the rule, `ArgumentNullException.ThrowIfNull(text)`).

Rules:
- A sentence ends with `.`, `!` or `?`. A run of these characters (`...`, `?!`) ends one sentence, not several.
- A terminator only ends a sentence if the sentence has content before it: at least one character that is neither white space (`char.IsWhiteSpace`) nor a terminator. `"..."` or `"!"` alone is 0.
- Text after the last terminator with at least one non-white-space character counts as one more sentence. `"Hello"` is 1, `"Hello. World"` is 2.
- Empty or whitespace-only text is 0. Null throws `ArgumentNullException`.
- Abbreviations and decimals are not special (`"Mr. Smith"` is 2, `"3.14"` is 2); mention this in the doc comment.

Examples: `"Hello world."` → 1; `"Hi! How are you? Fine."` → 3; `"Wait... what?!"` → 2; `"One.\n\nTwo."` → 2.

Tests: add `tests/TextTools.Tests/SentenceCountTests.cs` covering each rule above (e.g. `A_run_of_terminators_ends_one_sentence`, `Text_after_the_last_terminator_is_a_sentence`, `Terminators_without_content_are_not_a_sentence`, `Empty_or_white_space_only_text_has_no_sentences`, `Null_is_refused`).

Follow the repository's CLAUDE.md: English only, tests named after the behavior, no new packages, do not touch `.factory/`, `.github/`, `global.json` or `Directory.*.props`. Done when `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 2. Add ParagraphCount.Of to count paragraphs separated by blank lines

Part of #12 (text statistics report). Second of four tasks; independent of the first.

Add `src/TextTools/ParagraphCount.cs`: `public static class ParagraphCount` with `public static int Of(string text)`, shaped like the existing `WordCount` (XML doc comment that states the rule, `ArgumentNullException.ThrowIfNull(text)`).

Rules:
- Split the text into lines at `\n`; ignore a trailing `\r` on each line, so `\r\n` works.
- A line is blank when it is empty or white space only.
- A paragraph is a maximal run of non-blank lines. One or more blank lines separate paragraphs. Leading and trailing blank lines add nothing.
- Empty or whitespace-only text is 0. Null throws `ArgumentNullException`.

Examples: `"one"` → 1; `"one\ntwo"` → 1; `"one\n\ntwo"` → 2; `"one\n \n\t\n\ntwo\r\n\r\nthree"` → 3; `"\n\none\n\n"` → 1; `""`, `" \n \n"` → 0.

Tests: add `tests/TextTools.Tests/ParagraphCountTests.cs` covering each rule (e.g. `Lines_without_a_blank_line_between_them_are_one_paragraph`, `One_or_more_blank_lines_separate_paragraphs`, `Lines_of_white_space_count_as_blank`, `Windows_line_endings_are_handled`, `Leading_and_trailing_blank_lines_add_no_paragraphs`, `Empty_or_white_space_only_text_has_no_paragraphs`, `Null_is_refused`).

Follow the repository's CLAUDE.md: English only, tests named after the behavior, no new packages, do not touch `.factory/`, `.github/`, `global.json` or `Directory.*.props`. Done when `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 3. Add TextReport record with ToMarkdown rendering

Part of #12 (text statistics report). Third of four tasks; independent of the first two.

Add `src/TextTools/TextReport.cs`:

```csharp
/// <summary>Statistics about a text, as made by TextStats.Analyze.</summary>
public sealed record TextReport(int Words, int Sentences, int Paragraphs, double AverageWordLength)
{
    public string ToMarkdown() { ... }
}
```

`ToMarkdown()` returns exactly this, lines joined with `\n` (not `Environment.NewLine`) and ending with a final `\n`:

```markdown
| Statistic | Value |
| --- | --- |
| Words | 12 |
| Sentences | 3 |
| Paragraphs | 2 |
| Average word length | 4.25 |
```

- Counts are plain integers.
- The average has exactly two decimals in the invariant culture: `AverageWordLength.ToString("0.00", CultureInfo.InvariantCulture)`. Never culture-dependent (`4,25` must not appear).
- `new TextReport(0, 0, 0, 0).ToMarkdown()` renders `0` for counts and `0.00` for the average.

Tests: add `tests/TextTools.Tests/TextReportTests.cs` with the exact expected string for a typical report and for a zero report, a case showing the average is rounded to two decimals (e.g. `4.0` → `4.00`, `4.256` → `4.26`), and a case showing the output is the same while `CultureInfo.CurrentCulture` is `de-DE` (restore the culture afterwards).

Follow the repository's CLAUDE.md: English only, tests named after the behavior, no new packages, do not touch `.factory/`, `.github/`, `global.json` or `Directory.*.props`. Done when `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 4. Add TextStats.Analyze to build a TextReport from text

Part of #12 (text statistics report). Last task; needs `SentenceCount`, `ParagraphCount` and `TextReport` from the earlier tasks to be merged.

Add `src/TextTools/TextStats.cs`: `public static class TextStats` with `public static TextReport Analyze(string text)` and an XML doc comment.

- `ArgumentNullException.ThrowIfNull(text)`.
- `Words` = `WordCount.Of(text)`, `Sentences` = `SentenceCount.Of(text)`, `Paragraphs` = `ParagraphCount.Of(text)`. Call these; do not re-implement them.
- `AverageWordLength` = total `Length` of all words divided by the number of words, as an unrounded `double`. Words are the same as in `WordCount`: maximal runs of non-white-space characters (`char.IsWhiteSpace`), punctuation included, so `"Hello, world!"` gives 6.0. With zero words it is `0`, not `NaN`.
- Empty or whitespace-only text returns `new TextReport(0, 0, 0, 0)` without throwing.

Tests: add `tests/TextTools.Tests/TextStatsTests.cs`:
- a multi-paragraph sample (e.g. `"Hello world. How are you?\n\nFine, thanks!"`) gives the full expected `TextReport` (compare records with `Assert.Equal`);
- word count matches `WordCount.Of` for a few inputs;
- average word length cases, including punctuation counting toward length;
- empty and whitespace-only text give a report of zeros;
- null is refused.

Follow the repository's CLAUDE.md: English only, tests named after the behavior, no new packages, do not touch `.factory/`, `.github/`, `global.json` or `Directory.*.props`. Done when `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

## Approval

The spec is approved in the factory, not by merging this PR. The approval covers the proposed tasks as the factory shows them: editing this file does not change them.
