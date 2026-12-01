# 繁體中文（台灣）寫作規範（`tw-zh-writing`）

這個儲存庫提供一套繁體中文（台灣）寫作與在地化規範，採用開放的 **Agent Skills（`SKILL.md`）** 格式包裝，確保 AI 代理人撰寫、翻譯或審查任何中文內容時，一律符合台灣慣用語、全形標點與中英混排原則，涵蓋技術文件、README、程式碼註解、commit message、UI 字串、設定檔註解、電子郵件與簡報。

## 包含項目

- **常駐規則（`rules/AGENTS.md`）**：簡明扼要的常駐規範，確保無論使用者是否特別提醒，凡是輸出包含中文皆遵守繁體中文、台灣詞彙、全形標點與中英混排原則。
- **寫作與審查技能（`skills/tw-zh-writing/SKILL.md`）**：包含三個核心原則、最高頻台灣／大陸用語對照表、中英混排規則、既有專案一致性原則、審查既有內容的四項檢查流程，以及技術寫作語氣指引。
- **完整術語對照表（`skills/tw-zh-writing/references/glossary.md`）**：依 12 個領域分類（基礎運算、程式設計、資料結構與演算法、資料庫、網路與資安、雲端與 DevOps、作業系統與硬體、UI／UX、AI 與大型語言模型、電腦視覺與 SLAM、辦公與商業用語、大陸科技業行銷腔替代說法），方便查詢與校對。

---

## 安裝與使用方式

先將本儲存庫下載到本機，或直接下載 ZIP 壓縮檔：

```bash
git clone https://github.com/PHChenGit/zh-tw-cs-writing.git
```

### 1. Antigravity（原生 Plugin）

將儲存庫直接複製到全域 plugin 目錄即可自動載入：

```bash
git clone https://github.com/PHChenGit/zh-tw-cs-writing.git ~/.gemini/config/plugins/tw-zh-writing
```

安裝完成後會自動啟用 `rules/AGENTS.md` 常駐規則與 `tw-zh-writing` skill，無需重啟。

---

### 2. Claude（Claude Code／Claude.ai／Claude Desktop）

#### A. Claude Code（命令列）

將 `skills/tw-zh-writing` 資料夾複製（或建立符號連結）到 Claude 的全域或專案 skills 目錄：

```bash
# 全域安裝（所有專案共用）
mkdir -p ~/.claude/skills
cp -r zh-tw-cs-writing/skills/tw-zh-writing ~/.claude/skills/tw-zh-writing

# 或單一專案安裝（在專案根目錄執行）
mkdir -p .claude/skills
cp -r zh-tw-cs-writing/skills/tw-zh-writing .claude/skills/tw-zh-writing
```

- 安裝後，Claude Code 會在處理中文內容時自動觸發，也可直接輸入 `/tw-zh-writing` 手動呼叫。
- **若希望每次對話強制套用（即使未主動觸發 skill）**：將 `rules/AGENTS.md` 的內容附加到 `~/.claude/CLAUDE.md`（全域）或專案根目錄的 `CLAUDE.md`：

```bash
cat zh-tw-cs-writing/rules/AGENTS.md >> ~/.claude/CLAUDE.md
```

#### B. Claude.ai（網頁版）與 Claude Desktop

- **方式一：上傳自訂 Skill（支援 Skills 功能的帳號）**
  1. 將 `skills/tw-zh-writing` 整個資料夾（內含 `SKILL.md` 與 `references/glossary.md`）壓縮為 `tw-zh-writing.zip`：
     ```bash
     cd zh-tw-cs-writing/skills && zip -r tw-zh-writing.zip tw-zh-writing
     ```
  2. 前往 Claude 的 **Settings（設定）→ Customize（自訂）→ Skills（技能）→ Upload a Skill（上傳技能）**，上傳該壓縮檔即可。
- **方式二：使用 Claude Projects（所有支援專案功能的版本適用）**
  1. 建立一個新的 Project。
  2. 將 `skills/tw-zh-writing/SKILL.md`（移除開頭 `---` frontmatter 區塊）的內容貼上至 **Project Instructions**。
  3. 將 `skills/tw-zh-writing/references/glossary.md` 上傳至 **Project Knowledge**，讓 Claude 隨時查閱完整術語對照表。

---

### 3. ChatGPT 與 OpenAI Codex

#### A. ChatGPT Projects（網頁版／桌面版，最推薦）

1. 在 ChatGPT 左側選單建立或開啟一個 **Project（專案）**。
2. 開啟專案的 **Instructions（指示）**，貼上 `skills/tw-zh-writing/SKILL.md` 的內容（或較精簡的 `rules/AGENTS.md`）。
3. 將 `skills/tw-zh-writing/references/glossary.md` 上傳至 **Project Files（專案檔案）**。
4. 之後在該專案內開啟的對話都會套用繁體中文與台灣用語規範，並能自動檢索對照表。

#### B. ChatGPT Custom Instructions（全帳號預設生效）

若希望所有一般對話都預設遵守基本規範：

1. 前往 **Settings（設定）→ Personalization（個人化）→ Custom Instructions（自訂指示）**。
2. 將 `rules/AGENTS.md` 的內容貼上至指示欄位並儲存。

> Custom Instructions 有字數上限，建議貼入精簡版的 `rules/AGENTS.md`；需要完整術語對照表時，建議改用 **Projects** 或 **Custom GPT**。

#### C. Custom GPT（建立專屬繁體中文校對助理）

1. 前往 **Explore GPTs → Create（建立）→ Configure（設定）**。
2. 將 `skills/tw-zh-writing/SKILL.md` 的內容貼上至 **Instructions**。
3. 在 **Knowledge（知識）** 區塊上傳 `skills/tw-zh-writing/references/glossary.md`。
4. 儲存後即可當作專門的繁體中文寫作與簡轉繁校對助理使用。

#### D. OpenAI Codex（命令列／Agent Skills）

Codex 原生支援 `SKILL.md` 標準，將 skill 資料夾複製到 `.agents/skills/` 即可：

```bash
# 全域安裝
mkdir -p ~/.agents/skills
cp -r zh-tw-cs-writing/skills/tw-zh-writing ~/.agents/skills/tw-zh-writing

# 或單一專案安裝（在專案根目錄執行）
mkdir -p .agents/skills
cp -r zh-tw-cs-writing/skills/tw-zh-writing .agents/skills/tw-zh-writing
```

安裝後可依情境自動載入，或在 Codex 中透過 `/skills` 或 `$tw-zh-writing` 呼叫；若需常駐規則，亦可將 `rules/AGENTS.md` 併入 `~/.codex/AGENTS.md` 或專案根目錄的 `AGENTS.md`。

---

## 常見使用範例

啟用或設定完成後，可直接向 AI 提出以下需求：

- 撰寫符合台灣慣用語的技術文件、README 或程式碼註解
- 將簡體中文技術文章轉換為符合台灣慣用語的繁體中文
- 審查既有中文文件是否殘留簡體字、大陸用語、半形標點或術語不一致的問題
- 查詢特定技術詞彙（例如軟體工程、AI、電腦視覺與 SLAM）在台灣的慣用說法

## 授權條款

本專案採用 [MIT License](./LICENSE) 授權。
