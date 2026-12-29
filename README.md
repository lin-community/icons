# icons

English | [简体中文](README.zh-CN.md)

Pure-Lin vector icon catalog (`v0.1.2`, `Lin >= 0.22.0-rc.1`) compiling **208** original 24×24 geometric icons into `.rodata` across 8 categories (`System`, `Navigation`, `Data`, `Server`, `Security`, `Industrial`, `Media`, `Office` — 26 icons each). Provides the `IconProvider` DIP trait, XSS-safe inline `<svg>` output, raw Path `d` access, and `draw2d.CanvasRgba` rasterization.

## Features

- **208 Compiled `.rodata` Icons**: Zero heap catalog initialization across 8 `IconCategory` groups (`ICON_COUNT = 208`, 26 icons per category); query via `GetIcon`, `FindIconIndex`, and `ListByCategory`.
- **`IconProvider` DIP Trait**: Decouple UI kits and report engines from the built-in catalog (`DefaultIconSet`).
- **XSS-Safe Inline SVG**: `RenderSvg` and `DefaultIconSet.ToSvg` sanitize attributes via `EscapeSvgAttr` so untrusted colors or strings cannot inject markup or event handlers.
- **Rasterization**: `RenderIconToSurface` renders directly onto a `draw2d.CanvasRgba`; `RenderIconRgba` returns a packed RGBA pixel buffer.

## Installation

Add `icons` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/icons" = ">=0.1.0"
```

## Quick Start

```lin
import icons

let set = icons.DefaultIconSet.New()
let names = icons.ListByCategory(.Security)

if set.HasIcon("shield-check") {
	let svgTag = set.ToSvg("shield-check", 24, "#0ea5e9", 2.0)
	let rawPath = set.PathData("shield-check")
}

let pixels = icons.RenderIconRgba("server", 24, 0x00000000u32, 0xFFFFFFFFu32, 2.0)
```

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Memory / Allocs (`0.1.1` -> `0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchIconInlineSvg` | `15.4 us` | `467.9 ns` | **32.9×** | `1.0 KB / 8a` -> `352 B / 2a` |
| `BenchIconRaster24x24` | `76.6 us` | `23.1 us` | **3.32×** | `5.3 KB / 4a` -> `3.4 KB / 4a` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none` (`--include-tests`).
- Depends on `lin-community/draw2d` (`>=0.2.3`, locked `0.3.0`). Contains 208 geometric stroke icons authored for a 24×24 viewBox.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
