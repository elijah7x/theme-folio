---
description: 从 theme.css 重新扫描区段，刷新 AGENTS.md 里的区段地图表格
---

下面是 `theme.css` 当前的真实一级区段（兼容 `════` / ASCII banner，文件头归为 TOKENS，`@settings` 归为 STYLE SETTINGS，含亮/暗色 token；行号取标题所在行）：

!`awk '/^\/\* (═+|=+)/ { if (getline t) { sub(/^[[:space:]]+/, "", t); if (t == "" || t ~ /^(═|=|[0-9])/) next; if (t ~ /^Folio —/) t = "TOKENS（" t "）"; else if (t ~ /^@settings/) t = "STYLE SETTINGS（" t "）"; print NR ": " t } } /^\/\* ── (亮色|暗色)模式/ { t = $0; sub(/^\/\* ── /, "", t); sub(/[[:space:]]*─.*$/, "", t); print NR ": " t " token" }' theme.css`

各大节内的子区段（含缩进的 `── 标题 ──` 注释、带编号的行内 / ASCII banner 标题 + 行号）：

!`awk '/^\/\* =+/ { if (getline t && t ~ /^[[:space:]]*[0-9]+[a-z]?\./) { sub(/^[[:space:]]*/, "", t); print NR ": " t } next } /^[[:space:]]*\/\* (──|[0-9]+[a-z]?\.)/ { t = $0; sub(/^[[:space:]]*\/\* (──[[:space:]]*)?/, "", t); sub(/[[:space:]]*\*\/[[:space:]]*$/, "", t); sub(/[[:space:]]*─+[[:space:]]*$/, "", t); print NR ": " t }' theme.css`

任务：用上面的真实输出，更新 @AGENTS.md 中「## theme.css 区段地图」表格的行号与条目。

要求：
- 只改那张表格，不动 AGENTS.md 其余内容。
- 行号以扫描结果为准。
- 大节用一级区段输出，子区段行号写进对应大节的描述里（沿用现有风格）。
- 改完简述哪些行号变了。
