<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Kick Miner 標誌">
</p>

<h1 align="center">適用於 Home Assistant 的 Kick Miner</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>每個 Kick Miner 帳號在 Home Assistant 中都是一個裝置：正在觀看的內容、Drops 和頻道點數，並提供用於自動化的事件和動作。</strong><br>
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> 的整合。它可以領取 Kick Drops、頻道點數和等級挑戰，想用多少帳號都可以。
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="最新版本"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Kick Miner 下載次數"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 或更新版本"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="MIT 授權"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="將此儲存庫加入你的 Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>安裝</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">說明文件</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Home Assistant 應用程式</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">回報錯誤</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.nl.md">Nederlands</a> ·
  <a href="README.pl.md">Polski</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.uk.md">Українська</a> ·
  <a href="README.cs.md">Čeština</a> ·
  <a href="README.hu.md">Magyar</a> ·
  <a href="README.ro.md">Română</a> ·
  <a href="README.bg.md">Български</a> ·
  <a href="README.el.md">Ελληνικά</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.sv.md">Svenska</a> ·
  <a href="README.da.md">Dansk</a> ·
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="以 Home Assistant 內建卡片製作的儀表板，顯示兩個帳號"><br>
  <sub>以 Home Assistant 內建卡片製作的儀表板，顯示兩個帳號</sub>
</p>

## 我需要哪一個？

| 應用程式 | 整合 |
|---|---|
| 在執行 Home Assistant 的裝置上執行 Kick Miner。需要 Home Assistant OS。 | 在 Home Assistant 中顯示和控制 Kick Miner，無論它在哪裡執行：應用程式、Docker、NAS 或其他電腦。 |
| [![應用程式 Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![整合 Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

兩者可以一起使用：應用程式負責執行 Kick Miner，整合則把它的帳號帶到您的儀表板和自動化中。

## 功能一覽

| 功能 | 在 Home Assistant 中 |
|---|---|
| **每個帳號一個裝置** | 狀態、正在觀看的頻道及其分類、頻道點數、Drops 活動及進度、下一個活動 |
| **Drops** | 今天已領取多少、有多少待領取、有多少在等待連結帳號 |
| **頻道與等級** | 您所選頻道的點數、帳號的等級及其連續天數 |
| **開關與按鈕** | 暫停、繼續和重新整理帳號，以及領取其 Drops |
| **事件** | 已領取掉寶、活動完成、達到等級、預測獲勝或落敗、帳號已登出等：以事件實體和裝置觸發器的形式提供 |
| **動作** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **問題** | 每個帳號都有一個顯示原因的感測器；帳號需要重新登入時還會出現修復提示 |
| **Kick Miner** | 正在領取的帳號數量，以及附有版本說明的更新實體。Kick Miner 應用程式本身由 Home Assistant 更新 |
| **側邊欄** | 設定整合後，側邊欄會顯示 Kick Miner 自己的圖示 |

每個實體、事件和動作的說明都在 [Kick Miner 的文件](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md)中（英文）。

### 範例

每領取一個掉寶就傳送一則通知。請將 `notify.mobile_app_phone` 換成您自己手機的動作。

```yaml
alias: 已領取掉寶
triggers:
  - trigger: event
    event_type: kick_miner_event
    event_data:
      type: drop_claimed
actions:
  - action: notify.mobile_app_phone
    data:
      message: "{{ trigger.event.data.account }}: {{ trigger.event.data.drop_name }}"
```

## 需求

Home Assistant 2026.10 或更新版本，以及 Home Assistant 能夠存取到的 Kick Miner 1.0.0 或更新版本：Kick Miner 的 Home Assistant 應用程式、Docker、伺服器，或將 **應用程式設定 › 安全性與代理 › 本機 API › 可存取範圍** 設為 **區域網路** 的桌面應用程式。

整合本身的畫面提供英文和法文。

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>安裝

1. 在 **設定 › Marketplace** 中選擇 **從連結新增**，然後輸入 `https://github.com/SunkwiBOT/home-assistant-kick-miner`。在 Home Assistant 2026.11 之前，請使用 **HACS › ⋮ › Custom repositories**，類型為 **Integration**。
2. 開啟 **Kick Miner** 並安裝。若使用 HACS，之後請重新啟動 Home Assistant。
3. 在 Kick Miner 中開啟 **應用程式設定 › 安全性與代理 › 本機 API** 並建立權杖：**唯讀** 用於感測器和事件，**控制** 還可用於開關、按鈕和動作。
4. 在 Home Assistant 中開啟的視窗裡，輸入 Kick Miner 的位址和此權杖。如果沒有開啟視窗，請前往 **設定 › 裝置與服務**，選擇 **增加整合**，然後選擇 **Kick Miner**。

不使用 Marketplace 時，請將[最新版本](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest)中的 `custom_components/kick_miner` 複製到 Home Assistant 設定的 `custom_components` 資料夾，然後重新啟動 Home Assistant。
<!-- ha-marketplace:exclude-end -->

## 從 Kick Miner 的儲存庫切換

從 `SunkwiBOT/kick-miner` 安裝的整合可以繼續使用，但每次 Kick Miner 發布新版本時，Home Assistant 都會提示更新它並要求重新啟動。從這裡安裝後，只有整合本身有變更時才會如此。

只會取代整合的檔案。只要您**不從「裝置與服務」中刪除 Kick Miner**，也不接受 **刪除並解除安裝**，您的裝置、實體、名稱、自動化、儀表板和歷史記錄都會保留。

<details>
<summary><strong>Home Assistant 2026.11 或更新版本</strong></summary>

1. 刪除 Home Assistant 設定中的 `custom_components/kick_miner` 資料夾，例如使用 Samba share、Studio Code Server 或 Terminal & SSH 應用程式（File editor 應用程式只能刪除空資料夾）。
2. 重新啟動 Home Assistant。在步驟 5 之前，Kick Miner 會顯示為未載入，其實體無法使用，Home Assistant 也可能會回報使用它的自動化：請全部保持原樣。
3. 在 **設定 › Marketplace › ⋮ › 自訂存放庫** 中移除 `SunkwiBOT/kick-miner`。
4. 選擇 **從連結新增**，輸入 `https://github.com/SunkwiBOT/home-assistant-kick-miner`，然後在 Marketplace 中開啟 **Kick Miner** 並安裝。關閉隨後開啟的「Connect a Kick Miner」視窗：您原有的設定仍然在。
5. 再次重新啟動 Home Assistant。

</details>

<details>
<summary><strong>使用 HACS，Home Assistant 2026.11 之前</strong></summary>

1. 在 **HACS** 中開啟 **Kick Miner**，選擇 **⋮ › Remove**。HACS 會提示該整合已設定：選擇 **Ignore**，然後選擇 **Remove**。
2. 在 **HACS › ⋮ › Custom repositories** 中移除 `SunkwiBOT/kick-miner`，並加入 `https://github.com/SunkwiBOT/home-assistant-kick-miner`，類型為 **Integration**。
3. 開啟 **Kick Miner** 並選擇 **Download**。
4. 重新啟動 Home Assistant。

</details>

## 版本

版本由年、月和編號組成，例如 `2026.12.0`。它不跟隨 Kick Miner 的版本：您可以隨時分別更新。只有整合有變更時才會發布新版本。

## 回報問題

此整合與 Kick Miner 一起開發：請在[它的 issues](https://github.com/SunkwiBOT/kick-miner/issues)中回報問題或提出修改建議。

## 授權

[MIT](../../LICENSE)
