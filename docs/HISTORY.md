# 版本歷史

[← 專案首頁](../README.md) · [演進重建](EVOLUTION.md) · [維護流程](MAINTENANCE.md)

本頁讓舊版程式直接連到**當時 Git commit 的完整 HTML**。提交已保存完整內容，所以目前工作目錄只維持一份正式 HTML。

## 保存範圍與可信度

| 階段 | 現況 | 入口 |
| :--- | :--- | :--- |
| **2026-12-11 原始版** | 初期的價格排序網頁與優惠資料 | [原始網頁](../archive/肯德基優惠代碼_原始_2026-12-11.html) · [來源資料](../data/README.md) |
| **Muse Artifact v1–v50** | 原始逐版 HTML 已無法取得；保留依對話與記憶整理的創作經過 | [演進紀錄（重建）](EVOLUTION.md) |
| **Muse Artifact v51–v60** | 有真正的 HTML，且十個對應 commit 的檔案雜湊已重新核對一致 | 下表 |
| **目前 GitHub 正式封存** | [根目錄的單檔 HTML](../肯德基優惠代碼.html)，目前為 Muse v60 | [直接查看](../肯德基優惠代碼.html) |

> **兩套版號**：`v51` 等數字代表 Muse 平台 Artifact 版號；HTML 內的 `v2026.12.13-18` 等為頁面發布版號。不能互相推算。

## v51～v60 ｜Git 歷史還原入口

| Artifact | 保存時間（2026-12-13，台北） | 變更 | 歷史原始碼 |
| :--- | :--- | :--- | :--- |
| **v51** | 09:34 | 油鍋換人畫面標籤位置修正 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/6b437d839121045d45f7ba36f6d68f455a3de94c/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/6b437d839121045d45f7ba36f6d68f455a3de94c) |
| **v52** | 09:38 | 油鍋抽到即入圖鑑 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/c20eac924f6b73ba4f80f5e157782d7a1d3aa808/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/c20eac924f6b73ba4f80f5e157782d7a1d3aa808) |
| **v53** | 10:11 | 油鍋保底圖鑑同步、本局防重複 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/494cabbe52407903750281c4e2867b7dc2cd0a3f/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/494cabbe52407903750281c4e2867b7dc2cd0a3f) |
| **v54** | 10:39 | 保底至 SR、強卡池及本局增益 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/bbda4c3d18b483c0fa819e928495f1e501969dd0/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/bbda4c3d18b483c0fa819e928495f1e501969dd0) |
| **v55** | 10:49 | 桌面版關閉 X 修復 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/f526e066384bc358f9c7fdb5724b1495a847dc06/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/f526e066384bc358f9c7fdb5724b1495a847dc06) |
| **v56** | 11:09 | 油鍋本局增益、復活保留與越階 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/9be0cb22cd5ec383f338dfb21416de9b503dbcf3/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/9be0cb22cd5ec383f338dfb21416de9b503dbcf3) |
| **v57** | 11:14 | 增益池加入續航 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/f3fd60f3a174d7647ccaf4ba9f321a1e90627640/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/f3fd60f3a174d7647ccaf4ba9f321a1e90627640) |
| **v58** | 11:28 | 隱藏到期優惠碼 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/70cd36eab1a7ecd8e9c32b22a7cae83e515c9b16/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/70cd36eab1a7ecd8e9c32b22a7cae83e515c9b16) |
| **v59** | 11:42 | 卡背徽章穿透正面修復 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/543e60ef823f81d3a8547a5d078f752ebf788094/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/543e60ef823f81d3a8547a5d078f752ebf788094) |
| **v60** | 11:51 | 剪貼簿與 localStorage 可靠性 | [HTML](https://github.com/HaruLerrz/kfc-coupon/blob/daa649ef6d1a622fd9778795a4dde0f5dfb8acf9/肯德基優惠代碼.html) · [commit](https://github.com/HaruLerrz/kfc-coupon/commit/daa649ef6d1a622fd9778795a4dde0f5dfb8acf9) |

每個連結指向固定的完整 Git SHA，不會隨後續的 `main` 更新而改變。這些歷史提交是在取得原始檔案後補建，**沒有假裝是 Muse 當時實際建立的 Git commit**。

## 如何取得舊版？

直接點上表的 **HTML**，在 GitHub 檔案頁面使用下載原始檔功能；或在已 Clone 的 Git 儲存庫執行：

```bash
git show <完整commit-SHA>:肯德基優惠代碼.html > old-version.html
```

請使用表格提供的完整 SHA。若是 Windows PowerShell，建議直接在 GitHub 下載，避免 Shell 輸出重新編碼。

## 下一批版本

Muse 預計每五個 Artifact 版本交付當時仍可取得的最近十版 Git 備份。由庫管理者先核對重疊版本，確認無誤再接續 GitHub 歷史。

若只收到單份 HTML，能讀出**頁尾發布版號**與檔案雜湊；Artifact 編號須有 Muse 的來源證據才能確定。請見 [交接規範](MAINTENANCE.md)。

---

[← 專案首頁](../README.md)
