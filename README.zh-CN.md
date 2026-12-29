# icons

[English](README.md) | 简体中文

纯 Lin 矢量图标库（`v0.1.2`，`Lin >= 0.22.0-rc.1`）：将 **208** 枚原创 24×24 几何图标编译进 `.rodata`，覆盖 8 大分类（`System` 系统、`Navigation` 导航、`Data` 数据、`Server` 服务器、`Security` 安全、`Industrial` 工业、`Media` 媒体、`Office` 办公，每类 26 枚）。提供 `IconProvider` DIP Trait、XSS 安全的内联 `<svg>` 输出、原始 Path `d` 读取以及 `draw2d.CanvasRgba` 光栅化。

## 核心特性

- **208 枚 `.rodata` 内置图标**：目录零堆初始化，覆盖 8 个 `IconCategory` 分类（`ICON_COUNT = 208`，每类 26 枚）；支持通过 `GetIcon`、`FindIconIndex`、`ListByCategory` 检索。
- **`IconProvider` DIP Trait**：方便 UI 组件库与报表引擎解耦替换图标数据源（默认实现为 `DefaultIconSet`）。
- **XSS 安全的内联 SVG**：`RenderSvg` 与 `DefaultIconSet.ToSvg` 通过 `EscapeSvgAttr` 转义属性，防止不可信颜色值或字符串注入标签与事件处理器。
- **光栅化输出**：`RenderIconToSurface` 可直接绘制到 `draw2d.CanvasRgba`；`RenderIconRgba` 返回打包的 RGBA 像素缓冲。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/icons" = ">=0.1.0"
```

## 快速上手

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

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 内存 / 分配次数（`0.1.1` -> `0.1.2`） |
| --- | --- | --- | --- | --- |
| `BenchIconInlineSvg` | `15.4 us` | `467.9 ns` | **32.9×** | `1.0 KB / 8a` -> `352 B / 2a` |
| `BenchIconRaster24x24` | `76.6 us` | `23.1 us` | **3.32×** | `5.3 KB / 4a` -> `3.4 KB / 4a` |

## 跨目标支持与说明

- 已通过 `native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi`、`js-none`（含 `--include-tests`）零警告检查。
- 依赖 `lin-community/draw2d`（`>=0.2.3`，锁定 `0.3.0`）。内置 208 枚面向 24×24 viewBox 的几何描边图标。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
