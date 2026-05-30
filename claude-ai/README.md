# 在 claude.ai 使用這些 Prompts

claude.ai 不支援 Claude Code 的 skill 安裝機制，但可以透過 **Projects + Custom Instructions** 達到類似效果。

---

## 怎麼設定

1. 打開 [claude.ai](https://claude.ai)
2. 左側選 **Projects** → **New Project**
3. 進入 Project 後，點右上角 **Project Instructions**（或 Edit instructions）
4. 把下方任一 prompt 檔案的內容**完整複製貼上**
5. 儲存後，在這個 Project 內的對話就會套用該 prompt

---

## 可用 Prompts

| 檔案 | 對應功能 |
|---|---|
| `pm-coach-system-prompt.md` | PM 規劃框架（product-playbook 精簡版） |
| `product-execution-system-prompt.md` | PM 執行助理（product-execution-assistant） |
| `ui-ux-system-prompt.md` | UI/UX 設計建議（ui-ux-pro-max 精簡版） |

---

## 注意事項

- claude.ai 沒有 `/command` 語法，改用**觸發詞**啟動對應行為
- 每個 Project 建議只放一個 prompt，避免指令衝突
- Claude Code CLI 版本功能更完整（有多語言、agents、完整框架步驟）
