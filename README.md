# oracle-sim

A crypto price oracle simulator written in Go. Five workers process requests from a queue that holds up to 100 jobs.

Each worker simulates a price feed with a 5% chance of failure per request.

## Usage

### Run

Requires Go 1.27.5 or later.

```shell
go run .
```

### Request a price

Open a second terminal to query the server.

```shell
curl -H 'Content-Type: application/json' \
  -d '{"pair":"ETH/USD"}' http://localhost:8080/oracle/request
```

The simulator has prices for `ETH/USD`, `BTC/USD`, `USDC/USD` and `WBTC/USD`. Other pairs default to `100`.

### Check health and queue depth

```shell
curl http://localhost:8080/oracle/health
curl http://localhost:8080/oracle/queue/depth
```
