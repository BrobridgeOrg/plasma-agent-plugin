---
name: plasma-create-view
description: >-
  將報表、表單、Power BI 或資料需求建立為 Plasma pview（Parameter View）時使用；使用者明確指定 mview（Materialized View）為最終目標時也適用。涵蓋知識查核、SQL 驗證、mview 建立與同步排程、pview 參數篩選。不含資料 API 發布。
---

# 建立 mview 運算層與 pview 篩選層

維持一個建立技能。**預設最終輸出 pview；只有使用者明確指定 mview 為最終目標時，才停在 mview。**
「不需要參數」或 AI 判斷用途不需要參數，不等於使用者指定 mview；必要時釐清最後篩選需求，
不自行改變輸出類型。使用者明確限定「只建立定義」時，遵守範圍，不啟動同步。
本 skill 不建立一般 view；明確要求一般 view 時，說明本流程支援 pview／mview 並釐清，不能靜默替換。

pview 每次執行時代入 `@參數` 即時查詢、本身不儲存資料，所以運算與彙總都要先在 mview 完成。
資料 API（access entry）是使用者在 Plasma 為 pview 自行發布的讀取入口，URL 通常含存取權杖。

```text
預設：知識查核 → 報表粒度與 pview 回傳筆數設計 → SQL 驗證 → manual mview → 使用者確認同步／排程
      → 同步成功並核對排程 → pview 參數篩選 → 驗證與交付
指定 mview：同一流程到同步成功並核對排程 → 交付 mview
```

**不能略過 mview。** pview 的 FROM 只能是本流程建立或核對重用的 mview，
不能直接查來源表，也不能把運算 SQL 直接放進 pview。下列都不是略過 mview 的理由：

- SQL 很簡單、只有單表篩選，或 `run_query` 已驗證成功。
- 想省去同步等待、使用者尚未確認同步，或同步失敗／逾時。
- pview 本身可以帶參數，看起來「一步完成」比較快。

遇到上述情況時照流程建立 manual mview，並依第 4 節處理同步；
使用者未確認同步時，交付尚未同步的 mview（與指向它的 pview 定義），不改走來源表。

## 共通規則與工具

- 全程台灣繁體中文；SQL、工具名稱、識別名稱與 URL 保留原樣。
- 先用 `whoami` 核對 workspace、權限與知識服務；有工具組時需要「報表與查詢」，沒開時依 [連線技能](../plasma-mcp-setup/SKILL.md) 的「工具組」處理。全程使用同一連線。
  工具或權限不足時依 [連線技能](../plasma-mcp-setup/SKILL.md) 處理，不改用 shell／REST 繞過。
- 本流程使用 Plasma 知識庫工具、`whoami`、`list_views`、`get_view`、`run_query`、
  `create_view`、`sync_view`、`get_view_schedule`、`set_view_schedule`、
  `list_pviews`、`get_pview`、`create_pview`、`execute_pview`。參數以實際工具 schema 為準。
- 不建立 access entry、export API、匯出 blueprint、檔案或外部資料庫輸出。
  **資料 API 由使用者自行建立**，交付時說明即可，不詢問驗證方式／有效期限或要求發布權限。
- 已授權的查核、驗證與建立連續完成；不逐步詢問是否繼續。
  必要假設須明確說明並取得接受；同步與排程另外遵守下方確認規則。

## 1. 確認輸出與運算分工

整理欄位、指標、粒度、歷史涵蓋範圍、時間欄位、時區、最後篩選條件及更新頻率。
沒有頻率或必要參數資訊時，先釐清，不能自行設定高頻同步。

- **mview 完成運算**：JOIN、清理、業務條件、計算欄位、聚合、排名等都在 mview SQL 完成，
  並彙總到報表呈現的粒度（見下節）。mview 歷史範圍不綁死在本次查詢的起訖日。
- **pview 只做最後 filter**：選取既有欄位，加參數化 WHERE；不加入 JOIN、聚合、
  計算欄位、視窗函式或業務運算。參數型別轉換可放在 WHERE。
- 本 skill 的 pview 一律以 mview 為來源。使用者明確要求 pview 直接查來源表時，
  說明本流程不支援並建議改走 mview；不自行改走來源表，也不宣稱 backend 禁止。

