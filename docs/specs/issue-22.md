# Spec: Add top keywords to the text report

Spec for #22, written by Software Factory for task `01a29a87-4fc1-71b7-8d3a-53a8fa6bcbb7`.

## Problem

`TextReport` gives counts (words, sentences, paragraphs, average word length) but nothing about what a text is *about*. Issue #22 asks for the most frequent meaningful words ("keywords") in the report, built from small, separately tested pieces.

## What changes

New public types in `src/TextTools/`, each with tests in `tests/TextTools.Tests/`:

| Type | Member | Purpose |
| --- | --- | --- |
| `Words` | `IReadOnlyList<string> Split(string text)` | The words of a text, in order, lower-cased |
| `WordFrequency` | `IReadOnlyDictionary<string, int> Of(string text)` | How often each word occurs |
| `StopWords` | `bool Contains(string word)` | A fixed list of common English words |
| `Keywords` | `IReadOnlyList<string> Top(string text, int count)` | The most frequent non-stop words |

Changed:

- `WordCount.Of` is reimplemented as `Words.Split(text).Count`. Its behavior and existing tests do not change.
- `TextReport` gains a `Keywords` member (top 5), and `ToMarkdown()` gains a `| Keywords | ... |` row after the average word length row.
- `TextStats.Analyze` fills in the keywords with `Keywords.Top(text, 5)`.

## What does not change

- How a word is defined: a maximal run of non-white-space characters (`char.IsWhiteSpace`), punctuation included (see open questions).
- `SentenceCount`, `ParagraphCount`, `Slug`, `Truncate`, `WordWrap`.
- No new packages. Nothing in `.factory/`, `.github/`, `global.json` or `Directory.*.props`.

## Design

### `Words.Split(string text)`

- `null` throws `ArgumentNullException` (as every other entry point in the library does).
- Splits on runs of white space exactly as `WordCount.Of` does today; empty or white-space-only text gives an empty list.
- Each word is lower-cased with `ToLowerInvariant()` so results do not depend on the current culture.
- Punctuation stays part of the word: `"Hello, world!"` gives `["hello,", "world!"]`.
- `WordCount.Of(text)` becomes `Words.Split(text).Count`, so the two cannot disagree.

### `WordFrequency.Of(string text)`

- `null` throws `ArgumentNullException`.
- Returns a dictionary from each distinct word of `Words.Split(text)` to its number of occurrences, keys compared ordinally. Empty text gives an empty dictionary.

### `StopWords.Contains(string word)`

- `null` throws `ArgumentNullException`.
- Holds a fixed, private set: `a, an, and, are, as, at, be, but, by, for, from, has, have, he, her, his, i, if, in, is, it, its, not, of, on, or, she, so, that, the, their, they, this, to, was, we, were, what, which, who, will, with, you, your`.
- Comparison is case-insensitive (`StringComparer.OrdinalIgnoreCase`), so `"The"` and `"the"` are both stop words. Words with punctuation attached (`"the,"`) are not in the set.

### `Keywords.Top(string text, int count)`

- `null` text throws `ArgumentNullException`; `count < 1` throws `ArgumentOutOfRangeException` (`ArgumentOutOfRangeException.ThrowIfLessThan(count, 1)`, as `Slug.From(text, maxLength)` does).
- Takes `WordFrequency.Of(text)`, drops words for which `StopWords.Contains` is true, orders by count descending then by word ascending with ordinal comparison, and returns the first `count` words.
- Returns fewer than `count` words when there are fewer distinct keywords; empty or white-space-only text gives an empty list, not an exception.

### `TextReport` and `TextStats`

- `TextReport` becomes `TextReport(int Words, int Sentences, int Paragraphs, double AverageWordLength, IReadOnlyList<string> Keywords)`.
- A record compares list members by reference, which would break value equality (existing tests compare whole reports). `TextReport` therefore defines its own `Equals(TextReport?)` and `GetHashCode()` that compare `Keywords` element by element (`SequenceEqual`), and refuses a `null` keywords list.
- `ToMarkdown()` adds one last row: `| Keywords | alpha, beta, gamma |\n` — words joined by `", "`. With no keywords the row is `| Keywords |  |\n` (empty cell). A `|` inside a word is escaped as `\|` so the table stays valid.
- `TextStats.Analyze` passes `Keywords.Top(text, 5)`.

