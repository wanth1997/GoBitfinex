# Bitfinex WebSocket V2 API Reference

```go
import "github.com/wanth1997/GoBitfinex/v2/websocket"
```

## Usage

Create a client with `websocket.New()` and call `Connect()` once. Read events and data from `client.Listen()`. The listener stays open across socket reconnects. Calling `client.Close()` closes the listener.

The public subscription methods are `SubscribeTicker`, `SubscribeTrades`, `SubscribeBook`, `SubscribeCandles` and `SubscribeStatus`. Each returns a subscription ID and an error. Use the ID with `LookupSubscription` or `Unsubscribe`. For a subscription that starts on the first `*websocket.InfoEvent`, see the [public trade feed example](../examples/v2/trade-feed/main.go).

For a client that reads authenticated events, see the [private feed example](../examples/v2/ws-private/main.go).

## Connection settings

Start with `websocket.NewDefaultParameters()`, set the fields you need, then pass the parameters to `websocket.NewWithParams`.

| Setting | Effect |
| --- | --- |
| `CapacityPerConnection` | Defaults to 25 subscription slots per socket. When at most one slot remains across all sockets, `Subscribe` opens another and selects the socket with the most free slots. |
| `AutoReconnect` | Enables reconnection attempts. `ReconnectInterval` and `ReconnectAttempts` set the interval and retry limit. |
| `ResubscribeOnReconnect` | Restores public subscriptions after a reconnect. Each renewed subscription receives a new `SubID`. |
| `HeartbeatTimeout` | Sets how long a subscription can go without a heartbeat or update before the client detects a timeout. |
| `ManageOrderbook` | Maintains a local order book and enables checksum verification. After a snapshot arrives, `GetOrderbook(symbol)` returns the local book. |

Pass the precision, frequency and depth when calling `SubscribeBook`. See the [order book example](../examples/v2/ws-book/main.go) for a subscription with checksum verification.

## API lookup

From the repository root, use `go doc` to look up the full API, client methods and configuration fields.

```bash
go doc -all github.com/wanth1997/GoBitfinex/v2/websocket
go doc github.com/wanth1997/GoBitfinex/v2/websocket.Client
go doc github.com/wanth1997/GoBitfinex/v2/websocket.Parameters
```

The previous generated listing is available in the [archived WebSocket V2 snapshot](archive/ws_v2-godocdown.md).
