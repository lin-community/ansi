English | [简体中文](README.zh-CN.md)

# ansi

Zero-dependency pure-Lin ANSI terminal styling library with 16/256/24-bit TrueColor SGR colors, OSC-8 hyperlinks, `NO_COLOR`/`CLICOLOR`/`TERM` auto-detection, fluent `TextStyle` builder, SIMD-accelerated escape-sequence stripping, and CJK display-width helpers.

## Requirements

- Lin `>= 0.22.0-rc.1`
- Zero external dependencies, zero `unsafe`

## Features

- **Text Attributes**: `Bold`, `Dim`, `Italic`, `Underline`, `Reverse`, `Strike`, `Reset`, and generic `Style(code, text)`.
- **16-Color, Bright, and Background SGR**:
  - Standard foreground: `Black`, `Red`, `Green`, `Yellow`, `Blue`, `Magenta`, `Cyan`, `White`, `Gray`
  - Bright foreground: `BrightBlack`, `BrightRed`, `BrightGreen`, `BrightYellow`, `BrightBlue`, `BrightMagenta`, `BrightCyan`, `BrightWhite`
  - Standard & bright background: `BgBlack`..`BgWhite`, `BgGray`, `BgBrightRed`..`BgBrightWhite`
- **256-Color & 24-bit TrueColor**: `Color256(code, text)`, `BgColor256(code, text)`, `Rgb(r, g, b, text)`, `BgRgb(r, g, b, text)`.
- **OSC-8 Hyperlinks**: `Hyperlink(url, text)`.
- **Color Auto-Detection (`NO_COLOR` / `CLICOLOR` / `TERM`)**:
  - `ShouldColorize(isTty)` reads live process environment variables (`NO_COLOR`, `CLICOLOR_FORCE`, `CLICOLOR`, `TERM`).
  - Pure testable helpers `ShouldColorizeWith` and `ShouldColorizeFull` for deterministic unit testing across all targets (including `wasm32-wasi`).
- **Fluent `TextStyle` Builder**: `TextStyle.New()` with chainable `Bold()`, `Dim()`, `Italic()`, `Underline()`, `Reverse()`, `Strike()`, `Fg(AnsiColor)`, `Bg(AnsiColor)`, `Fg256(code)`, `Bg256(code)`, `FgRgb(r, g, b)`, `BgRgb(r, g, b)`, `Enabled(on)`, `SgrCode()`, `Render(text)`, and `Paint(text, isTty)`.
- **SIMD-Accelerated `Strip`**: Strips both CSI (`ESC [`) and OSC / OSC-8 (`ESC ]`) escape sequences with a fast `U8x16` scan path when no escape bytes are present.
- **CJK & East Asian Display Width**: `CharWidth(cp)`, `DisplayWidth(s)`, `PadRight(s, targetWidth)`, `Truncate(s, maxWidth)`, and `TruncateWith(s, maxWidth, ellipsis)`.

## Installation

```toml
[dependencies]
"lin-community/ansi" = "0.1.5"
```

```bash
lin fetch
```

## Usage

```lin
import ansi

pub fun Main() -> I64 {
	Println(ansi.Bold(ansi.Green("PASS")) + " " + ansi.Dim("all checks green"))
	Println(ansi.Color256(208, "amber warning"))
	Println(ansi.Rgb(127, 82, 255, "Lin TrueColor"))
	Println(ansi.Hyperlink("https://github.com/linlang-dev/lin", "Lin"))

	let header = ansi.TextStyle.New().Bold().Fg(.Cyan).BgRgb(24, 24, 37)
	Println(header.Paint("STATUS", ansi.ShouldColorize(true)))

	let plain = ansi.Strip(ansi.Bold(ansi.Red("error")))
	let padded = ansi.PadRight("中文OK", 10)
	Println(plain + " | " + padded)
	0
}
```

## Benchmarks

Measured with `lin bench . --opt speed --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.1`, 100% pure safe Lin, **`0 unsafe`**):

| Benchmark | Baseline (`0.1.4`) | Optimized (`0.1.5`) | Delta / Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchStyleAndRgb100` | `49.6 us` (`9.4 KB / 301a`) | **`31.4 us`** | **`1.58×`** | - | **`7.8 KB`** | `299` |
| `BenchStripAnsiMixed100Lines` | `19.0 us` (`401.2 MB/s`) | **`14.0 us`** | **`1.36×`** | **`543.1 MB/s`** | `8.0 KB` | `1` |
| `BenchStripPlain4KB` | `303.2 ns` (`unsafe` ptr) | **`761.7 ns`** (`0 unsafe`) | `0 unsafe` safe SIMD | **`5.05 GB/s`** | **`0 B`** | **`0`** |

## Development & Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License

Apache-2.0