## Testing

Each task adds tests named after behavior (e.g. `Lower_cases_every_word`, `Breaks_ties_in_alphabetical_order`, `Count_below_one_is_refused`). In particular:

- `Words.Split`: order is kept, lower-casing, punctuation stays attached, white-space handling, empty input, null. A theory showing `WordCount.Of(t) == Words.Split(t).Count` over the existing `WordCount` inputs. Existing `WordCountTests` stay green unchanged.
- `WordFrequency.Of`: counts repeated words, merges different casings, empty input, null.
- `StopWords.Contains`: listed words true, ordinary words false, case-insensitivity, null.
- `Keywords.Top`: frequency order, alphabetical ties, stop words excluded, fewer results than `count`, empty/white-space input gives empty list, `count` 0 and negative throw, null.
- `TextReport`/`TextStats`: updated markdown expectations with the new row (including the empty-keywords row and an escaped `|`), equality of two reports with equal but distinct keyword lists, `Analyze` keywords equal `Keywords.Top(text, 5)`, empty text gives no keywords.

All three checks in `CLAUDE.md` (`build`, `test`, `format --verify-no-changes`) must pass for every task.

## Open questions

1. **Punctuation in keywords.** The issue says words are split "the same way `WordCount` counts them", and `WordCount` keeps punctuation in words. Taken literally, `"world."` and `"world"` are different keywords and `"the,"` is not a stop word. This spec follows the issue literally. If reviewers prefer, `Words.Split` (or only `Keywords`) could trim leading/trailing punctuation — say so before task 1 is implemented, since that would change `Words.Split` and not `WordCount`.
2. **Empty keywords row.** The spec renders an empty cell. An alternative is a placeholder such as `—`.
3. **Stop-word list.** The list above is a proposal for "a small fixed list"; reviewers may add or remove words.

## Proposed tasks

Each task becomes its own implementation issue once the spec is approved.

### 1. Add Words.Split and make WordCount use it

Part of issue #22 (top keywords in the text report). See the spec for context.

## What to do

- Add `src/TextTools/Words.cs`: `public static class Words` with `public static IReadOnlyList<string> Split(string text)`.
  - `null` throws `ArgumentNullException`.
  - A word is a maximal run of characters that are not white space (`char.IsWhiteSpace`), exactly as `WordCount.Of` defines it today. Punctuation stays part of the word.
  - Words are returned in order, each lower-cased with `ToLowerInvariant()`.
  - Empty or white-space-only text gives an empty list.
  - XML doc comment describing this.
- Change `src/TextTools/WordCount.cs` so `Of(text)` returns `Words.Split(text).Count` (keep the null check / doc comment meaning).
- Add `tests/TextTools.Tests/WordsTests.cs` with behavior-named tests: keeps order, lower-cases (including a culture-independence check, e.g. `"TITLE"` under `tr-TR` gives `"title"`), punctuation stays attached (`"Hello, world!"` → `["hello,", "world!"]`), leading/trailing/repeated white space, empty and white-space-only input, null refused, and a theory that `WordCount.Of(t) == Words.Split(t).Count` for the inputs used in `WordCountTests`.

## Done when

- Existing `WordCountTests` and `TextStatsTests` pass unchanged.
- `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 2. Add StopWords.Contains with a fixed list of common English words

Part of issue #22 (top keywords in the text report). See the spec for context. Independent of the other tasks.

## What to do

- Add `src/TextTools/StopWords.cs`: `public static class StopWords` with `public static bool Contains(string word)`.
  - `null` throws `ArgumentNullException`.
  - A private, fixed set compared with `StringComparer.OrdinalIgnoreCase` (e.g. a `FrozenSet<string>` or `HashSet<string>`; no new packages) containing:
    `a, an, and, are, as, at, be, but, by, for, from, has, have, he, her, his, i, if, in, is, it, its, not, of, on, or, she, so, that, the, their, they, this, to, was, we, were, what, which, who, will, with, you, your`.
  - A word with punctuation attached (`"the,"`) is not a stop word; no trimming.
  - XML doc comment.
- Add `tests/TextTools.Tests/StopWordsTests.cs`: listed words are stop words (theory over several, including `the`, `a`, `an`, `and`, `or`, `of`, `to`, `in`, `is`, `it`), ordinary words are not (`keyword`, `text`, empty string), matching ignores case (`"The"`, `"AND"`), punctuation attached is not a stop word, null refused.

## Done when

- `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 3. Add WordFrequency.Of to count word occurrences

