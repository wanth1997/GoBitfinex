# Bitfinex Trading Library for Go

A Go client for the Bitfinex REST and WebSocket APIs.

### Features

* REST and WebSocket V2, with a legacy V1 client for both protocols
* Connection multiplexing with automatic load balancing
* Typed models for orders, trades and market data. Some REST methods, including `Account.UserInfo`, return `[]interface{}`.
* Configurable WebSocket reconnection and resubscription
* Go 1.21+

## Installation

From your Go module, install the V2 packages used by your application.

```bash
go get github.com/wanth1997/GoBitfinex/v2/rest github.com/wanth1997/GoBitfinex/v2/websocket
```

## Quickstart

```go
package main

import (
    "fmt"
    "log"
    "os"
    "time"

    "github.com/wanth1997/GoBitfinex/pkg/models/order"
    "github.com/wanth1997/GoBitfinex/v2/rest"
)

func main() {
    key := os.Getenv("BFX_API_KEY")
    secret := os.Getenv("BFX_API_SECRET")
    client := rest.NewClient().Credentials(key, secret)

    // Check platform status
    available, err := client.Platform.Status()
    if err != nil || !available {
        log.Fatal("platform not available")
    }

    // Submit order
    response, err := client.Orders.SubmitOrder(&order.NewRequest{
        Symbol: "tBTCUSD",
        CID:    time.Now().Unix() / 1000,
        Amount: 0.02,
        Type:   "EXCHANGE LIMIT",
        Price:  5000,
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(response)
}
```

## Available REST V2 Services

Find each service, its purpose and its methods in the [REST V2 service table](docs/rest_v2.md#services-restclient).

## Docs

Read the [REST V2](docs/rest_v2.md), [WebSocket V2](docs/ws_v2.md) and [legacy V1](docs/v1.md) API references, or browse the [documentation index](docs/README.md).

The original generated WebSocket listing is in the [archive](docs/archive/ws_v2-godocdown.md).

## Examples

#### Authentication

For the queries below, use the `authClient` created with `Credentials` as `client`. See [REST V2 client initialization](docs/rest_v2.md#client-initialization).

#### Subscribe to Trades (WebSocket)

For a complete example that connects a WebSocket client, subscribes to `tBTCUSD` and reads trade events, see the [public trade feed](examples/v2/trade-feed/main.go).

#### Get Order History (REST)

```go
// using github.com/wanth1997/GoBitfinex/v2/rest
os, err := client.Orders.AllHistory()
if err != nil {
    log.Fatalf("getting orders: %s", err)
}
```

#### Get Account Info (REST)

```go
info, err := client.Account.UserInfo()
if err != nil {
    log.Fatalf("getting account info: %s", err)
}
```

More programs are available in the [examples directory](examples/).

- [Creating/updating an order](examples/v2/ws-update-order/main.go)
- [Subscribing to order book updates](examples/v2/ws-book/main.go)
- [Integrating a custom logger](examples/v2/ws-custom-logger/main.go)
- [Changing a funding credit's keep setting, then submitting and canceling a funding offer](examples/v2/rest-funding/main.go)
- [Listing active positions, then requesting a claim using a fixed position ID](examples/v2/rest-positions/main.go)

## V1 API Note

The legacy client prefixes its REST service methods with `V1`. See the [V1 API reference](docs/v1.md).

```go
import "github.com/wanth1997/GoBitfinex/v1"

client := bitfinex.NewClient().Auth(key, secret)

ticker, err := client.Ticker.V1Get("btcusd")
orders, err := client.Orders.V1All()
```

## FAQ

### Is there any rate limiting?

For the SDK's subscription capacity and how it opens additional sockets, see the [WebSocket connection settings](docs/ws_v2.md#connection-settings).

The exchange limits and formula below were recorded in this project's 2019 FAQ (commit `3d1dd84`).

For a Websocket connection there is no limit to the number of requests sent down the connection (unlimited order operations) however an account can only create 15 new connections every 5 mins and each connection is only able to subscribe to 30 inbound data channels.

For REST the base limit per-user is 1,000 orders per 5 minute interval, and is shared between all account API connections. It increases proportionally to your trade volume based on the following formula:

```
1000 + (TOTAL_PAIRS_PLATFORM * 60 * 5) / (250000000 / USER_VOL_LAST_30d)
```

### Will I always receive an `on` packet?

No; if your order fills immediately, the first packet referencing the order will be an `oc` signaling the order has closed. If the order fills partially immediately after creation, an `on` packet will arrive with a status of `PARTIALLY FILLED...`

### nonce too small

If you make multiple parallel requests and receive a nonce error, note that nonces guard against replay attacks. When multiple HTTP requests arrive at the API with the wrong nonce (e.g. due to async timing), the API will reject the request. For parallel requests, use multiple API keys.

### How do `te` and `tu` messages differ?

A `te` packet is sent first immediately after a trade has been matched & executed, followed by a `tu` message once processing completes. During high load, `tu` may be delayed -- use `te` for realtime feeds.

### What is the difference between R* and P* order books?

Order books with precision `R0` are 'raw' and contain entries for each individual order, whereas `P*` books contain entries for each price level (aggregating orders).

## Contributing

1. Fork it (https://github.com/wanth1997/GoBitfinex/fork)
2. Create your feature branch (`git checkout -b feat/my-new-feature`)
3. Commit your changes (`git commit -m 'feat: add some feature'`)
4. Push to the branch (`git push origin feat/my-new-feature`)
5. Create a new Pull Request
