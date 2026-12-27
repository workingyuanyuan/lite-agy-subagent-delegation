# AGY Subagent Delegation

讓 Antigravity（AGY）主代理透過全域 `GEMINI.md` 的一句提示讀取個人全域 skill，主動把任務委派給內建 `invoke_subagent` 子代理（Gemini Neon、Gemini Helium）。只在能省下主代理 context 或提升品質、且驗證成本低於自己做時委派。

主 skill `delegate` 只用 AGY 原生的 `invoke_subagent`，不依賴其他 harness，名冊裡只有 subagents。其餘由使用者在 session 中輸入附加 skill 的指令開放，主代理不會自行載入。附加 skill 依 harness 和角色各一個：

| | Subagents：接委派的工作 | Advisor：給第二意見 |
| --- | --- | --- |
| Antigravity（`invoke_subagent`） | 主 skill `delegate`，一律可用 | `/advisor-agy`（Gemini Carbon Medium、AGY 內建的 Claude Opus 5.5 Low） |
| Codex CLI（GPT） | `/delegate-codex` | `/advisor-codex` |
| Claude Code CLI | `/delegate-claude` | `/advisor-claude` |

Advisor 平常在新設計搭建前給第二意見，分歧由使用者決定。使用者說自己不在電腦前或要去睡了，主代理才進入離席模式：不再停下來問使用者，有問題改問 advisor，代替使用者決定，把任務做完。

