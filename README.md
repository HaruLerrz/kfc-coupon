<div align="center">

# 🍗 肯德基優惠代碼

**優惠查詢 × 抽卡收藏 × 卡牌對戰 × Roguelite 爬塔**

從一份台灣肯德基優惠清單，逐漸長成可以玩的網頁小遊戲。

**[🎮 Muse 線上遊玩](https://muse.ai/s/ken-de-ji-you-hui-dai-ma-xdk7c9xs5xyxvx0r/v8u6_A8xAA7OpoMuFvpx63rZD6aeou_d18nUMSkGzHY)** · [📦 離線完整 HTML](肯德基優惠代碼.html) · [🕘 版本歷史](docs/HISTORY.md)

</div>

---

## 快速入口

| 想做的事 | 前往 |
| :--- | :--- |
| 直接查優惠、玩抽卡與爬塔 | [Muse 線上分享版](https://muse.ai/s/ken-de-ji-you-hui-dai-ma-xdk7c9xs5xyxvx0r/v8u6_A8xAA7OpoMuFvpx63rZD6aeou_d18nUMSkGzHY) |
| 下載單一 HTML 離線使用 | [肯德基優惠代碼.html](肯德基優惠代碼.html)（在 GitHub 取得原始檔） |
| 了解開發與歷史 | [版本歷史](docs/HISTORY.md) · [v1–v50 創作演進](docs/EVOLUTION.md) |
| 查詢卡片攻擊、血量與 CP 的公式 | [卡片數值與戰鬥公式](docs/GAME_MECHANICS.md) |
| 查看跨裝置進度合併、QR 與安全限制 | [多裝置同步說明](docs/SYNC.md) |
| 查詢最初的資料來源 | [歷史資料索引](data/README.md) |
| 了解接手與備份規則 | [維護與交接](docs/MAINTENANCE.md) · [品質檢查](docs/QUALITY.md) |

> Muse 分享頁面與 GitHub 版由不同流程維護，更新時間可能不同。**GitHub 根目錄目前封存發布版號為 `v2026.12.15-6`**（單檔 HTML 交付；Muse Artifact 編號待核實，上一個已核實 Artifact 為 v75）。線上分享連結為作者提供，與此處封存版不保證同步。

## 主要功能

| 找優惠 | 玩一下 |
| :--- | :--- |
| 名稱、代碼、價格搜尋 | 抽卡、十連抽與稀有度 |
| 金額、期限及 CP 排序 | 圖鑑、絕版收藏與成就 |
| 多條件篩選、預算組合 | NPC、異步對戰與 ATB |
| 複製優惠代碼 | 爬塔、事件、技能與增益（[數值詳解](docs/GAME_MECHANICS.md)） |
| 日夜介面及優惠定期更新 | [無伺服器多裝置進度同步](docs/SYNC.md) |
| 手機／桌機介面、深淺主題 | 瀏覽器本機進度與備份 |

以 **HTML、CSS、原生 JavaScript** 製作，保留單檔 HTML 的使用方式；玩家的遊戲進度保存在自己的瀏覽器。

## 版本保存原則

- **最初的網頁**：2026-12-11 的[純價格排序版](archive/肯德基優惠代碼_原始_2026-12-11.html)，以及[肯德基／必勝客的原始資料](data/README.md)。
- **v1～v50**：原始逐版 HTML 已無法取得，保留[依對話與記憶重建的演進紀錄](docs/EVOLUTION.md)。
- **已接收的歷史版本**：Muse v51～v75 的二十五份完整 HTML（其中 v66 為未發布歷史版本），另加一份頁尾 `v2026.12.15-6` 的單檔交付（Muse Artifact 編號待核實），均已保存到 Git；[各版可透過固定 commit 開啟及還原](docs/HISTORY.md)。
- **後續版本**：Muse 以 Artifact 五版一次作為交付節奏；我們依檔案內容與 Git commit 接續歷史。詳細見[交接流程](docs/MAINTENANCE.md)。

**Git SHA 是唯一可靠的程式版本識別。** 網頁頁尾發布版號供讀者辨識，Muse Artifact 編號用於來源追溯。v57／v58 曾共用相同頁尾版號，不能只靠版號推斷內容。

## 專案結構

```text
kfc-coupon/
├── README.md
├── 肯德基優惠代碼.html              # 最新已接受的單檔程式
├── docs/
│   ├── GAME_MECHANICS.md           # CP、卡片數值及戰鬥公式
│   ├── HISTORY.md                  # 固定 Git commit 版號索引
│   ├── EVOLUTION.md                # v1～v50 的重建紀錄
│   ├── MAINTENANCE.md              # Muse／GitHub 交接規範
│   ├── SYNC.md                     # 同步碼、QR 與進度合併說明
│   └── QUALITY.md                  # 回歸測試與規劃
├── data/
│   ├── README.md                   # 來源索引
│   └── 2026-12-11/                 # 初期優惠資料
└── archive/
    └── 肯德基優惠代碼_原始_2026-12-11.html  # 起點網頁
```

[**查看歷史版本列表與原始碼還原方式 →**](docs/HISTORY.md)

## 授權

由維護者有權授權的原創程式碼及相關原創技術文件採用 [MIT License](LICENSE)。優惠資料、品牌商標與其他第三方內容的權利不因本專案的 MIT 授權而轉移。詳細範圍及來源紀錄請見 [授權範圍與第三方資料](THIRD_PARTY_NOTICES.md)。

---

<sub>個人非官方作品，未與肯德基或必勝客合作。優惠代碼可能到期或提早兌完，實際使用以官方公告與門市條件為準。</sub>
