# MarketData 擴充新指標的設計限制（2026-10-24 核對程式碼，2026-10-28 補充資料來源）

新增股市指數、匯率、高收益債利差到 MarketData 時，必須遵守以下兩點，現有儀表板（marketdata-dga.pages.dev）才不受影響。

## 1. 新指標不能放進資料完整性檢查
- `fetch_market.py` 對 `checks_for(data)` 內每一項做檢查：任一項抓不到，整天的 JSON 都不寫入（「本次不寫 JSON」）
- 任一項不是同日資料，會標記 `has_stale`，觸發 06:30／07:00 重抓，儀表板也會顯示非同日資料提示
- 亞洲市場假日與美股不同，若混入檢查，假日時會讓原本的 VIX、美債等資料寫不進去或一直重抓
- 做法：新指標放在 latest.json 的獨立區塊（例如 `markets_ext`），有自己的品質資訊，抓失敗只標示該項，不影響原本寫檔

## 2. 新門檻不能放在 config.json 的 thresholds 底下
- 儀表板「設定」頁儲存時，`collectThresholds()` 只依固定清單 `THRESHOLD_FIELDS` 重建 `thresholds`，清單外的鍵會被刪掉
- `saveConfig()` 用 `...CFG` 保留其他頂層欄位
- 做法：新門檻放在獨立的頂層鍵（例如 `panel_thresholds`），在設定頁儲存時會被保留

## 3. 延伸指標的資料來源與重抓（2026-10-28 起）
- 問題：Yahoo 對亞洲指數最新一根日線常常收盤價是空值，06:07 只拿得到前一交易日；Yahoo `^TWII` 曾從 10/22 起停止更新
- 取得順序（`ext_market_get`）：同日日線 → Yahoo `meta.regularMarketPrice`（市場日期須等於目標日）→ 最近一筆並標示非同日
- 台股加權以證交所 `MI_INDEX`（type=IND）「發行量加權股價指數」為主，休市日往前找最近交易日並標示非同日
- 主要資料已齊全時，workflow 的「Check extension indicators」若發現延伸指標非同日或缺漏（高收益債利差固定晚 1 天，不列入），執行 `python fetch_market.py <日期> --ext-only`，只更新 `markets_ext`，主要資料與人工 CDS 不動
- 只重抓時逐項合併（`merge_ext`）：新值抓不到或日期較舊就保留原值，避免亞洲盤中重抓或 FRED 暫時失敗讓資料變差
- 亞洲盤中（台北約 08:00–16:00）重抓時，Yahoo 即時價格會是當天盤中價，不會被採用

## 4. 事件紀錄：2026-12-01～12-03 美債殖利率抓不到，整天 JSON 未寫入
- 現象：12/2–12/4 台北早上 workflow 全部失敗（DATA_UNAVAILABLE），latest.json 停在 11/30
- 原因：Treasury.gov 殖利率 XML（`pages/xml?data=daily_treasury_yield_curve`）回 404，2Y/10Y/30Y 在完整性檢查內，缺一項就整天不寫；VIX、MOVE、SOX、個股其實都有抓到
- Treasury.gov 於 12/4 上午（台北）恢復；當日以 workflow_dispatch 在 main 依序補跑 12/1、12/2、12/3，三天皆同日資料齊全
- 修正（2026-12-04 合併至 main，commit `e50277f`）：Treasury 無資料時改抓 FRED `DGS2/DGS10/DGS30`（`fred_get(..., scale=1, unit=None)`），FRED 通常晚 1 天，會標示非同日並照常重抓 Treasury
- 補跑產生的新檔不含人工維護的 CDS，需另行補登
- 監控建議：workflow 連續失敗時應有通知，這次三天後才被發現

## 其他
- 既有欄位（vix、move、y2、y10、y30、spread、sox、stocks、data_quality）名稱與結構不變
- 在分支開發，確認儀表板每日監控、趨勢圖、人工維護、設定頁、CDS 儲存都正常後再合併；workflow 可在分支上以 workflow_dispatch 測試，資料只會寫入該分支
