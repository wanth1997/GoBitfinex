# GoBitfinex

## 目標

GoBitfinex 提供 Bitfinex REST 與 WebSocket API 的 Go 用戶端，支援 v2 與 legacy v1。安裝方式與入門範例見[專案 README](../README.md)。

## 架構 / 技術棧

模組宣告 `go 1.21` 與 `toolchain go1.26.10`，版本資料見 [go.mod](../go.mod)。

| 路徑 | 職責 |
| --- | --- |
| [v2/rest](../v2/rest/) | `rest.Client` 整合公開行情與需驗證的 REST 服務。 |
| [v2/websocket](../v2/websocket/) | 透過 `gorilla/websocket` 管理連線、心跳、重連、頻道訂閱與訂單簿 checksum。 |
| [v1](../v1/) | Legacy REST 用戶端與使用 `gorilla/websocket` 的 WebSocket 服務。 |
| [pkg/models](../pkg/models/) | 27 個共用資料模型套件，涵蓋行情、訂單、持倉與資金資料。 |
| [pkg/convert](../pkg/convert/) | 共用型別轉換函式。 |
| [pkg/utils](../pkg/utils/) | 產生 REST 和 WebSocket 驗證所需的 nonce。 |
| [pkg/mux](../pkg/mux/) | 獨立的 WebSocket 多工器，其底層用戶端使用 `gobwas/ws`。 |
| [tests/integration](../tests/integration/) | v1、v2 整合測試，含連網測試及 v2 的模擬 WebSocket 測試。 |
| [examples](../examples/) | 可對照用戶端呼叫方式的 Go 程式。 |

套件單元測試使用 `testing`、`httptest` 與 `stretchr/testify`，驗證命令見 [AGENTS.md](../AGENTS.md#驗證命令)。

## 目前狀態

已實作的 v2 REST 服務與方法見 [REST v2 服務表](rest_v2.md#services-restclient)。例如 `Orders.AllHistory` 回傳具名模型，`Account.UserInfo` 仍回傳 `[]interface{}`。

v1 的維護範圍與新增 v2 端點的模型規則見 [AGENTS.md](../AGENTS.md#專案特有規則與禁忌)。過去的端點盤點、程式修復與工具鏈升級記錄見[工作記錄](work-log.md)。

## 待辦 / 下一步

- 為仍回傳原始陣列的 v2 REST 方法補具名模型，包括 `Account`、`Movements`、`Alerts`、`Settings`。
- 為 `5026f24` 新增的 v2 REST 端點補齊單元測試，涵蓋已回傳具名模型的 `Positions.History` 與 `Positions.Audit`。
- 評估 Go 最低語言版本及 `gorilla/websocket`、`stretchr/testify`、`op/go-logging` 的相依版本。
- 評估是否依使用情境將 `rest.Client` 的服務拆成較小的介面。
