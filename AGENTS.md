# GoBitfinex (bitfinex-api-go)

## 專案是什麼

本專案維護 Bitfinex 的 Go SDK，提供 v2 與 legacy v1 的 REST 和 WebSocket 用戶端。

## 架構速覽

套件分工與待辦事項見[專案概覽](docs/project-brief.md)。Go 語言版本、工具鏈與相依套件以 [go.mod](go.mod) 為準。

## 驗證命令

```bash
go build ./...
go vet ./v2/... ./pkg/...
go test ./v1/... ./v2/... ./pkg/...
```

（`tests/integration/` 內含連網 live 測試，未經確認勿對真實 API 憑證執行；legacy `v1/websocket.go:181` 既有 `unreachable code` vet 警示。）

## 專案特有規則與禁忌

- Module 路徑固定為 `github.com/wanth1997/GoBitfinex`，import 使用此路徑。
- `v1/` 僅維持相容修復，公開 REST service 方法一律保留 `V1` 前綴；新功能只加在 `v2/`。
- 新增 `v2/rest` endpoint 時，優先在 `pkg/models/` 補齊對應型別與單元測試，避免擴大裸 `[]interface{}` 回傳面。

## 相關文件

API 參考、工作記錄與歷史文件見[文件索引](docs/README.md)。完整的 Go 型別與方法簽名可用 `go doc` 查詢。

`make gen-docs` 會以 `godocdown` 的輸出覆寫三份手動維護的 API 參考文件。