### mview 資料準備與 pview 回傳上限

**1,000 筆限制只套用在 pview 代入參數、完成最後篩選後的一次完整結果，不限制 mview。**
mview 可準備全部所需資料，沒有這個筆數上限；其來源掃描量、中間運算列數、同步寫入量、
儲存總列數與歷史涵蓋範圍，都不能套用 pview 的回傳上限。使用者指定以 mview 為最終
輸出時，也不套用 pview 的回傳上限。

本流程仍由 mview 完成運算、pview 只做最後篩選。**是否彙總、使用哪種粒度，由報表
語意決定，不是因為 mview 需要壓到 1,000 筆。** 指標型報表在 mview 預先算好指標；
逐筆清單則可保存明細。不要為符合回傳上限，在 mview 加上 `LIMIT 1000`、只保留本次
月份、刪除必要歷史資料或擅自改變指標定義。

1. **確認 pview 單次完整結果的上限**。使用者或工具已說明時直接沿用；未提供時以
   1,000 列作為 pview 回傳的設計假設，不宣稱為 mview 限制。結果列數可等於上限。
2. **依報表決定粒度**：例如 KPI 卡片每期每指標 1 列、依維度的圖表每個類別 1 列、
   趨勢圖每個時間點 1 列。指標型 mview 可用「期別 × 區塊 × 指標／維度值」；
   所有期別及區塊合計超過 1,000 列是正常的，不因此縮減 mview。
3. **指標型報表的時間篩選對應預先運算的期別**：mview 以 `period_type`（如 `month`、`quarter`、`year`）
   與 `period_start` 保存各期結果；pview 參數選擇期別類型與起訖期別，不以任意日期篩選明細。
   需要哪些期別、是否需要全期，建立前與使用者確認。
4. **分清可加總與不可加總的指標**：次數、總和保存分子與分母，允許跨期加總；
   去重人數、中位數、比率的平均、排名等不可加總指標，必須在 mview 對該期別完整算出，
   交付時註明**不能跨列相加或平均**。跨期需求改為提供更大的期別（季、年、全期），
   不退回明細，也不把每期去重值相加。
5. **多區塊報表整合在一個 mview**：以 `UNION ALL` 合併各區塊，用 `section` 欄位區分，
   該區塊未使用的維度欄位填 NULL；各區塊使用相同的期別欄位。pview 可再以 `section` 篩選。
6. **Top N 等呈現規則依報表需求設定**，排名在 mview 各期別內計算。不得僅因 mview
   全部類別或歷史合計超過 1,000 列，就新增 Top N、併入「其他」或刪除類別。
7. **建立前推算的是 pview 篩選後筆數**：依粒度以「期別數 × 區塊數 × 維度值數」推算需求允許的
   最大參數範圍，完整結果須不超過上限；維度值數取自知識庫的值域或代碼，查不到就問使用者。
   不為了估算對來源表執行 `COUNT(*)`。mview 同步後，再以預定 pview 的 WHERE 條件對 mview
   計算 `COUNT(*)` 核對；各期各區塊列數不同時以這次的實際加總為準，不要把 mview 全表列數當成 pview 回傳列數。
   若單次結果確實超限，先檢查月份、區塊等最後篩選是否符合需求；仍超限才與使用者
   確認縮小單次範圍或調整呈現規則。不能自行限制成單月，也不以 LIMIT 截斷交付。
8. **工具樣本上限另計**：`run_query` 最多回傳 100 列、`execute_pview.page_size`
   最多 100 列都只是驗證樣本限制，不能用樣本列數推斷完整結果或限制 mview。
   pview 的完整結果依第 6 節核對 `total` 與 `truncated`。

## 2. 查核知識、驗證運算 SQL

mview 的 SQL 依知識取得，取得方式依知識庫的模式而定（判斷方式見 [查 Plasma 知識庫](../plasma-knowledge-query/SKILL.md)）：

- **一般模式**（工具清單有 `search_knowledge`）：依 [一般模式的 sql-path](../plasma-knowledge-query/references/sql-path/standard.md)
  完整查核來源後才撰寫 SQL。所有來源表、欄位與代碼依證據取得；mview 衍生欄位則以已驗證 SQL 與實際結果核對，
  不要求 Plasma 知識庫事先收錄本次新物件。
