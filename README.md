# 元氣騎士（Soul Knight）iOS 存檔解密與修改教學

> [!TIP]
> **📖 完整圖文教學與腳本用法（Notion）**：[點此查看元氣騎士存檔解密完整教學]([https://app.notion.com/p/42b1f38eb70f8020aec2ee2e52264a67](https://feline-lillipilli-14f.notion.site/42b1f38eb70f8020aec2ee2e52264a67?source=copy_link))

> [!WARNING]
> 修改遊戲存檔與透過 iMazing 恢復應用程式資料存在存檔損毀或資料覆蓋風險，**操作前請務必完整備份手機與原始存檔**。恢復重啟後於「將此設為您的新 iPhone」畫面務必選擇 **「自訂設定 → 不傳輸 App 與資料」**。

本專案整理 iOS 裝置透過 **iMazing** 匯出《元氣騎士》應用程式存檔，並以兩種方式（基礎 `.plist` 修改＋進階 `.data` 加解密）進行存檔研究與修改的完整流程。

---

## ✨ 重點內容

- **iOS 免越獄提取與回寫存檔**：透過 iMazing 備份／恢復 `.imazingapp` 應用程式數據，並附有重啟後防誤清手機資料的關鍵步驟圖解。
- **方法一：基礎存檔修改（`.plist`）**：使用 plist Editor Pro 編輯 `com.ChillyRoom.DungeonShooter.plist`，涵蓋角色解鎖、造型皮膚、角色等級、技能、金錢（Gems）與寵物解鎖。
- **方法二：進階存檔加解密（`.data`）**：搭配 PHP 8.3 與 VS Code（`script.php` / `encrypt.php`），針對 `Documents\` 下各類加密 `.data` 檔案（如 `game.data`、`item_data.data`、`season_data.data` 等）進行解密、修改明文與重新加密回寫。
- **ID 對照與檔案結構整理**：附上角色 ID、寵物 ID、物品 ID 查詢索引與主要 `.data` 加密類型對照表。

---

## ⚠️ 免責聲明與參考來源

- 本專案內容純屬個人技術研究與檔案結構學習分享，不對任何存檔損毀、帳號異常或裝置資料遺失負責，請勿用於任何商業用途或違反服務條款之行為。
- 參考資料來源：
  - [Suto-Commune/soul_knight](https://github.com/Suto-Commune/soul_knight)
  - [Soul Knight Wiki - Characters](https://soul-knight.fandom.com/wiki/Characters)
  - [元氣騎士灰機 Wiki - 特殊數據 ID](https://yqqs.huijiwiki.com/wiki/Project:ID/特殊数据ID)
  - [neko.ink - soul-knight-data-edit](https://www.neko.ink/2023/10/10/soul-knight-data-edit/)
