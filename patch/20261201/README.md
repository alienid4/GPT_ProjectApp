# 2.004.0 升級包放在 Releases

- 下載：https://github.com/alienid4/GPT_ProjectApp/releases/tag/full-2.004.0
  - `patch_projectapp_2.004.0_202612012337.tar.gz`＋同名 `.sha256`
- 做法：下載 → 放 /tmp → `sha256sum -c patch_projectapp_2.004.0_202612012337.tar.gz.sha256` → `sh /tmp/up-patch.ksh` → 看最後一行（`OK ProjectApp <舊版> → 2.004.0` 或 `FAIL …`）。2.002.8 可直接升。
- 內容：看板新增／編輯子專案、卡片層級、專案 WBS 先選專案、匯出套用專案篩選、我的工時匯出、個人備份 .bin、積木式時程範本；資料庫遷移 0031（僅新增資料表）。

狀態：測試候選，不是正式核准；正式部署須使用者本人批准。審查由 Antigravity（Google Gemini）替補，紀錄在作者機器產生、只能核對一致性、證明力弱於 Codex 原始標頭。
