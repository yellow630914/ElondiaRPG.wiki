> 這一頁由 repo 的 [`worldgen/README.md`](https://github.com/yellow630914/ElondiaRPG/blob/v0.4.14-hotfix/worldgen/README.md) 自動產生（v0.4.14-hotfix）。要修改請改 repo 裡的檔案；直接在 wiki 上編輯，下次同步時會被覆蓋。

> 這個資料夾教 Agent（或玩家）用填空與指南生成一整個世界的人事物：怪物、物品、技能、狀態、特質、地標、特殊地圖、地下城、商店、固定 NPC、特殊任務、事件，以及配套的世界書與提示詞。
> 遊戲系統的規則在 [`docs/`](%E6%96%87%E4%BB%B6%E5%9C%B0%E5%9C%96)；這裡的指南只講「怎麼寫出內容」，規則需要時指過去。計畫見 [世界生成計畫](%E4%B8%96%E7%95%8C%E7%94%9F%E6%88%90%E8%A8%88%E7%95%AB)。

## 0. 守則（一定要遵守）

1. **只產出檔案**：所有產出放在 `worldgen/worlds/<世界的英文代號>/`。**不要改 `data/`、`src/`、`docs/`**，也不要改別的世界的資料夾。
2. **一律做成新的世界**：產出的是「世界包」（見 [guides/content-file.md](%E4%B8%96%E7%95%8C%E5%8C%85%E8%88%87%E5%85%A7%E5%AE%B9%E6%AA%94%E7%9A%84%E6%A0%BC%E5%BC%8F)），玩家在遊戲裡用「🌍 世界 → 📥 匯入成新的世界」載入。內建的原版世界與玩家其他的世界不會被動到；玩壞了刪掉那個世界就好。
3. **每改一次就檢查一次**：`WORLD=worldgen/worlds/<代號>/world.json npx vitest run src/__tests__/worldCheck.spec.ts`，看同一個資料夾的 `check-report.md`。**錯誤要修到 0**；「整理時改了」的提醒也要處理（那代表寫錯了，匯入時被默默改掉）。流程見 [balance/README.md](%E5%B9%B3%E8%A1%A1%E6%80%A7%E8%87%AA%E6%AA%A2%E6%B5%81%E7%A8%8B)。
4. **新內容一律 `"custom": true`**，id 照各指南的規則（`mod_<種類>_<英文小寫>`、地標 `lm_`、特殊地圖 `sm_`、商店 `shop_`、地下城 `loc_`）。改內建的項目時用原本的 id、不加 `custom`；能新增就不要改內建的。
5. **地圖是固定的**：聚落、路線、地區、城鎮區塊、職業與種族目前不能新增或修改（[世界生成計畫](%E4%B8%96%E7%95%8C%E7%94%9F%E6%88%90%E8%A8%88%E7%95%AB) 決定 1）。所有內容都要放在現有的地點上；地點 id 查 `data/world/geography.json`。例外是**自建的地下城**：可以新增，路線只能接內建的聚落（[guides/content-file](%E4%B8%96%E7%95%8C%E5%8C%85%E8%88%87%E5%85%A7%E5%AE%B9%E6%AA%94%E7%9A%84%E6%A0%BC%E5%BC%8F) 3.1 節）。
6. **世界書是設定的來源**：動筆前先讀 `data/worldbook/elondia.worldbook.json` 相關的條目（地區、種族、勢力、神祇），內容不能和它矛盾；新增的設定最後要寫回世界書（[design/worldbook-and-prompts.md](%E4%B8%96%E7%95%8C%E6%9B%B8%E8%88%87%E6%8F%90%E7%A4%BA%E8%A9%9E)）。

## 1. 閱讀順序

| 要做的事 | 先讀 |
|---|---|
| 從頭生成一個世界 | [世界生成指南](%E4%B8%96%E7%95%8C%E7%94%9F%E6%88%90%E6%8C%87%E5%8D%97)（依序生成的步驟）＋ [templates/world-template.md](%E4%B8%96%E7%95%8C%E7%94%9F%E6%88%90%E6%A8%A1%E6%9D%BF)（玩家填的設定）；範例：內建世界的固定 NPC（`data/world/npcs.json`）與故事線規劃（[design/elondia-storylines](%E5%85%A7%E5%BB%BA%E4%B8%96%E7%95%8C%E7%9A%84%E6%95%85%E4%BA%8B%E7%B7%9A%E8%A6%8F%E5%8A%83)） |
| 新增或修改某一種內容 | `guides/` 對應的那一份（格式、欄位、範圍、範例） |
| 檢查平衡 | [balance/README.md](%E5%B9%B3%E8%A1%A1%E6%80%A7%E8%87%AA%E6%AA%A2%E6%B5%81%E7%A8%8B)，再看對應的那一份 |
| 設計固定 NPC | [design/npc-design.md](%E8%A8%AD%E8%A8%88%E5%9B%BA%E5%AE%9A-NPC) |
| 設計特殊任務 | [design/story-design.md](%E8%A8%AD%E8%A8%88%E7%89%B9%E6%AE%8A%E4%BB%BB%E5%8B%99) |
| 世界書與提示詞 | [design/worldbook-and-prompts.md](%E4%B8%96%E7%95%8C%E6%9B%B8%E8%88%87%E6%8F%90%E7%A4%BA%E8%A9%9E) |

## 2. 指南

**新增編輯指南**（`guides/`）：

| 內容 | 指南 |
|---|---|
| 檔案格式、id、引用的先後、匯入 | [世界包與內容檔的格式](%E4%B8%96%E7%95%8C%E5%8C%85%E8%88%87%E5%85%A7%E5%AE%B9%E6%AA%94%E7%9A%84%E6%A0%BC%E5%BC%8F) |
| 怪物 | [怪物（製作指南）](%E6%80%AA%E7%89%A9%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 物品、底材、材料 | [物品、底材與材料（製作指南）](%E7%89%A9%E5%93%81%E3%80%81%E5%BA%95%E6%9D%90%E8%88%87%E6%9D%90%E6%96%99%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 技能（玩家與怪物） | [技能（製作指南）](%E6%8A%80%E8%83%BD%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 狀態、特質、刺青與印記 | [狀態、特質、刺青與奴隸印記（製作指南）](%E7%8B%80%E6%85%8B%E3%80%81%E7%89%B9%E8%B3%AA%E3%80%81%E5%88%BA%E9%9D%92%E8%88%87%E5%A5%B4%E9%9A%B8%E5%8D%B0%E8%A8%98%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 固定 NPC | [固定 NPC（製作指南）](%E5%9B%BA%E5%AE%9A-NPC%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 特殊任務 | [特殊任務（製作指南）](%E7%89%B9%E6%AE%8A%E4%BB%BB%E5%8B%99%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 地標 | [地標（製作指南）](%E5%9C%B0%E6%A8%99%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 特殊地圖 | [特殊地圖（製作指南）](%E7%89%B9%E6%AE%8A%E5%9C%B0%E5%9C%96%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 自建的地下城 | [地下城（製作指南）](%E5%9C%B0%E4%B8%8B%E5%9F%8E%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 商店 | [商店（製作指南）](%E5%95%86%E5%BA%97%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |
| 旅途與城鎮事件 | [旅途與城鎮事件（製作指南）](%E6%97%85%E9%80%94%E8%88%87%E5%9F%8E%E9%8E%AE%E4%BA%8B%E4%BB%B6%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) |

**平衡性測試**（`balance/`）：[README（自檢流程）](%E5%B9%B3%E8%A1%A1%E6%80%A7%E8%87%AA%E6%AA%A2%E6%B5%81%E7%A8%8B)、[怪物](%E6%80%AA%E7%89%A9%E7%9A%84%E5%B9%B3%E8%A1%A1)、[物品](%E7%89%A9%E5%93%81%E7%9A%84%E5%B9%B3%E8%A1%A1)、[技能](%E6%8A%80%E8%83%BD%E7%9A%84%E5%B9%B3%E8%A1%A1)、[狀態、特質、刺青](%E7%8B%80%E6%85%8B%E3%80%81%E7%89%B9%E8%B3%AA%E3%80%81%E5%88%BA%E9%9D%92%E7%9A%84%E5%B9%B3%E8%A1%A1)、[經濟與報酬](%E7%B6%93%E6%BF%9F%E8%88%87%E5%A0%B1%E9%85%AC)、[特殊任務](%E7%89%B9%E6%AE%8A%E4%BB%BB%E5%8B%99%E7%9A%84%E5%B9%B3%E8%A1%A1)。

**內建內容的產生腳本**：`scripts/elondia/`（任務、獨特裝備、地下城事件、寄生物、打工線……），哪些可以重跑見那裡的 README。

**任務線走向**：內建艾隆迪亞的所有特殊任務、地下城事件與寄生物的發作整理成一頁 [design/ElondiaQuestFlows.html](https://github.com/yellow630914/ElondiaRPG/blob/v0.4.14-hotfix/worldgen/design/ElondiaQuestFlows.html)（分支、條件、檢定、效果、親密場景）；內建內容改過之後在 repo 根目錄跑 `python3 worldgen/tools/flowdoc/flowdoc.py` 重新產生。

**遊戲攻略**：給玩家查的[特殊任務、事件、物品、NPC 與地標](%E6%94%BB%E7%95%A5%E7%B8%BD%E8%A6%BD)，同步到 wiki 的「遊戲攻略」；改了 `data/` 之後跑 `python3 worldgen/tools/guide/guide.py` 重新產生（沒重跑時測試會失敗）。

## 3. 完成前的檢查清單

- [ ] 所有產出都在 `worldgen/worlds/<代號>/`，沒有改到 `data/`、`src/`、`docs/`
- [ ] `world.json` 是世界包格式，`name` 是玩家看得懂的世界名稱
- [ ] 世界檢查沒有錯誤；「整理時改了」的提醒都處理掉了
- [ ] 每隻新怪物都有出現地點（或特殊任務用到），每位固定 NPC 都找得到（活躍地點、固定格子、地標或店）
- [ ] 每條特殊任務都有開頭的方式、會完成，旗標前後接得起來；對過 [特殊任務（製作指南）](%E7%89%B9%E6%AE%8A%E4%BB%BB%E5%8B%99%EF%BC%88%E8%A3%BD%E4%BD%9C%E6%8C%87%E5%8D%97%EF%BC%89) 6.4 節「執行時的坑」（緊急、`settlement` 擋人、旅途與臨時地圖、`foes` 會死、小隊）
- [ ] 新的人物、地點、勢力、傳聞都寫進了世界書（提示詞），沒有和原本的設定矛盾
- [ ] 資料夾裡有規劃（`plan.md`）、規劃清單（`npcs.md`、`stories.md`……）與 `check-report.md`，方便玩家看懂這個世界多了什麼
- [ ] 大量的內容由 `scripts/` 的腳本產生，重跑腳本與 `build-world.mjs` 能得到同一份 `world.json`