`gemini-4-helium` 是目前的版本：**主代理只支援 Gemini 4 Neon**（推理強度由使用者選擇）；資料夾名稱反映引入 Gemini Helium 子代理的改版世代，並非給 Helium 主代理使用。舊版原樣保留當紀錄：`gemini-4-neon`（Neon 主代理、`swarm` worker 與內建雙 advisor）與 `gemini-4-argon`（Argon 主代理、Hydrogen worker 與單一 Opus 5.5 advisor）。Claude Code 版見 [lite-claude-subagent-delegation](https://github.com/workingyuanyuan/lite-claude-subagent-delegation)，Codex 版見 [lite-codex-subagent-delegation](https://github.com/workingyuanyuan/lite-codex-subagent-delegation)。

## 檔案

```text
gemini-4-helium/                目前的版本（Gemini 4 Neon 主代理，含 Helium 子代理與角色拆分）
  GEMINI.md
  MODEL-SELECTION.md
  skills/
    delegate/                   主 skill（AGY 原生 subagents）
      SKILL.md
    advisor-agy/                附加 skill：AGY 內建 advisor（Carbon、Opus 5.5）
      SKILL.md
    delegate-codex/             附加 skill：Codex CLI 的 subagents
      SKILL.md
    advisor-codex/              附加 skill：Codex CLI 的 advisor
      SKILL.md
    delegate-claude/            附加 skill：Claude Code CLI 的 subagents
      SKILL.md
    advisor-claude/             附加 skill：Claude Code CLI 的 advisor
      SKILL.md
gemini-4-neon/                  前一版（Gemini 4 Neon 主代理，純 AGY）
gemini-4-argon/                 更早的版本（Gemini 4 Argon 主代理，純 AGY）
```

- [GEMINI.md](gemini-4-helium/GEMINI.md)：加入個人全域規則的英文入口句。
- [delegate/SKILL.md](gemini-4-helium/skills/delegate/SKILL.md)：英文委派策略、advisor 與離席模式的規則、brief 與驗收規則、`invoke_subagent` 的呼叫方式。
- [advisor-agy/SKILL.md](gemini-4-helium/skills/advisor-agy/SKILL.md)：AGY 內建的兩個 advisor 的名冊列與呼叫方式：`Gemini Carbon (Medium)` 用唯讀的 `research` 子代理，`claude-opus-5-5-low` 用 `agy` CLI，走與 Gemini 分開的額度。
- [delegate-codex/SKILL.md](gemini-4-helium/skills/delegate-codex/SKILL.md)、[delegate-claude/SKILL.md](gemini-4-helium/skills/delegate-claude/SKILL.md)：跨 harness subagents 的名冊列與 CLI 呼叫方式，其餘規則沿用 `delegate`。
- [advisor-codex/SKILL.md](gemini-4-helium/skills/advisor-codex/SKILL.md)、[advisor-claude/SKILL.md](gemini-4-helium/skills/advisor-claude/SKILL.md)：跨 harness advisor 的名冊列與呼叫方式，規則在 `delegate` 的 `Advisors` 與 `Away mode` 兩節。
- [MODEL-SELECTION.md](gemini-4-helium/MODEL-SELECTION.md)：選模型、工具選擇（`invoke_subagent` vs `swarm`）的依據與實測紀錄。只在升級 skill 時讀，不安裝。

## 前置需求

- 主 skill 與 `advisor-agy` 只需要 Antigravity（已驗證 `agy` 1.6.4；於 `invoke_subagent` 顯式指定 Gemini 模型需使用個人 Google 帳號的 Gemini 主模型，Workspace / Enterprise 帳號行為未實測）。
- `delegate-codex`、`advisor-codex` 需要已登入的 [Codex CLI](https://github.com/openai/codex)（本機版本 0.180.0）；`delegate-claude`、`advisor-claude` 需要已登入的 [Claude Code](https://claude.com/claude-code)（本機版本 2.1.358）。
- AGY 的 `run_command` 在 Linux / WSL 啟動非 login bash，請確認 `codex`、`claude` 位於非 login `PATH`（或 `~/.local/bin/claude`）。兩個 CLI 都需要網路與寫入家目錄；若 session 開啟終端機沙盒，需核准該指令跳出沙盒執行。
- 支援 WSL / Linux（bash）與 Windows（PowerShell 5.1 / 7）；Windows 端的 CLI 管線與編碼處理尚未實測驗證。
- `advisor-claude` 的「只回答、不改檔」為交辦要求，`claude -p` 實際權限取決於 Claude Code 設定，git 專案會在執行前後核對 `git status --porcelain` 與 `git diff`。

## 手動安裝

在每個要使用的環境（Windows、WSL / Linux）各自安裝一次。若先前已安裝 `gemini-4-neon` 或 `gemini-4-argon`，請直接覆蓋 `delegate` 資料夾並更新 `GEMINI.md` 入口句。

### 1. 複製 skill 資料夾

將 `gemini-4-helium/skills/delegate` 整個資料夾複製到 AGY 的全域技能目錄；要用哪個附加 skill，就一併複製它的資料夾（`advisor-agy`、`delegate-codex`、`advisor-codex`、`delegate-claude`、`advisor-claude`）：

| 系統 | 全域技能目錄 |
| --- | --- |
| Windows | `%USERPROFILE%\.gemini\config\skills` |
| WSL / Linux | `~/.gemini/config/skills` |

完成後應為 `~/.gemini/config/skills/delegate/SKILL.md`。在本機維護 repo 時，也可以改用 symlink 指向 repo 內的 `SKILL.md`。

> **與 Codex 版共機注意事項**：AGY 也會自動掃描跨工具全域目錄 `~/.agents/skills/`，且不會讀取 Codex 的 `agents/openai.yaml`。若同一台機器安裝了 `lite-codex-subagent-delegation`，請將 Codex 版 skill 安裝在 `~/.codex/skills/` 而非 `~/.agents/skills/`，避免 Codex 的 `delegate-agy` 或未加防護的附加 skill 混入 AGY。

### 2. 加入全域入口句

在 `~/.gemini/GEMINI.md`（Windows：`%USERPROFILE%\.gemini\GEMINI.md`）加入 [gemini-4-helium/GEMINI.md](gemini-4-helium/GEMINI.md) 的這一句：

```text
Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

若已有舊版委派 skill 的入口句，改成上句。附加 skill 不需要入口句。

### 3. 確認載入

開啟新對話（選擇 Gemini 4 Neon 主代理），確認可用 skill 清單中出現 `delegate`（已安裝的附加 skill 設了 `disable-model-invocation: true`，不會出現在自動發現清單），再以明確呼叫檢查：

```text
/delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

## 使用附加 skill

在 session 中輸入斜線指令（通常放在 session 開頭）：

```text
/advisor-agy
```

```text
/delegate-codex
```

```text
/advisor-claude
```

同一個 harness 的兩個角色分開載入：只輸入 `/advisor-codex` 時，主代理只能向 Astra 詢問意見，不能把實作派給它；要兩種都開就兩個指令都輸入。載入後，這些模型加入主代理的名冊直到 session 結束，主代理依自己的判斷使用。

載入 advisor 之後，新專案、新功能或改版開始搭建前，主代理會平行、唯讀地詢問名冊中所有 advisor，等待全部完成後將採納點與分歧呈報使用者，分歧由使用者決定後才動工（離席模式除外）。

## 離席模式

預設關閉。使用者在訊息裡說自己不在電腦前或要去睡了才開始，例如：

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

使用者傳來下一則訊息時結束。開啟期間：

- 主代理不停下來、也不呼叫 `ask_question` 等使用者，一直做到任務完成。
- 原本要問使用者的問題，改成問名冊中所有 advisor；主代理權衡回答、使用者說過的話和手上的證據，依使用者最可能的選擇決定。advisor 或 worker 意見分歧時由主代理決定。
- 名冊中沒有 advisor，或都無法使用時，主代理自己決定。
- 只有做了就無法復原的步驟，以及需要使用者才有的東西（例如登入）的步驟留給使用者，其餘照做。
- 主代理在最後的報告列出每個代替使用者做的決定：問題、各 advisor 的立場、選擇與理由。

要有 advisor 可問，先輸入 `/advisor-*` 再說自己要離開；離席模式本身不會載入附加 skill。若要無人值守推進寫檔或 CLI 委派，建議離開前確認 session 的權限模式不會因工具核准或沙盒跳出提示而卡住。

## 委派策略（`gemini-4-helium`）

主 skill（AGY 原生 `invoke_subagent`）：

| 模型（`Model` 參數） | effort | 適用工作 |
| --- | --- | --- |
| `Gemini Neon (Medium)` | ID 內 | 要 merge 但大到會吃滿主代理 context 的程式碼；其餘要 merge 的程式碼由主代理自己寫。需要長時間量測迭代的效能與體積優化（附 benchmark、獨立 worktree，可能跑好幾小時） |
| `Gemini Helium (Medium)` | ID 內 | 快速程式碼探索、多模態／文件檢視（影音、圖片、PDF）；以及測試、build 或腳本可驗收的機械性編輯、大量文字或資料處理、不 merge 的程式碼（重現腳本、資料腳本、一次性工具） |

`delegate-codex`（`codex exec`）：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 要 merge 的程式碼（主代理或 worker 寫的）交付前的 code review，含大型或高風險 diff；不 merge 的後端工作 |
| `gpt-6.3-astra` | `medium` | 從零到一的端到端開發（含前端視覺、3D 互動）；跨架構或跨引擎的遷移與重構 |

`delegate-claude`（`claude -p`）：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `opus`（Claude Opus 5.6） | `high` | 漏掉細節代價高、可驗證、適合逐步迭代的細緻工程（當細節正確性是主要風險時優先於原生 Neon）；brief 要寫明範圍上限 |
| `fable`（Claude Fable 5.2） | `medium` | 打破卡關：跳脫框架的做法、多個替代方案、創意、視覺或架構突破；程式碼已經夠好時判斷放行或再迭代；小細節須再檢查 |

Advisor（各由一個附加 skill 提供，只回答問題，不接實作）：

| 附加 skill | 模型 | effort | 適用工作 |
| --- | --- | --- | --- |
| `advisor-agy` | `Gemini Carbon (Medium)`（`invoke_subagent` `research`） | ID 內 | Advisor |
| `advisor-agy` | `claude-opus-5-5-low`（AGY 內建，`agy -p`） | ID 內 | Advisor；其他家模型的觀點，用 AGY 的 Claude 額度，Gemini 額度用完時仍可問 |
| `advisor-codex` | `gpt-6.3-astra`（`codex exec -s read-only`） | `medium` | Advisor；另加動手前的根因假設 |
| `advisor-claude` | `fable`（Claude Fable 5.2，`claude -p`） | `medium` | Advisor；另加卡關時的出路、替代方案，以及程式碼已經夠好時放行或再迭代的判斷 |

- **原生隔離與紀錄**：純探索、多模態檢視與 `advisor-agy` 的 Carbon 使用唯讀的 `TypeName: "research"`；寫檔或需寫暫存檔的檢查使用 `TypeName: "self"`，平行寫檔以 `Workspace: "branch"` 建立獨立 git worktree，驗收並合併後以 `manage_subagents(Action: "kill")` 清除。原生子代理結果直接回傳主代理（不另寫紀錄檔）；經 CLI 呼叫的 subagent 與 advisor 會將 brief 與輸出存於 `~/.local/state/delegation-log/<專案>/`（同 stem 已存在時加 `-2`、`-3`），採納與驗收結果記在同一資料夾的 `outcomes.md`。
- **配額與驗收**：所有 Gemini 模型共用 AGY 的 Gemini 配額池，額度耗盡時不退回 Hydrogen 或其他 Gemini 模型；`advisor-agy` 的 Opus 5.5 用另一個 Claude 額度池，不受影響；某個 worker 或 advisor 無法使用時，告知使用者一次後繼續。所有委派結果一律視為未驗證，主代理負責最終驗收與整合。

## 授權

[MIT](LICENSE)