- **進階模式**（工具清單有 `compile_query`）：依 [進階模式的 sql-path](../plasma-knowledge-query/references/sql-path/advanced.md)
  由 `compile_query` 編譯 SQL，第 4 節「要建成 mview 時」決定請求怎麼寫（不帶 `as_of`、`window`，期間寫成分組留給 pview）。
  程式產生的 SQL 原樣作為 mview 的運算 SQL，只補洞、不改寫；`complete` 為 true 才往下建立。
  知識沒說的地方由 agent 依事實推測補上，建立前把每筆推測列給使用者核對（sql-path 第 3.1 節），核對完才建立。
  `reading`、`basis` 與 `release` 是這個 mview 的定義依據，交付時列出。

兩種模式下，代碼的名稱／描述缺漏時，都依 [代碼名稱的候選補充](../plasma-knowledge-query/references/code-names.md) 主動提出 LLM
候選清單，取得使用者確認後才在 mview 套用；來源查核、補充核准與同步核准分別處理。

兩種模式都把整份表單整合在一份 SQL，依第 1 節的粒度設計；
進階模式一個請求對應一個指標或一組成員（比率的分子、分母可用 `columns` 一起輸出）；表單有多個指標時，以相同的分組分別編譯，
各自放進一個 CTE、內層原封不動，再以 `UNION ALL` 合成第 1 節的「期別 × 區塊 × 指標」長格式（加上指標名稱欄），
或以分組欄位 `FULL OUTER JOIN`；不用 INNER JOIN，避免只有部分指標有值的組被丟掉。

`run_query` 會實際查來源，最多回傳 100 列；LIMIT 不能保證掃描／聚合量小。
驗證依 [輕量查證](../plasma-knowledge-query/references/light-probes.md) 第 2 節：整份 SQL 以最小期間執行一次，
改了 SQL 才再執行，並記下該期間的指標值供第 6 節比對；必須讀完整張來源表時先取得使用者同意。
不能將驗證用的範圍或樣本 LIMIT 留在正式 mview，除非它本來就是報表需求。
同步確認不代表 SQL 驗證不會查來源，建立前如實說明驗證結果及假設。

## 3. 建立或重用 mview

`list_views` → `get_view` 檢查同名物件及可重用來源。核對 SQL、欄位、粒度、歷史範圍、
workspace 與同步狀態；同名但不相符時不覆寫、不默認可重用。
既有 mview 的粒度不符合第 1 節（例如指標型報表只有明細 mview）時，不能重用為 pview 來源，
改為新建符合報表粒度的 mview。既有 mview 總列數超過 1,000 本身不是拒絕重用的理由。
讀取 `get_view_schedule`，保留既有合適排程；不為重用而重複同步或修改排程。

mview 名稱最多 **30 個字元**。使用者名稱過長時提出替代名稱並取得確認；未指定時
直接產生清楚且符合長度的名稱。建立與查核沿用相同名稱。

新建一律 `create_view(type=materialized_view, sync_mode=manual)`，省略 `scheduler_settings`。
**不能用 scheduled 建立繞過同步確認**；scheduled 會啟動首次同步。
建立後用 `get_view` 核對 ID、SQL、path、類型及狀態，等非同步初始化完成才操作同步／排程。
逾時先查是否已建立，不直接重送。只建立定義的需求到此交付未同步的 mview，
若最終要求 pview，依已核對路徑建立 pview 定義，但明確標記尚未完成資料驗證。

## 4. 同步與排程前取得確認（skill 軟限制）

在任何 `sync_view`、`set_view_schedule` 或其他會啟動同步的操作前，**一律以下列固定格式詢問**，
不自行改寫段落、不省略欄位：

