# delegate skill：選模型與呼叫方式的依據

升級 `SKILL.md` 時才讀。skill 本體不引用這份檔案，也不放分數和額度。

## 適用範圍

- harness：Antigravity（AGY）；主代理只支援 **Gemini 4 Neon**（推理強度由使用者每個 session 決定）。
- 一個 harness 一個 repo（Claude Code 版：`lite-claude-subagent-delegation`；Codex 版：`lite-codex-subagent-delegation`）。
- **版本資料夾命名說明（2026-12-27）**：前兩版（`gemini-4-argon/`、`gemini-4-neon/`）原樣保留作為歷史紀錄。本版命名為 `gemini-4-helium/`，反映 2026-12 引入 Gemini Helium 子代理的改版世代，**主代理仍只支援 Gemini 4 Neon**，並非給 Helium 主代理使用。此外，Helium 在 `agy models` 中的 CLI ID 不帶 `4`（`gemini-helium-{low,medium,high,xhigh}`），在原生 `invoke_subagent` 的 `Model` 參數則使用顯示名稱 `Gemini Helium (Medium)`。
- 這份檔案放在版本資料夾根目錄，不在 `skills/` 裡，安裝時不會被複製進 skill。

## 依 harness 與角色拆分、改用 `invoke_subagent` 與加入離席模式（2026-12-27）

