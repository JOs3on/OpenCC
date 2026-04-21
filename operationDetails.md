# Polymarket CLOB V2 for a custom Java bot

Date: 2026-04-20  
Primary source: Polymarket, “Migrating to CLOB V2” [page:3]

## What matters most for a Java bot

If you are not using the official TS/Python SDK and instead have a custom Java bot, the parts that matter most are the raw API and signing changes: the new Exchange EIP‑712 domain, the new V2 order struct, the updated POST `/order` body, unchanged API auth headers, the new fee model, and the collateral change from USDC.e to pUSD.[page:3]

You should treat the TS/Python examples as **reference** rather than SDK‑only logic, because the migration doc explicitly includes the wire‑format changes needed by anyone who signs and posts orders directly.[page:3]

---

## The three areas you need to implement

### 1. Signing

For raw order signing, the **Exchange** EIP‑712 domain changes from version `"1"` to `"2"`, and the `verifyingContract` changes to the new V2 exchange contract address.[page:3]

For standard CTF markets, the V2 Exchange domain is:

```json
{
  "name": "Polymarket CTF Exchange",
  "version": "2",
  "chainId": 137,
  "verifyingContract": "0xE111180000d2663C0091e4f400237545B87B996B"
}
```

For Neg Risk markets, use the NegRisk V2 verifying contract `0xe2222d279d744050d28e00520010520000310F59` instead.[page:3]

The `ClobAuthDomain` used for L1 API authentication does **not** change; it stays at version `"1"` and the migration guide says API auth is unchanged in V2.[page:3]

### 2. Limit order creation

The signed V2 order struct removes `taker`, `expiration`, `nonce`, and `feeRateBps`, and adds `timestamp`, `metadata`, and `builder`.[page:3]

The V2 signed struct is documented as:

```text
Order(
  uint256 salt,
  address maker,
  address signer,
  uint256 tokenId,
  uint256 makerAmount,
  uint256 takerAmount,
  uint8 side,
  uint8 signatureType,
  uint256 timestamp,
  bytes32 metadata,
  bytes32 builder
)
```

The migration guide also documents the exact JSON body shape for POST `/order`, which is the main example that applies directly to a Java implementation.[page:3]

```json
{
  "order": {
    "salt": "12345",
    "maker": "0x...",
    "signer": "0x...",
    "tokenId": "102936...",
    "makerAmount": "1000000",
    "takerAmount": "2000000",
    "side": "BUY",
    "signatureType": 1,
    "timestamp": "1713398400000",
    "metadata": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "signature": "0x..."
  },
  "owner": "",
  "orderType": "GTC"
}
```

Important mapping details for Java:

- `side` is `uint8` in the EIP‑712 payload (`0 = BUY`, `1 = SELL`) but string‑based in the HTTP body (`"BUY"` / `"SELL"`).[page:3]  
- `timestamp` is in **milliseconds** and replaces the old nonce‑based uniqueness system.[page:3]  
- `builder` is zero unless you intentionally attach a builder code.[page:3]  
- `feeRateBps` is gone because fees are no longer embedded in the signed order.[page:3]

### 3. Wrapping / collateral

V2 changes the collateral token from USDC.e to **pUSD**, and API‑only traders are expected to wrap USDC.e into pUSD through the **Collateral Onramp** contract’s `wrap()` function.[page:3]

That means your Java bot needs a simple on‑chain flow before trading: approve USDC.e to the onramp if needed, call `wrap()`, and then place orders using the resulting pUSD balance.[page:3]

The migration guide says the UI handles wrapping automatically for polymarket.com users, but API‑only traders must do it themselves and should use the pUSD page plus the Contracts page for examples and canonical addresses.[page:3]

---

## Which examples apply to you

### Signing examples that apply

The most relevant examples for Java are the sections titled:[page:3]

- “For API users”  
- “EIP‑712 domain”  
- “EIP‑712 Order type”  
- “Order value to sign”  
- “POST /order body”  
- “Request headers”  

These are language‑agnostic because they define the structs and payloads you need to reproduce in Java.[page:3]

### Limit order examples that apply

