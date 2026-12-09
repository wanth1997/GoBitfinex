# Bitfinex REST V2 API Reference

```go
import "github.com/wanth1997/GoBitfinex/v2/rest"
```

`rest.Client` exposes 23 services covering public market data and authenticated account, order, position, funding, and wallet operations.

For full struct fields, parameter types, and doc comments, run:

```bash
go doc -all github.com/wanth1997/GoBitfinex/v2/rest
go doc github.com/wanth1997/GoBitfinex/v2/rest.OrderService
```

## Client Initialization

```go
client := rest.NewClient()
authClient := rest.NewClient().Credentials(apiKey, apiSecret)
```

Additional constructors: `NewClientWithURL`, `NewClientWithHTTPClient`, `NewClientWithURLHTTPClient`, `NewClientWithHttpDo`, `NewClientWithURLHttpDo`, `NewClientWithURLNonce`, `NewClientWithURLHttpDoNonce`, `NewClientWithSynchronousNonce`, `NewClientWithSynchronousURLNonce`.

## Services (`*rest.Client`)

| Field | Type | Purpose | Methods |
|---|---|---|---|
| `Account` | `AccountService` | User info, summary, margin info, available balance, login/audit history | `UserInfo()`, `Summary()`, `MarginInfo(key)`, `AvailableBalance(symbol, dir, rate, orderType)`, `LoginsHistory()`, `AuditHistory()` |
| `Alerts` | `AlertService` | Price alert list, set, delete | `All(alertType)`, `Set(alertType, symbol, price)`, `Delete(symbol, price)` |
| `Book` | `BookService` | Order book with configurable precision | `All(symbol, precision, priceLevels)` |
| `Candles` | `CandleService` | OHLCV candlestick data | `History(symbol, resolution)`, `HistoryWithQuery(symbol, resolution, start, end, limit, sort)`, `Last(symbol, resolution)` |
| `Currencies` | `CurrenciesService` | Platform configuration and currency info | `Conf(label, symbol, unit, explorer, pairs)` |
| `Derivatives` | `DerivativesService` | Derivative position collateral limits | `CollateralLimits(symbol)` |
| `Funding` | `FundingService` | Offers, loans, credits, trades, auto-renew, keep, close | `Offers(symbol)`, `OfferHistory(symbol)`, `SubmitOffer(fo)`, `CancelOffer(fc)`, `CancelAllOffers()`, `Loans(symbol)`, `LoansHistory(symbol)`, `Credits(symbol)`, `CreditsHistory(symbol)`, `Trades(symbol)`, `Info(key)`, `KeepFunding(args)`, `AutoRenew(currency, amount, rate, period, enabled)`, `Close(id, fundingType)` |
| `Invoice` | `InvoiceService` | Lightning Network deposit invoices | `GenerateInvoice(payload)` |
| `Ledgers` | `LedgerService` | Ledger history | `Ledgers(currency, start, end, max)` |
| `Liquidations` | `LiquidationsService` | Historical liquidation data | `History()` |
| `Market` | `MarketService` | Average execution price, FX rates | `AveragePrice(pld)`, `ForeignExchangeRate(pld)` |
| `Movements` | `MovementsService` | Deposit/withdrawal history | `History(currency)`, `AllHistory()` |
| `Orders` | `OrderService` | Active orders, history, submit/update/cancel, multi-ops | `All()`, `AllActive()`, `AllHistory()`, `GetByOrderId(orderID)`, `GetBySymbol(symbol)`, `GetHistoryByOrderId(orderID)`, `GetHistoryBySymbol(symbol)`, `OrderTrades(symbol, orderID)`, `SubmitOrder(onr)`, `SubmitUpdateOrder(our)`, `SubmitCancelOrder(oc)`, `CancelOrderMulti(args)`, `OrderMultiOp(ops)`, `OrderNewMultiOp(onr)`, `OrderUpdateMultiOp(our)`, `CancelOrderMultiOp(orderID)`, `CancelOrdersMultiOp(ids)` |
| `Platform` | `PlatformService` | Platform operational status | `Status()` |
| `Positions` | `PositionService` | Active positions, history, audit, snapshots, claim, increase | `All()`, `History()`, `Audit()`, `Snapshot()`, `Claim(cp)`, `Increase(symbol, amount)`, `IncreaseInfo(symbol, amount)` |
| `Rankings` | `RankingsService` | Leaderboard standings | `History(key, timeFrame, symbol, limit)` |
| `Settings` | `SettingsService` | User settings read/write/delete | `Read(keys)`, `Write(settings)`, `Delete(keys)` |
| `Stats` | `StatsService` | Funding, credit size and position size statistics | `PositionLast(symbol, side)`, `PositionHistory(symbol, side)`, `FundingLast(symbol)`, `FundingHistory(symbol)`, `CreditSizeLast(symbol, side)`, `CreditSizeHistory(symbol, side)`, `SymbolCreditSizeLast(fundingSymbol, tradingSymbol)`, `SymbolCreditSizeHistory(fundingSymbol, tradingSymbol)` |
| `Status` | `StatusService` | Derivative status (current and historical) | `DerivativeStatus(symbol)`, `DerivativeStatusMulti(symbols)`, `DerivativeStatusAll()`, `DerivativeStatusHistory(key)` |
| `Tickers` | `TickerService` | Ticker data (single, multi, all) | `Get(symbol)`, `GetMulti(symbols)`, `All()` |
| `TickersHistory` | `TickerHistoryService` | Historical ticker data | `Get(pld)` |
| `Trades` | `TradeService` | Public and authenticated trade history | `AccountAll()`, `AccountAllWithSymbol(symbol)`, `AccountHistoryWithQuery(...)`, `PublicHistoryWithQuery(...)` |
| `Wallet` | `WalletService` | Wallets, transfers, deposit addresses, withdrawals and collateral updates | `Wallet()`, `Transfer(from, to, currency, currencyTo, amount)`, `DepositAddress(wallet, method)`, `CreateDepositAddress(wallet, method)`, `Withdraw(wallet, method, amount, address)`, `SetCollateral(symbol, amount)` |
