[English](README.md) | 简体中文

# ansi

零依赖纯 [Lin](https://github.com/linlang-dev/lin) 终端 ANSI 样式库，支持 16/256/24 位 TrueColor SGR 配色、OSC-8 超链接、`NO_COLOR`/`CLICOLOR`/`TERM` 自动检测、链式 `TextStyle` 构建器、SIMD 加速转义序列剥离以及 CJK 显示宽度计算。

## 环境要求

- Lin `>= 0.22.0-rc.1`
- 零外部依赖、零 `unsafe`

## 核心特性

- **文本修饰属性**：`Bold`、`Dim`、`Italic`、`Underline`、`Reverse`、`Strike`、`Reset` 与通用 `Style(code, text)`。
- **16 色、高亮色与背景色 SGR**：
  - 标准前景色：`Black`、`Red`、`Green`、`Yellow`、`Blue`、`Magenta`、`Cyan`、`White`、`Gray`
  - 高亮前景色：`BrightBlack`、`BrightRed`、`BrightGreen`、`BrightYellow`、`BrightBlue`、`BrightMagenta`、`BrightCyan`、`BrightWhite`
  - 标准与高亮背景色：`BgBlack`..`BgWhite`、`BgGray`、`BgBrightRed`..`BgBrightWhite`
- **256 色与 24 位 TrueColor**：`Color256(code, text)`、`BgColor256(code, text)`、`Rgb(r, g, b, text)`、`BgRgb(r, g, b, text)`。
- **OSC-8 超链接**：`Hyperlink(url, text)`。
- **终端颜色自动检测（`NO_COLOR` / `CLICOLOR` / `TERM`）**：
  - `ShouldColorize(isTty)` 读取进程环境变量（`NO_COLOR`、`CLICOLOR_FORCE`、`CLICOLOR`、`TERM`）。
  - 提供纯函数 `ShouldColorizeWith` 与 `ShouldColorizeFull`，便于在所有目标（含 `wasm32-wasi`）上进行确定性测试。
- **链式 `TextStyle` 构建器**：`TextStyle.New()` 支持链式调用 `Bold()`、`Dim()`、`Italic()`、`Underline()`、`Reverse()`、`Strike()`、`Fg(AnsiColor)`、`Bg(AnsiColor)`、`Fg256(code)`、`Bg256(code)`、`FgRgb(r, g, b)`、`BgRgb(r, g, b)`、`Enabled(on)`、`SgrCode()`、`Render(text)` 与 `Paint(text, isTty)`。
- **SIMD 加速 `Strip`**：同时剥离 CSI（`ESC [`）与 OSC / OSC-8（`ESC ]`）转义序列，对无转义字节文本走 `U8x16` 快速扫描路径。
- **CJK 与东亚字符显示宽度**：提供 `CharWidth(cp)`、`DisplayWidth(s)`、`PadRight(s, targetWidth)`、`Truncate(s, maxWidth)` 与 `TruncateWith(s, maxWidth, ellipsis)`。

## 安装

```toml
[dependencies]
"lin-community/ansi" = "0.1.5"
```

```bash
lin fetch
```

## 快速开始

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

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0-rc.1`、`lin bench . --opt speed --samples 5 --time 200ms`（100% 纯安全 Lin、**`0 unsafe`**）：

| 基准项 | 基线 (`0.1.4`) | 优化后 (`0.1.5`) | 变化 / 加速比 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchStyleAndRgb100` | `49.6 us` (`9.4 KB / 301a`) | **`31.4 us`** | **`1.58×`** | - | **`7.8 KB`** | `299` |
| `BenchStripAnsiMixed100Lines` | `19.0 us` (`401.2 MB/s`) | **`14.0 us`** | **`1.36×`** | **`543.1 MB/s`** | `8.0 KB` | `1` |
| `BenchStripPlain4KB` | `303.2 ns`（`unsafe` 指针） | **`761.7 ns`**（`0 unsafe`） | 零 `unsafe` 安全 SIMD | **`5.05 GB/s`** | **`0 B`** | **`0`** |

## 开发与校验

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## 许可证

Apache-2.0
