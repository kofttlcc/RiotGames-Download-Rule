# RiotGames-Download-Rule

專為 **Surge（iOS / macOS）** 整理的拳頭公司（Riot Games）遊戲更新、安裝包與補丁下載分流規則庫，涵蓋 **英雄聯盟（League of Legends）**、**Riot Client 客戶端**、**特戰英豪（VALORANT）**、**激鬥峽谷（Wild Rift）**、**符文大地傳說（LoR）** 與測試服（PBE）等下載通道。

設計目標是將體積龐大的遊戲安裝包與版本更新流量導向**直連（`DIRECT`）或普通大流量代理節點**，避免消耗高價的專線／遊戲加速節點流量，同時**不干擾帳號登入、反作弊、配對與實際對戰連線**。

## 規則檔案說明

| 檔案 | Surge 規則類型 | 適用場景 | 訂閱 Raw 連結 |
| :--- | :--- | :--- | :--- |
| `RiotGames-Download.list` | `RULE-SET` | **推薦預設**：以 `dyn.riotcdn.net` 與新一代簽章分發 `scd.riotcdn.net` 後綴完整涵蓋所有現有與未來新增的拳頭更新下載子網域，另含 Akamai / Level3 補丁節點與啟動器靜態資源 CDN | `https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download.list` |
| `RiotGames-Download-DomainSet.list` | `DOMAIN-SET` | **高效能版**：與標準版規則完全等價，使用 Surge 原生純網域集格式（查詢更快、記憶體更低） | `https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download-DomainSet.list` |
| `RiotGames-Download-Strict.list` | `RULE-SET` | **精確列舉版**：逐條精確匹配 `SagerNet/sing-geosite` 全部 18 條拳頭下載網域、實測補充的雲頂之弈／PBE／簽章分發子網域（12 條）及 4 條補丁 CDN，不含萬用後綴與啟動器靜態資源 | `https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download-Strict.list` |

## Surge 設定範例

請務必將本規則放在「拳頭整體規則」或「遊戲加速規則」**之前**，才能確保大流量更新優先命中普通線路，而登入與對戰繼續走原本的專線／遊戲節點。以下方式**擇一加入即可，無需重複訂閱**。

### 方式一：使用 `RULE-SET`（推薦）

```ini
[Rule]
# 拳頭遊戲更新與安裝包下載分流（指向直連或普通大流量節點）
RULE-SET,https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download.list,DIRECT

# 以下放你原本的拳頭遊戲 / 專線規則...
```

### 方式二：使用 `DOMAIN-SET`（效能更佳）

```ini
[Rule]
# 拳頭遊戲更新與安裝包下載分流（純網域集格式）
DOMAIN-SET,https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download-DomainSet.list,DIRECT

# 以下放你原本的拳頭遊戲 / 專線規則...
```

### 方式三：僅分流純補丁下載（精確列舉版）

```ini
[Rule]
# 僅匹配已知精確補丁與安裝包網域（不含啟動器圖片／宣傳媒體 CDN）
RULE-SET,https://raw.githubusercontent.com/kofttlcc/RiotGames-Download-Rule/main/RiotGames-Download-Strict.list,DIRECT
```

> 提示：若你的網路環境直連海外 CDN 速度偏慢，或發現遊戲大廳首頁／商城圖片載入較慢，建議將上述範例中的 `DIRECT` 換成你設定好的「普通大流量代理節點群組」名稱，或改用精確列舉版 `RiotGames-Download-Strict.list`。

## 刻意排除的流量（不會被此清單誤傷）

為了兼顧更新穩定性與低延遲對戰，本規則庫刻意**不包含**以下網域：
- 帳號認證與登入服務（如 `auth.riotgames.com` 等）
- 客戶端設定與更新清單控制 API（如 `clientconfig.rpg.riotgames.com`、`sieve.services.riotcdn.net`，此類請求僅數 KB，保留在穩定線路可避免卡在「檢查更新中」）
- 聊天、配對與遊戲對戰伺服器（如 `*.pvp.net`、`*.si.riotgames.com` 等）
- 中國大陸騰訊國服／WeGame 下載伺服器（本清單針對拳頭國際服客戶端）

## 來源與參考

- [SagerNet/sing-geosite](https://github.com/SagerNet/sing-geosite)（`geosite-category-game-platforms-download.srs`）
- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)
- [uklans/cache-domains](https://github.com/uklans/cache-domains)（`riot.txt`）

## 實機測試建議

套用規則後，請在開啟 Riot Client / 英雄聯盟進行一次更新時，打開 Surge 的「最近請求（Recent Requests）」檢查：
1. 下載更新包時的大流量連線是否命中本規則並走預期線路。
2. 登入與進入對戰房間的連線是否仍維持走你原本的專線節點。
