# 瀏覽器事件監聽與 passive：學習階梯

目標：2026-12-29 前自己寫出 `useEventListener` hook，並能解釋 React 的 `onTouchStart`／`onWheel` 裡為什麼呼叫 `preventDefault()` 沒效果
目前程度：L2（懂冒泡和捕獲、用過 `removeEventListener`；還沒碰過 options 物件的完整語意與 passive）

## 概念依賴圖

```mermaid
graph LR
  A[addEventListener 與函式參照] --> B[捕獲／目標／冒泡三階段]
  A --> C[options：capture／once／signal]
  C --> D[passive 與 preventDefault]
  D --> E[瀏覽器預設 passive 的目標與事件]
  B --> F[React 事件委派到 root]
  E --> G[React 的 onWheel／onTouchStart 為何擋不住]
  F --> G
  C --> H[useEventListener hook]
  G --> H
```

重點：hook 要同時用到 options 語意（C）和 React 的限制（G），所以這兩條路線都要先走完。

## L1 新手

- **必懂**：`addEventListener` 的三個參數；`event.target` 與 `currentTarget` 的差別；移除時要傳同一個函式參照
- **常見錯誤**：用匿名函式註冊，之後 `removeEventListener` 傳另一個匿名函式，結果根本沒移掉
- **練習**：
  1. 在 console 對 `document` 綁一個 click，再把它移掉（5 分鐘）
  2. 故意用匿名函式註冊，證明移不掉
- **過關標準**：寫出一段註冊後能正確移除的程式，並在 console 證明移除後點擊不再觸發

## L2 能跟著做（目前在這級）

- **必懂**：捕獲、目標、冒泡三個階段；`stopPropagation` 與 `preventDefault` 是兩件事；options 物件的 `capture`、`once`、`signal`
- **常見錯誤**：註冊時帶 `{ capture: true }`、移除時沒帶，結果移不掉（移除只比對 type、函式和 capture）；以為 `stopPropagation` 會取消瀏覽器預設行為
- **練習**：
  1. 巢狀三層 div，各綁捕獲與冒泡兩種 listener，印出觸發順序
  2. 用 `AbortController` 的 `signal` 一次移掉三個 listener
- **過關標準**：交出觸發順序的 console 輸出，並解釋 capture 不一致為什麼會讓 `removeEventListener` 失效

## L3 能獨立解決小問題

- **必懂**：`passive: true` 是對瀏覽器保證「我不會呼叫 `preventDefault()`」，捲動因此不用等 JS 跑完；passive listener 裡呼叫 `preventDefault()` 會被忽略並在 console 警告；Chrome 對 `window`、`document`、`body` 上的 `touchstart`／`touchmove`／`wheel` 預設就是 passive
- **常見錯誤**：以為 passive 只是效能提示、不影響行為；以為綁在任何元素上的 wheel 都預設 passive（預設只套在那三個目標）；需要擋捲動時沒想到先用 CSS `touch-action`、`overscroll-behavior`
- **練習**：
  1. 在 `document` 上綁 wheel，呼叫 `preventDefault()`，看 console 警告與頁面照樣捲動
  2. 同樣程式改帶 `{ passive: false }`，確認擋住
  3. 用 `touch-action: none` 改寫，比較哪個做法適合哪種情境
- **過關標準**：修好一個「Unable to preventDefault inside passive event listener」警告，並說明修法為什麼對

## L4 能設計與取捨

- **必懂**：React 17 起事件委派到 root 容器，不是 `document`；React 把 `touchstart`、`touchmove`、`wheel` 以 passive 方式綁在 root；合成事件（React 包過的事件物件）與 `e.nativeEvent`
- **常見錯誤**：在 `onWheel` 裡呼叫 `e.preventDefault()` 以為能擋縮放或捲動；以為 `e.stopPropagation()` 能擋住綁在 `window` 上的原生 listener
- **練習**：
  1. 寫一個元件用 `onWheel` 呼叫 `preventDefault()`，在瀏覽器確認擋不住
  2. 改成 `useRef` 加原生 `addEventListener(..., { passive: false })`，確認擋住
- **過關標準**：用三句話解釋 React 的 `onTouchStart`／`onWheel` 為什麼擋不住（第一個目標成果）；另外說明一個取捨：什麼時候選 CSS `touch-action`、什麼時候選 `{ passive: false }`

## L5 能獨立做專案

- **必懂**：handler 用 ref 存最新版本，避免每次 render 都重綁；options 是物件，每次 render 都是新的參照，要拆成原始值當依賴；target 可以是 `window`、`document`、元素或 ref；SSR 時沒有 `window`；cleanup 要帶同一個 capture
- **常見錯誤**：把 handler 放進 effect 依賴，導致每次 render 重綁；cleanup 只移 listener、忘了 capture；型別只寫 `Event`，用的時候沒有 `KeyboardEvent` 的欄位
- **練習**：
  1. 先寫只支援 `window` 的版本
  2. 加上元素 ref 與 options
  3. 補型別：依 target 推出事件型別
- **過關標準**：交出 `useEventListener` 加測試，測試要證明這四件事：會觸發、unmount 後不觸發、換 handler 不會重綁、`passive: false` 時 `preventDefault()` 有效（第二個目標成果）
