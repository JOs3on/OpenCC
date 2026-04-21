# Polymarket CLOB V2 – Integration Findings

Date: 2026‑04‑20  
Source: Migrating to CLOB V2 – Polymarket Documentation [page:1]

---

## 1. ClobAuth domain: version

- The EIP‑712 **Exchange** domain version changes to `"2"` for V2. [page:1]  
- The **`ClobAuthDomain` used for API authentication remains at version `"1"`**; L1/L2 auth flow is unchanged between V1 and V2. [page:1]  

**Conclusion:** Keep `ClobAuthDomain.version = "1"` when signing auth payloads against `clob-v2.polymarket.com`. [page:1]

---

## 2. `deferExec` support in V2

- The V2 migration doc lists field‑level changes to the order struct and order creation payload; it **does not mention `deferExec` at all**. [page:1]  
- The documented order schema adds `timestamp`, `metadata`, and `builder`, and removes `taker`, `expiration`, `nonce`, and `feeRateBps`; `deferExec` is not present. [page:1]  

**Conclusion:** Treat `deferExec` as **not supported / not part of the documented V2 API**. If you rely on it, explicitly test by POSTing an order including `deferExec` to `https://clob-v2.polymarket.com/order` and see if it is accepted, ignored, or rejected. [page:1]

---

## 3. pUSD contract address (Polygon)

- The migration guide introduces pUSD as the **new collateral token** but does **not include the Polygon contract address inline**. [page:1]  
- It instructs integrators to refer to:
  - The **pUSD page** for examples. [page:1]  
  - The **Contracts page** for canonical addresses. [page:1]  

**Conclusion:** The exact Polygon pUSD contract address must be taken from:
- `https://docs.polymarket.com/concepts/pusd` (pUSD page), and/or  
- `https://docs.polymarket.com/resources/contracts` (Contracts page). [page:1]

---

## 4. Collateral Onramp (wrap) contract address

- V2 introduces a **Collateral Onramp** contract that accepts USDC.e and exposes a `wrap()` function to mint pUSD. [page:1]  
- As with pUSD, the migration guide **does not include the address inline**, and instead again points to the Contracts and pUSD pages for addresses. [page:1]  

**Conclusion:** The Collateral Onramp (wrap) contract address is not specified on the migration page; fetch it from the Contracts resource and/or the pUSD concept page. [page:1]

---

## 5. CTF Exchange / NegRisk Exchange contract addresses

The migration doc explicitly lists **new verifying contracts** for both exchanges in V2. [page:1]

- **CTF Exchange**
  - V1 `verifyingContract`: `0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E`. [page:1]  
  - V2 `verifyingContract`: `0xE111180000d2663C0091e4f400237545B87B996B`. [page:1]  

- **NegRisk Exchange**
  - V1 `verifyingContract`: `0xC5d563A36AE78145C45a50134d48A1215220f80a`. [page:1]  
  - V2 `verifyingContract`: `0xe2222d279d744050d28e00520010520000310F59`. [page:1]  

The text also says to see **Contracts** for canonical V2 addresses, confirming these changes. [page:1]

**Conclusion:** The CTF Exchange and NegRisk Exchange contract addresses **do change in V2**; update your EIP‑712 `verifyingContract` values to the new V2 addresses. [page:1]

---

## 6. `builderCode` mandatory vs optional

- In the SDK examples, `builderCode` is annotated as **“optional”** in the order construction snippet. [page:1]  
- In the Builder Program section, the docs say you can:
  - Attach a **single builder code per order**; or  
  - Pass the builder code once when constructing the client so all orders inherit it. [page:1]  
- The struct field is used for attribution / builder rewards, not as a requirement for order validity. [page:1]  

**Conclusion:** `builderCode` is **optional**. If omitted, the `builder` field in the signed order is effectively zeroed and the order is still valid. [page:1]

---

## 7. Test event token IDs (73106 / 79831)

