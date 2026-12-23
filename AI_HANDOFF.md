# Project State & Handoff

## 2026-12-23 Claude：發布 v2.0.2（預發行版）

- 使用者要求「發布」。版本由 2.0.1 升為 2.0.2（`Cargo.toml`／`Cargo.lock`／README），內容為 `6a71ef6` 的效能最佳化；新增 `.github/release-notes/v2.0.2.md`，帶 `<!-- prerelease -->`（筆電實機仍未驗收）。
- 本機 fmt、clippy、`cargo test --locked` 80/80 通過；CI run 51327681749 與 Release run 51327693109 全部成功；tag `v2.0.2` 指向 `80b1aac`。
- 預發行 https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v2.0.2 。下載三個資產，SHA256 皆與 GitHub digest 一致，ZIP 內的 EXE 與 Portable EXE 相同：
  - Portable EXE 8,930,816 bytes `f4e20219…d9ea`
  - ZIP 4,201,736 bytes `6d7dd6ba…5600`
  - Setup EXE 5,552,219 bytes `58821e68…a624`
- 發行的 Portable EXE 已實際執行：`--background` 啟動、具名事件正常結束 (exit code 0)。未執行安裝程式；未簽章；未附 SHA256SUMS.txt。

## 2026-12-23 Claude：效能最佳化（記憶體、喚醒次數、背景重繪）

- 使用者要求「最佳化」。先量測再修改；之後以 v2.0.2 發布。
- **字型改用唯讀檔案映射**（`win::map_file`、`ui/theme.rs`）：epaint 0.36.2 的 `blob_from_font_data` 會把 owned 字型整份再複製一次，21 MB 的 `msjh.ttc` 因此在堆積中有兩份。映射失敗時退回原本的整份讀取。
- **監測執行緒不再每 100 ms 輪詢**（`monitor.rs`）：改以 Condvar 等待，由 `Shared::wake_monitor` 在托盤還原與結束時喚醒。日後若新增需要立即取樣的情境，必須呼叫它。
- **`--background` 啟動補上工作集修剪**：原本只在 `hide_to_tray` 執行，背景啟動永遠走不到。
- **視窗失去焦點時暫停能量粒子**（`MotionClock`）：粒子停在原位，取得焦點後從原處繼續；數值仍每秒更新。這是可見的行為變更。聚焦時維持 30 fps，成本未改變。
- 量測（桌機、RTX 4080、release 版，新舊交錯各 3 次取中位數，舊 → 新）：
  - 隱藏於托盤：Private 142.6 → 100.0 MB；工作集 146.7 → 7.4 MB（修剪效果，不代表已配置記憶體減少）；context switch 24.9 → 15.2 次/秒；CPU 2.08 → 1.72 Mcycles/s（原本就極低）。
  - 視窗顯示：Private 156.0 → 113.9 MB。
  - 動畫成本：以同一個實驗版在失焦且動畫啟用時量得 181／205 Mcycles/s，關閉動畫為 18（各僅 1–2 次）；關閉 vsync 反而升至 366，故未採用。
- 舊紀錄疑慮「隱藏 10 秒用掉 0.34 s CPU」：release 版未重現（約 0.04% 單核）。
- 驗證：fmt、clippy `-D warnings`、`cargo test --locked` 80/80、`cargo build --release --locked` 通過。實機確認 `--background` 保持隱藏、具名事件還原、`WM_CLOSE` 隱藏至托盤且行程存活、具名事件正常結束 (exit code 0)。
- 已提交並推送 `6a71ef6`；CI run 51324183846 全部成功（fmt、clippy、測試、release 建置）。
- 真實視窗驗證（暫存目錄的 debug 探測版：最終程式碼加上 OpenGL 緩衝區讀回，強制開啟動畫並模擬焦點狀態）：畫面、中文字形、圖表與示範充電資料皆正常；失焦穩定後約 2 fps 且粒子保留在原位，聚焦後約 21 fps。中文字形另有 `mapped_system_fonts_cover_chinese` 測試。
- **未驗證**：
  - 最終 release 版在動畫開啟時的 CPU 用量（上列 Mcycles/s 來自實驗版）。
  - 電池相關路徑（本機無電池）。
- 量測注意：
  - Private 會隨執行波動（最終版隱藏時另量到 70.7 MB）；最穩定的指標是視窗顯示時三次都少約 42 MB，與兩份字型的大小相符。
  - 比較可見模式前先讀 `SPI_GETCLIENTAREAANIMATION`：量測後段讀到為關閉（原因未查明，未更動），此時沒有動畫重繪，數據會差十倍以上。
  - `Process.MainWindowHandle` 可能抓到 winit 的 16×16 輔助視窗，須改用 `EnumWindows`。`PrintWindow` 擷取本視窗時新舊版都曾得到全黑或全白，不能用來判斷畫面是否正常。
  - winit 0.30.13 在 Windows 不支援 `Occluded` 事件，視窗被完全遮住不會自動停止重繪；失焦暫停正好補上這一點。
- 待評估：NVML 每次取樣都會查詢獨顯功耗，在 Optimus 筆電上可能妨礙獨顯進入休眠；需要實機確認，本次未更動。

## 2026-10-23 Claude：發布 v2.0.1（預發行版）

- 使用者要求「發布執行檔」。版本由 2.0.0 升為 2.0.1（`Cargo.toml`／`Cargo.lock`／README 徽章與示意圖），內容為 `854ae6f` 的背景啟動視窗修正。
- 新增 `.github/release-notes/v2.0.1.md`，帶 `<!-- prerelease -->`，與 v2.0.0 一致維持預發行（筆電實機與重開機登入流程未驗收）。README 過時的「v2.0.0 尚未發行」說明已改為目前狀態。
- 本機驗證：`cargo fmt --check` 通過、`cargo test --locked` 75/75 通過。發行建置交由 GitHub Actions Release workflow（本機 Smart App Control 會擋未簽章的新建置）。
- 已發布：Release run 39965560868 全部步驟成功；tag `v2.0.1` 指向 `a218f14`。預發行 https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v2.0.1 。下載三個資產並比對 SHA256 與 GitHub digest 一致：Portable EXE 8,907,264 bytes `15ca1a3b…26b6`；ZIP 4,192,341 bytes `ffcff4ce…acd`；Setup EXE 5,543,496 bytes `07e9048a…9531`。EXE ProductVersion/FileVersion 為 2.0.1。未簽章；未附 SHA256SUMS.txt（v2.0.0 有）；未執行安裝或發行版執行冒煙測試。

## 2026-10-23 Codex：修正開機背景視窗無法關閉（已驗證）

- 目標：修正使用者回報的「開機自動啟動視窗無法關閉」；開始時 `main` 工作目錄乾淨。
- 已重現：`cargo build --locked` 後以 `target/debug/WinBatLens.exe --background` 啟動，仍出現空白主視窗；透過 `computer-use` 傳送 `Alt+F4` 後視窗依然存在，行程仍回應。
- 根因證據：eframe 0.36.2 的 `EpiIntegration::post_rendering` 首幀強制 `set_visible(true)`，而 `Shared.hidden` 在背景啟動時已是 true；`hide_to_tray` 因此提前返回，關閉事件又被 `CancelClose` 攔截。
- 修正：隱藏指令不再被內部旗標略過，首幀後以原生可見性確認隱藏結果；隱藏時停止動畫，托盤失敗時保留可操作視窗。
- 驗證：依序 `cargo check --locked`、`cargo test --locked`（75/75）、`cargo build --locked` 通過（MSVC），`cargo clippy --all-targets --locked -- -D warnings` 通過。首輪 4 項新測試因未清除 egui 字型紋理更新而失敗，補上與既有測試一致的 `textures_delta.clear()` 後全數通過。
- GUI 已驗證：修正版 Debug 以 `--background` 啟動後未出現在可見視窗清單；具名啟用事件可還原正常儀表板；實際點選右上角 × 後視窗消失，行程持續回應，並可再次還原。
- 追加驗證：Debug 還原後 `Alt+F4` 可隱藏；再次啟動同一 EXE 時新行程自行退出並還原原視窗；具名退出事件可正常結束隱藏中的行程。`cargo build --release --locked` 成功（1 分 43 秒），格式與差異空白檢查通過。
- Release GUI 已驗證：`--background` 啟動保持隱藏；具名事件可還原；實際點選 × 或最小化後視窗消失，具名退出事件可正常結束隱藏中的行程。測試行程均已退出。
- 修正版：`target/release/WinBatLens.exe`（8,904,704 bytes），SHA256 `825ee37eea1608b856b410afa4a2ede0bf3754a140327f7024df497a286273e3`。版本號維持 2.0.0，尚未發布新 Release 或安裝程式；沒有變更開機登錄設定或既有安裝，未重開機驗證登入流程或瞬間閃現。
- 狀態：程式碼與交接紀錄已完成驗證，依既有授權一併提交並同步至 origin/main。

## 2026-10-17 Codex: repository-wide Rust / branches / release audit

- User authorized checking Rust feasibility, merging all branches, deleting unused branches and publishing latest executables. Current Rust application is already on main; no rewrite needed for this audit.
- Verified `git merge-base --is-ancestor claude/rust-rewrite main` exit 0. Created and verified complete Git bundle `D:/Github/release-audit-2026-10-17/WinBat-Lens-before-cleanup.bundle`; deleted merged local and remote `claude/rust-rewrite` using normal push-delete and `git branch -d`. `git ls-remote --heads origin` now reports main only.
- Current main `1ab204d` differs from release `v2.0.0` (`79bdefd`) only in AI_HANDOFF.md. Exact-main CI run 38893335791 succeeded (fmt, clippy, tests, release build); no executable changes require another version.
- Downloaded all four published assets into `D:/Github/release-audit-2026-10-17/WinBat-Lens`; every SHA256 matched GitHub asset digest. Portable EXE: 8906240 bytes, SHA256 2e9c036e77470322e277f9337255e0f3b7a856d971a452a076753c80198acf82. Setup EXE: 5543417 bytes, SHA256 dc36484d2dc4b7b5b11e7cb3f9547fb8f6d357cd42a606c8f741e5eb3b7b63f2.
- Latest Rust download remains https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v2.0.0 (published prerelease). Retained prerelease status and existing immutable assets; AMD/Intel dGPU wattage and laptop/interactive acceptance limits from the rewrite still apply. No installation/runtime acceptance claimed.

## 2026-10-16 Antigravity: merged claude/rust-rewrite into main

- **Request:** User explicitly requested "合併所有分支" (Merge all branches).
- **Action:** Switched from `claude/rust-rewrite` to `main` and fast-forward merged `claude/rust-rewrite` (`599822f`), bringing the full Rust rewrite (v2.0.0) and prerelease publication docs into `main`.
- **Evidence:** `git merge claude/rust-rewrite` completed via fast-forward (66 files changed, +11,491 / -8,836). All 71 unit/contract tests previously verified clean.
- **Status:** `main` branch now contains the Rust codebase (v2.0.0).

## 2026-10-16 Codex: v2.0.0 published (prerelease)

- User explicitly requested publishing the latest executable. Clean source commit: `79bdefd2aaef1ad03d050f38c271eeb3c63ceaa0` on `claude/rust-rewrite`.
- Verified GitHub Windows CI run 38648114063: fmt, clippy, 71 tests (0 failed), release build and artifact upload all succeeded. This supersedes the prior local release-build blocker for CI builds only; laptop hardware and full interactive acceptance remain unverified.
- Dispatched Release workflow run 38890950764 against this exact branch/commit, input `v2.0.0`. Existing release notes request prerelease status. Expected assets: Setup EXE, portable EXE, portable ZIP.
- Completed: Release run 38890950764 succeeded; v2.0.0 tag points to 79bdefd2aaef1ad03d050f38c271eeb3c63ceaa0. Published prerelease https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v2.0.0 with portable EXE (8,906,240 bytes), ZIP (4,192,121 bytes), Setup EXE (5,543,417 bytes), plus SHA256SUMS.txt. Downloaded all three assets and verified their SHA256 against GitHub asset digests; EXE product versions are 2.0.0 / 2.0.0.0. No certificate supplied: unsigned. No installation or final release runtime smoke performed.


## 2026-10-14 Antigravity: automatic commit and push to GitHub policy

- User authorized automatic local commits and automatic push to GitHub for all projects; AGENTS.md now records the standing policy. A Git post-commit hook has been installed in `.git/hooks/post-commit` to automatically push the current branch to `origin` upon commit. Destructive operations (force-push, release, merge, rebase, reset, branch deletion) still require separate authorization.
- Evidence: inspected branches, git remotes, and status across all repositories. Verified hook execution on Windows Git. Pushed existing unpushed commits where applicable.
- Verification: git status clean, post-commit hook configured and tested, collaboration rules updated.
- Status: auto-push policy established and active.

## 2026-10-12 Claude: full rewrite from C#/WPF to Rust (v2.0.0, committed locally, NOT released)

- **Request:** `/goal 程式改寫成Rust語言`. User chose, when asked: install rustup via winget (approved), GUI framework **egui / eframe**, and **remove** the C#/WPF sources once the Rust version builds and tests.
- **Result:** the application is now a single Cargo binary crate (`winbat-lens`, binary `WinBatLens.exe`, version 2.0.0, ~8,200 lines of Rust). All C#/WPF sources, the `.sln`/`.csproj` and the xUnit project were removed from the tree (they remain in git history at `d0cd93d`). Untracked, git-ignored .NET build output (`bin/`, `obj/`, `tests/WinBatLens.Tests/{bin,obj}`) was left on disk untouched; it is safe to delete by hand.
- **Module map:** see the table in `README.md` ("架構與核心模組"). Key design points:
  - `realtime::compose_state` is a pure function from raw readings to `RealTimePowerState`; all the "never fabricate a number" rules live there and in `ui/present.rs`, both unit-tested without hardware.
  - Sensors run on a `monitor` thread (1 s visible / 5 s hidden). The tray owns its own thread and hidden window (`tray.rs`, raw `Shell_NotifyIconW` + GDI-drawn icon), so it keeps working while the main window is hidden and not repainting.
  - Hide-to-tray uses eframe 0.36's `App::logic` (called even while hidden). Exit goes through `Lifecycle::request_exit`, which also arms a 2 s watchdog that cleans up and exits if the hidden window never answers.
  - LibreHardwareMonitor is gone. dGPU watts come from NVML loaded from System32 only (`gpu::NvmlPowerSensor`); GPU utilisation from PDH `\GPU Engine(*)\Utilization Percentage`; CPU load from `GetSystemTimes`; brightness and the voltage fallback from WMI (`wmi` crate).
