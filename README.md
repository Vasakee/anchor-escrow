# Anchor Escrow — Trustless Token Swap

Peer-to-peer trustless token swap without a centralized exchange. Alice and Bob exchange tokens atomically.

## What This Demonstrates

Advanced Anchor patterns from Escrow Tutorial Sessions 1 & 2:
- Multi-party transactions
- Time-locked operations
- `has_one` validation
- `init_if_needed` constraint
- `Box<>` for stack optimization
- Atomic two-party swaps

## The Flow

**Alice (Maker):**
1. Calls `make(deposit: 10 USDC, receive: 100 WIF)`
2. Escrow PDA created, vault holds her 10 USDC

**Bob (Taker):**
1. Sees Alice's offer on-chain
2. Calls `take()`
3. **Atomically:**
   - Bob sends 100 WIF → Alice
   - Vault sends 10 USDC → Bob
   - Everything closes, rent returned

**Or Alice cancels:**
1. Calls `refund()` after 5 days
2. Gets her 10 USDC back
3. Everything closes

## Instructions

| Instruction | Signer | What Happens |
|-------------|--------|--------------|
| `make` | Maker | Create escrow + deposit tokens |
| `take` | Taker | Accept offer, swap tokens atomically |
| `refund` | Maker | Cancel offer, get tokens back |

## Time Lock

Neither `take` nor `refund` can execute until **5 days** after `make`. This cooling-off period prevents front-running.

## Build

```bash
anchor build
```

## Key Anchor Features Used

- `#[instruction(seed: u64)]` — Access params in constraints
- `has_one = maker, mint_a, mint_b` — Relationship validation
- `init_if_needed` — Create ATAs on-demand
- `Box<InterfaceAccount>` — Stack optimization for 10 accounts
- `close = maker` — Auto rent refund

## Pattern Evolution

This builds on `token_vault`:
- Vault → Escrow vault (same PDA signing)
- Single user → Two users
- Anytime operations → Time-locked operations

## Security Notes

The project includes:
-  Has_one checks prevent account substitution
-  Time lock prevents immediate action
-  Atomic swap (both transfers or neither)
-  PDA authority over vault (no private key risk)

---

**Next:** Build an AMM (`amm-program`) — same patterns, shared liquidity pool.
