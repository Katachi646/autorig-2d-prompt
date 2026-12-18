# AutoRig-2D Prompt

**[開啟英文提示詞](PROMPT.md)** · [繁體中文使用說明](#繁體中文使用說明) · [English quick start](#quick-start)

這份提示詞可讓 Codex 從零開發一套離線 2.5D 角色建模工具。使用者從空白畫布開始，匯入自己的分層 PSD 或透明 PNG，即可自動布點、調整頭部九點姿勢，並用跨圖層筆刷微調角色動作。

工具規格涵蓋表情與口型控制、果凍物理、WebGL 即時預覽、錄影及獨立 HTML 匯出。此儲存庫只提供英文提示詞與中英文教學，不含軟體成品或角色素材。

A prompt for building an offline 2.5D character rigging editor with Codex. The editor starts with an empty canvas and uses artwork supplied by the user. This repository contains the specification only. It includes no application binary, character artwork, trained model or SDK.

## Quick start

1. Open [PROMPT.md](PROMPT.md). Click **Raw** and copy the full text, or save the file in a new workspace.
2. Paste the text into Codex, or give Codex the following instruction in the workspace containing the file.

```text
Read PROMPT.md in full and implement the blank edition in this workspace.
Start with an empty canvas. Use synthetic artwork only in tests.
Build and test the application, then report the output path and any gaps.
```

3. Review the generated code and test report. Open the generated HTML locally and check that it starts empty before importing your own layered PSD or transparent PNGs.

The specification covers automatic rigging, nine head poses, mesh placement, linked deformation, multi-layer perspective brushes, symmetry, expressions, physics, recording and project export. The target interface is Traditional Chinese. To change it, specify the desired UI language in your instruction.

**Keep artwork private.** Use a separate workspace for your own project. Exported character HTML can contain embedded textures. Do not commit personal exports or source images to a public repository.

## 繁體中文使用說明

這份英文 Prompt 可交給 Codex 開發離線 2.5D 角色建模工具。預設為繁體中文介面，啟動時畫布全空。此儲存庫只提供提示詞與說明，沒有附程式成品、角色素材或 SDK。

1. 開啟 [PROMPT.md](PROMPT.md)，按 **Raw** 複製全文貼給 Codex，或把檔案存到新的工作區。
2. 如果使用檔案，請在該工作區把以下指令交給 Codex。

```text
請完整讀取 PROMPT.md，在這個工作區實作空白版建模工具。
首次開啟時畫布必須全空。測試只用合成圖形。
請完成建置及測試，回報成品路徑與尚未完成的項目。
```

3. 檢查產生的程式碼與測試報告，開啟產生的 HTML，確認空白啟動後再匯入自己的分層 PSD 或透明 PNG。

請將個人作品存放在獨立的私人工作區。匯出的完整角色 HTML 可能包含貼圖，請勿連同公開 Prompt 一起上傳。
