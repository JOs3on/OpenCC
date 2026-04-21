# Council of 3 HFT Coders: Live Trading Readiness Audit

## The Council

| Coder | Background | Bias |
| :--- | :--- | :--- |
| **Alex** | Ex-Citadel, Java low-latency specialist | Latency is everything. Microseconds matter. |
| **Ben** | Ex-Jump Trading, systems architect | Correctness first, then optimize. Don't break what works. |
| **Carlos** | Ex-Two Sigma, crypto-native HFT | The CLOB game has specific rules. Play them or lose. |

---

## Verdict: Will This Bot Work in Live Trading?

**Yes, it will place orders. No, it will not survive.**

The signing, auth, and CLOB integration are complete and correct. `feeRateBps` IS included in the EIP-712 signing struct, and the `/fee-rate` endpoint IS queried. Orders will not be rejected.

But the bot is far too slow for the post-taker-delay world.

### The Latency Problem
**Current Live-Mode Order Path (per single order):**

- Strategy tick (AS math): ~1ms
- → HTTP POST localhost:8080: ~3ms (strategy → executor)
- → GET /tick-size from CLOB: ~40ms (HTTPS roundtrip)
- → GET /neg-risk from CLOB: ~40ms (HTTPS roundtrip)
- → GET /fee-rate from CLOB: ~40ms (HTTPS roundtrip)
- → EIP-712 signing: ~2ms
- → POST /order to CLOB: ~40ms (HTTPS roundtrip)
- **Total: ~166ms per order**

For a cancel/replace cycle (2 legs): **~330-500ms**. The target is **<100ms**.

> [!WARNING]
> **Alex:** "Dead on arrival. At 166ms per order, you're the slowest bot on the CLOB. Every fill you receive is adverse selection — someone faster already knows the price moved and you're quoting stale."

---

## The 5 Critical Issues

### Issue 1: Three Uncached REST Lookups Per Order (SEVERITY: CRITICAL)
`OrderManager.placeOrder()` passes null for `tickSize`, `negRisk`, and `feeRateBps`, forcing `PolymarketTradingService` to make 3 synchronous REST calls every time.
- **Fix:** Cache all three at the executor-service level with a 10-minute TTL. This eliminates ~120ms per order instantly.

### Issue 2: Single-Threaded Sequential Tick Loop (SEVERITY: HIGH)
The AS engine evaluates markets sequentially. While fine for separate JVMs, parallelizing market evaluation within a single instance would improve burst performance.
- **Fix:** parallelize market evaluation across markets.

### Issue 3: No WebSocket for Fill Notifications (SEVERITY: HIGH)
Fill detection polls via REST every 500ms. Without real-time updates, inventory data is stale, causing the bot to quote based on outdated positions.
- **Fix:** Enable the user WebSocket channel for real-time fill notifications.

### Issue 4: Cancel/Replace Is Sequential, Not Atomic (SEVERITY: MEDIUM)
The bot cancels, then places (~200ms window with no quote on the book).
- **Fix:** Parallelize — send the cancel and place concurrently.

### Issue 5: 10-Second HTTP Timeout (SEVERITY: MEDIUM)
A hung request blocks the entire tick loop for 10 seconds.
- **Fix:** Reduce timeout to 1-2 seconds. If the CLOB doesn't respond, skip and retry next tick.

---

## What's Already Done Right

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **EIP-712 signing with feeRateBps** | DONE | Correct struct, correct field order |
| **/fee-rate endpoint queried** | DONE | clobClient.getBaseFeeBps(tokenId) |
| **WebSocket for market data** | DONE | ClobMarketWebSocketClient with auto-reconnect |
| **HMAC-SHA256 L2 auth** | DONE | PolyHmacSigner with all required headers |
| **Rate limiting** | DONE | Token bucket, 20 req/s, burst 50 |
| **Paper/Live mode switch** | DONE | Dual gate: executor.sim.enabled + hft.mode |

---

## Priority-Ranked Fixes for Live Trading

1.  **Cache metadata** (tick-size, neg-risk, fee-rate): Saves ~120ms/order. (**Medium Effort**)
2.  **Reduce HTTP timeout** (10s → 2s): Prevents stalls. (**Trivial Effort**)
3.  **Pass cached values** through `LimitOrderRequest`: Saves ~80ms/order. (**Small Effort**)
4.  **Parallelize cancel + place**: Saves ~40ms/cycle. (**Medium Effort**)
5.  **Enable user WebSocket** for fills: Eliminates 500ms lag. (**Large Effort**)

---

## The Council's Final Word

**Alex:** "The signing and auth are correct. But 166ms is 'slow trading.' The three uncached REST lookups are a self-inflicted wound. Cache them and you're at ~46ms, which is competitive."

**Ben:** "Start with the cache. It's the safest, highest-impact change. The architecture is sound."

**Carlos:** "The new meta is 'be a maker.' But being a slow maker is worse than being a fast taker. Cache first, then parallel cancel/place, then WebSocket fills. Don't go live until you're under 50ms."

> [!IMPORTANT]
> **Bottom line:** Fix the caching (issues 1-3) and you go from ~166ms to ~46ms per order. That's the difference between being picked off and being competitive.
