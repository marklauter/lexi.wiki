For contributors: how each lexer reads a token, how `DfaLexer` compiles a vocabulary into a state machine, and how the lex path stays free of heap allocations.

Lexi has two lexers behind one interface, `ILexer`. `VocabularyBuilder.Build()` returns a `Lexer`, which tries every pattern at each offset. `VocabularyBuilder.BuildDfa()` returns a `DfaLexer`, which compiles the whole vocabulary into one deterministic finite automaton (DFA) and steps through it one character at a time. Both return the longest match and break a tie by the lower pattern index.

## Lexer

`NextMatch(Source)` in [Lexer.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Lexer.cs) runs three steps:

1. If `source.IsEndOfSource`, return an end-of-source symbol.
2. Run every pattern at the offset. Keep the longest match; on a tie keep the lower pattern index.
3. On a match, return the symbol with a `Source` advanced past it. Otherwise return a `NoMatch` symbol of length 1 over the offending character, with the `Source` left at that offset.

`Pattern` in [Pattern.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Pattern.cs) is abstract, with a private sealed subclass for each kind. A literal pattern tests `StartsWith` on the span at the offset, ordinally, and matches its text's length or misses. A regex pattern calls `Regex.EnumerateMatches(span, offset)` and takes the first match. It counts only if `match.Index == offset`; any other result returns a miss, a symbol with `tokenId | Pattern.NoMatch` and length 0. A string pattern is wrapped in `\G(?:…)`, so its regex stops at the offset. An unanchored supplied `Regex` may find a later match, which is discarded.

Each call costs one match attempt per pattern, so the time per token grows with the vocabulary.

## DfaLexer

### Compiling the vocabulary

The `DfaLexer` constructor in [DfaLexer.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/DfaLexer.cs) calls `Dfa.Build` in [Dfa.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Automata/Dfa.cs), which follows the construction in chapter 3 of the Dragon book (Aho, Lam, Sethi and Ullman, *Compilers: Principles, Techniques, and Tools*):

1. Syntax. Each pattern returns a `RegexNode` tree from `Pattern.Syntax()`. `RegexParser` parses a string pattern into sets, concatenations, alternations and repeats. A literal becomes one set per character; ignoring case, each set holds the character's case equivalents, and a surrogate pair becomes an alternation of its case forms. A pattern built from a `Regex` object throws `NotSupportedException`, because the parser needs the pattern text.
2. NFA. `Nfa` compiles each tree into a Thompson nondeterministic automaton and joins them under one start state with epsilon edges. Each pattern's final state records the pattern's index and token id.
3. Character classes. `Partition` splits the 65,536 UTF-16 code units into classes that every character set either wholly contains or wholly excludes. A `ushort[65536]` maps each character to its class, so the transition table needs one column per class, not per character. Class 0 holds the characters no pattern uses.
4. Subset construction. `Determinize` makes each DFA state a set of NFA states. A DFA state accepts the token of its lowest-indexed accepting NFA state, which settles the tie rule at build time. State 0 is the dead state, the empty set, which no input leaves. A vocabulary that needs more than 65,536 states here, such as `[ab]*a[ab]{20}`, throws `NotSupportedException`.
5. Minimization. `Minimize` merges states that behave the same on every input, using Hopcroft's algorithm. Blocks start grouped by the token their states accept. A splitter block splits every block whose states disagree on whether a class leads into the splitter. After a split, only the smaller half goes back on the worklist, which bounds the work at O(n·k·log n) for n states and k classes. The start state merges like any other state. The dead state's block is renumbered to 0.

The result is three arrays: the class map, a row-major transition table of `int` (`transitions[state * classCount + class]`), and the token each state accepts, or `Pattern.NoMatch`.

### Reading a token

`NextMatch(Source)` starts at the start state and, for each character from the offset, looks up the character's class and the next state. It stops at the dead state or the end of the source. Each time it enters an accepting state it records that state's token and the position after the character. It returns the last recorded token and length, which is the longest match. With nothing recorded, it returns a `NoMatch` symbol of length 1, as `Lexer` does.

The start state's own acceptance is never checked, so a pattern that can match the empty string, such as `\d*`, never yields a zero-length token. Each character costs one table step whatever the vocabulary size, so the time per token follows the token's length. [Benchmarks](Benchmarks) measures both lexers.

### The regular subset

`RegexParser` accepts characters and escapes, character classes with negation and subtraction, `\d`, `\w`, `\s`, `\p{…}` and their negations, `.`, alternation, groups, the inline options `i` and `s`, and greedy quantifiers. `\d`, `\w` and `\s` match the same characters as .NET's. Anchors, lookaround, backreferences, atomic groups, conditionals, lazy quantifiers, Unicode block names and `RegexOptions.IgnorePatternWhitespace` throw `NotSupportedException`, because an automaton without memory or lookahead cannot express them.

Two behaviors differ from .NET regex. Within one pattern the longest match wins, so `a|ab` reads `ab`, where a backtracking regex takes `a`. Ignoring case follows invariant ordinal rules, not the current culture.

## Zero allocation

After warm-up, lexing a token allocates nothing on the heap, with either lexer.

- `Source` is a `readonly ref struct` over the caller's `ReadOnlySpan<char>`. Advancing creates a new `Source` on the stack.
- `MatchResult` is a `readonly ref struct` pairing a `Source` and a `Symbol`.
- `Symbol` is a `readonly record struct` of two `int`s and a `uint`.
- `Regex.EnumerateMatches` yields `ValueMatch` structs; `Regex.Match` would allocate a `Match` object per call.
- `DfaLexer` only reads its arrays.
- `ReadSymbol` returns a slice of the span for a match.

`ReadSymbol` allocates only for a `NoMatch` symbol, to build its message. `Remaining()` and `ToString()` return new strings; the lexers do not call them. Building a vocabulary allocates `Regex` and `Pattern` objects, and `DfaLexer` its tables, once, outside the lex path.

Two fuzz properties enforce this. Each lexes a random input once to warm up, lexes it again, and asserts that `GC.GetAllocatedBytesForCurrentThread` did not move:

- `Lexer_LexesWithoutAllocating` in [LexerFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/tests/Lexi.Tests/Fuzz/LexerFuzzTests.cs). A `Regex` caches one runner; when another thread uses the same `Regex` concurrently, `EnumerateMatches` allocates a fresh runner. The property therefore runs single-threaded, in a collection with parallelization disabled.
- `DfaLexer_LexesWithoutAllocating` in [DfaLexerFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/tests/Lexi.Tests/Fuzz/DfaLexerFuzzTests.cs). Building each lexer allocates a large class map, which can start a background GC, and a GC inside the window moves the count without an allocation. The property measures inside `GC.TryStartNoGCRegion`.
