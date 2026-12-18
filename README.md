# ansi

Zero-dependency ANSI terminal colors, 24-bit TrueColor, and escape-sequence stripping for Lin.

## Installation

```toml
[dependencies]
"lin-community/ansi" = "0.1.0"
```

## Usage

```lin
import ansi

pub fun Main() -> I64 {
	Println(ansi.Bold(ansi.Green("PASS")) + " " + ansi.Dim("all checks green"))
	Println(ansi.Rgb(127, 82, 255, "Lin"))
	0
}
```

## License

Apache-2.0