The SDK `Order creation` examples are still useful because they show the semantic changes in V2: `feeRateBps`, `nonce`, and `taker` are removed, and `builderCode` is the new optional field.[page:3]

Even though the snippet is written for TS/Python SDK users, it still tells you what your Java order builder should and should not include.[page:3]

### Wrapping examples that apply

The “Collateral token: USDC.e → pUSD” section is the key migration section, and it explicitly tells API traders to use the Collateral Onramp `wrap()` function.[page:3]

For actual implementation details and addresses, the migration doc tells you to use the linked **pUSD** page and **Contracts** page; those are the examples/resources that matter for your Java bot’s wrapping code path.[page:3]

---

## API auth and headers

Your API auth headers remain unchanged in V2: `POLY_ADDRESS`, `POLY_SIGNATURE`, `POLY_TIMESTAMP`, `POLY_API_KEY`, and `POLY_PASSPHRASE` still apply.[page:3]

What disappears is the old builder HMAC header flow: `POLY_BUILDER_API_KEY`, `POLY_BUILDER_SECRET`, `POLY_BUILDER_PASSPHRASE`, and `POLY_BUILDER_SIGNATURE` are removed in V2.[page:3]

For a Java bot, this means your authentication layer is mostly stable, but any builder integration must move into the signed order’s `builder` field via a `builderCode` instead of custom headers.[page:3]

---

## Fee handling

Fees are now determined by the protocol at match time, not embedded in the signed order, and Polymarket says makers are never charged while takers pay market‑specific dynamic fees.[page:3]

If your Java bot was previously computing or stuffing `feeRateBps` into the order, remove that logic and instead query market‑level fee parameters through `getClobMarketInfo()` semantics, which the doc describes as returning minimum tick size, minimum order size, fee details, token list, and RFQ enablement.[page:3]

---

## Practical implementation plan for Java

1. Update your EIP‑712 Exchange domain to version `"2"` and the correct V2 verifying contract.[page:3]  
2. Keep your `ClobAuth` signing flow unchanged at version `"1"`.[page:3]  
3. Replace your V1 order struct with the documented V2 struct using `timestamp`, `metadata`, and `builder`.[page:3]  
4. Update your `/order` JSON serializer to the V2 body shape.[page:3]  
5. Remove V1‑only fields like `nonce`, `feeRateBps`, `taker`, and any builder HMAC headers.[page:3]  
6. Add a pUSD prep step: wrap USDC.e with the Collateral Onramp before submitting orders.[page:3]  
7. Rework any fee logic around protocol‑side fees and market info instead of signed fee values.[page:3]  
8. Test against `https://clob-v2.polymarket.com` before the cutover.[page:3]  

---

## Bottom‑line mapping

| Bot function        | What to read in docs                                  | Why it matters                           |
| ------------------- | ------------------------------------------------------ | ---------------------------------------- |
| API authentication  | `Request headers`, `ClobAuthDomain` note              | Auth flow stays mostly unchanged         |
| EIP‑712 signing     | `EIP‑712 domain`, `EIP‑712 Order type`, `Order value` | Core Java signing implementation         |
| Limit order submit  | `POST /order body`, `Order creation`                  | Exact payload fields                     |
| Fee handling        | `Fee model`, `Querying fee parameters`                | V1 fee embedding is gone                 |
| Builder support     | `Builder Program`                                     | Optional `builderCode`, HMAC removed     |
| Funding collateral  | `Collateral token: USDC.e → pUSD`                     | You must wrap before trading             |
| End‑to‑end tests    | `Test markets`                                        | Gives event IDs and live V2 orderbooks   |

---

## Best examples to port into Java

If you only port three things from the docs into Java, port these first:[page:3]

1. The **EIP‑712 domain** example, because the version and verifying contract changed.  
2. The **Order type / Order value to sign** example, because your struct fields changed materially.  
3. The **POST `/order` body** example, because that is the exact wire payload your Java bot must send.  

For collateral, use the **Collateral token: USDC.e → pUSD** section as the migration rule and then implement wrapping using the linked pUSD + Contracts resources for ABI/address details.[page:3]