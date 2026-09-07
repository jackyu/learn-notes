# 英文自然發音（phonics）：學習階梯

目標：2027-03-07 前做到「拿到一份沒看過的技術文件，能把 20 個生字念到母語者聽得懂」
目前程度：L1（看到生字完全靠記憶，還沒有任何拼讀規則可用）

## 概念依賴圖

```mermaid
graph LR
  A[26 個字母的基本音] --> B[短母音 CVC 拼讀]
  B --> C[子音組合 blends／digraphs]
  B --> D[Magic e 與長母音]
  D --> E[母音組合 vowel teams]
  C --> F[r 控制母音 ar／er／ir／or／ur]
  E --> F
  F --> G[音節切分 與 schwa]
  G --> H[重音規則 與 字尾規律]
  H --> I[技術詞彙實戰]
```

看的重點：CVC 拼讀是所有後續規則的地基；音節切分（G）是從「單音節小字」跨到「技術文件長字」的關鍵一步。

## L1 新手

- **必懂**：每個字母的「音」不是「名」（b 是 /b/ 不是 bee）；5 個短母音 a e i o u；CVC 拼讀（cat, big, hot）；子音不變的一群（b d f h j k l m n p r t v w z）
- **常見錯誤**：把字母名當音念（把 `map` 念成 em-ay-pee）；短母音 a／e 混（bad／bed）；中文母語者習慣在子音後加母音（`big` 念成 bi-gu）
- **練習**：
  1. 5 分鐘：把 `cat bat sat mat hat` 一個字一個字拆音、再合起來念
  2. 30 分鐘：短母音各 10 個 CVC 字，錄音自己念，對照字典發音
  3. 把 `bit bat bet bot but` 五個字連念，確認五個短母音分得開
- **過關標準**：給 20 個沒看過的 CVC 假字（如 `lom`, `zep`, `fud`），錄音念出來，與字典拼讀規則一致 18 個以上

## L2 能跟著做

- **必懂**：子音 blends（bl, st, tr, spr）與 digraphs（sh, ch, th, ph, wh, ck）；Magic e（cap→cape）；c／g 的軟硬音（cat／city, go／gem）；字尾 -s -ed -ing 的三種讀法
- **常見錯誤**：th 念成 s 或 d；blend 中間插母音（`street` 念成 su-treet）；-ed 一律念 /ɪd/（`fixed` 念成 fix-ed）
- **練習**：
  1. 5 分鐘：`ship chip thip whip` 對比念
  2. 30 分鐘：找 20 個帶 Magic e 的字，先念不加 e 的版本再加 e
  3. 拿一段 README，把所有 -ed 結尾的字圈出來，分成 /t/ /d/ /ɪd/ 三堆念
- **過關標準**：念出 `stack, cache, patched, throttle, whitelist, scope, changelog` 等 20 個含 blend／digraph／magic e 的單音節技術字，母語者或字典比對錯 3 個以內

## L3 能獨立解決小問題

- **必懂**：母音組合（ai/ay, ee/ea, oa/ow, oo, ou/ow, oi/oy）；r 控制母音（ar, or, er/ir/ur 三個同音）；音節切分規則（VC/CV、V/CV、-le 字尾）；schwa（非重音節的母音弱化成 /ə/）
- **常見錯誤**：`ea` 一律念長音（`head`、`bread` 是短音）；`ow` 只認一種音（`row` vs `now`）；每個母音都用力念、沒有 schwa（`button` 念成 bu-ton）
- **練習**：
  1. 5 分鐘：`road load boat` vs `loud cloud` 對比
  2. 30 分鐘：拿 30 個雙音節字（`error, router, layout, button, table`），先畫音節切線再念
  3. 找 10 個含 er／ir／ur 的技術字（`server, first, return`），確認三者念法相同
- **過關標準**：給 20 個沒看過的雙音節字，能標出音節切分點與 schwa 位置，念出來被字典比對錯 4 個以內

## L4 能設計與取捨

- **必懂**：重音規律（雙音節名詞前重、動詞後重；-tion -sion -ic 前一音節重音；-ate -ize 倒數第三）；常見字尾與字首的固定讀法（-ous, -ture, -able, -ology, pre-, de-, re-）；希臘／拉丁字根的固定發音（ch=/k/ 如 `architecture`、`schema`）；例外字策略（sight words，如 `queue`, `cache`, `niche` 直接記）
- **常見錯誤**：長字每個音節都重音；`-ture` 念成 tu-re（`architecture`）；`ch` 一律念 /tʃ/（`schema`, `archive`）
- **練習**：
  1. 5 分鐘：`record（名）/ record（動）` `object / object` 前後重音對比
  2. 30 分鐘：從一份 API 文件挑 20 個三音節以上的字，標重音再念
  3. 整理自己 20 個「規則救不了、只能記」的技術例外字清單
- **過關標準**：念出 20 個三音節以上技術字（`asynchronous, hierarchy, deprecated, idempotent, authentication`），錄音對照字典重音位置，錯 4 個以內；並能解釋一個取捨：「這個字為什麼我選擇用規則推、而不是死記」（或反之）

## L5 能獨立做專案

- **必懂**：整合 L1–L4，遇到生字有固定流程：切音節 → 標重音 → 套母音規則 → 查例外；能自己判斷「這字八成是外來語，規則不適用」
- **常見錯誤**：一個字卡住就放棄整段；過度依賴字典而不先試推；把英式／美式差異當成自己念錯
- **練習**：
  1. 5 分鐘：隨機開一份沒看過的 changelog，念前三行
  2. 30 分鐘：讀一頁沒看過的官方文件（如 TanStack 或 Next.js 的某頁），錄音
  3. 錄音給母語者或用語音辨識（如 Google 語音輸入）驗證，記錄辨識錯的字並歸因到哪個規則
- **過關標準**：拿到一份沒看過的技術文件，選出 20 個生字念出來，母語者（或語音辨識）能正確辨識 17 個以上