參照 Claude Code 版 [`claude-opus-5-6`](https://github.com/workingyuanyuan/lite-claude-subagent-delegation/tree/main/claude-opus-5-6) 與 Codex 版 [`gpt-6.3-astra`](https://github.com/workingyuanyuan/lite-codex-subagent-delegation/tree/main/gpt-6.3-astra) 的結構與最新選型紀錄，並就本版草案（含 `invoke_subagent` vs `swarm`）平行盲審詢問 **Claude Fable 5.2 (medium)**、**GPT-6.3 Astra (medium)** 與 **Gemini 4 Carbon (medium)** 三位 advisor。

### 結構決定（6 個 skill）

- **主 skill `delegate`**：只留 AGY 原生子代理（`Gemini Neon (Medium)`、`Gemini Helium (Medium)`）與跨角色規則（`Advisors`、`Away mode`、`Run`、`Brief and integrate`），零外部 CLI 依賴。
- **5 個附加 skill（皆設 `disable-model-invocation: true`）**：依 harness 與角色各一個，由使用者在 session 中以 `/<skill-name>` 明確載入：
  - `advisor-agy`：AGY 內建的兩個 advisor（`Gemini Carbon (Medium)`、`claude-opus-5-5-low`）
  - `delegate-codex`：Codex CLI subagents（`gpt-6.2-sol` medium、`gpt-6.3-astra` medium）
  - `advisor-codex`：Codex CLI advisor（`gpt-6.3-astra` medium）
  - `delegate-claude`：Claude Code CLI subagents（`opus` high、`fable` medium）
  - `advisor-claude`：Claude Code CLI advisor（`fable` medium）
- **檢查點調整（對齊 `claude-opus-5-6` 與 `gpt-6.3-astra`）**：
  - 入口句統一為 `Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.`。
  - 舊版 `gemini-4-neon` 每次 merge-bound code 與根因修正前都會強制呼叫雙 advisor；本版改為預設無 advisor，載入 `/advisor-*` 後於新設計（新專案、新功能、改版，不含小改動）開始搭建前平行詢問所有已載入的 advisor，根因假設交由 `advisor-codex` 列承接，交付前程式碼審查交由 `delegate-codex` 的 Sol 列承接。
- **離席模式（`Away mode`）**：沿用 `claude-opus-5-6`（含 2026-12-15 修正），另加 `do not stop or call ask_question for the user`（Carbon 建議），避免 AGY 呼叫 `ask_question` 卡住離席任務。

### 原生工具選擇：全面改用 `invoke_subagent`，停用 `swarm`

三位 advisor（Fable 5.2、Astra 6.3、Carbon）一致建議全面改用 `invoke_subagent`，不保留 `swarm` 或混合方案：

1. **已支援精確指定模型與 effort**：2026-11-19 `gemini-4-neon` 選擇 `swarm` 是因當時 `invoke_subagent` 無法指定具體模型與推理等級；`agy 1.6.4` 的 `invoke_subagent` 已直接接受 `Model` 顯示名稱（如 `Gemini Neon (Medium)`、`Gemini Helium (Medium)`、`Gemini Carbon (Medium)`）。必須明確傳入 `Model`，避免繼承主代理的 `XHigh` 設定（Fable 指出）。
2. **原生唯讀沙盒與盲審隔離**：`swarm` 無唯讀沙盒，且所有成員共享公開留言板，會破壞多 advisor 獨立盲審；`invoke_subagent` 為 1 對 1 私有通道，且 `TypeName: "research"` 提供真正的無寫檔工具唯讀環境。
3. **跨介面相容性與系統規範**：`swarm` 仍屬 Preview 且 AGY 工具說明要求未呼叫 `/swarm` 時優先用 `invoke_subagent`；`invoke_subagent` 完整支援 App、CLI、IDE 與 ACP（T3 Code）。
4. **`advisor-agy` 的 Carbon 不再依賴 `agy -p`**：改用 `invoke_subagent(TypeName: "research", Model: "Gemini Carbon (Medium)")`，不需要 `--dangerously-skip-permissions`、stdin 關閉與 `git status` 保護。同一個 skill 的 Opus 5.5 仍走 `agy -p`（見下方「使用者修正」）。
5. **不採用混合方案（`invoke_subagent` + `swarm` 分片）**：主 skill 的批次規則「先試跑一份並檢查再送其餘」本身就與單次 `swarm(tasks: [...])` 衝突；同一回合平行呼叫多個 `invoke_subagent` 已可並發執行。

### 名冊與 effort 決定

沿用「每個模型只列一個 effort、不在 skill 內自動升 effort」的原則（結果不足時先確認 worker 能執行驗收，再透過 `send_message` 釐清 brief，仍不行由主代理接手）：

- **`Gemini Neon (Medium)`（主 skill）**：接大到會吃滿主代理 context 的 merge-bound 程式碼（其餘 merge-bound 程式碼由主代理自己寫），以及需要長時間量測迭代的效能與體積優化（見下方「使用者修正」）。
  - 使用者決定用 `Medium`（見下方「使用者修正」）。初稿是 `High`，三位 advisor 當時的理由留作紀錄：2026-12-23 快照中 Neon High 在 Frontier Code 2.0 領先 Medium +8.0（46.2 vs 38.2）、Terminal-Bench 4.1 領先 +8.5（63.6 vs 55.1）、TB-Science 領先 +10.9（65.7 vs 54.8）、AutomationBench 1.5 領先 +10.0（55.0 vs 45.0），且 `High` 是 AGY 官方對 Neon 的預設等級；此列觸發頻率低，重工成本遠高於單次 ~2× 代理成本。
- **`Gemini Helium (Medium)`（主 skill）**：快速程式碼探索與多模態／文件檢視（影音、圖片、PDF）；以及在測試、build 或腳本可驗收前提下的機械性編輯、大量文字／資料處理與不 merge 的程式碼（重現腳本、資料腳本、一次性工具）。
  - 使用者決定用 `Medium`（見下方「使用者修正」）。初稿是 `High`，三位 advisor 當時的理由留作紀錄：Medium 在 Frontier Code 2.0 驟降至 22.3、Terminal-Bench 4.1 驟降至 39.4（接近舊版 Haiku 5.5 xHigh），容易驗收失敗重跑；High 躍升至 FC2 32.9、TB 4.1 58.1（甚至高於 Neon Medium 的 55.1）、AB 1.5 48.0（高於 Neon Medium 的 45.0），FC2 成本代理僅為 Neon Medium 的一半（$1.11 vs $2.17）、Neon High 的四分之一（$4.38），且 `High` 是 AGY 官方對 Helium 的預設等級。
  - **採納 Fable、Astra、Carbon 修正**：把探索與多模態檢視從「只在測試／build／腳本可驗收時」的條件拆開（改以可驗證的檔案行號或時間戳驗收），並補回影音／圖片／PDF 檢視以節省主代理 context。
- **`Gemini Carbon (Medium)`（`advisor-agy`）**：三位 advisor 一致建議單列 Carbon Medium。
  - 定位為「與 Neon 主代理不同模型的獨立 Gemini 第二意見」，而非宣稱全面強於 Neon（當主代理開到 Neon High 時，Neon High 在 FC2 46.2、TB 4.1 63.6、AA-Omniscience 59.4 均高於 Carbon Medium 的 40.9、61.6、48.9；Carbon Medium 在 AA-Briefcase 62.3 與 CritPt v2 82.3 具優勢，且在過往紀錄中提供互補觀點）。
- **`claude-opus-5-5-low`（`advisor-agy`）**：見下方「使用者修正」。
- **共用配額池降級規則**：`agy usage` 實測確認 AGY 所有 Gemini 模型（Neon、Helium、Carbon、Hydrogen）共用同一個 `Gemini Models` 配額池（5 小時＋每週上限）；配額耗盡時不得退回 Hydrogen 或其他 Gemini 模型，直接告知使用者一次並繼續。
- **4 個跨 harness 附加 skill**：
  - `delegate-codex`（Sol medium、Astra medium）與 `advisor-codex`（Astra medium）直接對齊 `claude-opus-5-6`。
  - `delegate-claude`（Opus 5.6 high、Fable 5.2 medium）對齊 `gpt-6.3-astra`（不加 Sonnet，因機械性／不 merge 任務已由原生 Helium 承擔）；採納 Fable L1，明寫當細節漏掉代價高是主要風險時優先選 Opus High 於原生 Neon。
  - `advisor-claude`（Fable 5.2 medium）保留較完整的任務說明（含卡關出路、替代方案與放行判斷），使只載入 `/advisor-claude` 未載入 `/delegate-claude` 的 session 也能善用其專長。

### 採納的其他關鍵審查意見

- **防止原生子代理遞迴委派（Fable H4、Carbon #5、Astra #5）**：`TypeName: "self"` 會繼承全域 `GEMINI.md`（要求主動讀 `delegate` 委派），且 Neon worker 也會通過「主代理是 Neon」的檢查，導致最多 5 層遞迴消耗同一配額池。→ 在 `delegate/SKILL.md` 明文禁止子代理再委派或問 advisor，且 brief 要求所有 worker 自己完成、不 commit。
- **原生 subagent 的 brief 必須內嵌於 `Prompt`（Fable H2、Carbon #2）**：不可讓 `invoke_subagent` 去讀 `~/.local/state/...` 工作區外路徑，以免觸發權限提示逾時。
- **委派紀錄策略（Astra #11、Fable M7、Carbon #10 一致推薦）**：比照 Codex 版 `gpt-6.3-astra`，原生 `invoke_subagent` 不強制寫 `.brief.md` / `.out.md` / `outcomes.md`（結果直接回傳主代理且 AGY 自動留存對話紀錄檔 `transcript.jsonl`，避免工作區外寫檔卡住預設權限或離席模式）；4 個 CLI 附加 skill 維持將 `.brief.md`、`.out.md`（同 stem 碰撞時預先加 `-2`、`-3`）與 `outcomes.md` 寫在 `~/.local/state/delegation-log/<專案>/`。
- **CLI 呼叫的沙盒、非 login `PATH`、編碼與防誤改保護（Astra #4/#9/#10、Fable M6、Carbon #9）**：
  - 所有 4 個 CLI skill 皆註明網路與家目錄寫入需求（沙盒環境需跳出沙盒執行）、非 login bash 的 `PATH` 處理，以及「exit code 非 0 或 `<out>` 為空即失敗」。
  - `advisor-claude` 與 `delegate-claude` 沿用 stdin 傳遞 brief（Carbon 指出未開 `bypassPermissions` 時 `claude -p` 讀工作區外 brief 檔會被權限擋下），並註明 Windows PowerShell 5.1 須避免 `>` 寫出 UTF-16LE（如改用 `cmd /c` 包裝重導向）；`advisor-claude` 保留 git 前後 `git status --porcelain` 與 `git diff` 檢查。
- **跨 harness 全域 skill 路徑衝突（Carbon #3）**：AGY 會同時自動掃描 `~/.gemini/config/skills/` 與 `~/.agents/skills/`。若同機將 Codex 版 skill 安裝在 `~/.agents/skills/`，AGY 會忽略 Codex 的 `agents/openai.yaml`，導致 Codex 的 `delegate-agy` 與其他未加防護的 skill 漏進 AGY。→ 在 `README.md` 明確建議同機並用時將 Codex skill 安裝至 `~/.codex/skills/`。

### 使用者修正（2026-12-27，使用者決定；沒有問 advisor）

初稿有兩處偏離先前的討論，使用者指出後改回：

- **效能與體積優化放回主 skill 的 Neon 列**：優化是 Neon 擅長的事。依據是 Claude Code 版 2026-12-14 紀錄的兩個實例（一次達成二進位與 WASM 體積減半；一次優化手機 app 熱喚醒，Neon 跑 12 小時提升 86%），Claude Code 版與 Codex 版因主代理不是 Neon，只讓 Neon 以 advisor 身分給優化建議。本版主代理就是 Neon，初稿卻把這項工作整個漏掉。現在由 Neon 子代理接需要長時間量測迭代的優化：這種工作會吃滿主代理 context，brief 要附它自己能跑的 benchmark，並用 `Workspace: "branch"` 給它獨立 worktree，可能跑好幾小時。短的優化主代理自己做。產出是否探索性、能否 merge 由主代理或使用者判斷，列中不寫。
- **`advisor-agy` 收回 AGY 內建的 `claude-opus-5-5-low`，與 Carbon 並列**：初稿以「`invoke_subagent` 不提供 Claude、要退回 `agy -p`」為由拿掉，並把跨家族意見全推給 `/advisor-claude`。這樣 AGY 的 `Claude and GPT models` 額度池完全閒置，沒裝 Claude Code 或沒載入 `/advisor-claude` 的 session 也拿不到其他家模型的觀點。Opus 與 Gemini 不同池，Gemini 額度用完時它仍可用。effort 沿用 `gemini-4-neon` 版的 `low`（commit `092ed20` 由 medium 降為 low）。呼叫方式沿用 `gemini-4-neon` 版加固過的 `agy -p`（關閉 stdin、`--disable-slash-commands`、前後核對 git 狀態、空輸出或 `AGY_ERROR` 視為失敗），brief 與輸出比照其他 CLI 附加 skill 存進紀錄資料夾。
- **主 skill 的 Neon 與 Helium 由 `High` 改為 `Medium`**：使用者直接指定，沒有給理由，也沒有問 advisor。與 Claude Code 版、Codex 版名冊裡 `gemini-4-neon-medium`、`gemini-helium-medium` 的 effort 一致。三位 advisor 先前一致建議 `High`，主要顧慮是 Helium Medium 的程式與終端機分數偏低（FC2 22.3、TB 4.1 39.4），驗收失敗時依 skill 規則先釐清 brief、再由主代理接手，不自動升 effort。
- **實測**：修正當下 Gemini 池的 5 小時額度是 0%，Claude 池是 100%，`agy --model claude-opus-5-5-low -p` 正常回覆且沒有改檔。以 Opus 5.5 為主代理時，`invoke_subagent` 的 `Model` 只接受 `inherit`、`flash_lite`、`flash`、`pro`，傳 `Claude Opus 5.5 (Low)` 被拒絕。Neon 主代理下 `invoke_subagent` 是否接受 Claude 顯示名稱，因 Gemini 額度用完沒有測；若接受，Opus 可改走唯讀的 `research` 子代理。

## 實測紀錄（2026-12-27，`agy 1.6.4`、`claude 2.1.358`、`codex-cli 0.180.0`，Linux）

- **`disable-model-invocation: true`（回應 Fable H3 假設）**：
  - 官方 `skills.md` 未記載此欄位（僅記載相反語意的 `disable-slash-command`），但在暫存 git 專案建立 `.agents/skills/probe-optin/SKILL.md` 並設 `disable-model-invocation: true` 實測：
    1. `agy --model gemini-helium-low --disable-slash-commands -p` 列出 `Available skills`：`probe-optin` **完全不出現**，不佔自動發現清單。
    2. `agy --model gemini-helium-low -p "/probe-optin ..."`：成功載入並讀出內容。
  - 5 個附加 skill 皆加上 `disable-model-invocation: true`，同時保留 `description` 負向觸發與正文第一行檢查作為舊版相容保險。
  - **六 skill 實裝驗證（2026-12-27）**：將完整 `gemini-4-helium/skills/*` 複製至暫存 repo 實測 `agy -p`：自動發現清單只出現 `delegate`（5 個附加 skill 全數隱藏），顯式呼叫 `/advisor-agy` 正確載入並回報 `Gemini Carbon (Medium)` 與 `TypeName: "research"`。
- **`invoke_subagent(TypeName: "research")` 工具能力探測（回應 Fable H1 / Astra #2 / Carbon #2）**：
  - 實際派發 `Gemini Helium (High)` `research` 子代理回報工具清單：擁有 `read_file`、`run_command`（唯讀探索，實測 `git status --porcelain` exit 0）、`search_web`、`manage_task`、`schedule`、`send_message`、`list_resources`、`read_resource`、`call_mcp_tool`；**無** `write_file`、`edit_file`、`invoke_subagent`。
  - 確認 `research` 適合 advisor 與純讀檔／唯讀 git 檢視，但需寫暫存檔或快取的測試仍須由主代理先跑或交給 `self`。
- **`invoke_subagent(TypeName: "self")` `Workspace: "share"` vs `"branch"` 探測（回應 Carbon #1 / Fable M1 / Astra #3）**：
  - 實測兩者均立即回傳 `conversationId`、`logAbsoluteUri` 與獨立 worktree 的 `workspaceUris`，並皆在 `git worktree list` 建立獨立分支與目錄；呼叫 `manage_subagents(Action: "kill")` 後兩個 worktree 皆自動清除。對齊官方 `subagents.md` 採用 `Workspace: "branch"`。
- **配額與模型清單（`agy models`、`agy usage`）**：確認 `gemini-4-neon-{low,medium,high,xhigh}`、`gemini-helium-{low,medium,high,xhigh}`、`gemini-4-carbon-{low,medium,high}`、`gemini-4-hydrogen-*`、`claude-opus-5-5-*`、`claude-sonnet-5-5-*`；配額分為 `Gemini Models` 與 `Claude and GPT models` 兩池。
- **未實測項目**：Windows PowerShell 5.1 / 7 的 UTF-8 管線與 `cmd /c` 重導向；AGY 內端到端呼叫 `/advisor-codex`、`/advisor-claude`、`/delegate-codex`、`/delegate-claude` 與離席模式；在已含未追蹤／未暫存變更的 dirty repo 中 `Workspace: "branch"` 是否自動帶入未提交變更；Workspace / Enterprise 帳號使用顯式 Gemini `Model` 的行為。

## 待觀察

- `Gemini Helium (Medium)` 在機械性編輯與不 merge 程式碼上的驗收通過率（分數快照中 Medium 的程式與終端機分數偏低）。
- Neon 子代理的長時間優化：`Workspace: "branch"` 的子代理能否連跑數小時、主代理等待期間是否逾時，以及產出可 merge 的比例。
- `claude-opus-5-5-low` 的意見與 Carbon 重疊多少、`Claude and GPT models` 額度的消耗速度。
- `Gemini Carbon (Medium)` 作為 opt-in `advisor-agy` 在 Neon High 主代理下是否持續提供有價值的第二意見，以及在離席模式下對共用 Gemini 配額的消耗速度。
- AGY 長對話自動壓縮後，以 `/advisor-*`、`/delegate-*` 載入的附加 skill 名冊是否維持有效。
- Windows PowerShell 環境下 `codex exec` 與 `claude -p` 的 UTF-8 編碼與 exit code 擷取實測。

## 分數快照（2026-12-23，Gemini 與 GPT；引自 Claude Code 版 `MODEL-SELECTION.md`）

| Benchmark | Helium · medium | Helium · high | Helium · xHigh | Neon · medium | Neon · high | Carbon · medium | GPT-6.2 Sol · medium | GPT-6.3 Astra · medium |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AA-Briefcase | 47.7 | 54.1 | 60.1 | 53.2 | 58.2 | 62.3 | 48.2 | 51.4 |
| AA-Omniscience | 52.9 | 53.8 | 55.9 | 57.9 | 59.4 | 48.9 | 59.2 | 60.4 |
| AutomationBench 1.5 | — | 48.0 | 52.0 | 45.0 | 55.0 | 37.0 | — | 31.0 |
| CritPt v2 | — | — | 78.9 | 78.0 | 76.6 | 82.3 | — | — |
| Frontier Code 2.0 | 22.3 | 32.9 | 37.0 | 38.2 | 46.2 | 40.9 | 38.3 | 35.3 |
| FrontierPhysics | 6.7 | 11.3 | 20.1 | 12.0 | 20.8 | 15.6 | 15.5 | 25.0 |
| GDP.pdf | 42.0 | 36.4 | 37.4 | 43.2 | 42.0 | 38.0 | 41.2 | 45.2 |
| HLE-Diamond | 45.0 | 57.1 | 64.7 | 63.6 | 68.4 | 67.4 | 50.7 | 56.2 |
| Terminal-Bench 4.1 | 39.4 | 58.1 | 61.6 | 55.1 | 63.6 | 61.6 | 53.5 | 60.6 |
| Terminal-Bench-Science 0.1 | 31.4 | 50.0 | 59.0 | 54.8 | 65.7 | 62.4 | 60.5 | 73.3 |

### 每題成本代理（美元，2026-12-23；API 價格僅供粗估訂閱配額）

| 來源 | Helium · medium | Helium · high | Helium · xHigh | Neon · medium | Neon · high | Carbon · medium | GPT-6.2 Sol · medium | GPT-6.3 Astra · medium |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index | 0.91 | 2.28 | 3.80 | 2.18 | 4.39 | 7.53 | 0.47 | 1.21 |
| Frontier Code 2.0 | 0.63 | 1.11 | 1.24 | 2.17 | 4.38 | 4.49 | 0.69 | 1.34 |
| AutomationBench 1.5 | — | 0.52 | 0.83 | 0.75 | 1.25 | 2.90 | — | 0.56 |

### AGY 內建 Opus 5.5 的分數（2026-12-26 資料版）

來源：[FM-DCC](https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/)（使用者的排行榜網站，彙整各家公開 benchmark；每個 effort 的原始分數在 [`data/dashboard-v2.json`](https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/data/dashboard-v2.json)）。上方 Gemini 與 GPT 的分數與該站 12/26 資料版逐項核對一致，之後更新分數以該站為準。

| Benchmark | Opus 5.5 · low | Opus 5.5 · medium | Neon · medium（對照） | Carbon · medium（對照） |
| --- | --- | --- | --- | --- |
| AA Intelligence Index v5.1.1 | 31.8 | 44.7 | 50.5 | 53.5 |
| AA-Briefcase | 42.5 | 57.0 | 53.2 | 62.3 |
| AA-Omniscience | 63.3 | 63.9 | 57.9 | 48.9 |
| ARC-AGI-2 | 70.1 | 87.5 | 93.8 | 94.2 |
| AutomationBench 1.5 | 11.0 | 15.0 | 45.0 | 37.0 |
| Frontier Code 2.0 | 14.8 | 31.4 | 38.2 | 40.9 |
| FrontierPhysics | 5.6 | 15.5 | 12.0 | 15.6 |
| GDP.pdf | 32.8 | 39.8 | 43.2 | 38.0 |
| HLE-Diamond | 41.7 | 51.4 | 63.6 | 67.4 |
| Terminal-Bench 4.1 | 31.3 | 53.0 | 55.1 | 61.6 |
| Terminal-Bench-Science 0.1 | 24.3 | 43.3 | 54.8 | 62.4 |
| 每題成本（AA Intelligence Index，美元） | 1.16 | 2.91 | 2.18 | 7.45 |

Opus 5.5 low 除了 AA-Omniscience（知識正確率）領先兩個 Gemini 模型，其餘都明顯落後，也比自己的 medium 低一大截。它在 `advisor-agy` 的價值是不同家族的觀點和獨立的額度池，不是能力更強。主代理看到分數後建議升回 medium，使用者決定維持 low（2026-12-27）。

Claude 模型（Opus 5.6、Sonnet 5.6、Fable 5.2）完整分數快照見 Claude Code 版的 [`claude-opus-5-6/MODEL-SELECTION.md`](https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/main/claude-opus-5-6/MODEL-SELECTION.md)。