```text
【mview 同步確認】
同步會連線來源 DB（source DB），依 mview SQL 實際查詢並拉取資料，寫入 Plasma 的 mview。

⚠️ 注意：回覆「確認同步」後會「立即」開始對來源 DB 執行查詢並拉取資料，不會再次詢問。
   資料量大時可能對來源 DB 造成查詢負載，且本流程不提供中途取消。若來源 DB 為正式環境，
   請先確認執行時段與資料範圍。

- Workspace：<whoami 回傳的 workspace name>
- mview：<get_view 回傳的 name>（新建／重用）
- 來源 DB 資料表（同步時讀取）：<database.table>、<database.table>
- 資料範圍：<歷史涵蓋範圍與業務條件>
- 首次同步：執行一次 sync_view，從來源 DB 拉取上述資料範圍寫入 mview｜不執行（已同步且符合需求）
- 定期排程：每 <N> <分鐘／小時／日／週>從來源 DB 重新拉取，首次 <YYYY-MM-DD HH:mm>（<時區>）｜不設定
- 既有排程：無｜<目前設定> → <變更後設定>｜維持不變

請回覆「確認同步」執行以上內容，或說明要調整的項目。
```

- 所有名稱**使用 Plasma 回傳的 name**：workspace 取自 `whoami`，mview 取自 `get_view`，
  來源表使用第 2 節取得的 SQL 實際讀取的 `database.table`（一般模式為知識查核確認的表，進階模式為編譯出的 SQL 讀取的表）。不用 ID、使用者口述名稱或自行翻譯的名稱代替；
  ID 只在交付時另外列出。工具沒有回傳 name 時標明「未回傳」，不猜測。
- 開頭的來源 DB 說明句必須保留，讓使用者清楚同步是從來源 DB 拉資料，而非只在 Plasma 內運算。
- ⚠️ 注意段落必須原文保留，不可刪減或弱化，讓使用者清楚「確認同步」即立即對來源 DB 拉取資料。
- 多個 mview 需同步時，每個 mview 各列一份上述區塊，一次詢問。
- 使用者要求調整後，以同一格式重新呈現更新後的內容再確認。

**等待使用者明確確認該次具體內容後才執行。**「幫我做報表」、OAuth 授權、工具 annotations
或先前對不同 SQL／範圍的同意，都不是這次同步核准。不以逾時或沉默視為同意。
有宿主確認工具時使用，否則直接詢問並結束回合等待回覆。

首次同步與排程可一次確認，已確認的定期排程不逐次詢問；變更 SQL、資料範圍或頻率時
重新確認。使用者拒絕或尚未回答時，保留定義並交付「尚未同步／未設定排程」的狀態，
不執行同步、不宣稱資料可用。不把確認做成可由 AI 自填的 `confirmed=true`。
這是 skill 行為規範，gateway 沒有強制核准機制。

## 5. 同步、核對並設定排程

操作前讀取 [API 與工具格式](references/api.md) 的同步／排程部分。

1. 重新讀取 mview 與排程，確認自核准後 SQL／範圍未變、沒有其他同步正在執行。
2. 新建或確實需要刷新時，記錄 `last_sync_at`、`last_sync_status`，呼叫一次 `sync_view`。
   已同步且資料範圍／新鮮度符合需求的既有 mview，可重用，不額外觸發同步。
3. `sync_view` 只表示請求已接受。以 `get_view` 核對當次同步成功，不能把先前的
   `last_sync_status=synced` 當成本次成功；結合 `last_sync_at` 更新判斷。
   每次查詢間隔約 10 秒，最多觀察 5 分鐘；仍執行中時交付 ID 與狀態，讓後續回合續查。
   失敗或請求逾時時先查狀態，不直接重送、不改查來源 DB 代替 mview。
4. 首次同步成功後，設定已確認的定期排程。預設使用未來的 `start=setTime`，
   避免 `immediately` 又觸發一次同步；若已確認時間已過，提出新時間再確認。
   `get_view_schedule` 核對設定與 enabled，並用 `get_view` 核對 sync_mode。
   既有排程 disabled 時不能只 PUT 設定就宣稱已啟用；工具無法啟用時回報限制。
5. 同步成功但排程失敗，明確分別交付，不能回報整體完成。指定 mview 最終輸出時到此結束。

## 6. 建立 pview 與驗證

先讀取 [API 與工具格式](references/api.md) 的 pview 部分。

**呼叫 `create_pview` 前逐項核對，任一項不成立就回到對應步驟，不建立 pview：**