The migration guide surfaces concrete token IDs for test markets.

### Event 73106 – “US / Iran nuclear deal in 2027?”

- Example V2 orderbook URL includes:
  - `token_id=102936224134271070189104847090829839924697394514566827387181305960175107677216`. [page:1]  

**Conclusion:** For event 73106, the documented test token ID is:

- `102936224134271070189104847090829839924697394514566827387181305960175107677216` [page:1]

---

### Event 79831 – “Highest grossing movie in 2026?”

The doc lists multiple orderbook URLs for this event, each with a different `token_id` corresponding to a distinct outcome. [page:1]

Documented token IDs:

- `81662326158871781857247725348568394697379926716334270967994039975048021832777` [page:1]  
- `17546146554206665273662853938002443411871542020107489725107067382874986311707` [page:1]  
- `28161183422242370392388296744035422249088647252796713903067039294971789722479` [page:1]  
- `89576274136595202327975910079635847102293810595609428633134997662847357374694` [page:1]  
- `21556669163785052148858748369786715040594704429426952390307023288865165566607` [page:1]  
- `51020513216536535954567404775362000484668846352577848437115610667663875702516` [page:1]  

**Conclusion:** For event 79831, these six token IDs are the documented test outcomes. They should match what Gamma returns for that event. [page:1]

---

## 8. V2‑specific rate‑limit behavior

- The migration guide has **no mention of rate‑limit policy changes**, new headers, or per‑endpoint throttling for V2. [page:1]  
- All changes described concern contracts, auth domains, order fields, fee model, collateral, and builder program; throttling is not touched. [page:1]  

**Conclusion:** There are **no documented V2‑specific rate‑limit changes**. To confirm real behavior, inspect response headers (e.g., `X‑RateLimit-*`) and actual throttling patterns when calling `https://clob-v2.polymarket.com` from your integration. [page:1]

---

## 9. `/fee-rate` endpoint in V2

- V2 introduces a **new fee model** and exposes fee parameters through `getClobMarketInfo()` which returns:
  - Fee details as `info.fd` (`{ r: rate, e: exponent, to: takerOnly }`), plus tick size, min order size, and token metadata. [page:1]  
- There is **no mention of a `/fee-rate` HTTP endpoint** anywhere in the V2 migration document. [page:1]  
- The text and examples suggest that the canonical way to obtain fee information is now via `getClobMarketInfo()` rather than a dedicated `/fee-rate` endpoint. [page:1]  

**Conclusion:** Plan as if `/fee-rate` is **deprecated or at least not part of the official V2 surface**. For fee/edge calculations, switch to using `getClobMarketInfo()` (via the official SDK or equivalent underlying API calls). [page:1]

---

## Summary Table

| Item | V2 Finding | Source |
| --- | --- | --- |
| ClobAuth domain version | Stays `"1"`; only Exchange domain version is `"2"` | [page:1] |
| `deferExec` | Not documented in V2 order schema; treat as unsupported | [page:1] |
| pUSD Polygon address | Not on migration page; get from pUSD / Contracts docs | [page:1] |
| Collateral Onramp address | Not on migration page; get from Contracts / pUSD docs | [page:1] |
| CTF Exchange contract | New V2 address `0xE111180000d2663C0091e4f400237545B87B996B` | [page:1] |
| NegRisk Exchange contract | New V2 address `0xe2222d279d744050d28e00520010520000310F59` | [page:1] |
| `builderCode` | Optional; used for attribution / builder rewards | [page:1] |
| Event 73106 token ID | `102936224134271070189104847090829839924697394514566827387181305960175107677216` | [page:1] |
| Event 79831 token IDs | 6 token IDs listed for test outcomes | [page:1] |
| Rate limits | No V2‑specific changes documented | [page:1] |
| `/fee-rate` | Not mentioned; superseded by `getClobMarketInfo()` | [page:1] |