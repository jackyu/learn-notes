# Zod v4：20% 計畫（10 課）

目標：2026-09-26 前做出「Next.js 專案的 env schema 與 API 回傳 schema，型別全由 z.infer 推導」

為什麼是這 10 個：目標卡在兩件事——env 啟動時 fail fast、API 回傳型別安全全靠 `z.infer`。砍掉用到再查文件就好的細節（`z.record` 雙參數、冷門頂層驗證器、`superRefine`），優先排「後面都建在它上面」的 `z.infer` → `z.input`/`z.output` → `transform`/`pipe` 這條鏈，最後兩課直接組進 Next.js。

| 課 | slug | 等級 | 小主題 | 這課要會 | 課後那一題／那個任務 |
|---|---|---|---|---|---|
| 1 | schema-basics | L1 | 基本型別與 parse | `.parse()` 丟例外、`.safeParse()` 回傳 discriminated result | 寫一支 30 行 TS 檔，同一 schema 跑三筆測資（全對／型別錯／缺欄位） |
| 2 | type-inference | L1 | z.infer 型別推導 | schema 本身的型別 vs `z.infer` 推出的資料型別，兩者不能搞混 | 把課 1 的 schema 換成 `z.infer<typeof S>` 當函式參數型別，不手寫 interface |
| 3 | optional-nullable-default | L2 | optional／nullable／default | 三者語意差異：缺欄位 vs null vs 有預設值 | 寫一份含三種欄位的 schema，各餵一筆刻意觸發的測資 |
| 4 | shape-api | L2 | v4 形狀 API | `z.email()` 等頂層驗證器、`enum`／`literal`、`strictObject`／`looseObject` 差別 | 寫一份真實 API schema（≥8 欄位、含巢狀／array／enum），同一資料分別餵 strict／loose 比對輸出 |
| 5 | error-issues | L3 | 錯誤處理 issues | `result.error.issues` 結構、`flattenError`／`treeifyError`／`prettifyError` 各自的場景 | 寫 helper 把 issues 轉成 `{ [field]: string }`，餵三種錯誤驗證輸出 |
| 6 | input-output | L3 | z.input 與 z.output | 有 transform 時輸入型別跟輸出型別會不同，`z.infer` 預設拿到哪個 | 寫一個帶 transform 的 schema，同時取 `z.input`／`z.output` 並註解說明差異 |
| 7 | coerce | L4 | coerce | `z.coerce.*` 的轉型時機，以及 boolean 陷阱 | 寫 `PORT` 的 `z.coerce.number()` schema，並解釋為何 `z.coerce.boolean()` 不能拿來轉字串 `"true"／"false"` |
| 8 | transform-pipe-refine | L4 | transform／pipe／refine 分工 | 轉型用 transform／pipe，驗證邏輯用 refine，不要混在一起 | 把課 6 的 transform 改用 `.pipe()` 銜接 `z.boolean()`，再加一個 `.refine()` 做業務規則檢查 |
| 9 | schema-reuse | L4 | schema 復用與 discriminatedUnion | `.extend`／`.pick`／`.omit` 做衍生 schema；success／error 兩種形狀該用 discriminatedUnion | 做一個 base schema 加兩個衍生 schema，並用 discriminatedUnion 處理 API 的 success／error 回傳 |
| 10 | env-api-integration | L5 | env 與 API 邊界驗證 | env schema 啟動時 fail fast、server-only 與 `NEXT_PUBLIC_` 變數分開；fetch wrapper 裡跑 safeParse | 在 Next.js 專案做出 `env.ts`（缺變數就啟動失敗）＋一支走 schema 驗證的 API，型別全來自 `z.infer` |

## 不在這 10 課裡的

- `z.record()` 雙參數與較冷門的頂層驗證器（`z.uuid()` 等）：用到再查文件，不值得佔一整課
- `.superRefine()`：進階跨欄位校驗，等真的遇到多欄位聯動驗證需求再學
- schema 放共用套件還是各專案：團隊規模到一定程度才要決策的架構問題，先把單一專案做出來再談
