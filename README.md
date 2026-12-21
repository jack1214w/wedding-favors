# 婚禮桌上禮候選清單

手機好讀的候選清單網頁：https://jack1214w.github.io/wedding-favors/

## 新增品項

只要改 `items.json`：

1. 在 `items` 陣列最後加一筆（`id` 接著往下編）。
2. 把最上面的 `updated` 改成當天日期。

欄位：`id`、`added`（加入日期）、`category`（糖果／甜點／飲品…）、`pick`（是否推薦 true/false）、`name`、`shop`、`size`、`fit`（放得進／要問店家）、`price`、`note`、`url`（商品頁，https 開頭）。

不適合的品項寫在 `ruled_out`。`index.html` 不用動。
