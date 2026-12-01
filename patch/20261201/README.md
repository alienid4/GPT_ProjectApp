# 2.002.8 升級包放在 Releases

- 下載：https://github.com/alienid4/GPT_ProjectApp/releases/tag/full-2.002.8
  - `patch_projectapp_2.002.8_202612010935.tar.gz`＋同名 `.sha256`
- 做法：下載 → 放 /tmp → `sha256sum -c patch_projectapp_2.002.8_202612010935.tar.gz.sha256` → `sh /tmp/up-patch.ksh` → 看最後一行（`OK ProjectApp <舊版> → 2.002.8` 或 `FAIL …`）。
- 內容：時程表「整張顯示」與「顯示工作細項」開關、主管／科長／工程師首頁改善、里程碑與完成率人人一致（2.002.1～2.002.8）。

狀態：測試候選，不是正式核准；正式部署須使用者本人批准。
