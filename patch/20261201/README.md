# 2.003.0 升級包放在 Releases

- 下載：https://github.com/alienid4/GPT_ProjectApp/releases/tag/full-2.003.0
  - `patch_projectapp_2.003.0_202612011441.tar.gz`＋同名 `.sha256`
- 做法：下載 → 放 /tmp → `sha256sum -c patch_projectapp_2.003.0_202612011441.tar.gz.sha256` → `sh /tmp/up-patch.ksh` → 看最後一行（`OK ProjectApp <舊版> → 2.003.0` 或 `FAIL …`）。
- 內容：意見回饋（系統 BUG／系統許願／待解決問題、截圖、提案審核、同意人數、轉成工作、機密可見範圍）＋主管中心「使用狀況」＋右上角「本月使用時數」（心跳限流）；資料庫遷移 0030。

狀態：測試候選，不是正式核准；正式部署須使用者本人批准。審查由 Antigravity（Google Gemini）替補，紀錄在作者機器產生、只能核對一致性、證明力弱於 Codex 原始標頭。
