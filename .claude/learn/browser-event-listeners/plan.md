# 瀏覽器事件監聽與 passive：20% 計畫（10 課）

目標：2026-12-29 前自己寫出 `useEventListener` hook，並能解釋 React 的 `onTouchStart`／`onWheel` 裡為什麼呼叫 `preventDefault()` 沒效果
為什麼是這 10 個：你已經懂冒泡和捕獲，所以 L1 整段跳過，L2 只補 options 物件那塊。重心放在 passive（第 3～5 課）和 React 的事件系統（第 6～8 課），兩個目標都建在這兩段上；最後兩課把前面的東西組成 hook。

| 課 | slug | 等級 | 小主題 | 這課要會 | 課後那一題／那個任務 |
|---|---|---|---|---|---|
| 1 | listener-identity | L2 | 移除 listener 時比對什麼 | `removeEventListener` 只比對 type、函式參照、capture 三樣 | 寫一段註冊帶 capture、移除沒帶的程式，證明移不掉再修好 |
| 2 | options-once-signal | L2 | options 的 `once` 與 `signal` | 用 `AbortController` 一次移掉多個 listener | 用一個 `signal` 移掉綁在三個目標上的 listener，console 證明都不再觸發 |
| 3 | passive-contract | L3 | passive 是什麼承諾 | passive listener 裡呼叫 `preventDefault()` 會被忽略，捲動不用等 JS | 解釋非 passive 的 wheel listener 為什麼會讓捲動卡頓 |
| 4 | default-passive-targets | L3 | 瀏覽器預設 passive 的範圍 | 預設 passive 只套在 `window`／`document`／`body` 的 touchstart、touchmove、wheel | 預測四種「目標 × 事件」組合裡 `preventDefault()` 有沒有效，再實測驗證 |
| 5 | css-touch-action | L3 | 用 CSS 取代擋捲動的 JS | 什麼時候用 `touch-action`、`overscroll-behavior` 就夠，不用寫 listener | 修好一個「Unable to preventDefault inside passive event listener」警告，說明修法 |
| 6 | react-event-delegation | L4 | React 的事件委派 | React 17 起 listener 綁在 root 容器，合成事件從 root 分派 | 預測原生 listener 和 React `onClick` 誰先觸發，實測驗證 |
| 7 | react-passive-handlers | L4 | React 的 onWheel／onTouchStart 為何擋不住 | React 在 root 上把 touchstart、touchmove、wheel 綁成 passive | 用三句話解釋 `onWheel` 裡的 `preventDefault()` 為什麼沒效果（目標一） |
| 8 | native-listener-in-react | L4 | 在 React 裡綁原生 listener | `useRef` 加 `useEffect` 綁 `{ passive: false }`，cleanup 帶同樣的 capture | 寫一個擋住滾輪捲動的元件，並說明選 `touch-action` 還是 `passive: false` 的取捨 |
| 9 | latest-handler-ref | L5 | handler 換了不重綁 | handler 存進 ref，options 拆成原始值當依賴 | 寫測試證明 handler 換了 `addEventListener` 只被呼叫一次 |
| 10 | use-event-listener | L5 | 組成完整的 hook | target 支援 window／document／元素／ref，事件型別跟著 target 推導，SSR 時不炸 | 交出 `useEventListener` 加測試，四項過關標準全綠（目標二） |

## 不在這 10 課裡的（之後再說）

- `stopImmediatePropagation`、自訂事件（`CustomEvent`）：兩個目標都用不到
- Pointer Events 與 touch 事件的對照：要做手勢元件才需要，hook 和 React 那題都不靠它
- `requestAnimationFrame` 節流捲動 handler：屬於效能調校，不在這兩個目標的路徑上
- Shadow DOM 的事件重新指向（retargeting）：專案沒用到 Web Components
- React 18 的事件優先級與批次更新：跟 `preventDefault()` 有沒有效無關