1. 已有 mview ID，且 `get_view` 回傳 `type=materialized_view`（本流程新建或已核對重用）。
2. pview SQL 的 FROM 只有該 mview 的路徑，沒有來源表、JOIN 或子查詢。
3. SELECT 只選 mview 已產出的欄位，WHERE 只有參數化篩選。
4. mview 同步狀態已依第 4、5 節處理；尚未同步時在交付標明。
5. mview 粒度符合報表語意，且最大允許參數範圍下，pview 最後篩選後的完整估算列數不超過回傳上限；不檢查 mview 總列數是否低於 1,000。

用 `list_pviews`／`get_pview` 核對同名物件，完整相符可重用；不覆寫不同定義。
pview 使用 `get_view` 回傳並經查詢核對的 mview 路徑，不猜 schema、catalog 或物件名稱。
原樣處理後端回傳的 SQL 路徑，不把 mview 的來源 SQL 複製到 pview。

定義參數名稱、型別、必要值／預設值、時區；時間區間採 `[開始, 結束)`。
若使用者輸入含尾日的日期範圍，說明如何換成下一日的排他結束值。
未提供的必要參數不能默認查全表；確認 start < end。

`create_pview` → `get_pview` 核對 SQL／param_def → `execute_pview` 驗證。
以下驗證只讀 mview，不讀來源資料庫。pview 依使用者要求直接讀來源表時，只以最小範圍執行一次，
不執行最大範圍，並說明完整筆數未驗證。
至少驗證兩個不同區間、區間邊界與空結果；視需要檢查缺少／無效參數的回應。
另以最大允許參數範圍執行一次，`total` 須不超過 pview 回傳上限且 `truncated=false`；
比較的是 pview 完整結果，不是 `data.rows` 的樣本長度或 mview 儲存總列數。
超過時回到第 1 節檢查最後篩選與報表需求，不直接縮減 mview；不以分頁、LIMIT 或
只測較小範圍掩蓋超限。驗證工具的樣本分頁不等於 pview 完整結果超限。
將 pview 在第 2 節驗證期間的指標值，與當時記下的結果比對，不為了比對再查一次來源。
查詢使用 `is_constant=true` 的測試值；日期參數在 SQL 用 DATE／TIMESTAMP 前綴或 CAST。
不把驗證樣本 LIMIT 留在 pview 定義；`truncated=true` 時不把 total 當完整筆數。
建立逾時先查既有物件再決定，不直接重建。

## 7. 交付並結束

交付 workspace、最終 pview／mview 的名稱、來源 mview、運算與篩選摘要、
參數格式／範例、已接受假設、SQL 驗證結果、最後成功同步時間及排程。
分開列出 mview 粒度與歷史範圍（總列數若已量測可附上）、pview 最大允許參數範圍的實測筆數，
以及哪些指標不能跨列相加或平均；不混稱為同一個筆數限制。
重用物件標明重用；同步、排程或驗證未完成時分別列出，不宣稱全部成功。

完成 pview（或指定的最終 mview）後，**在對話中直接整理本次 SQL 的輸出欄位表**，
不另建檔案。欄位順序與 pview SELECT 一致，名稱與型別以 `get_pview`／`execute_pview`
回傳或 `get_view` 核對結果為準，不憑記憶填寫：

| 欄位名稱 | 型別 | 說明 | mview 運算方式／來源 |
|---|---|---|---|
| `report_date` | date | 報表日期 | `CAST(l.loaned_at AS DATE)`，來源 `lib.loans.loaned_at` |

- 「說明」使用業務語意；「運算方式／來源」寫出 mview 中的運算式或來源 `database.table.column`。
- 在表格下方另列 pview 參數：名稱、型別、是否必填、對應篩選欄位及條件（如 `report_date >= @start_date`）。
- 無法確認的型別或語意標明「未確認」，不猜測。

說明「資料 API 請在 Plasma 自行建立」。不產生 API URL、不建立或發布 export API，
不要求使用者提供 API 驗證方式、有效期限或匯出目的地。

使用者要接著產生 BI 時，依 [建立 BI 技能](../plasma-create-bi/SKILL.md) 以本次 pview 為來源。
