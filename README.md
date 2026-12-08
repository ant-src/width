# width

The columns text takes in a terminal, for [Ant](https://ant-lang.org): East Asian wide characters,
emoji and flags take two, combining marks and zero-width characters none.

```sh
ant add github.com/ant-src/width
```

## Measuring

`String.length` counts code points, which is not what a terminal shows. `Width.of` counts columns:

```ant
import "width" Width

println(Width.of("Hello"))      // 5
println(Width.of("漢字"))       // 4
println(Width.of("e\u{301}"))   // 1, an e with a combining accent
println(Width.of("👨‍👩‍👧"))       // 2, one emoji joined from three
println(Width.of("🇨🇭"))         // 2
```

So a column of names lines up when it is padded by width:

```ant
let names = ["notes.txt", "漢字.txt", "café.md"]
let widest = Array.max(Array.map(names, Width.of)) ?? 0
for name in names {
  println(name + String.repeat(" ", widest - Width.of(name)) + " |")
}
```

```text
notes.txt |
漢字.txt  |
café.md   |
```

## Cutting

`Width.truncate` cuts a string at the end to fit a width, with an optional tail where it cut.
`Width.truncateStart` cuts at the start, which suits a path:

```ant
println(Width.truncate("Hello, world", 8, "…"))           // Hello, …
println(Width.truncate("漢字かな", 5))                    // 漢字
println(Width.truncateStart("/home/ant/notes", 10, "…"))  // …ant/notes
```

Both keep whole grapheme clusters, so an emoji or an accented letter is never split.

## Rules

Text is measured by grapheme cluster, as `String.graphemes` splits it.

- East Asian Wide and Fullwidth characters (漢, か, Ｈ) and Hangul syllables take two columns.
- Emoji take two columns, and flags too. A pictograph that is text by default, such as ❤ or ©, takes
  one, and two with U+FE0F or a skin tone after it, as in ☝🏽. An emoji takes one with U+FE0E after
  it.
- Control characters take none, the tab, the newline and the escape of an ANSI sequence among them.
  So do combining marks, zero-width characters such as U+200B, and the joiner U+200D.
- Characters whose East Asian Width is Ambiguous, such as ° and ±, take one column.
- Any other cluster takes the sum of its characters, so a letter with a spacing vowel sign, as in
  Devanagari कि, takes two.

The rules follow [uniseg](https://github.com/rivo/uniseg), which most Go terminal programs use. They
differ in a few places, each to match what terminals draw: a keycap such as 1️⃣ takes two columns, a
Hangul syllable takes two whatever jamo follow it, a wide pictograph such as 〰 takes two, and the
dashes ⸺ and ⸻ take one.

The tables follow the Unicode version of `String.unicodeVersion`. To regenerate them after Ant moves
to a new version:

```sh
ant run internal/gen.ant
```

## License

[MIT](LICENSE)