- **Cross-version contracts preserved (and pinned by `src/contract_tests.rs`):** mutex/event names `WinBatLens_SingleInstance_Mutex` / `_Activate_Event` / `_Exit_Event`; HKCU Run value `WinBatLens` with `--background`; EXE name `WinBatLens.exe`; `%LOCALAPPDATA%\WinBatLens\battery-voltage-history.json` format (a unit test reads a .NET-written file); PascalCase JSON export.
- **Deliberate behaviour changes vs v1.1.8:** desktops (no battery) show "市電直供 (無電池)" instead of "充電中"; unmeasured voltage/brightness are no longer written into history rows or tips as if measured; "放電中 (推估)" became "未回報功率"; machines without a dGPU show the iGPU utilisation row; history event types lost their colour emoji.
- **Known regression:** dGPU power is NVIDIA-only. AMD/Intel discrete cards (previously partly covered via LibreHardwareMonitor/ADL) show utilisation but `-- W`.
- **Tooling updated:** `build-release.ps1` (version from `Cargo.toml`, `cargo build --release --locked`, checks the EXE's version resource), `installer/WinBatLens.iss` (packages `target\release\WinBatLens.exe`; the `%TEMP%\.net` purge is kept to clean up after v1.x), `.github/workflows/ci.yml` (fmt, clippy `-D warnings`, test, release build) and `release.yml` (Rust toolchain, tag checked against `cargo metadata`). `.github/release-notes/v2.0.0.md` is written and carries the `<!-- prerelease -->` marker.
- **Verified on the development machine (a desktop: no battery, RTX 4080 + UHD 770, Windows 11 26300):**
  - `cargo fmt --all -- --check`, `cargo clippy --all-targets --locked -- -D warnings`: clean.
  - `cargo test --locked`: 71/71 passed (three consecutive runs). Includes headless layout + tessellation of every tab for four simulated power scenarios in both languages, plus the no-battery and no-data states.
  - Real sensors, via an earlier debug build: sampler init 280 ms, ~1 ms per sample; NVML read 17.7 W; DXGI enumerated both adapters; `powercfg` ran in ~210 ms and its real report parsed (system info, 10 life-estimate rows, 10 recent-usage rows, "無電池裝置").
  - Real window, via two earlier debug builds: the dashboard rendered correctly with Chinese system fonts at 150% scaling (screenshots inspected), before and after the no-battery fix.
  - Lifecycle, driven from PowerShell against a running debug build: `WM_CLOSE` hides to tray (process alive, window hidden); a second launch exits by itself and brings the first to the front; minimise hides; the named activate event restores; the named exit event sent while hidden ends the process in ~320 ms and the mutex is gone afterwards.
- **NOT verified — do not assume these work:**
  - **Release build and everything downstream of it.** Midway through the session Windows **Smart App Control** (enforced on this machine, CodeIntegrity event 3077/3118) started blocking freshly built unsigned executables: first `target\debug\WinBatLens.exe`, then a separate integration-test binary, then third-party crates' compiled build scripts under `target\release\build\` (os error 4551). `cargo build --release` therefore cannot complete here, so the optimised EXE, its size/memory/CPU figures, `build-release.ps1`, and the Inno Setup compile are all untested. No security setting was changed or bypassed; CI on GitHub (not yet run, nothing was pushed) is the first place the release build will actually execute.
  - **Any battery hardware path.** The machine has no battery, so the battery IOCTL reads (rate, voltage, capacity, temperature, manufacture date), charger-deficit detection, time-to-full and the voltage-history recorder have only been exercised through unit tests on synthetic readings. Struct layouts are asserted against the documented sizes, nothing more.
  - **Interactive UI on the final code.** The last successful window launch predates the final small changes (flow colour for no-battery, clippy refactors in `tray.rs`/`widgets.rs`, splitting `App::ui` into `App::dashboard`). Never observed in a real window: tabs 2–6, the language toggle, file dialogs (open report, export JSON/CSV), message boxes, the loading overlay, the tray icon's rendered glyph, the tray context menu, the first-hide balloon, `--background` start, the cross-version replace prompt, and the debug-only `WINBAT_LENS_DEMO` scenarios.
  - Idle CPU/memory of the Rust build (only a debug build was sampled: 34 MB working set after hide; 0.34 s CPU over 10 s hidden, which is higher than expected and worth re-measuring on a release build).
- **Suggested next steps:** run CI (needs a push, not authorised yet); try the release EXE on a laptop with a battery and walk the unverified list above; decide whether dGPU power for AMD/Intel should come back; decide whether v2.0.0 should stay marked pre-release.
- **Not done / not authorised:** no push, no tag, no GitHub Release, no installer run, nothing installed except the Rust toolchain (`winget install Rustlang.Rustup`, user-approved).

## 2026-10-05 Codex: automatic local commit policy

- User authorized automatic local commits without further confirmation; AGENTS.md now records the standing policy. Push/release/history changes require separate authorization.
- Evidence: inspected branch, git status, git diff, and git log; reviewed collaboration rules and handoff. The initial working tree was clean; this task changes collaboration documentation only.
- Verification: full staged git diff --cached --check passed; automatic commit wording and remaining authorization limits were checked. Documentation-only work; no build/runtime validation was needed.
- Status: automatic commit policy established; this record accompanies the authorized local snapshot. No build/test or runtime behavior is claimed by this snapshot task.

## 2026-09-03 Post-Install Startup Failure Fix & Installer Cache Purge Hardening (complete, uncommitted)

- **Issue Reported:** User reported that the program failed to launch after installation (`程式安裝後無法啟動`).
- **Root Cause Analysis:**
  - In Windows Application Event Log, `.NET Runtime` Event ID 1023 reported:
    `Failed to load System.Private.CoreLib.dll (error code 0x80131018)`
    `Path: C:\Users\nojac\AppData\Local\Programs\WinBat Lens\System.Private.CoreLib.dll`
    `Failed to create CoreCLR, HRESULT: 0x80131018`.
  - Inspection of the .NET single-file runtime extraction cache (`%TEMP%\.net\WinBatLens\CDXkHh8AtjH7\`) revealed that `System.Private.CoreLib.dll` was corrupted (filled with all `0x00` zero bytes), likely caused by an interrupted previous extraction, disk cleanup, or antivirus locking.
  - Because .NET AppHost trusts existing files in `%TEMP%\.net\<app>\<bundle_id>\` matching expected file length without checking PE integrity, it refused to re-extract and attempted to load the zeroed file, triggering `COR_E_BADIMAGEFORMAT` (HRESULT `0x80131018`) and terminating silently before any WPF code or window could initialize.
- **Immediate Resolution:**
  - Purged the corrupted cache directory (`%TEMP%\.net\WinBatLens\CDXkHh8AtjH7\`).
  - Executed `C:\Users\nojac\AppData\Local\Programs\WinBat Lens\WinBatLens.exe`; verified that clean extraction succeeded, the battery report generated properly, and the application started up responsive and healthy.
- **Permanent Hardening Implemented:**
  - `installer/WinBatLens.iss`:
    - Added `[InstallDelete]` and `[UninstallDelete]` directives targeting `{localappdata}\Temp\.net\{#MyAppName}` to automatically wipe any stale or corrupted extraction cache upon setup or uninstall.
    - Added Pascal script procedure `CleanDotNetTempCache()` invoked in `PrepareToInstall` and `InitializeUninstall` using `DelTree` on `{localappdata}\Temp\.net\{#MyAppName}`.
  - `tests/WinBatLens.Tests/InstallerContractTests.cs`:
    - Added regression contract test `InstallerPurgesDotNetTempExtractionCache` to guarantee the installer always maintains cache cleanup directives.
- **Verification:**
  - Inno Setup 6.7.3 compilation completed successfully with 0 errors (`dist\WinBatLens_v1.1.8_Setup_x64.exe`).
  - Unit tests `dotnet test tests\WinBatLens.Tests\WinBatLens.Tests.csproj -c Release` passed all 23/23 tests.
  - `dotnet format tests\WinBatLens.Tests\WinBatLens.Tests.csproj --verify-no-changes` and `git diff --check` passed cleanly.

## 2026-08-31 Dynamic Visual & Graphic-Driven UI Redesign (complete, uncommitted)

- **User Feedback & Objective:** The user reported that the interface was plain/dull, heavily text-dominated, and lacked graphical diagrams and dynamic animation effects. The objective was to transform the dashboard into an interactive visual cockpit featuring native dynamic energy flow schematics, a 3D glass battery vessel with liquid shimmer, a 120px precision cybernetic dual-ring health gauge, a visual capacity degradation/loss chart, and an oscilloscope waveform surface with glowing area gradient fills.
- **Architectural & Safety Constraints:**
  - Strict telemetry integrity: zero fabricated CPU/RAM wattages, maintaining 100% truthful hardware IOCTL & dGPU telemetry.
  - 100% native WPF vector geometries, storyboards, and gradient brushes — zero external raster assets or heavyweight dependencies.
  - Background & power efficiency: Storyboards pause during system tray minimization and resume cleanly on window restore. All animations respect `SystemParameters.ClientAreaAnimation`.
  - Localization safety: All bindings and bilingual support (Traditional Chinese & English) fully maintained.
- **Key Enhancements Implemented:**
  - `App.xaml`:
    - Added high-tech vector geometries (`GeoSchematicAdapter`, `GeoSchematicChip`, `GeoSchematicBatteryVessel`, `GeoSchematicGpuDie`, `GeoSchematicMotherboard`, `GeoSparkleCharging`).
    - Added engineering diagonal hatch pattern brush `LossHatchBrush` for visual battery capacity loss / wear zone.
    - Added oscilloscope translucent area gradient fills (`WaveformDischargeAreaGradient`, `WaveformChargeAreaGradient`, `WaveformGpuAreaGradient`).
  - `MainWindow.xaml`:
    - **Hero Power Architecture Schematic:** Replaced plain card with a 3-node dynamic power schematic: AC Adapter node with live LED status -> animated particle conduit -> Power Management Hub chip (live wattage readout) -> animated particle conduits -> 3D Glass Battery Vessel with fluid shimmer & Discrete GPU die load card.
    - **Cybernetic Dual-Ring Health Meter:** Upgraded health gauge to a 120px circular instrument with an outer calibration tick ring and glowing health arc.
    - **Visual Battery Capacity Degradation Tank:** Dual horizontal bars showing Design Capacity vs Full Charge Capacity alongside a hatched red wear/loss zone.
    - **4 Quick Spec Visual Badges:** 2x2 grid displaying Manufacturer, Battery Chemistry, Cycle count, and Pack Age.
    - **Oscilloscope Waveform Surface:** Added translucent neon area gradient fills beneath the live 60s discharge, charge, and GPU polylines.
  - `MainWindow.xaml.cs`:
    - Updated `ApplyEnergyFlowAnimation` to drive multi-strand AC and Battery particle streams for Charging, Discharging, and On AC Idle modes.
    - Updated `RedrawWaveformChart` and `EnsureChartPointCapacity` to compute closed polygon point collections for the oscilloscope area gradients.
    - Updated `DisplayReport` to compute capacity wear ratios and set the visual degradation dual-bar proportions and cybernetic arc dash lengths.
    - Updated `UpdateLivePowerUI` with AC adapter LED states, battery vessel Wh telemetry, and dGPU load states.
- **Verification:**
  - `dotnet build WinBatLens.sln -c Debug` passed with 0 warnings, 0 errors.
  - `dotnet test tests\WinBatLens.Tests\WinBatLens.Tests.csproj -c Debug --no-build` passed all 22/22 unit tests.

## 2026-08-30 Graphic-Driven Dark Instrument Dashboard UI Redesign & Responsive Header Polish Pass (complete, uncommitted)

- **Objective:** Redesign the .NET 10 WPF desktop application UI into a graphic-driven, high-density dark instrument dashboard with dynamic motion, and complete a precision visual polish pass addressing header/tab icon permanence, concise bilingual status telemetry, directional energy streaming, smooth one-time entrance reveal, and responsive compact header action buttons.
- **Architectural Constraints Preserved:**
  - Preserved all telemetry boundaries: no fabricated CPU/RAM/screen wattage, strict separation of measured battery driver IOCTL vs dGPU hardware power.
  - Zero external UI packages, raster graphics, or downloaded assets: 100% native WPF `Path`, `Geometry`, `Storyboard`, `LinearGradientBrush`, and vector resources.
  - Lifecycle & Background Safety: Storyboards pause/stop on `HideToTray()` and resume on `RestoreFromTray()`; all animations respect `SystemParameters.ClientAreaAnimation`.
  - All existing `x:Name` references, event handlers, report parsing, 60s live waveform polylines, voltage curves, localization, system tray, and exports preserved.
- **Key Enhancements Implemented:**
  - `App.xaml`:
    - Full dark instrument token system (`BgDark`, `BgCard`, `BgRaised`, `BgInset`, `BorderStrong`, `AccentCyan`, `AccentButtonGradient`, `HeroCardGradient`, etc.).
    - 17 reusable WPF vector `Geometry` icon resources (`GeoIconBattery`, `GeoIconBolt`, `GeoIconClock`, `GeoIconVolt`, `GeoIconThermometer`, `GeoIconGpu`, `GeoIconShieldCheck`, `GeoIconPlug`, `GeoIconEnergyWh`, `GeoIconChart`, `GeoIconPowerPlan`, `GeoIconFileReport`, `GeoIconRefresh`, `GeoIconExport`, `GeoIconGlobe`, `GeoIconInfo`, `GeoIconCheck`, `GeoIconSparkle`).
    - Icon-led `ControlTemplate` for `PrimaryButtonStyle`, `SecondaryButtonStyle`, and `TabItem` rendering a vector `Path` bound to `Tag` (`Data="{Binding Path=Tag, RelativeSource={RelativeSource TemplatedParent}}"`) beside localized text, cleanly hiding the icon via Triggers when `Tag` is null.
    - Reusable `HeaderIconButtonStyle` (secondary) and `HeaderPrimaryIconButtonStyle` (primary) for compact 34x30 fixed-size icon-only buttons with centered 15px vector glyphs, clear interactive states (hover, pressed, disabled, keyboard focus), and automatic `ToolTip` bound to localized `Button.Content` (`ToolTip="{Binding RelativeSource={RelativeSource Self}, Path=Content}"`) for UI Automation and accessibility.
  - `MainWindow.xaml`:
    - Top Header Bar: Applied `HeaderIconButtonStyle` and `HeaderPrimaryIconButtonStyle` to `BtnOpenReport` (`GeoIconFileReport`), `BtnGenerateReport` (`GeoIconRefresh`), and `BtnExportData` (`GeoIconExport`), preventing English text overflow clipping while preserving full accessibility and text visibility for `BtnLanguageToggle` and `ChkAutoStart`.
    - Tab Actions: Assigned vector geometries to `BtnExportPowerCsv`, `BtnClearPowerHistory`, `BtnClearVoltageHistory`, and all 6 `TabItem` headers (`GeoIconBolt`, `GeoIconFileReport`, `GeoIconVolt`, `GeoIconShieldCheck`, `GeoIconClock`, `GeoIconChart`), ensuring icon-led visual identity persists even across runtime `ApplyLocalization` updates.
    - Left Panel: High-contrast circular Health Score Gauge with radial glow backdrop, styled battery specs card with loss highlight, and capacity degradation history.
    - Right Panel (Tab 1): Dominant Hero Energy Command Center (large live wattage with status glow, dynamic battery vessel with fill & directional energy stream), companion metric tiles (estimated runtime with clock vector, electrical telemetry with volt/temp vector), 60s Waveform Card with coordinate overlay and multi-series legend, and icon-led Hardware Real-Time Breakdown rows (Battery IOCTL, Wh capacity, Power scheme, dGPU with custom glowing load bar).
    - Energy Stream Storyboards: Added bidirectional storyboards (`StoryboardEnergyFlowCharging` animating left-to-right into battery, `StoryboardEnergyFlowDischarging` animating right-to-left away from battery).
    - Loading Overlay: Vector radar/ring spinner with smooth rotating gradient and pulse icon.
    - Root Entrance Transform: Added `TranslateTransform x:Name="EntranceTransform"` on `RootLayoutGrid` for smooth window entrance reveal.
  - `MainWindow.xaml.cs`:
    - Concise Status Pill & Full Tooltip: Replaced long sentence copy with short bilingual state labels (`供電不足 (電池補足)` / `Deficit (Battery Covering)`, `充電中 (實測)` / `Charging (Measured)`, `充電中 (未回報功率)` / `Charging (Rate Unavailable)`, `市電直供 (電池待機)` / `On AC (Battery Idle)`, `放電中 (全系統實測)` / `Discharging (Measured)`, `放電中 (推估)` / `Discharging (Estimated)`). Preserved complete honest descriptions in `BadgeLiveAcState.ToolTip` and `TxtLiveAcState.ToolTip`.
    - Dedicated Charger Verdict: Reserved separate `TxtLiveChargerSupply` warning line exclusively for deficit / inadequate charger conditions.
    - State-Transition-Based Directional Flow Animation: `ApplyEnergyFlowAnimation(...)` caches direction and triggers storyboard changes only on state change; pauses/stops on tray minimize and respects `SystemParameters.ClientAreaAnimation`.
    - One-Time Entrance Reveal: `PlayEntranceRevealIfNeeded()` executes a non-blocking opacity & slide-up reveal on first visible presentation, correctly skipping `--background` startup until restored by user.
- **Verification & Quality Checks:**
  - `git diff --check` passed with 0 trailing whitespace or blank line issues.
  - Solution build `dotnet build WinBatLens.sln -c Debug` succeeded with 0 warnings and 0 errors.
  - xUnit unit tests `dotnet test tests\WinBatLens.Tests\WinBatLens.Tests.csproj -c Debug --no-build` passed 22/22 (including OptimizationContractTests and InstallerContractTests).
  - Working tree contains uncommitted changes exclusively to `App.xaml`, `MainWindow.xaml`, `MainWindow.xaml.cs`, and `AI_HANDOFF.md`.
- **Remaining Visual/Manual Validation Needs:**
  - Live window render inspection across display scaling (100%, 125%, 150%) at minimum size (980x620) and standard size (1200x780).
  - Manual verification of tray minimize/restore animation pause/resume under physical AC connect/disconnect transitions.

## 2026-08-13 GitHub upload (complete)

- User authorized uploading the complete current verified worktree, including the WPF redesign and installer-experience hardening. Scope is this repository only.
- Remote audit after `fetch --prune --tags` found local `main` and `origin/main` identical with no other pre-existing branches. Initial source commit `66b6498` was pushed to `agent/ui-installer-experience`; Draft PR #10 targets `main`: https://github.com/nojackno2-ctrl/WinBat-Lens/pull/10
- GitHub connector PR creation returned `403 Resource not accessible by integration`; the authenticated host `gh pr create` fallback succeeded. A final handoff-only commit records the completed remote state on the same PR branch.
- This authorization does not include a GitHub Release, tag, installer execution, or installed-application update.

## 2026-08-13 installer experience hardening (complete, uncommitted)

- Scope is limited to `installer/WinBatLens.iss` and a new installer contract test; the concurrent uncommitted WPF redesign remains preserved and untouched.
- Start Menu application/uninstall shortcuts are now always created with a stable AppUserModelID and `{app}` working directory. Desktop and Windows-startup choices now default unchecked, and upgrades continue to restore previous task choices.
- Added GitHub support/update metadata, installed README registration, setup/uninstall logging, explicit uninstall identity/version fields, narrowed Restart Manager filtering from every executable to `WinBatLens.exe`, and matching README guidance for manual Start/Taskbar pinning.
- First test compile failed only because the new standalone contract test omitted the repository's explicit `using Xunit`; the import was added before the successful rerun. No product or installer failure was observed in that attempt.
- Verification after correction: tests passed 22/22 with no warnings; changed-file `dotnet format --verify-no-changes --no-restore` and `git diff --check` passed; .NET 10 self-contained publish, portable packaging, and Inno Setup 6.7.3 compilation succeeded. Final installer: `dist/WinBatLens_v1.1.7_Setup_x64.exe`, 80,174,427 bytes, SHA-256 `9918D06B8EB4B43B94FD635E789A80B2AFC7ED30EF47B9AFB66631BE4CB10DBC`, file version 1.1.7. The full-solution format check still reports pre-existing whitespace in unrelated files, so only the new test was used as the scoped format gate. Inno's existing, documented admin/HKCU startup warning remains expected.
- No installer was executed, no installed application was updated, and no commit/push/release was performed.

## 2026-08-13 UI redesign baseline and design audit

- Scope is a preserve-mode redesign of the active WPF application. The legacy
  Electron prototype under `src/` is not part of the shipped .NET build and is
  not being treated as the product UI.
- Baseline before edits: clean `main` at `6c4d5b2`, tracking `origin/main`, with
  no uncommitted diff. `AGENTS.md`, this handoff, the latest five commits,
  `App.xaml`, `MainWindow.xaml`, localization wiring, and the relevant code-behind
  state transitions were reviewed.
- Design read: dense Windows battery and hardware monitoring for laptop users,
  with a precise, quiet, instrument-like dark UI. Native WPF remains the only UI
  system and no dependency will be added.
- Dials: `DESIGN_VARIANCE 4`, `MOTION_INTENSITY 2`, `VISUAL_DENSITY 8`.
  Redesign mode is `Redesign - Preserve / targeted evolution`.
- Preserve: all six information areas, control names and event handlers, report
  and history data, measured-versus-unavailable telemetry boundaries, the shared
  physical watt scale, and semantic power colours. The historical compact-layout
  constraint remains: recover space from padding and chrome before reducing type.
- Retire: scattered one-off colours, emoji-dependent labels, weak or missing
  keyboard focus/disabled/pressed states, inconsistent radii and nested-card
  contrast, and blank data surfaces with no empty-state explanation.
- Planned design system: one cyan interaction accent; graphite neutral surfaces;
  red/green/blue/amber reserved only for real telemetry and health semantics;
  Segoe UI Variable/Segoe UI with tabular numerals for measurements; 10 px cards,
  6 px controls, and pill radii only for semantic status badges.
- No hardware/UI runtime result is claimed yet. Release build, tests, formatting,
  `git diff --check`, XAML parsing/build validation, and safe visual QA remain to
  be completed. No commit, push, release, deployment, or installed-app update is
  authorized.

### Implementation milestone

- `App.xaml` now defines one graphite instrument-dark token system, one cyan
  interaction accent, shared card/data-row/status shapes, and complete hover,
  pressed, keyboard-focus, selected, and disabled states for buttons, tabs,
  checkboxes, list rows, headers, and progress bars.
- `MainWindow.xaml` keeps the existing 1200x780 compact architecture and six
  information areas, but replaces scattered one-off surfaces with the shared
  system, gives the primary measured-power card slightly more weight, uses
  tabular numerals on live measurements and axes, and adds contextual empty
  states plus a focused report-loading surface.
- Emoji-dependent product labels were removed from the window and bilingual
  localization. Runtime dGPU/tip text follows the same rule. Visible range text
  now uses regular hyphens instead of typographic dash separators.
- New bilingual strings cover hardware-source labels, empty states, and loading
  states. Existing names, handlers, bindings, report content, history data, and
  measured/unavailable telemetry decisions remain intact.
- Validation has started; no build, test, render, or live hardware result is
  claimed at this milestone.

### Final validation

- The first Release solution build with the repository's normal self-contained
  settings and `--no-restore` failed before compilation with `NETSDK1112` because
  this local restore state lacks the .NET 10 `win-x64` runtime packs. No product
  or XAML error was reported. To validate source without downloading anything,
  the build was rerun with `SelfContained=false` and an empty
  `RuntimeIdentifier`; it passed with 0 warnings and 0 errors.
- Release tests passed 20/20. Changed-file `dotnet format
  --verify-no-changes` passed for `MainWindow.xaml.cs` and
  `Services/LocalizationService.cs` after applying its whitespace fixes.
- Both XAML files parse as XML, WPF XAML compilation passed as part of the
  Release build, `git diff --check` passed, and scans found no emoji in the
  redesigned window/runtime/localization labels and no em/en dash in visible
  C# strings.
- No live UI screenshot or hardware smoke test was performed. An installed
  monitor may already own the single-instance mutex, so launching this build
  could foreground the old installed UI and produce false evidence or disturb
  ongoing monitoring. Visual QA is therefore limited to source audit plus
  successful WPF compilation; live layout, focus appearance, and min-size
  behaviour remain unverified.
- Final working tree intentionally contains only `App.xaml`,
  `MainWindow.xaml`, `MainWindow.xaml.cs`, `Services/LocalizationService.cs`,
  and this handoff. No commit, push, release, deployment, or installed-app
  update was performed.

## 2026-08-12 v1.1.7 publication and installed update

- Published GitHub Release `v1.1.7` from `66e4f3f147fad925841a09528f8a73f9cd2d0cf6`; branch CI and tag Release succeeded. Downloaded server digests: portable EXE `352B0A73...BC9497`, ZIP `3FB557F0...82D17`, Setup `1CD18AEC...B16AA`.
- Updated the installation from `1.1.5` to `1.1.7`; installed product version is `1.1.7+66e4f3f147fad925841a09528f8a73f9cd2d0cf6`, and the process remained responsive.

## 2026-08-12 v1.1.7 optimization baseline

- Baseline was inspected before edits: clean `main` at `a76b7e3`, tracking `origin/main`, with no uncommitted diff. `AGENTS.md`, this handoff, and the latest eight commits were reviewed.
- Current scope is limited to evidence-backed removal of unused performance-counter/network/RAM work, release packaging safeguards, regression tests, and version 1.1.7. No hardware/UI behavior is to be claimed without fresh runtime evidence.

### Implementation milestone

- Global reference search proved `_diskTimeCounter`, `_diskBytesCounter`, `GetWifiThroughputKbps`, and `GetSystemRamInfo` had no consumer outside their own declarations/initializers. Their disk counter startup work, network enumeration/cache, RAM P/Invoke/struct, and unreachable helpers were removed. The consumed `_cpuCounter` and `_gpuEngineCategory` paths remain unchanged.
- Added reflection-based regression coverage fixing that boundary: only the CPU counter and GPU Engine category may remain, and the deleted network/RAM helpers must stay absent.
- Version metadata is now 1.1.7 and `.github/release-notes/v1.1.7.md` records this scope. `build-release.ps1` now requires Inno Setup and the installer by default; portable-only developer packaging must explicitly pass `-AllowMissingInstaller`.
- The first static absence gate falsely failed because it searched the regression test's `InlineData` method-name strings as well as production source. This was a verifier-scope error, not a product/build failure; the rerun excludes `tests/**` and checks production source only.
- The first Release solution build reached the main application successfully, then the new test file failed to compile because it omitted `using Xunit;`. The missing import was added; this was a test-source compile error and no product code was changed in response.
- Full-solution `dotnet format --verify-no-changes` currently fails on pre-existing whitespace in 11 unrelated files (including `App.xaml.cs`, `MainWindow.xaml.cs`, and several model/service files); none is part of this pass. To avoid a broad unrelated rewrite, format verification is being rerun only against the changed C# production/test files. Release build already passes and all 20 tests pass.
- The first packaging run exposed an existing release-script hazard: sandboxed `dotnet publish` failed to read the user NuGet config, but PowerShell continued and packaged an old publish-directory EXE before ISCC itself was denied. `build-release.ps1` now removes the exact publish output first and explicitly fails on a non-zero `dotnet publish` exit code, so stale binaries cannot be packaged. The failed run's `dist` files are invalid and will be replaced by the next successful run.

### Final local validation and packages

- Release solution build with `--no-restore -warnaserror`: passed, 0 warnings / 0 errors.
- Tests: passed 20/20, including the new optimization contracts.
- Changed-file format verification: passed for `Services/RealTimePowerService.cs` and `tests/WinBatLens.Tests/OptimizationContractTests.cs`. Full-solution formatting remains blocked only by the pre-existing unrelated whitespace listed above.
- `git diff --check`, PowerShell parser validation, production-source dead-symbol search, exact three-artifact set, file-version check, ZIP entry/content check, and SHA-256 hashing all passed.
- `build-release.ps1` completed from a freshly deleted publish directory with .NET 10 publish and Inno Setup 6.7.3. Final unsigned artifacts:
  - `WinBatLens_v1.1.7_Portable_x64.exe`: 85,604,190 bytes, SHA-256 `C4CF465AC1AF7F12D9275D7E9C10AB56F426486090F97C67BAD691666FE45019`, file version 1.1.7.0.
  - `WinBatLens_v1.1.7_Portable_x64.zip`: 79,421,692 bytes, SHA-256 `2425EB573D5C61492122060CFDF4E4878CB7236F30E02A290B6B55F016A84A9D`; contains `WinBatLens.exe`, `README.md`, and `LICENSE`, and the packaged README names all 1.1.7 assets and the final 20/20 test badge.
  - `WinBatLens_v1.1.7_Setup_x64.exe`: 80,148,307 bytes, SHA-256 `27D5CA41E5BACCC99B8A7521D6C318D45D5DF8CAAD2FFA616CA07E72A28CA03A`, product version 1.1.7.
- No fresh live battery/GPU/UI/startup test was performed, so existing monitoring behavior is supported by unchanged consumed paths plus build/tests, not claimed as new hardware/UI evidence. No commit, push, tag, release, branch mutation, or installed-app update was performed by this workstream.

## Public Documentation Refresh (2026-08-10)

Updated `README.md` to a comprehensive, professional, user-facing Traditional
Chinese document matching v1.1.6 capabilities. Replaced old change-log dumps with
clear feature highlights (honest battery health metrics, real-time power with
unified-scale waveform, charger deficit detection, 0-100% voltage history curve,
sub-watt tray icon, zero fabricated metrics), UI walkthrough, release download
table (Setup, Portable EXE, ZIP), system requirements, architecture overview, and
developer build instructions.

## v1.1.6: battery voltage history by percentage (2026-08-05)

Added a battery voltage history feature. The monitor records a real
battery-driver voltage only when the integer battery percentage changes; the
same percentage is ignored on subsequent one-second polls. The first
observation seeds a percentage that has no prior record, while a percentage
seen again after the battery moves is aggregated as another change event.

`BatteryVoltageHistoryService` persists per-percentage average/minimum/maximum
voltage, event count, and last timestamp in the user's LocalAppData. The new
Battery Voltage History tab plots the observed 0-100% curve, leaves gaps for
unmeasured percentages, and includes an exact-value table plus clear action.
The chart never uses `RealTimePowerState.BatteryVoltageV` when
`IsVoltageMeasured` is false, because that state can carry an internal nominal
voltage used only for power math.

Shipped together with the sub-watt tray icon fix below as **v1.1.6**; release
notes are in `.github/release-notes/v1.1.6.md`.

### Review pass before release

Four defects were found and fixed in the new tab before publication, all in
presentation rather than in the recorded measurements:

1. **The vertical gridlines did not line up with the data.** They were drawn
   across the whole container in tenths (`width/10*i`), but the curve is
   plotted into an inset area (`plotLeft = 44`, `plotRight = 8`) that leaves
   room for the Y-axis labels. `DrawVoltageChartGridlines` now takes
   `plotLeft`/`plotWidth` and draws `i = 0..10` across the plot area, so a
   gridline sits exactly under the percentage it marks and the plot's own
   0%/100% edges are visible.
2. **The 25% and 75% X-axis labels were in the wrong place.** Five equal
   columns with the outer two edge-aligned put their centres at 30% and 70%.
   The end columns are now `0.5*`, which lands every label on its true
   position.
3. **`LastRecordedAt` was bound raw**, so the column rendered a
   culture-dependent `DateTime.ToString()` instead of the app's
   `yyyy-MM-dd HH:mm:ss` convention. A `LastRecordedAtText` property was added
   (and change-notified from `AddSample`) to match `PowerHistoryRecord`.
4. **The XAML placeholder text and the samples-column header disagreed with
   the localization strings** they are overwritten with at runtime — the header
   said 樣本數 where the string is 變化次數, which is the more accurate name for
   what is counted.

Validation after the fixes: Debug and Release solution builds passed with
`-warnaserror` at 0 warnings / 0 errors, `dotnet test` passed 17/17, and
`git diff --check` passed.

### Published

PR #9 passed the `build-test` CI job and was merged to `main` as `96162b0`;
its branch was deleted on both sides, so only `main` remains locally and on
`origin`. Tag `v1.1.6` triggered Release workflow run `31007842363`, which
published the normal (non-prerelease) release at
`https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v1.1.6`.

The runner built the assets, so these are the authoritative hashes:

- `WinBatLens_v1.1.6_Portable_x64.exe` (85,605,398 bytes): SHA-256
  `f32153d3865f585da70d0d9956bdcf1ca65a574f482873563bc196dbe3ba1150`
- `WinBatLens_v1.1.6_Portable_x64.zip` (79,666,324 bytes): SHA-256
  `e5f8d1ed17ed7be6fbbfb54af508756c76da3140d527d82f17a775989fa6c948`
- `WinBatLens_v1.1.6_Setup_x64.exe` (80,147,082 bytes): SHA-256
  `edcc950f19373ba0c30bd936a16c49dcd1c4b0b0b059c4fd7310bc6120440aca`

The executables are unsigned, the repository's standing distribution
limitation. **Not verified on hardware:** the 0–100% voltage curve needs a full
discharge cycle to fill in, so only the empty-data and axis behaviour were
exercised.

## v1.1.5 release and publication (2026-08-05)

The post-v1.1.4 background-startup and comprehensive audit changes are being
published as v1.1.5. The project version is 1.1.5 and the release notes are in
`.github/release-notes/v1.1.5.md`.

The intended release scope is the complete existing working-tree change set:
background startup, tray warmup/idle behavior, removal of unsupported or dead
telemetry work, timeout cleanup, cross-build duplicate-launch discovery,
parser coverage, and related documentation/comments. No unrelated changes were
found in the current diff. GitHub CLI authentication is valid in the host
network context. Local validation passed: Debug and Release builds with
`--no-restore -warnaserror` completed with 0 warnings/errors, the parser suite
passed 5/5, and `git diff --check` passed. `build-release.ps1` generated all
three assets; they are unsigned by design in this environment:

- `WinBatLens_v1.1.5_Portable_x64.exe`: SHA-256
  `4EC0100C5A33479896D96ADE147A946FEC0FA3F299A58B89BB1B9AA3C162B3C9`
- `WinBatLens_v1.1.5_Portable_x64.zip`: SHA-256
  `458CA504049B48A10A982F95FDB136E37425BBE039B2D7D146263E5D04C9D525`
- `WinBatLens_v1.1.5_Setup_x64.exe`: SHA-256
  `B4F5C013BA3F6CEAF1D1E917C068304A2CD993E3CB8FE90A2A830DAFA4DDA4B9`

The ZIP contains `WinBatLens.exe`, `README.md`, and `LICENSE`. PR #8 was merged
to `main` at `c9fdbed`, tag `v1.1.5` triggered Release workflow run
`30962533960`, and the normal GitHub Release is published at
`https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v1.1.5`.

The GitHub runner rebuilt the release assets, so the authoritative downloaded
asset hashes are:

- `WinBatLens_v1.1.5_Portable_x64.exe`: SHA-256
  `1c8e0757439a0bde196149022bf048f6f7faf91574ff5496d640a07abaf798c9`
- `WinBatLens_v1.1.5_Portable_x64.zip`: SHA-256
  `1cdd0edf0908228021ef1ae34e0beec903c670fab2dc4b72ca889d16d6b35d2a`
- `WinBatLens_v1.1.5_Setup_x64.exe`: SHA-256
  `c66ca8fe3e8928240917a29d4df8a4364c2b1a3fe571fe443244fd973164cd76`

## Sub-watt tray icon power display (2026-08-05)

`DynamicTrayIconService` previously rounded every measured charge/discharge
rate to an integer before drawing it. A real rate between 0.1W and 0.9W was
therefore rendered as `0`, hiding the fact that power was flowing. The shared
`FormatWattageForIcon` formatter now keeps one decimal place below 1W while
preserving the existing integer and `99+` display rules at higher values.

Added `TrayIconPowerFormattingTests` covering sub-watt, whole-watt, and
overflow formatting. Released as part of v1.1.6.

## v1.1.4 released (latest)

`main` had diverged: the version-display / duplicate-launch work sat locally
while the v1.1.3 perf pass and the release pipeline landed on the remote. Merged
both ways and published as **v1.1.4, a normal (non-prerelease) release**.

Two merge conflicts, both resolved in favour of the local single-source rule —
the version now lives in `WinBatLens.csproj` alone, so the hard-coded
`$Version = "1.1.3"` in `build-release.ps1` and `#define MyAppVersion` in
`installer/WinBatLens.iss` are gone for good. **`.github/workflows/release.yml`
had to change with them**: its "verify tag matches project version" step used to
regex those two literals out of the script and the .iss, which no longer exist —
it would have thrown on `.Matches[0]` and failed every release. It now reads
`<Version>` from the csproj and compares it against the tag, nothing else.

v1.1.3's four unverified items were checked on this machine against the shipped
portable EXE, read out of the running app's UI Automation tree (probe scripts in
the session scratchpad):

| item | result |
|---|---|
| battery voltage / current | 15.83 V ｜ 1.38 A |
| charge/discharge wattage | +21.8 W measured, Wh and time-to-full agree |
| dGPU power | RTX 3060 Laptop 9.8 W idle, moved to 12.8 W across reads |
| tray → restore | working set 43.8 → 79 MB, values resume at 1 Hz |
| waveform | three series on the shared 35 W scale, axis labels rendered |

Only "dGPU load % tracks load" was left at idle (0.0%); no 3D load was applied.

Duplicate-launch handling verified end to end: instance A hidden to tray
(hwnd 0, 43.8 MB), launching the same EXE again exits with code 0 and A's window
returns (`WindowVisualState.Normal`, on screen), one process left.

**Trap for the next session:** `Get-Process WinBatLens` finds nothing when the
portable build is running — the process takes its name from the file, which is
`WinBatLens_v1.1.4_Portable_x64.exe`. Two probes concluded "the app killed
itself" on that basis when the instance was alive the whole time and later
launches were correctly stepping aside. Match on `Win32_Process` `Name like
'%WinBat%'` instead. `SingleInstanceService.FindRunningInstance` now matches
the `WinBatLens` process-name prefix instead of only the current executable
name, so installed and portable launches can find each other while sharing the
mutex.

## Background Windows startup (2026-08-05)

The current task is to keep a Windows-started monitor in the background instead
of briefly opening the dashboard. `StartupService.SetAutoStart(true)` now writes
the per-user Run value as `"<exe>" --background`, and the Inno Setup autostart
entry uses the same argument. `MainWindow` detects that argument, initializes
the tray icon, hides the window during `Loaded`, and suppresses the first tray
balloon for this launch. Manual launches without the argument still open the
dashboard normally.

An existing pre-change Run value cannot identify whether the current launch
came from Windows startup or a manual shortcut, so users with that old value
must toggle auto-start off and on once (or reinstall with the autostart task)
to write the new argument.

Code changed: `Services/StartupService.cs`, `MainWindow.xaml.cs`, and
`installer/WinBatLens.iss`.

Verification: Debug and Release builds passed with `-warnaserror` and no
warnings/errors; the existing four parser tests passed. `git diff --check`
also passed. Inno Setup (`ISCC`) is not installed in this environment, and a
live `--background` startup smoke test was intentionally not run because an
already-running installed WinBat Lens instance owns the single-instance mutex;
terminating it would risk interrupting the user's monitor.

## Comprehensive code audit started (2026-08-05)

The working tree already contained the background-startup changes above; they
remain in place and are not being discarded. Baseline verification before the
audit: `dotnet build WinBatLens.csproj -c Debug -warnaserror` passed with 0
warnings/errors, and the parser test project passed 4/4.

Confirmed audit targets for the current pass:
- `RealTimePowerService` still calculated RAM, disk, network and legacy GPU
  values that no control or history record consumes; these are dead per-tick
  work and will be removed rather than left as misleading data fields.
- Native RAM-read failure still returned a hard-coded 8/16 GB pair; this must
  become an unavailable result, never a fabricated measurement.
- Battery metadata retried every tick on no-battery systems because an invalid
  cache bypassed the refresh interval; invalid battery-temperature replies also
  never reached the failure threshold.
- `SingleInstanceService` searched only the exact current process name, so an
  installed `WinBatLens.exe` and a portable `WinBatLens_v...exe` could share the
  mutex while version/foreground handoff discovery failed.
- Timed-out `powercfg` runs could leave temporary report files, and dynamic tray
  HICON ownership/cleanup needs a safer explicit lifetime.

Audit implementation and verification completed: the dead RAM/disk/network/
legacy-GPU/load calculations and their unused model fields were removed; RAM
failure no longer fabricates 8/16 GB; battery metadata and invalid-temperature
polling are throttled/failure-counted correctly; portable/installed process
names are matched safely; timed-out `powercfg` reports are cleaned up; tray
HICON handles and sensor shutdown have explicit cleanup; UI refreshes no longer
append duplicate history samples; charger deficit is shown as a warning; and
health is left unmeasured when the report lacks full-charge capacity. Debug and
Release builds both pass with `-warnaserror` and 0 warnings/errors, the parser
test suite passes 5/5, and `git diff --check` reports no errors. Inno Setup is
still unavailable in this environment, and no live hardware/UI smoke test was
run during this pass.

## Branch consolidation (2026-08-05)

After refreshing `origin`, `codex/v1.1.5-release` was confirmed to have no
commits outside `main`; `main` already contained its release commit via the
`c9fdbed` merge. The local and `origin` copies of that already-merged branch
were deleted. Only `main` remains locally and on `origin`. The battery-voltage
history and sub-watt tray-formatting changes in the working tree remain
uncommitted and were preserved.

## Complete Traditional Chinese XML Documentation Pass (2026-08-05)

Added comprehensive Traditional Chinese XML doc comments (`/// <summary>`, `<param>`, `<returns>`) and inline explanatory notes across all project files:
- **Models**: `BatteryReportData.cs`, `GpuInfo.cs`, `PowerHistoryRecord.cs`
- **Services**: `AppInfo.cs`, `BatteryReportParser.cs`, `DxgiAdapterService.cs`, `DynamicTrayIconService.cs`, `GpuInfoService.cs`, `HardwareSensorService.cs`, `LocalizationService.cs`, `PowerCfgService.cs`, `PowerSupplyService.cs`, `RealTimePowerHistoryService.cs`, `RealTimePowerService.cs`, `SingleInstanceService.cs`, `StartupService.cs`
- **UI & Converters**: `App.xaml.cs`, `HealthGradeBrushConverter.cs`, `MainWindow.xaml.cs`
- **Scripts & Tests**: `build-release.ps1`, `tests/WinBatLens.Tests/BatteryReportParserTests.cs`

Verification: `dotnet build -c Debug -warnaserror` succeeds with 0 errors and 0 warnings. `dotnet test` passes all 5/5 unit tests cleanly.


## v1.1.3 release pipeline

Release artifacts are now built by GitHub Actions rather than only by hand.
`.github/workflows/release.yml` fires on a `v*` tag, runs the very same
`build-release.ps1` on `windows-latest` (with Inno Setup installed via choco so
the installer is never silently skipped), and attaches all three artifacts to a
GitHub Release.

Guards, because a bad release is expensive to retract:
- The tag, `build-release.ps1`, `WinBatLens.csproj` and `installer/WinBatLens.iss`
  versions must all agree, checked **before** the build starts.
- All three expected artifact filenames must exist before anything is published.
- Release notes come from `.github/release-notes/<tag>.md`, so the published
  text is reviewed in the same pull request as the code it describes.
- A release is marked pre-release when the tag carries a suffix (`v1.2.0-rc1`)
  or its notes file contains a `<!-- prerelease -->` marker. Future normal tags
  publish as normal releases; the flag is not hardcoded.

v1.1.3 itself is tagged pre-release on purpose: it is the memory/CPU pass
below, which reworks hardware-read paths that CI cannot exercise (the runner has
no battery, no discrete GPU and no GPU Engine counters). Promote it to latest
from the GitHub UI once it has been confirmed on real hardware.

Version bumped to 1.1.3 in `WinBatLens.csproj`, `build-release.ps1`,
`installer/WinBatLens.iss` and `README.md`.


## Memory + CPU optimization pass (latest)

Goal: cut what this always-on tray monitor costs per tick, in both allocations
and CPU, without changing a single number the dashboard reports. No display
behaviour changed — every reading, cadence and label is what it was.

### Per-tick hot path (`Services/RealTimePowerService.cs`)
1. **GPU Engine instance names are parsed once, not ~600 times a second.**
   The sweep used to lower-case every instance name and take two `Substring`s
   from it on every tick — roughly 1,800 throwaway strings a second, all
   identical to the previous second's. The LUID/engine-type split is now cached
   per instance name (`_gpuEngineKeys`), pruned alongside `_gpuEngineSamples`,
   and `ExtractToken` matches case-insensitively so nothing is lower-cased.
   Parsing is also deferred until an instance reports non-zero utilisation,
   which is a small minority of them.
2. **The per-adapter aggregation dictionaries are reused**, cleared in place
   rather than rebuilt: a machine has two or three adapters and a handful of
   engine types, so the same dictionaries now last the life of the process.
3. **GPU names resolved once** (`EnsureGpuNames`). The adapter list cannot
   change under a running process, but two LINQ scans with two closures ran
   every second to reach a constant answer.
4. **One battery read per tick instead of two.** `GetCurrentPowerState` already
   held a `BatteryTelemetryService.Reading`; the voltage path used to call
   `TryRead()` again, which is three more device IOCTLs. The reading is now
   handed over (`GetBatteryVoltage(bool, double)`).

### Battery IOCTLs (`Services/BatteryTelemetryService.cs`)
5. **No native allocations on the polling path.** Every struct involved is
   blittable, so `DeviceIoControl` now has typed `ref`/`out` overloads and the
   marshaller pins stack locals. That removes 6 `AllocHGlobal`/`FreeHGlobal`
   pairs, 3 `StructureToPtr` and 2 `PtrToStructure` calls per second. The
   variable-length string levels (read once per pack) still use a heap buffer.
   Struct sizes are resolved once into static fields instead of by
   `Marshal.SizeOf<T>()` on each call.

### Background sensors (`Services/HardwareSensorService.cs`)
6. **`SetIdleMode(bool)`** drops the LibreHardwareMonitor sweep from 1 s to 5 s
   while the window is hidden, matching the tray tick that consumes it. That
   sweep is the largest single piece of background CPU the app spends (~16 ms
   per sweep, measured), and while minimized four of every five were discarded.
   Called from `HideToTray`/`RestoreFromTray`; deliberately lock-free so the UI
   thread can never block on `Initialize`'s long-held lock.

### UI (`MainWindow.xaml.cs`)
7. **Tray tooltip assigned only when it changes.** `NotifyIcon.Text` is a
   `Shell_NotifyIcon` call into the shell, not a field write, and it was made
   every second regardless.
8. **Waveform point collections written in place.** Three fresh
   `PointCollection`s (180 points) were handed to the Polylines each second;
   they are now allocated once and mutated (`EnsureChartPointCapacity`).
9. **Y-axis labels rewritten only when the scale changes**, instead of five
   text assignments — each of which WPF answers with a measure and arrange
   pass — every second.
10. **Working-set trimming is growth-driven.** A blocking gen2 collection plus
    `EmptyWorkingSet` ran every 60 s forever while hidden, whether or not
    anything had accumulated; it now runs only when the managed heap has grown
    at least 8 MB since the last trim. The trim on minimize is now compacting
    (the visual tree has just been released, so it is the one moment worth it).
11. **Handle leak fixed**: `Process.GetCurrentProcess().Handle` allocated a
    `Process` object and an OS handle on every trim and disposed neither. The
    `GetCurrentProcess()` pseudo-handle needs no release.
12. `_isTrayMode` is now written with `Volatile.Write`, pairing with the
    `Volatile.Read` the polling loop already used.

### History (`Services/RealTimePowerHistoryService.cs`)
13. `AddRecord`/`ClearHistory` take the same-thread path directly when the
    caller is already on the UI thread (it always is), instead of building a
    `DispatcherOperation` for it.

### CI
- `.github/workflows/ci.yml` also builds `claude/**` branches, so this work is
  compiled and tested on `windows-latest` like `agent/**` is.

### Verification status
**Not built or run in this environment** — the session is Linux and this is a
Windows-only WPF project with no .NET SDK present. Correctness rests on review
plus the Windows CI job; the numbers above are the measurement notes already
recorded in this file for the same code paths, not fresh measurements. Someone
on Windows should run `dotnet build WinBatLens.sln -c Release -warnaserror`,
`dotnet test`, and then confirm on a live machine that the dGPU utilisation row
still tracks load and that battery voltage/temperature still read.

### Not done, deliberately
- **`InvariantGlobalization`** would drop the ICU data from the single-file
  bundle and shrink both the download and the mapped footprint noticeably, but
  it changes culture-sensitive formatting for every user and could not be
  verified here. Worth measuring on Windows before taking.
- **Replacing `PerformanceCounterCategory.ReadCategory()` with raw PDH.** That
  call is now the app's dominant allocator (~1,200 `InstanceData` objects and
  as many fresh strings per sweep on a machine with ~600 GPU Engine instances).
  `PdhGetFormattedCounterArray` would avoid the managed objects entirely, but it
  is a rewrite of the load-measurement path and not something to land unverified.


## v1.1.2 quality upgrade merged and released

The requested quality pass was committed as `94ace83` on
`agent/v1.1.2-quality`, reviewed in PR #2, and merged into `main` as
`4dc33ad49c87c74eaf1ce920de164f61497da04d`. The existing v1.1.1 branch was
reviewed and merged first through PR #1. The public v1.1.2 release is:
https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v1.1.2

The worktree was clean before this pass;
all changes below are part of the same intended v1.1.2 scope:

- `WinBatLens.csproj`, `build-release.ps1` and `installer/WinBatLens.iss` now
  target .NET 10 and version 1.1.2.
- `MainWindow.xaml.cs` no longer performs `GetCurrentPowerState()` from a
  `DispatcherTimer`. A background cancellation-aware loop reads hardware and
  dispatches completed snapshots to WPF. Visible polling remains 1 second;
  tray polling is 5 seconds; working-set trimming remains once per minute while
  hidden.
- `tests/WinBatLens.Tests` contains four parser tests covering normal parsing,
  driver overlays, mAh/mWh guards and no-battery diagnostics. The legacy
  solution includes the test project.
- `.github/workflows/ci.yml` restores, builds with `-warnaserror`, tests and
  publishes on Windows using .NET 10.
- `README.md` and `release_notes.md` now describe only measured or explicitly
  estimated values and no longer claim adapter wattage.
- `build-release.ps1` accepts `WINBAT_SIGNING_CERTIFICATE` and optional
  `WINBAT_SIGNING_PASSWORD`, signs all generated EXEs with SHA-256 plus an RFC
  3161 timestamp, and verifies them with SignTool. Without a certificate it
  completes packaging with an explicit unsigned warning.

Validation completed locally: Debug and Release solution builds pass with 0
warnings / 0 errors; all 4 parser tests pass; PowerShell syntax parses; .NET 10
single-file publish and Inno Setup v6.7.3 produce all three v1.1.2 artifacts.
Both Windows CI runs on PR #2 passed before merge. The public EXEs are
unsigned because no Authenticode certificate was provided; the GitHub Release
notes state this explicitly.

| asset | bytes | SHA-256 |
|---|---:|---|
| `WinBatLens_v1.1.2_Portable_x64.exe` | 85,571,647 | `B77EDC64BF082C8F0B6395867DF73E68D9EE970D3A7F7FF3CB4A297559EA5AC1` |
| `WinBatLens_v1.1.2_Portable_x64.zip` | 79,387,508 | `33F5C7A88AD738143DE7FBDFD46E328120C558F1DBBF6174FE67711977E1758C` |
| `WinBatLens_v1.1.2_Setup_x64.exe` | 80,116,571 | `5DE2BE07A051682F67FC1249945F50CF662BCE159931C2686FC831B08BE207AF` |

## v1.1.1 GitHub release published

The shared-scale waveform change and 1.1.1 version metadata were committed as
`a4823aaca108d6502b4f4be1e935889fb60e3d9c` on branch
`agent/unify-waveform-scale-v1.1.1`; draft PR #1 targets `main`. Annotated tag
`v1.1.1` resolves exactly to that built commit. The final public, non-prerelease
GitHub Release is the repository's latest release:
https://github.com/nojackno2-ctrl/WinBat-Lens/releases/tag/v1.1.1

`build-release.ps1` needed process-scoped `-ExecutionPolicy Bypass` because the
machine blocks scripts by default. The final package passed Release publish,
Inno Setup compilation, asset name/count, file-version, ZIP-content and an
8-second hidden startup smoke test. GitHub reported the same SHA-256 digests as
the local files:

| asset | bytes | SHA-256 |
|---|---:|---|
| `WinBatLens_v1.1.1_Portable_x64.exe` | 80,454,959 | `3B0B3513ABD37F2EB3552002FD4F7DE695416709F66E29981A6A50BDD7E8279A` |
| `WinBatLens_v1.1.1_Portable_x64.zip` | 74,454,105 | `553F082B27CB8F9F281F196FC409F86F3F146F1B0F1B4BBC5394F2BD01EDEC33` |
| `WinBatLens_v1.1.1_Setup_x64.exe` | 75,315,533 | `E60F1A7C8C730AFD9E1B49584258B72FAF4BBB450A549F1CF8A138A440C8436E` |

Both EXEs remain unsigned, the repository's known distribution limitation.
The GitHub App could not create the PR (`403 Resource not accessible by
integration`), so the authenticated `gh` fallback was used as prescribed.
After the final documentation push, local and remote branch heads matched;
`gh pr checks 1` reported no checks on the branch, so there was no remote CI run
to await or claim as passed.

## Waveform dGPU / battery shared scale (current task)

The 60-second waveform now plots discharge, charge and measured dGPU power
against one shared wattage maximum. The separate blue right-hand dGPU axis was
removed: equal wattages now always appear at equal heights, so pack draw and
dGPU draw can be compared directly. The scale retains the 35 W floor and 15%
headroom, but its peak is calculated across all three series.

Changed: `MainWindow.xaml` and `MainWindow.xaml.cs`. Debug and Release builds
both pass with 0 warnings / 0 errors. Source assertions confirm that all former
right-axis names are gone and `GpuW` is divided by the same `maxPowerW` used by
charge/discharge. Live visual QA was attempted with Windows app automation, but
launch approval timed out before the Debug executable opened; no new rendered
screenshot was obtained in this task.

## USB-C charging: what the dashboard can and cannot say (latest)

Asked to report "USB charging wattage" while the machine was running off a
USB-C charger. **The adapter's own wattage is not obtainable**, and that was
established against this hardware rather than assumed. Every avenue, and how it
closed:

| avenue | result |
|---|---|
| UCM-UCSI ACPI device (`ACPI\USBC000\0`) | present, but its two device interfaces (`{4cedf9cf-…}`, `{ae05a169-…}`) appear nowhere in the public SDK — driver-to-driver only, no documented user-mode IOCTL |
| `BATTERY_USB_CHARGER_STATUS` (poclass.h) | carries the PD contract flag, port mA and mV — but travels in the `IOCTL_BATTERY_SET_INFORMATION` direction, pushed in by a Charging Arbitration Driver this class of laptop does not have. No matching query level exists |
| `POWER_ADAPTER_STATUS.MaxOutputPower` | the rated wattage, but batclass.h exposes it only through a **kernel-mode** adapter miniclass callback. The generic Microsoft AC Adapter driver on `ACPI\ACPI0003` does not provide it |
| battery Customized I/O (`IOCTL_QUERY_CUSTOMIZED_IO_CAPABILITIES`) | the OEM escape hatch. Answers `SupportedInputs = 0`, `SupportedOutputs = 0` — nothing exposed |
| ASUS ATK WMI (`AsusAtkWmi_WMNB`, `DSTS`) | knows the charge source on a ROG machine, but every query is access-denied unelevated, and this app runs unelevated by design |

So no adapter figure is shown anywhere, consistent with the rest of the
dashboard: an unobtainable number is left out, not estimated.

### What was added instead — both measured

**1. `PowerSupplyService` — `Windows.System.Power.PowerManager.PowerSupplyStatus`.**
The one documented, unelevated thing Windows will say about the *supply* rather
than the pack: `Adequate` / `Inadequate` / `NotPresent`. `Inadequate` is exactly
the under-powered-PD-charger case.

Reached by **raw WinRT activation** (one IID, one vtable slot) rather than the
C# projection on purpose: the projection needs a `net8.0-windows10.0.x` target,
which drags the SDK projection assembly into a single-file bundle whose size and
cold-start time this project measures and tunes. Measured cost of a read:
**0.022 us**, so it is taken fresh every tick with no caching. Verified by
compiling the real shipping file into a harness and driving it exactly as the
app does — activate on a background warmup thread, read from an STA thread.

**2. Plugged in and still discharging is no longer invisible.**
This was a real bug. `RealTimePowerService` only ever read a discharge rate when
`!IsAcOnline`, so a charger that cannot keep up — the pack draining *while the
cable is in* — fell into the "on AC, battery idle" branch and rendered as
`-- W` / "市電直供 | 電池未充放電". That is the single most useful number when
charging over USB-C, and the app was hiding it.

Now `IsChargerDeficit` is set, the shortfall is reported as a measured
`DischargeRateW`, and it flows through consistently: the headline number, the
badge (rose — the pack really is being spent, so green would be a lie), the
60-second chart's discharge trace, the tray icon digits and the tray tooltip.
Time-remaining in that state comes from pack energy over the measured deficit.
`BatteryCurrentA` also follows the real direction of flow now, instead of
assuming AC means charging.

Colour discipline from the previous commit is preserved: rose = power leaving
the pack, emerald = charging, amber = the supply warning (a caution, not a rate).

## The 1-second tick cost a third of a CPU core

Measured on this machine, window open, steady state: **374 ms of CPU per
second — 37.4% of one core, burned continuously by a battery monitor.** It is
now **30 ms/s (3.0%)**, a ~12x cut, with no change to a single displayed value.

### Where it went: one PerformanceCounter per GPU Engine instance

`RealTimePowerService.GetDualGpuUsage` held a `PerformanceCounter` per GPU
Engine instance and called `NextValue()` on each one, every tick. Every such
call re-reads the *whole* category's performance data block, so the loop was
quadratic in the instance count — and Windows exposes one GPU Engine instance
per process per engine type. **This machine has ~600.**

| per tick | wall | CPU |
|---|---|---|
| old: `GetInstanceNames()` + ~600 x `NextValue()` | 354-925 ms | 354-925 ms |
| new: 1 x `ReadCategory()` | 1-7 ms | ~0-30 ms |

`ReadCategory()` takes one snapshot of every instance in a single pass.
The per-instance rate is then computed from the previous tick's raw sample with
`CounterSampleCalculator.ComputeCounterValue`, which is exactly what
`NextValue()` was doing internally — so the cached `PerformanceCounter` objects
became a `Dictionary<string, CounterSample>` of last tick's raw samples. The
"two samples over an interval or the value is always 0" constraint that the old
cache existed to satisfy is unchanged; only the thing being cached moved.

Verified rather than assumed: both implementations were run against the same
category over the same intervals and compared per adapter, per engine type.
Same adapters, same engine types, agreement within 0.35 percentage points
(pure sampling noise — the two reads cannot be simultaneous). Driving the real
shipping method afterwards showed the dGPU tracking a live load through 0.4%,
16.5%, 33.2%, so nothing is stuck at zero.

Worth knowing: this was running on the **UI thread**, in `DispatcherTimer.Tick`.
The 1-second timer could not always finish its own tick.

Counter names come back localised on some systems, so the English
`"Utilization Percentage"` key is a preference with a substring search behind
it, and a missing counter reports 0% rather than a guess.

### And: sweeping sensors nothing reads

`HardwareSensorService` polled the CPU, dGPU, iGPU and battery once a second.
Only `DgpuPackageW` and `BatteryVoltageV` are ever read by anything — grep the
solution and `CpuPackageW`, `CpuTempC` and `IgpuPackageW` had no consumer at
all. `IHardware.Update()` is not free (measured, per sweep: dGPU 15.6 ms of CPU,
iGPU 6.2 ms, CPU 3.1 ms, battery 0.0 ms), so those were ~9 ms/s of pure waste.
The dead properties are gone along with the sweeps.

The CPU group is now also off in the `Computer` config. It is the part that
loads the ring-0 driver, and RAPL reads 0 W unelevated here anyway — the UI has
not reported CPU package power since the linear estimate was removed. Side
benefit: **`Computer.Open()` went from 934 ms to 248 ms**, off the warmup
thread, and the process no longer loads a kernel driver.

Both configurations were opened side by side to confirm the two values that
matter are identical with the CPU group disabled: GPU Package 23.3 W / 25.9 W
(live load), battery voltage 15.83 V in both.

### Still on the table

- The 1 Hz sensor sweep (~16 ms/s) is the largest single item left. It could
  drop to 2 s while minimized to the tray, at the cost of halving the
  resolution of the history the app records while hidden — a product call, not
  a performance one, so it was left alone.
- First call to `GetDualGpuUsage` still costs ~1 s (DXGI enumeration plus the
  cold registry blob). That already happens on the warmup thread via
  `RealTimePowerService.Initialize()`, never on the first UI tick.

## IOCTL_BATTERY_QUERY_INFORMATION: the third battery IOCTL

`BatteryTelemetryService` only ever used two of the battery class driver's
IOCTLs — `QUERY_TAG` and `QUERY_STATUS`. `QUERY_INFORMATION` was untouched, and
it holds most of what the driver knows. It is now wired in, along with the
`Capacity` field of `BATTERY_STATUS`, which was being read into the struct and
then thrown away.

Everything here is a direct device IOCTL on the handle the service already
holds: no elevation, no WMI, no COM.

### What this machine actually reports (ASUS ROG, unelevated)

| level | result |
|---|---|
| `BatteryInformation` — design/full capacity | ✅ 75,998 / **56,032** mWh |
| `BatteryInformation` — chemistry | ✅ `LIon` |
| `BatteryInformation` — cycle count | ❌ 0, firmware does not keep the tally |
| `BatteryDeviceName` / `BatteryManufactureName` | ✅ `ASUS Battery` / `ASUSTeK` |
| `BatteryManufactureDate` | ❌ not implemented |
| `BatteryTemperature` | ❌ not implemented |
| `BatteryEstimatedTime` | ❌ unknown on AC (untested on battery) |
| `BATTERY_STATUS.Capacity` | ✅ 56,032 mWh, real resolution |

`BatteryUniqueID` (level 7) is deliberately **not** queried: this firmware
answers with `ASUSTeKASUS Battery`, its manufacturer and device name
concatenated rather than a serial number, and nothing in the UI wants it.

Levels that fail three times in a row are given up on (`MaxLevelFailures`), so
an unimplemented one costs three IOCTLs at start-up and nothing afterwards.
The counters and the cached pack info reset on device re-open, since a
different pack may implement a different set. Pack information is re-read once
a minute (`PackInfoRefreshMs`) because capacities and cycle count drift over
hours; the strings and the manufacture date are carried over rather than
re-queried, as those never change for a given pack.

### The report's capacities were stale, and the driver's are not

The full-charge capacity in the powercfg report is a snapshot Windows logged
earlier. Measured side by side: **report 55,969 mWh, driver 56,032 mWh.**
`BatteryReportParser.Parse` now takes an optional `PackInfo` and prefers the
driver's figures, which moved the health score from 73.6% to 73.7% and the
capacity loss from 20,029 to 19,966 mWh. It also means a machine whose report
is empty or unparseable still gets a real health score instead of being
reported as having no battery at all.

Two guards on the overlay: a `BATTERY_CAPACITY_RELATIVE` pack reports
capacities in its own arbitrary units, and a report in mAh cannot be mixed with
the driver's mWh — in both cases the report's own numbers are left alone. And
`BtnOpenReport_Click` passes **no** pack info, because a hand-picked HTML report
may well come from another machine, where this machine's pack would be
describing someone else's battery.

### A hard-coded 56 Wh pack size is gone

Time-to-full was `(100 - percent) / 100 * 56.0 / chargeRate` — this laptop's
capacity baked into the formula and wrong on every other machine. It is now
`(FullChargedCapacity - Capacity) / chargeRate`, both terms measured.

Remaining runtime gained two fallbacks behind Windows' own forecast, which
reports nothing for the first minute or so after unplugging and used to leave
the card stuck on "估算中...": the driver's `BatteryEstimatedTime`, then
remaining watt-hours over the present draw. The second is arithmetic on two
pack measurements, not a utilisation curve.

State of charge now comes from `Capacity / FullChargedCapacity` where it used
to be an integer percentage from `GetSystemPowerStatus`, so a charge limit that
stops at 95% reads as 95.0% rather than being rounded into "full".

### Temperature, honestly this time

An earlier version displayed the CPU thermal zone as the battery's temperature
(see the v1.0.3 notes below). `BatteryTemperature` is the pack's own sensor and
is now read properly — converted from tenths of a degree Kelvin, with values
outside -40..80 °C rejected, since firmware that does not really implement the
level tends to answer 0 and would otherwise render as a plausible -273 °C.

**This machine does not implement it.** The code stays because it is correct
and nearly free on hardware that does. Nothing shows a permanent "--": the
telemetry card's subtitle carries the temperature when it exists and says
"此電池未回報溫度" when it does not. Same rule for the manufacture-date row and
the new energy row — both hide themselves rather than occupying the UI with
placeholders.

### UI

- **Specs card**: a 出廠日期 row (date plus age in years), collapsed unless the
  driver supplies one. Design/full capacity, chemistry and cycle count now fall
  back to (in fact prefer) driver values. Cycle count was hard-coded Chinese
  "次" even in English mode; localised.
- **Remaining-time card**: the level line appends real energy —
  `目前電池剩餘電量: 100% · 56.0 / 56.0 Wh`.
- **Telemetry card**: subtitle now states where the voltage came from, and
  carries pack temperature when available.
- **Hardware breakdown**: new 電池蓄電量 row — `56.0 / 56.0 Wh`, `真實 SoC
  100.0%`, subtitle `滿電 56.0 / 76.0 Wh，健康度 73.7%`. The neighbouring
  telemetry row's subtitle claimed "WMI & ACPI"; voltage comes from the IOCTL,
  so it now says so.
- **Diagnostics**: a blank cycle count now gets an explicit item saying the
  firmware does not implement the field rather than that the read failed, and a
  battery-age item appears when the manufacture date exists.

### Verification

Values above were read from a probe project compiling `BatteryTelemetryService`,
`BatteryReportParser` and the models directly, and the rendered UI text was read
out of the running app's UI Automation tree. **Not exercised on this hardware:**
the charge-time formula and both runtime fallbacks need the machine on battery
or charging; their inputs are all confirmed readable.

### Two fixes that came out of looking at the running app

**The chart briefly used independent battery and dGPU axes.** That made small
battery changes easier to see beside a heavily loaded GPU, but identical chart
heights represented different wattages and could not be compared directly. Per
the latest product decision, discharge, charge and dGPU are back on one shared
W axis. A high peak may make a smaller trace flatter, but its height now always
has one unambiguous wattage meaning.

**Whole-number health percentages did not line up.** `CapacityHistoryItem.
HealthPercent` is a double, so 74.0 rendered as `74` in a column of `73.6`s. The
binding now carries `StringFormat={}{0:F1}`.

## Compact UI pass (on top of v1.0.8)

The dashboard was sized for a much larger window than it needed. Shrunk it to
**1200x780** (was 1380x960; minimum 980x620, was 1060x800) by taking the space
out of padding, margins and corner radii rather than out of type.

The constraint given was that text must stay legible, so nothing is smaller than
11px, and several previously-tiny labels were made **larger**: the health-%
badges in the capacity table (9/10px -> 10/11px), the report timestamp (10 ->
11px) and the header subtitle (10 -> 11px). Body text sits at 12px, card titles
at 13px. What actually shrank: card padding 16 -> 11,9; card gaps 16 -> 9; outer
window margin 18 -> 10; right-panel padding 20 -> 12; health ring 115 -> 84px;
chart 160 -> 136px tall; button padding 16,8 -> 11,5; tab padding 14,10 -> 10,6.

Two structural fixes came out of it:

**The sidebar could not align with the right panel.** It was a `StackPanel`
inside a `ScrollViewer`, so its height was whatever the three cards summed to —
unrelated to the right panel's height, which stretches. The bottom edges never
matched and the last history row was clipped mid-row. The sidebar is now a
3-row `Grid` (`Auto` / `Auto` / `*`) with the capacity-history card in the `*`
row, so it fills the leftover height and both columns end on the same line. The
card's inner `MaxHeight="164"` went away with it; the list now grows with the
window.

**powercfg embeds newlines in date ranges.** `StripTags` only did `.Trim()`, so
the interior newline in

```
<td class="dateTime">2026-07-12
      - 2026-07-19</td>
```

survived into the cell text and a `TextBlock` rendered it as two lines, with the
second line clipped by the column width. `StripTags` now collapses every
whitespace run to a single space. This is shared by every parsed field, so all
of them are normalised, and `ExtractNumber` strips non-digits anyway.

Worth knowing for anyone confused by that first row: **powercfg keeps only the
last 7 days at daily granularity and merges everything older into one aggregated
row.** Verified by diffing two reports from consecutive days — 07-25's report
listed 07-12, 07-13, 07-14 ... individually; 07-26's report collapsed 07-12 to
07-19 into a single row reading 55,950 mWh, which is not any single day's value
(those were 55,811 / 55,929 / 55,969). The exact averaging powercfg uses is
undocumented and was not reverse-engineered. The range row will keep growing;
the daily rows stay a rolling 7.

The capacity table's header and data grids are now width-matched on purpose: the
data list's scrollbar is pinned visible and the header carries a 17px right
margin (`SystemParameters.VerticalScrollBarWidth`), so both grids get the same
305px and the columns line up in every state. Previously the header shifted by
the scrollbar width whenever the list happened to scroll.

Sizing note for future edits: the right panel's tab strip needs ~750px. At a
1200px window that leaves the sidebar about 20px of room to grow before the tabs
wrap — widen the window at the same time if the sidebar needs more.

## The palette, second pass (v1.0.9)

v1.0.8 (below) made each concept use one colour, but the colours themselves were
arbitrary — amber for discharge, cyan for the dGPU — and half the dashboard was
outside the rule: the hardware rows, the runtime estimate and the health card
were painted whatever looked good when they were written. So the page still had
green meaning "charging" in one card and "power plan" in another, and a pack at
73.6% health wore the same green ring as one at 100%.

The rule now is **what the colour means, not what it labels**:

| colour | meaning | where |
|---|---|---|
| red `#F43F5E` | spending power | discharge headline + badge, discharge line/legend, V\|A while draining, performance power plan, dGPU under load, tray icon |
| green `#10B981` | gaining or saving power | charge headline + badge, charge line/legend, V\|A while charging, saver power plan, idle dGPU, tray icon |
| blue `#3B82F6` | the dGPU series | chart line, legend, the dGPU row's wattage |
| amber `#F59E0B` | a battery figure that is neither | stored energy, runtime estimate, balanced power plan, pack idle on AC |

Defined once as `PowerDischarge` / `PowerCharge` / `PowerGpu` / `PowerNeutral` in
`App.xaml`, and repeated as frozen brushes in `MainWindow.xaml.cs` because a
brush assigned on a timer tick cannot come from a `StaticResource` lookup — the
two lists have to be kept in step by hand.

What moved off green: the runtime estimate and the `PowrProf` power-plan row,
both of which were emerald for no reason and diluted "charging". The energy row
moved off cyan for the same reason with respect to the dGPU.

Health is graded rather than fixed: `HealthGood` / `HealthWarn` / `HealthDanger`
on the same 80% / 60% cuts `BatteryReportParser` uses for the status wording, so
the ring, the number, the badge and the label can never disagree. Per-row grading
in the capacity-history list goes through `HealthGradeBrushConverter`
(`ConverterParameter=Badge` returns the translucent pill fill).

While colouring the ring it turned out `RingHealthProgress` **had never drawn at
all**: `StrokeDashArray="360" StrokeDashOffset="360"` put the whole circle inside
the dash pattern's off half, so the only visible circle was the `#1E293B` track
behind it. It now draws a real arc — dash units are multiples of the stroke
thickness, so the 84px circle is `π × 84 / 8 ≈ 33` units and the dash is that
times the health fraction, followed by a gap long enough never to repeat. The
ellipse carries a `-90°` `RotateTransform` so the arc starts at twelve o'clock
instead of three.

## One colour per meaning (v1.0.8)

Discharge was being drawn in three different colours depending on where you
looked, and the dGPU shared a colour with it:

| surface | discharge (before) | dGPU (before) |
|---|---|---|
| headline number | amber `#F59E0B` | — |
| chart line + legend | cyan `#38BDF8` | amber `#F59E0B` |
| tray icon | red `#EF4444` | — |

So the amber in the headline and the amber line on the chart meant different
things, while the same concept changed colour three times.

Settled on **discharge = amber `#F59E0B`, charge = emerald `#10B981`, dGPU =
cyan `#38BDF8`**, applied to the headline, the chart polylines, the legend and
the tray icon. Charge was already emerald everywhere and did not move. Amber
won for discharge because the headline is the most-looked-at surface; the dGPU
took over the freed cyan.

Also removed with it: the `PolylineCpu` series and the orphaned purple legend
swatch (a `Border` with no label after its `TextBlock` was deleted earlier). The
CPU line had been pinned flat at zero since v1.0.5 removed CPU wattage. The
chart history tuple drops its `CpuW` slot, so it is now a 3-tuple.

## GPU list card removed (v1.0.7)

Removed the 「系統顯示卡清單」 card. It listed adapter name, VRAM, driver version
and driver date — inventory data, not power, and nothing else consumed it.

The cascade was larger than the card itself:

- `GpuInfo` dropped `GpuTypeTag`, `VramText`, `DriverVersion`, `DriverDate`,
  `Status` and `StatusClass`. Only `Name`, `IsDiscrete` and `VramBytes` remain —
  `VramBytes` solely because the discrete-GPU heuristic tests `>= 1 GB`.
- `GpuInfoService` no longer selects `DriverVersion`, `DriverDate`, `Status` or
  `Availability` from `Win32_VideoController`, and no longer formats a VRAM
  string or a status string.
- `RealTimePowerService.InstalledGpus` was the accessor that fed the card and is
  gone; `_cachedGpus` stays for resolving dGPU/iGPU names.
- `MainWindow.LoadGpuSpecs()` and the `GpuListTitle` localisation key are gone.

The tip box still claimed the app updates "CPU、獨顯、內顯、螢幕背光、Wi-Fi、磁碟與
記憶體功耗" every second — untrue since v1.0.6 removed those rows. Now just
「即時監測每 1 秒自動更新一次。」

## Charging shown in the headline; power-less rows removed (v1.0.6)

Two user-reported problems, the first a genuine bug I introduced in v1.0.5.

### Bug: the headline card read 0.0 W while charging at 56.1 W
The v1.0.5 refactor removed the *assignments* to `TotalSystemHardwareW` and
`AcTotalInputW` but left the fields on the model and **six UI references** to
them. Both stayed 0 forever, so on AC the main card showed `~0.0 W` and its
subtitle still carried the old v1.0.4 wording — while the subtitle's own
`電池充電 +56.1W 實測` proved a real measurement was in hand.

Fixed by deleting both fields outright and reworking the headline to show
whichever rate is actually measured:

| state | headline |
|---|---|
| charging | `+56.1 W` (emerald) |
| on battery | `-48.9 W` (red) |
| on AC, pack idle | `-- W` |

The tray icon and its tooltip had the same defect and now follow the same rule
(a slate `–` glyph when there is nothing real to show). `DynamicTrayIconService`
also keyed its redraw cache on `IsAcOnline`, which no longer determines the
colour; the key is now the drawn text **and** colour, otherwise a state change
that kept the digits would have kept a stale colour.

Card title changed from 「電池總放電 / AC 變壓器總供電功率」 to
「電池充放電功率 (實測)」 — it never showed adapter power and now never will.

### Rows without a power sensor removed from the breakdown
Per the user: components whose power cannot be detected are meaningless in a
power breakdown. Removed the CPU, iGPU, screen, Wi-Fi, disk and RAM rows
entirely. **Only the dGPU row remains**, because NVML gives it a real wattage.

Their underlying utilisation values are still collected — `SystemPowerLoadStatus`
and the history log still use CPU/dGPU load — they are simply no longer
displayed on a page about wattage. A short note now explains on-screen why each
component is absent. Section retitled to 「硬體實測功耗」.

Verified live: charging read **54.5 W** through the production service at the
time of the build.

## All estimated wattage deleted (v1.0.5)

User decision, stated plainly: *"我不要推估的東西，如果真的沒辦法抓到真實的數據
就刪掉該功能"* — no estimates; if a real value cannot be obtained, remove the
feature. Every formula-derived wattage is now gone from the codebase rather
than being shown with a disclaimer.

### Deleted outright
| removed | what it was |
|---|---|
| `CpuPowerW` | `2.5 + usage*22.5` — unreadable here (OEM owns the AMD SMU) |
| `IgpuPowerW` | `1.0 + usage*12.0` — no consumer iGPU exposes package power |
| `ScreenPowerW` | `1.0 + brightness*5.5` |
| `DiskPowerW` | `0.4 + usage*3.2` |
| `WifiPowerW` | `0.6 + throughput-scaled` |
| `RamPowerW` | `0.8 + usage*1.7` |
| `MotherboardPowerW` | hard-coded `2.5` — no data source whatsoever |
| `TotalSystemHardwareW` | the sum of the above |
| `AcTotalInputW` | `charge + total` — Windows has no adapter-input API |
| `IsCpuPowerMeasured`, `IsTotalPowerMeasured` | no longer meaningful |

The motherboard/USB **row was removed from the UI entirely** (nothing real
remained in it), as was the CPU (W) series from the waveform chart and its
legend. The hardware-breakdown rows for CPU, iGPU, screen, disk, Wi-Fi and RAM
were **kept** — their utilisation, throughput, brightness and GB figures are
genuinely measured; only the wattage line was stripped out of each.

### What still shows a wattage, and why it is trustworthy
- **Battery discharge** — `IOCTL_BATTERY_QUERY_STATUS`. Verified live at
  **48.9 W** on battery. This is the whole machine's real draw.
- **Battery charge** — same IOCTL.
- **dGPU package power** — NVML, works unelevated.

Nothing else. When no real figure exists the UI shows `-- W` and the tip text
says why, e.g. on AC with a full pack: "此狀態下沒有可量測的系統功率（變壓器輸入
功率 Windows 並未提供）".

### Consequence worth knowing
**On AC there is now no system wattage at all.** That is correct rather than a
regression: the pack passes no current, and adapter input is vendor-EC
territory. The old screen filled that gap with an invented number.

`SystemPowerLoadStatus` is now derived from utilisation thresholds only; it
previously mixed in `TotalSystemHardwareW`. The CSV export swapped its
`螢幕功耗(W)` column (an estimate) for `獨顯功耗(W)` (real NVML).

## Real battery charge/discharge power (v1.0.4)

**The app was falling back to an estimate while the battery was reporting a
real figure the whole time.** `RealTimePowerService` read
`Win32_Battery.DischargeRate` (`root\CIMV2`), which is blank on this laptop and
on many others. `root\WMI BatteryStatus` and the underlying
`IOCTL_BATTERY_QUERY_STATUS` both work fine.

### The earlier "the EC does not report rate" conclusion was wrong
Every previous check ran with `RemainingCapacity == FullChargedCapacity` and
the charger plugged in — a full pack on AC passes no current, so **0 mW was the
correct answer** and was misread as "unsupported". The tell was that the driver
returned a real `0` rather than `BATTERY_UNKNOWN_RATE` (`0x80000000`), which is
the value the spec reserves for genuine unavailability.

Confirmed by unplugging while polling:

```
21:54:24  電池  放電中   -5.51 W    idle, just unplugged
21:54:38  電池  放電中  -22.29 W
21:54:57  電池  放電中  -30.91 W
21:58:45  電池  放電中  -39.90 W    under load
21:58:51  市電  ...      0.00 W     replugged
```

### New `Services/BatteryTelemetryService.cs`
Reads the battery class driver directly over
`IOCTL_BATTERY_QUERY_STATUS` (SetupDi enumeration of
`GUID_DEVCLASS_BATTERY` → `CreateFile` → `IOCTL_BATTERY_QUERY_TAG`).

- **No elevation, no WMI/COM.** Measured **0.4 ms average / 1.2 ms max** per
  read, so unlike the WMI path it is cheap enough to poll every second on the
  UI thread. (Contrast the LibreHardwareMonitor sweep at 85–256 ms, which had
  to be moved to a background timer.)
- Returns voltage in the same call, so the separate voltage WMI query is gone.
- `IsRateKnown` distinguishes a true `0` from `BATTERY_UNKNOWN_RATE`. **Do not
  treat 0 W as failure** — that is the bug this section exists to document.
- Direction comes from the `BATTERY_CHARGING`/`BATTERY_DISCHARGING` state flags
  with `Math.Abs` on the rate, because not every driver honours the
  negative-means-discharging convention.
- Re-queries the battery tag once on failure (the tag invalidates when a pack
  is swapped) before giving up.

### On battery, the headline number is now a real measurement
`DischargeRateW` with `IsDischargeRateMeasured` set is the **whole machine's
actual power draw, measured at the pack** — no per-component estimation, and it
neatly sidesteps the Armoury-Crate-owns-the-SMU problem that makes CPU package
power unreadable (see v1.0.3). This is the app's core metric.

### Two other fabrications removed while in here
- Charging wattage fell back to hard-coded `12.5 / 28.0 / 45.0 W` chosen by
  battery percentage. Now reports `--` when unknown.
- `IsCharging` was inferred from `BatteryPercent >= 98`. Wrong on any laptop
  with a charge limit — this ASUS stops around 95%, which the old test called
  "still charging". The driver's own `BATTERY_CHARGING` flag is now used.

### AC adapter input is still an estimate, and always will be
Windows exposes no API for adapter input wattage; it is vendor-EC territory
(hence Armoury Crate can show it). It stays `charge rate + hardware estimate`
and is rendered with a leading `~`. A USB-C PD machine could read the
negotiated contract over UCSI, but this laptop uses a barrel connector.

## Real hardware sensors + temperature removal (v1.0.3)

Triggered by the user noticing WinBat Lens disagreed with Armoury Crate during
a 3DMark run. It did, and the reasons were real.

### Every wattage was a formula, not a measurement
Verified by reverse-computing the on-screen numbers from the user's screenshot:
`dGPU 3.0 + 0.869*35.0 = 33.4 W` and `CPU 2.5 + 0.184*22.5 = 6.6 W` — both
matched the display exactly. The formulas also had hard ceilings that made
correct full-load readings impossible on this class of machine:

| component | old formula | ceiling |
|---|---|---|
| CPU | `2.5 + u*22.5` | 25.0 W |
| dGPU | `3.0 + u*35.0` | **38.0 W** |
| six others | — | 30.5 W |
| **total** | | **93.5 W** |

An RTX 3060 Laptop alone runs to 115 W TGP (Armoury Crate showed 60 W at that
moment against the app's 33.4 W). Worse, the estimate reported **0 W at idle**
while `nvidia-smi` measured **18.76 W**.

### "Battery temperature" was the CPU thermal zone
`GetWmiBatteryTelemetry` read `Win32_PerfFormattedData_Counters_ThermalZone
Information` — on this machine the only zone is `\_TZ.THRM`, measured at
90.9 °C — and stored it in `BatteryTemperatureC`, which the UI labelled
"電池物理狀態 (電壓/電流/溫度)" with the subtitle "WMI & ACPI 即時電氣感測".
The screenshot showed "battery" 81.1 °C while Armoury Crate showed CPU 81 °C.
A lithium pack at 81 °C would be a fire. Real battery-temperature sources
(`MSAcpi_ThermalZoneTemperature`, `MSBatteryClass`) are inaccessible here
(access denied / general failure).

**Per the user's decision, temperature was removed entirely** — model, UI
cards, ListView column, CSV column, and both localization dictionaries. Both
thermal-zone WMI queries are gone, which also drops two per-cycle WMI calls.

### New `Services/HardwareSensorService.cs`
Wraps LibreHardwareMonitorLib 0.9.6 (this forced `System.Management` 8.0.0 →
10.0.2). Every reading is a `double?`; `null` means the machine genuinely does
not report it, and the caller falls back to the formula **and says so**.

Measured on this machine (Ryzen + RTX 3060 Laptop), unelevated:

| sensor | result |
|---|---|
| NVIDIA GPU package power | ✅ real, 11–19 W tracking (NVML is userspace) |
| GPU core / hot-spot temp | ✅ real |
| Battery pack voltage | ✅ 15.83 V |
| CPU package power | ❌ 0 W — SMU owned by Armoury Crate; elevation does not help (tested) |
| AMD iGPU power | ❌ no such sensor exists |
| Battery charge/discharge W | ❌ EC does not report it (long-standing) |

Three non-obvious things this cost, all verified by measurement:

1. **A full sweep took 85–256 ms.** That cannot sit on the 1 s UI tick. Polling
   moved to a background `System.Threading.Timer` with `Interlocked` re-entry
   guard; the UI now only reads cached fields — **0.003 ms**.
2. **Updating CPU hardware is the most expensive part of a sweep**, and is
   pointless when RAPL reports nothing, so `_cpu` is nulled after
   `IsCpuPowerAvailable` comes back false.
3. **Every `ISensor` retains a day of value history by default.** Polling ~40
   sensors at 1 Hz grew private bytes 139 → 159 MB in three minutes. Fixed by
   setting `ISensor.ValuesTimeWindow = TimeSpan.Zero` + `ClearValues()` on all
   sensors after open. Note this is on **ISensor, not Computer** — `Computer`
   has no such property in 0.9.6. Private bytes are now flat at ~139 MB and the
   tray working set trims to **23.8 MB** (better than the 26.4 MB pre-sensor
   baseline). Warm start moved only ~373 → ~383 ms because `Initialize()`
   (~1.0 s) runs on the existing warmup thread, off the first-paint path.

`MainWindow.FormatPower` renders `18.8 W (實測)` for sensor values and
`~6.6 W (推估)` for formula values, so the two can never be confused.

### Closed: CPU power cannot be read on this machine, elevated or not
The user ran the sensor probe elevated. **Elevation does not help.** On an
AMD Ryzen 9 5900HS every SMU sensor still reports zero:

```
系統管理員權限: 是 ✔
[Cpu] AMD Ryzen 9 5900HS with Radeon Graphics
    Power       Core #1..#8 (SMU) = 0.00 W
    Power       Package           = 0.00 W
    Temperature Core (Tctl/Tdie)  = 0.00 °C
[GpuNvidia] NVIDIA GeForce RTX 3060 Laptop GPU
    Power       GPU Package       = 10.84 W    <-- works fine
```

CPU *temperature* reads zero too, and it shares the SMU mailbox with power —
so this is not a privilege problem, the whole SMU channel is unreachable.
Cause confirmed by process/service enumeration: `ArmouryCrateService`,
`ArmouryCrateControlInterface` and `ASUSOptimization` are running, and ASUS's
driver takes exclusive ownership of the AMD SMU mailbox. This is the standard
reason third-party tools read zero for AMD sensors on ROG laptops — Armoury
Crate can show CPU watts precisely because it is the one holding the channel.

**Do not build an elevation path.** It was tested and does not work, and the
only workaround would be asking the user to quit their OEM software. The CPU
figure stays a clearly-labelled estimate. Probe source kept at
`scratchpad/probe/` if another machine ever needs checking.

## Icon fix + startup/installer session (v1.0.2)

### The app icon never appeared — root cause found and fixed
`app_icon.ico` was **not an ICO file**. It was a JPEG with a hand-written 22-byte
ICO header glued on the front (`00 00 01 00 01 00 ...` followed immediately by
`FF D8 FF E0 ... JFIF`). `app_icon.png` was the same JPEG with a `.png` name.
Windows could not parse either, so the exe shipped with no icon and Explorer fell
back to the generic window placeholder — exactly what the desktop shortcut showed.

Both files were regenerated from the original 1024×1024 artwork:
- `app_icon.ico` — 10 entries (16/20/24/32/40/48/64/96/128 as **32-bit BMP/DIB**
  with AND mask, plus 256 as PNG).
  **The sub-256 entries must stay DIB**: `System.Drawing.Icon.ToBitmap()` — which
  `MainWindow.InitSystemTrayIcon` uses to build the `NotifyIcon` — mis-decodes
  PNG-compressed ICO entries and renders colour noise. A first attempt using PNG
  entries for every size looked fine in Explorer but garbled through GDI+.
- `app_icon.png` — a real 256×256 PNG (used for the WPF window/taskbar icon).
- Regeneration script kept at `scratchpad/make_icon2.ps1` if the art changes.

Verified: `Icon.ExtractAssociatedIcon` on the new `dist` exe returns the battery
artwork; the old installed copy still returns the generic placeholder.

> After installing, Windows may still show the cached old icon. `ie4uinit.exe
> -show` (or a re-login) refreshes the shell icon cache.

### Startup speed
Enabled `PublishReadyToRun` + `TieredPGO`. Measured warm start to first paint
(`WaitForInputIdle`, median of 3, this machine):

| config | exe size | warm start |
|---|---|---|
| no R2R + compressed (old) | 69 MB | ~409 ms |
| **R2R + compressed (chosen)** | **73 MB** | **~373 ms** |
| R2R, uncompressed | 171 MB | ~350 ms |

Compression stays **on**: turning it off buys ~23 ms for +98 MB. `build-release.ps1`
no longer passes packaging flags on the command line — they all live in the csproj
so a plain `dotnet publish` produces an identical binary.

### Tray working set now stays trimmed
`TrimWorkingSet()` ran only once, on minimize. Measured over 4 minutes in the tray
the working set climbed straight back (52 → 119 MB) as the OS paged the app in.
`LivePowerTimer_Tick` now re-trims every 60 ticks for as long as the window is hidden.

| in tray | before | after |
|---|---|---|
| on minimize | 52.7 MB | 52.0 MB |
| +2 min | 63.3 MB | 58.3 MB |
| +4 min | **112.1 MB** | **26.4 MB** |

GDI 38 / USER ~35 / handles ~844 held flat across both runs, and private bytes
stayed ~112–137 MB — no handle or managed leak.

### Installer: Traditional Chinese + Start Menu option
- **`installer/ChineseTraditional.isl`** — Inno Setup 6 ships no Chinese language
  file, so the full translation is authored and maintained in this repo (UTF-8
  **with BOM**, `LanguageID=$0404`, `LanguageCodePage=950`, `LanguageName` written
  as `<hex>` escapes because it is read before the encoding is known). Listed
  first in `[Languages]` so it is the default; `ShowLanguageDialog=yes`.
- New **`startmenuicon`** task controls the `{group}` shortcuts;
  `DisableProgramGroupPage=yes` fixes the folder to `DefaultGroupName` so the
  choice is a single checkbox on the Tasks page rather than a whole wizard page.
- `desktopicon` no longer defaults to unchecked.
- Task/group captions moved into a per-language `[CustomMessages]` block.
- ISCC still warns `PrivilegesRequired=admin` + HKCU. That is deliberate and
  documented inline: the app's own `StartupService` reads/writes that exact
  per-user Run value, so the installer task and the in-app checkbox must agree.

### Runtime honesty: no more invented readings
Fallback constants were being displayed as if measured. Removed:
CPU 12.5%, disk 2.0%/0.5 MB-s, RAM 16/8 GB, Wi-Fi 120 kbps, temperature 36.5 °C.
`RealTimePowerState` gained `IsVoltageMeasured` / `IsTemperatureMeasured` /
`IsBrightnessMeasured`; `BatteryTelemetryText` renders `--` per-field, and the
brightness row shows `-- (無法讀取)` on panels without `WmiMonitorBrightness`.
Voltage keeps a 15.4 V nominal internally (the `I = P / V` maths needs it) but is
no longer *shown* as a reading.

### Other
- `GetWifiThroughputKbps` enumerated every NIC once per second — the heaviest
  remaining per-tick call. Now on the same `WmiRefreshMs` throttle as the WMI
  queries, reporting the average over the window.
- Tray menu, tooltip and balloon text are localized and re-label on language
  toggle (previously hard-coded Chinese).
- The minimize balloon tip now shows **once** per session instead of every time.
- CSV export escapes embedded quotes per RFC 4180.

## Startup + tray-idle optimization session
Goal: faster first paint / first tick, and near-zero work while minimized to tray.

1. **Background warmup** (`RealTimePowerService.Initialize()`, called via `Task.Run`
   in `MainWindow_Loaded` before the 1s timer starts): forces the static ctor
   (PerformanceCounters + GPU WMI enumeration), primes the GPU Engine counter
   category and all slow WMI caches off the UI thread. Previously the first
   monitoring tick paid all of this (potentially seconds) on the UI thread.
2. **`LoadGpuSpecs` reuses `RealTimePowerService.InstalledGpus`** — removed the
   duplicate `Win32_VideoController` WMI query at startup.
3. **Tray-idle short-circuit**: `UpdateLivePowerUI` returns right after updating
   tray icon/tooltip + history when `!IsVisible`; waveform history still
   accumulates but `RedrawWaveformChart` is skipped. `RestoreFromTray` calls
   `UpdateLivePowerUI()` once so the window is fresh on restore.
4. **Tray icon regeneration skipped when unchanged** (`DynamicTrayIconService`
   caches last drawn text + AC state) — most seconds the rounded wattage is
   identical, so the per-second GDI bitmap/font/icon churn is gone.
5. **WMI throttle timestamps switched `DateTime.Now` → `Environment.TickCount64`.**
6. **`PowerCfgService`**: `powercfg` is killed on the 10s timeout (was left running).
7. **Battery report parsing moved off the UI thread** (`Task.Run` in
   `RunBatteryCheckAsync`); real-exit path now stops the timer and disposes the
   tray icon in `MainWindow_Closing` (Window `Unloaded` is unreliable).
- Verified `dotnet build WinBatLens.csproj -c Debug` -> 0 warnings, 0 errors.

## Current Objective
Synchronizing codebase to GitHub repository and creating GitHub Release v1.0.1 with Installer (`Setup.exe`), Portable Single Executable (`.exe`), and Portable ZIP (`.zip`) packages.

## Power-Only Focus & Windows Power Plan Integration (latest)
- Refocused telemetry strictly on **Power Consumption ($W$)**, battery energy metrics ($V, A, W, \text{mWh}$), and Windows Power Efficiency modes.
- Added native zero-allocation Windows Power Scheme detection via `PowrProf.dll` (`PowerGetActiveScheme`, `PowerReadFriendlyName`) to display active Windows Power Plan (e.g., `Balanced`, `High Performance`, `Power Saver`, `Turbo`).
- Updated `RealTimePowerState.PowerPlanName`, `LocalizationService`, `MainWindow.xaml` (added Power Scheme row), and `MainWindow.xaml.cs`.
- Verified `dotnet build WinBatLens.csproj -c Debug` -> 0 warnings, 0 errors.

## Battery Hardware Telemetry Integration (latest)
- Added real-time **Battery Voltage ($V$)**, **Current ($A$)**, and **Temperature ($^\circ C$)** monitoring to WinBat Lens.
- Polling via cached `root\WMI:BatteryStatus` (Voltage), ACPI / $I = P / V$ derivation (Current), and `Win32_PerfFormattedData_Counters_ThermalZoneInformation` / `MSThermal_ThermalZoneTemperature` (Temperature).
- Updated models (`RealTimePowerState`, `PowerHistoryRecord`), services (`RealTimePowerService`, `RealTimePowerHistoryService`, `LocalizationService`), and WPF UI (`MainWindow.xaml`, `MainWindow.xaml.cs`).
- Dashboard top cards now feature a dedicated 3rd telemetry card, hardware power breakdown list includes a physical telemetry row, and event history log table/CSV export includes Voltage, Current, and Temp columns.
- Verified `dotnet build WinBatLens.csproj -c Debug` -> 0 warnings, 0 errors.

## Waveform Chart Unit Unification (latest)
- Unified waveform graph (60s live graph) to display all metrics using **Wattage (W)** on the same Y-axis scale.
- Changed CPU and dGPU trendlines from percentage (`%`) to power consumption in Watts (`CpuPowerW` and `DgpuPowerW`).
- Updated graph legend and localization strings from `CPU (%)` / `獨顯 (%)` to `CPU (W)` / `獨顯 (W)`.
- Verified `dotnet build WinBatLens.csproj -c Debug` -> 0 warnings, 0 errors.

## Release Packaging & Version Upgrade Session (latest)
- Added **Single Instance Mutex** (`WinBatLens_SingleInstance_Mutex`) in `App.xaml.cs`.
- Updated **Inno Setup Script** (`installer/WinBatLens.iss`):
  - Fixed `AppId={{D2B3F0E1-8E4B-4D2A-9A2C-5F1B3E7A902A}` for continuous version tracking across builds.
  - Configured `AppMutex=WinBatLens_SingleInstance_Mutex`, `UsePreviousAppDir=yes`, `UsePreviousGroup=yes`, `UsePreviousTasks=yes`, `CloseApplications=yes`.
  - Installer automatically detects existing installed version, safely shuts down background instances, updates binaries, updates registry version numbers, and preserves user preferences.
- Generated **Dist Packages** (`dist/`):
  - `WinBatLens_v1.0.1_Setup_x64.exe` (Installer Setup with in-place update support).
  - `WinBatLens_v1.0.1_Portable_x64.exe` (Standalone Portable Single Executable).
  - `WinBatLens_v1.0.1_Portable_x64.zip` (Portable ZIP archive).



## Memory optimization session (latest)
Goal: reduce the footprint of this always-on, once-per-second tray monitor.

Changes (all in `Services/RealTimePowerService.cs`, `MainWindow.xaml.cs`, `WinBatLens.csproj`):
1. **RAM stats via native `GlobalMemoryStatusEx`** instead of a per-second
   `Win32_OperatingSystem` WMI query — removes heavy COM allocation each tick.
2. **Throttled the remaining WMI queries** (brightness, charge rate, discharge
   rate) to a 4s cache (`WmiRefreshSeconds`); they change slowly. Tray wattage
   still moves each second via the hardware estimate. ~75% fewer WMI calls.
3. **Frozen, shared `SolidColorBrush`/`DoubleCollection`** in `MainWindow` —
   `UpdateLivePowerUI` + `DrawChartGridlines` no longer allocate brushes per tick.
4. **Waveform redraw** iterates the `Queue` directly (no `.ToList()`/`.Max()` LINQ each tick).
5. **GC tuning** in csproj/runtimeconfig: `Server=false`, `Concurrent=false`,
   `System.GC.ConserveMemory=5`.
6. **`EmptyWorkingSet` + `GC.Collect` on minimize-to-tray** (`TrimWorkingSet()` in
   `MainWindow.HideToTray`) — the app's dominant use case.

Measured (Release self-contained single-file, this machine):
- Steady-state visible: WS ~200–220 MB (WPF framework baseline dominates), flat over
  time (no more per-tick heap creep — the key anti-leak win).
- **Minimized to tray: WS drops ~201 MB → ~61 MB (~70% less) and stays stable.**
- Build: `dotnet build/publish WinBatLens.csproj -c Release` → 0 warnings, 0 errors.

Not yet committed at time of writing.

## Prior session: code review + reliability fixes
Verified on a live AMD iGPU + NVIDIA RTX 3060 dGPU laptop.

## Project Status
- **Build**: `dotnet build WinBatLens.csproj -c Debug` → 0 warnings, 0 errors. Launches clean (no `winbat_crash.log`).
  - NOTE: because the csproj sets `<RuntimeIdentifier>win-x64</RuntimeIdentifier>`, build output lives in `bin/Debug/net8.0-windows/win-x64/`, not `bin/Debug/net8.0-windows/`.
- **Verified working on this machine** (by replaying each underlying data source):
  - Battery %/AC (`Win32_Battery` / `GetSystemPowerStatus`), brightness (`WmiMonitorBrightness`), RAM (`Win32_OperatingSystem`), CPU/disk PerformanceCounters, GPU list (`Win32_VideoController`).
  - dGPU real-time load: GPU Engine counter LUIDs map exactly to DXGI adapter LUIDs; NVIDIA RTX 3060 correctly flagged discrete.
  - `powercfg /batteryreport` generation + regex parsing (health 74%, absent cycle-count handled). Report labels are English even on zh-TW Windows, so the parser is locale-safe.
- **Known caveat**: `Win32_Battery.ChargeRate`/`DischargeRate` return blank on this laptop, so on-screen charge/discharge wattage is an estimate from built-in formulas, not a measurement (common — many laptops' EC does not expose these).

## Fixes applied this session (not yet committed at time of writing)
1. **No-battery / desktop machines no longer show a misleading "0% critically degraded" health score.**
   - `HealthMetrics.HasBattery` flag added; `CalculateHealthMetrics` returns a neutral "無電池裝置" state when `DesignCapacity <= 0`; `GenerateDiagnostics` emits a single informational tip instead of degradation warnings; UI shows `—` for health/capacity and hides the `%` sign.
   - Verified with the real parser: desktop report → `HasBattery=false`; laptop report → 74.2% "需要注意" (no regression).
2. **DXGI LUID map no longer caches an empty result on enumeration failure.**
   - `EnsureLuidMap()` returns without caching when `DxgiAdapterService.GetAdapters()` yields 0 adapters, so a transient DXGI failure can no longer strand the dGPU at 0% for the whole session.

## Open items / suggestions (not yet done)
- **Unsigned binaries** — the biggest remaining distribution problem. SmartScreen
  shows "Windows protected your PC" on every other machine and some AV engines
  flag self-extracting single-file .NET exes. Needs a real code-signing
  certificate (OV ~US$200/yr, or EV for instant SmartScreen reputation).
- **`.git` is ~334 MB** because `publish/WinBatLens.exe` + `.pdb` were committed
  historically. `publish/` is now gitignored, but the blobs remain in history —
  shrinking it needs a history rewrite (`git filter-repo`), which rewrites SHAs.
- **The 1-second `DispatcherTimer` never stops while in the tray.** Sampling at
  1 Hz forever is what forces the repeated working-set trims. Dropping to ~5 s
  while hidden would cut background CPU ~80%; the tray wattage number would just
  update less often. Not done because it changes observable behaviour.
- **CPU package power is unavailable on ASUS ROG / AMD hardware** and stays a labelled estimate. Verified elevated: every SMU sensor reads 0 because Armoury Crate owns the SMU mailbox. Not fixable from this side — see the v1.0.3 section.
  headline wattage is still a formula estimate, not a measurement. A proper fix
  reads `IOCTL_BATTERY_QUERY_STATUS` against the battery device directly.
- **500-record history cap is memory-only** — nothing is persisted, so closing the
  app loses the log. CSV export is manual.
- **No automated tests.** Every verification in this file is a manual measurement;
  the parser (`BatteryReportParser`) in particular is regex-heavy and would
  benefit from unit tests over the two saved sample reports.

## 2026-08-13 installed software update verification

- Silently updated the current-user installation with `dist\WinBatLens_v1.1.7_Setup_x64.exe`; the elevated installer returned exit code `0` and did not request a reboot.
- Installed executable: `%LOCALAPPDATA%\Programs\WinBat Lens\WinBatLens.exe`; FileVersion `1.1.7.0`, ProductVersion `1.1.7+6c4d5b22e196ca3f17333d35f141184bbab706a9`, SHA-256 `D1477D4783758F820A6535E793B3E9F8890B3CA544C9A57F826DCBFC9772F4E7`. It is byte-for-byte identical to the current publish output.
- Verified the registered version, install location, uninstall command, project/issues/update URLs, and the Start Menu launch/uninstall shortcuts. Removed the stale duplicate English uninstall shortcut; the current localized uninstall shortcut remains valid.
- Launched the installed build with `--background`; PID `2196` reported `Responding=True`. This verifies launch and process responsiveness, not every hardware reading or UI state.
- The user's authorization in this milestone covers updating installed software; this handoff entry is not yet committed or pushed.
