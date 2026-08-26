# Zod v4：學習階梯

目標：2026-09-26 前做出「Next.js 專案的 env schema 與 API 回傳 schema，型別全由 z.infer 推導」
目前程度：L1（沒實際寫過 Zod schema；TS 與前端底子厚，L1–L2 會走得比一般人快）

## 概念依賴圖

```mermaid
graph LR
  A[schema 基本型別] --> B[parse 與 safeParse]
  B --> C[z.infer 型別推導]
  A --> D[optional／nullable／default]
  D --> E[v4 形狀 API]
  B --> F[錯誤處理 issues]
  C --> G[z.input 與 z.output]
  E --> H[coerce／transform／pipe]
  F --> H
  G --> H
  H --> I[env 與 API 邊界驗證]
```

這張圖只畫「必須先會」的邊。重點：`z.input／z.output` 一定要在碰 transform 之前弄懂，否則型別會推歪而你看不出原因。

## L1 新手

- **必懂**：`z.object`／`z.string`／`z.number`／`z.boolean`／`z.array`；`.parse()` 與 `.safeParse()` 的差別；`z.infer<typeof S>`。能做到：把一個 JSON 物件驗過並拿到型別
- **常見錯誤**：拿 `typeof Schema` 當資料型別（那是 schema 自己的型別，要用 `z.infer`）；在不該 throw 的地方用 `.parse()`
- **練習**：
  1. 用 `z.object` 驗一個 `{ id, name }`，parse 一筆對的資料
  2. 換 `safeParse`，把 `result.success` 兩條分支都寫出來，失敗時印 `result.error.issues`
  3. 接起來：同一支檔案讀三筆假資料，成功印型別安全的欄位，失敗印錯誤
- **過關標準**：一支 30 行內的 TS 檔，同一個 schema 跑三筆測資（全對／型別錯／缺欄位），三筆輸出都符合預期

## L2 能跟著做

- **必懂**：v4 頂層格式驗證器 `z.email()`／`z.uuid()`／`z.url()`／`z.iso.datetime()`；`optional` vs `nullable` vs `default` 三者差別；`z.enum` 與 `z.literal`；`z.record(key, value)` 要兩個參數；`z.strictObject`／`z.looseObject`
- **常見錯誤**：把 `optional` 當 `nullable`；抄到 v3 寫法 `z.string().email()`（已 deprecated）或 `z.string().ip()`（v4 已移除，改 `z.ipv4()`）；`z.record()` 只給一個參數會直接報錯
- **練習**：
  1. 把一段 v3 風格的 schema 逐行改寫成 v4 寫法
  2. 寫一份真實 API 回傳的 schema，含巢狀物件、array、enum、optional
  3. 同一份資料分別餵 `strictObject` 與 `looseObject`，比對多餘欄位的處理差別
- **過關標準**：寫出一份實際 API 回傳的 schema（至少 8 個欄位、含巢狀與 enum），拿真資料 parse 通過，並能逐欄說明哪些刻意留 optional 以及為什麼

## L3 能獨立解決小問題

- **必懂**：`result.error.issues`（v4 移除了 `.errors`）；`z.flattenError`／`z.treeifyError`／`z.prettifyError` 三者各自的使用場景；統一的 `error` 參數（取代 v3 的 `message`／`invalid_type_error`）；`z.input` 與 `z.output` 的差別
- **常見錯誤**：讀 `error.errors` 拿到 `undefined`，錯誤靜靜消失；還在用 deprecated 的 `.format()`／`.flatten()`；schema 有 transform 卻拿 `z.infer` 當輸入型別
- **練習**：
  1. 對一個失敗結果印一次 `z.prettifyError`，看它長什麼樣
  2. 寫一個 helper，把 `issues` 轉成 `{ [field]: string }`
  3. 一個帶 transform 的 schema，同時取 `z.input` 與 `z.output`，寫註解解釋差在哪
- **過關標準**：一支錯誤格式化 helper 加測試，餵三種錯誤（型別錯、巢狀欄位錯、多餘 key）都輸出正確結構

## L4 能設計與取捨

- **必懂**：`z.coerce.*`；`.transform()`／`.pipe()`／`.refine()`／`.superRefine()` 各自的分工；schema 復用（`.extend`／`.pick`／`.omit`／shape 展開）；`z.discriminatedUnion`
- **常見錯誤**：`z.coerce.boolean()` 會把字串 `"false"` 變成 `true`（非空字串都是 truthy）；把驗證邏輯塞進 `transform` 而不是 `refine`；該用 `discriminatedUnion` 卻用 `union`，錯誤訊息爆成一長串
- **練習**：
  1. 用 `z.coerce.number()` 寫 `PORT` 的 schema
  2. 寫一個 `"true"｜"false"` → boolean 的 transform，再 `.pipe()` 進 `z.boolean()`
  3. 用 `discriminatedUnion` 處理 API 的 success／error 兩種回傳形狀
- **過關標準**：做出一個 base schema 加兩個衍生 schema 並實際復用；且能解釋一個取捨——這個欄位為什麼用 `pipe` 不用 `coerce`（或反過來）

## L5 能獨立做專案

- **必懂**：env schema 在啟動時 fail fast，且 server-only 與 `NEXT_PUBLIC_` 變數要分開；API 回傳驗證放哪一層（fetch wrapper vs TanStack Query 的 `select`）；驗證失敗的降級策略（擋掉 vs 記 log 放行）；schema 放共用套件還是各專案
- **常見錯誤**：在 client component 不小心 import 到含 server 變數的 env schema，機密進 bundle；每次 render 都重跑 parse；API schema 寫太嚴，後端加一個欄位就整條線炸掉
- **練習**：
  1. `env.ts` 驗三個變數，缺一個就啟動失敗並印出清楚訊息
  2. 一層 fetch wrapper，回傳前跑 `safeParse`
  3. 接進一支真的 TanStack Query hook，型別完全由 schema 推導
- **過關標準**：在 Next.js 專案裡，env 於啟動時驗證且型別自動推導；至少一支 API 走 schema 驗證，回傳型別來自 `z.infer` 而非手寫 interface；並能對團隊講清楚驗證失敗時系統的行為與理由
