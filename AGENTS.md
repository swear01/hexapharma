# HexaPharma

Big Pharma 的工廠 + Potion Craft 的地圖。確定性 sim core（純 TS）＋薄渲染層。詳見 `docs/design.md`。

## Gate（宣告完成前必跑，唯一驗收標準）

`npm run check` → `tsc --noEmit && npm run lint && vitest run && npm run e2e`
（`e2e` = `playwright test`, headless, against a throwaway dev server on :53347）

## Playtest 伺服器（真人測試）

要給使用者真人測試 / demo 時，dev 或 preview server **必須**綁 **`0.0.0.0:53346`**（Vite：`--host 0.0.0.0 --port 53346 --strictPort`）。這是 Oracle Cloud 上**唯一**開白名單的 port——換任何其他 port 使用者從外部連不上。`--strictPort`：port 被佔用就直接報錯，**禁止**靜默 fallback 到別的 port。

## Hard Rules（HexaPharma 專屬，AI 推不出來的才放這）

- **code-as-truth**：不用引擎視覺編輯器、不用 scene 檔。所有內容是資料，runtime 生成 + 程式碼畫出。
- **sim core 是純的**：`src/sim/**` **禁** import Pixi / React / DOM，必須能在 node headless 跑。
- **sim/mapgen 確定性**：禁 `Math.random()`（走 `rng`）、禁 `Date.now()`/`performance.now()`（時間 = tick 計數）。不得依賴 `Set`/`Map` 迭代順序做有副作用邏輯。離散量用整數；比例（scale）用有理數（分子/分母），**不用 float**。
- **mapgen 純由 seed 決定**：同 seed → 逐欄位相等的地圖 + 難度 + 藥價。
- **熱迴圈禁 `new`**：每 tick 的熱迴圈用 object pool / TypedArray，不在迴圈內 `new` 物件或產生新陣列。冷路徑（Lab/UI）照常。
- **求解器只 dev/test 用**：**絕不**接進遊戲內自動解。人類手動解謎是樂趣核心。
- **早期存檔政策**：正式 release candidate 前不維護跨 build 存檔相容、legacy generator 或 migration chain；save correctness 只保證同 content build。見 `docs/development-policy.md`。
- **模組擁有權**：同時只有一個 agent 改某模組 public interface；其他人對凍結介面寫，別動別人的 public interface。見 `docs/module-ownership.md`。
- **bug 回報**：一律附 `seed + tick 區間 + input trace`（+ 違反的不變式 / 壞掉的 tick）。

## Project Docs

- Design（canonical）：`docs/design.md`
- Overview：`docs/overview.md` ｜ Structure：`docs/structure.md` ｜ Notes：`docs/notes.md`
- Plan：`docs/plan.md` ｜ Roadmap：`docs/roadmap.md`
- Invariants：`docs/invariants.md` ｜ Module ownership：`docs/module-ownership.md` ｜ Decisions：`docs/decisions.md`
- Early development policy：`docs/development-policy.md`