_Starts when task 1 is merged._

Part of issue #22 (top keywords in the text report). See the spec for context. Needs `Words.Split` from task 1.

## What to do

- Add `src/TextTools/WordFrequency.cs`: `public static class WordFrequency` with `public static IReadOnlyDictionary<string, int> Of(string text)`.
  - `null` throws `ArgumentNullException`.
  - Maps each distinct word from `Words.Split(text)` to the number of times it occurs. Use an ordinal key comparer (words are already lower-case).
  - Empty or white-space-only text gives an empty dictionary.
  - XML doc comment.
- Add `tests/TextTools.Tests/WordFrequencyTests.cs`: counts repeated words (`"a b a"` → `a:2, b:1`), different casings count as one word (`"Cat cat CAT"` → `cat:3`), punctuation makes a different word (`"end end."` → `end:1, end.:1`), empty and white-space-only input give an empty dictionary, null refused.

## Done when

- `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 4. Add Keywords.Top to return the most frequent non-stop words

_Starts when tasks 2 and 3 are merged._

Part of issue #22 (top keywords in the text report). See the spec for context. Needs `StopWords` (task 2) and `WordFrequency` (task 3).

## What to do

- Add `src/TextTools/Keywords.cs`: `public static class Keywords` with `public static IReadOnlyList<string> Top(string text, int count)`.
  - `null` text throws `ArgumentNullException`; `count < 1` throws `ArgumentOutOfRangeException` via `ArgumentOutOfRangeException.ThrowIfLessThan(count, 1)` (same style as `Slug.From(text, maxLength)`).
  - Take `WordFrequency.Of(text)`, drop words where `StopWords.Contains(word)` is true, order by count descending, then by word ascending using ordinal comparison, and return the first `count` words.
  - Fewer distinct keywords than `count` returns all of them. Empty or white-space-only text returns an empty list, not an exception.
  - XML doc comment.
- Add `tests/TextTools.Tests/KeywordsTests.cs`: most frequent first, ties in alphabetical order, stop words excluded (`"the cat and the hat and the cat"` → `["cat", "hat"]`), result limited to `count`, fewer results when fewer keywords exist, case folded (`"Cat cat dog"` → `["cat", "dog"]`), empty and white-space-only text give an empty list, `count` of 0 and -1 refused, null refused.

## Done when

- `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

### 5. Add the top 5 keywords to TextReport and its Markdown table

_Starts when task 4 is merged._

Part of issue #22 (top keywords in the text report). See the spec for context. Needs `Keywords.Top` from task 4.

## What to do

- `src/TextTools/TextReport.cs`:
  - Add a fifth positional member: `TextReport(int Words, int Sentences, int Paragraphs, double AverageWordLength, IReadOnlyList<string> Keywords)`. A `null` keywords list throws `ArgumentNullException`.
  - Records compare list members by reference, so define `public bool Equals(TextReport? other)` and `public override int GetHashCode()` that compare `Keywords` element by element (`SequenceEqual`) along with the other members.
  - `ToMarkdown()` adds a last row `| Keywords | <words> |\n`, words joined by `", "`. No keywords gives `| Keywords |  |\n`. Escape `|` inside a word as `\|`. Update the doc comment.
- `src/TextTools/TextStats.cs`: pass `Keywords.Top(text, 5)` as the keywords; update the doc comment.
- Tests:
  - `tests/TextTools.Tests/TextReportTests.cs`: update existing expectations for the new constructor and row; add tests for the keywords row with several words, the empty-keywords row, an escaped `|`, and equality/hash code of two reports with equal but distinct keyword lists (and inequality when keywords differ).
  - `tests/TextTools.Tests/TextStatsTests.cs`: update existing expected reports; add tests that `Analyze(t).Keywords` equals `Keywords.Top(t, 5)`, that at most 5 keywords are returned, and that empty or white-space-only text gives no keywords.

## Done when

- `dotnet build TextTools.slnx`, `dotnet test TextTools.slnx` and `dotnet format TextTools.slnx --verify-no-changes` all pass.

## Approval

The spec is approved in the factory, not by merging this PR. The approval covers the proposed tasks as the factory shows them: editing this file does not change them.
