# AGENTS.md — Folio

Obsidian theme. Single-file CSS (`theme.css`), no build step; companion snippets live in `snippets/` (e.g. `folio-h2-color`, `folio-heading-font-serif`). Promo source assets live outside this repo.

Aesthetic: **Anthropic 社论风（无衬线标题）** — 标题自 v1.1.9 起默认与正文同为无衬线（中英混排下衬线视觉跳动，刻意取舍；原衬线社论标题保留为 opt-in snippet `folio-heading-font-serif`，`--font-heading-theme` 仅由该 snippet 消费）。色板取典雅陶土/书卷系（Clay `#D97757`、Ivory、Olive、Fig、Sky、Heather），配克制交互与纸张微质感，基调是"安静、文气、可长时间阅读"。

## 核心不变量与视觉规则

### Token 与双模式
- **官方变量优先**：先查 Obsidian 官方变量及本主题既有 token 体系（`--callout-color-*`、`--code-*`、`--radius-*`、`--anim-*`、`--font-*-theme`），改色只动 token，不在组件里散写魔法色值。
- **Light / Dark 双覆盖**：亮色块与暗色块必须同步维护。
- **预算实色 token**：为避免运行时 `color-mix()` 开销，`--code-*` 与微染背景均用预算好的实色 token，不引入运行时混色。
- **保护既有区段**：改动颜色或交互时不得破坏 **Accessibility** 区（高对比、减少动画、键盘导航、链接/模态 a11y）；**Settings Page** 只改颜色，不碰布局。
- **覆盖官方长选择器**：官方规则（如 `input[type=text]:focus-visible`）特异性高于短选择器时，把覆写放在基础规则之后，按本主题既有惯例加 `!important`。

### 视觉约束
- 中性色走 Ivory / Slate 带微色温体系，**不用纯黑/纯白**。
- **Clay `#D97757` 是唯一强调色**且压低饱和度，不引入抢戏的第二强调色或霓虹渐变。
- 层级靠字重与色彩拉开，不靠一味放大字号；阴影省略或染成背景色调。
- 动画只动 `transform` 与 `opacity`（配合 GPU 合成区），绝不动 layout 属性。
- UI chrome（按钮、菜单、状态栏）保持克制无衬线，不滥用衬线字体。

## Obsidian 共享语法误伤表

当 A 元素的渲染异常无法用自身 CSS 解释、且底层与 B 共享语法时，先排查 B 的规则是否越界：

| 共享语法 | 外观层 | 编辑态底层 | 误伤场景 |
|----------|--------|-----------|---------|
| **callout ↔ blockquote** | callout 独立块 | 底层同为 `>`（`HyperMD-quote`） | blockquote 引号伪装（`::before` SVG + 隐藏 `>`）会命中 callout 展开源码行 |
| **embed ↔ image** | `![[x]]` 嵌入 | 同图片语法 | 图片相关规则可能波及嵌入块 |
| **tag ↔ link** | `#tag` 胶囊 | 同链接底层 | 链接规则可能波及 `#tag` 胶囊 |

- Callout 源码行带独有 class `HyperMD-callout`，用反向豁免规则（见 `theme.css` 中 `HyperMD-callout .cm-formatting-quote`）去掉引号图标并恢复 `>` 可见。
- 裁剪/遮挡类渲染问题先用 `Cmd+Opt+I` 量祖先链 `getBoundingClientRect()` 与 `overflow` 再动手改，不盲改多版。

## `theme.css` 区段定位

2700+ 行单文件，行号会随修改漂移；定位区段用一行 `awk` 实时生成（不维护静态行号表）：

```bash
awk '/^\/\* (═+|=+)/ { if (getline t) { sub(/^[[:space:]]+/, "", t); if (t == "" || t ~ /^(═|=|[0-9])/) next; if (t ~ /^Folio —/) t = "TOKENS（" t "）"; else if (t ~ /^@settings/) t = "STYLE SETTINGS（" t "）"; print NR ": " t } } /^\/\* ── (亮色|暗色)模式/ { t = $0; sub(/^\/\* ── /, "", t); sub(/[[:space:]]*─.*$/, "", t); print NR ": " t " token" }' theme.css
```

## 可视化验证回路

DEV_VAULT 位于 iCloud（`Oort/DEV_VAULT` 无本地软链）：
`$HOME/Library/Mobile Documents/com~apple~CloudDocs/Universe-storage/Oort-storage/DEV_VAULT`

本主题通过 symlink 挂入 `<DEV_VAULT>/.obsidian/themes/Folio`。修改 `theme.css` 后：

1. 将 `<DEV_VAULT>/.obsidian/appearance.json` 的 `cssTheme` 设为 `"Folio"`，在 Obsidian 中 `Cmd+R` 重载或切换外观。
2. 对照 DEV_VAULT 中的表格、按钮、可访问性测试笔记与设计基准笔记，用系统截图核对 Electron 实际渲染（不用浏览器 MCP）。
3. **light + dark 双模式必验**；改动打印区段时验证 PDF 导出；同步确认 `snippets/` 是否需要跟进。

## 发版契约（Release Contract）

- **硬红线**：单分支（`main`）开发与发版；禁止把破损或未经 light/dark 肉眼验证的 `theme.css` 推到 `main`。`manifest.json` 的 `name` 永远为 `"Folio"`，`theme.css` 严禁引用外部网络资源或远程字体；不合规 release 会导致主题被移出官方 `community-css-themes.json` 索引。
- **忽略 `versions.json`**：仓库内该文件属插件概念，Obsidian 主题不读它，非发版必做项。
- **单分支发版**：先同步远端防 main 被拒时 tag 悬空，再 bump 版本并打无 `v` 前缀的精确 tag：
  ```bash
  git pull --rebase origin main && jq -r .version manifest.json
  # bump manifest.json version 后：
  git add -A && git commit -m "v<version>: <摘要>" && git tag <version> && git push origin main --tags
  ```
- **CI 强制校验**：[.github/workflows/release.yml](.github/workflows/release.yml) 自动校验 tag 格式与 `== version`、`name == "Folio"`、tagged commit 位于 `main`、无外链资源与必备文件齐全，随后以白名单资产发布 `--latest` 非 draft release 并执行发布后自检。
- **人工把关**：workflow 仅取提交标题生成 notes（精细 changelog 用 `gh release edit <version> --notes ...`）；发版后回 Obsidian 市场点「检查更新」确认。
