---
name: plasma-report
description: >-
  使用者要從 Plasma 進階模式知識庫出報表、算指標或列出符合條件的資料時使用（工具清單有 `compile_query`）：找到已發布的指標與概念，以 `compile_query` 由程式產生 Plasma SQL，知識沒說的地方先依事實推測補上，以 `run_query` 執行後交出結果、依據與需要使用者核對的推測。
---

# 出報表

全程使用台灣繁體中文；工具名稱、欄位名稱、符號與 SQL 保留原樣。
開始前先確認連線：依 [連結 Plasma 與診斷](../plasma-mcp-setup/SKILL.md) 完成授權，以 `whoami` 核對 workspace，
並確認 scopes 含 `knowledge:read` 與 `query:run`（工具組「報表與查詢」）。

**本 skill 只用於進階模式。** 核對 scopes 之前，先依 [查 Plasma 知識庫](../plasma-knowledge-query/SKILL.md) 判斷模式：`whoami` 的 `Mode` 是 `simple`（沒有 `Mode` 一行時：工具清單沒有 `compile_query`、但有 `search_knowledge`）時，這個系統是一般模式（建立後不會改變）。這時告訴使用者：這個系統是一般模式，plugin 目前還沒有一般模式的一次性報表；要做成可重複查詢的報表，可以改依 [建立 pview 技能](../plasma-create-view/SKILL.md) 建立 pview，只想查欄位或規則時依查 Plasma 知識庫，然後結束本 skill：不要求使用者重新授權、不改用其他工具或自己寫 SQL 繞過。是進階模式而 `whoami` 的「已開啟的工具」沒有「報表與查詢」時，這個連線沒開這一組工具：請使用者依 [連結 Plasma 與診斷](../plasma-mcp-setup/SKILL.md) 的「工具組」重新連結並勾選「報表與查詢」（也要分析文件的話一併勾選另一組），使用者確認重新連結前結束本 skill，不改用其他工具繞過。模式判斷不出、知識工具也都沒有時，依連結 Plasma 與診斷的「診斷」處理。

報表是一次性查詢：問題 → SQL → 執行 → 交出結果與依據。使用者說明的是一個情況、事實寫在問題裡而不在資料表裡時，改依 [依規則判斷或計算](../plasma-apply-rules/SKILL.md)。要建成可重複查詢、可帶參數的 pview 或 BI 時，改依 [建立 pview 技能](../plasma-create-view/SKILL.md)。

## 1. 取得 SQL

依 [進階模式的 sql-path](../plasma-knowledge-query/references/sql-path/advanced.md) 第 1 至 3 節：
以 `read_knowledge` 找到指標與概念（`search` 找、`trace` 一次讀完指標用到的全部知識）、組成請求，`compile_query` 編譯；每個洞先讀它帶的 `gap_details`、`related` 與 `column_notes`，不夠再用 `read_knowledge` 與 `read_schema` 找事實，依事實推測補上並記下這一筆，事實分不出來或被資料推翻的關聯才先問使用者，直到 `complete` 為 true 才有 `sql`。
編譯前先依 sql-path 第 1.2 節核對來源與篩選值。只給代碼或名稱時，比對相關欄位的定義與例值，必要時依 [輕量查證](../plasma-knowledge-query/references/light-probes.md) 用 `run_query` 查證，不掃整張來源表。即使沒有洞，也要列出自行推測的來源、篩選欄位與依據。
一次性報表可以帶 `as_of` 與 `window`；使用者說民國年時換成西元期間並說明換算。

## 2. 執行並交出結果

1. 以 `run_query` 帶 `compile_id` 執行 `complete` 的編譯（回覆的 `run` 就是這個呼叫）：Plasma 照編譯出的 `sql` 執行，參數不必抄 SQL；`sql` 留給交出結果與核對時看。
   題目對結果的要求請求本身表達不了時（例如指定欄名、兩欄的比率、只要部分欄位或部分列、年份以民國年顯示、日期格式、排序、四捨五入），照 sql-path 第 3.1 節寫成 `compile_query` 的 `outer`（只讀 `report`），
   再以 `run_query {compile_id}` 執行（執行的就是包好的那份）；`outer` 做了什麼要在回報中說明。
   結果要附的合計、平均、差值與比率也寫在 `outer` 裡由 SQL 算（例如 `SELECT customer, sum(total) AS total FROM report GROUP BY ROLLUP(customer)`）；回報裡的每個數字都照查詢結果的列抄寫。
   零筆、彙總為空或與依據矛盾時，交付前依第 1.2 節複查推測的欄位。若選錯，修正請求並重新編譯、執行。保留使用者指定欄位及合法空結果。
2. 交出結果時一併說明：算的是什麼（`reading`）、截點、依據的發布版本與規則，以及 `basis` 中的假設與 `unverified_relations`（文件寫明、尚未經 Plasma 驗證、依文件讀取的關聯，附文件與行號）；套用的群組規則（`basis.group_rules`）、條件式讀法、讀到的退役表與輸出的敏感欄位（`basis.sensitive_columns`）也附來源說明。使用者明說不要某條群組規則時，照 sql-path 第 2 節以 `scopes` 取消後重新編譯。
3. 接著照 sql-path 第 3.1 節列出兩段：**需要你核對的**（每筆推測：知識庫缺什麼、補成什麼、依據、不對時結果哪裡會變）與**我自己決定的**（欄名、排序、呈現這類不改變定義的選擇）。沒有推測時明說這份結果全部依已發布的知識。
4. 使用者核對後照第 3.1 節處理：說對的才寫回知識庫，帶使用者的原話：補洞的用 `keep_fills`，你自己依規則寫的 SQL 用 `keep_agreed`；說不對的依他的話重補、重新執行。
5. 結果看起來不合理時，先回頭核對 `reading` 與補上的運算式，把可疑的那一筆列在需要核對的最前面。

## 問題無法由知識庫回答時

使用者要的東西沒有對應的指標或概念、或需要知識庫沒有的資料時，說明無法精確回答，並列出需要補充的定義或資料來源；
使用者願意補充時，依 [文件分析](../plasma-document-analysis/SKILL.md) 上傳說明文件，或依 [補齊缺口](../plasma-fill-gaps/SKILL.md) 回答。
