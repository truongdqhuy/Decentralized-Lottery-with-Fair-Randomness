# FairDraw

## Decentralized Lottery with Fair Randomness

**Project 10 · Team 7**

Trương Đức Quốc Huy — 29211154415  
Trần Bảo Duy — 28211354517

> **Presentation length:** approximately 10 minutes  
> **Environment:** Solidity 0.8.24, Hardhat, Ganache, ethers.js 6, Vite, MetaMask  
> **Important:** This is an educational local-chain prototype. Use Ganache test ETH only.

---

## Presentation plan

| Time | Section | Presenter |
|---:|---|---|
| 0:00–1:00 | Problem and project goal | Huy |
| 1:00–2:30 | Commit–reveal model | Huy |
| 2:30–5:30 | Buy tickets and reveal secrets | Huy |
| 5:30–7:00 | Finalize, collect, and refund | Duy |
| 7:00–8:30 | Results and gas evidence | Duy |
| 8:30–10:00 | Security limits and conclusion | Both |

---

# 1. The problem

A lottery must answer three questions:

- Was entry recorded fairly?
- Can the result be verified?
- Were prizes and fees paid according to the rules?

Traditional or off-chain lotteries require players to trust an organizer, operator, or hidden random-number source.

## Our solution

**FairDraw records the complete round on Ethereum and lets any participant verify or finalize it.**

```mermaid
flowchart LR
  A[Player] -->|Buy ticket| B[Solidity contract]
  B -->|Public round data| C[Everyone can verify]
  C --> D[Winner]
  C --> E[Owner fee]
  C --> F[Refunds if cancelled]
```

**Speaking point:** The contract does not hide the rules. Ticket ownership, deadlines, participation counts, payout credits, and round status are available on-chain.

---

# 2. Main features

| Feature | Rule |
|---|---|
| Ticket price | 0.01 ETH |
| Reveal bond | 0.02 ETH per wallet per round |
| Winning share | 98% of ticket sales |
| Owner fee | 2% of ticket sales |
| Wallet limit | Up to 100 tickets |
| Round limit | 1,000 tickets and 100 distinct wallets |
| Minimum round | At least two wallets |

Additional features:

- Multiple tickets per wallet
- One bond and one reveal per wallet
- Private 32-byte secret generated in the browser
- Commitments bound to contract, chain, round, and wallet
- Full ticket refunds for cancelled rounds
- Pull-based withdrawals
- Archived round lookup and old-round refund claims
- Owner controls limited to opening rounds

---

# 3. Commit–reveal randomness

```mermaid
flowchart TD
  A[Commit window] --> B[Wallet buys tickets]
  B --> C[Wallet stores commitment]
  C --> D[Reveal window]
  D --> E[Wallet reveals private secret]
  E --> F[Contract checks commitment]
  F --> G{Two wallets and all revealed?}
  G -->|Yes| H[Winner + owner fee]
  G -->|No| I[Cancelled round + refunds]
```

## Commitment

Each secret is committed with:

```text
keccak256(contract, chainId, roundId, wallet, secret)
```

This prevents:

- Revealing the secret before ticket purchase
- Copying commitments to another contract or chain
- Copying one player's commitment to another wallet
- Using the same commitment for a different round

## Entropy combination

```text
entropy = XOR(keccak256(wallet, secret))
finalRandom = keccak256(contract, chainId, roundId, entropy)
winner = ticketOwners[finalRandom modulo totalTickets]
```

**Speaking point:** XOR makes the result independent of reveal order. Reveal order should not decide the winner.

---

# 4. Live demo: opening and buying

## Before the demo

1. Start Ganache on `127.0.0.1:7545`.
2. Deploy the contract.
3. Import three throwaway Ganache accounts into MetaMask.
4. Connect account 0 to open the round.
5. Use 120-second Commit and Reveal windows.

## Show the on-chain flow

```mermaid
sequenceDiagram
  participant Owner
  participant Player1
  participant Player2
  participant Contract

  Owner->>Contract: openRound(120, 120)
  Player1->>Contract: buy 3 tickets + bond
  Player2->>Contract: buy 1 ticket + bond
  Player1->>Contract: reveal secret
  Player2->>Contract: reveal secret
  Contract->>Contract: verify and choose ticket
```

Example:

- Player 1 buys 3 tickets: 0.03 ETH in the pot plus 0.02 ETH bond
- Player 2 buys 1 ticket: 0.01 ETH in the pot plus 0.02 ETH bond
- Total pot: 0.04 ETH
- Winner receives: 0.0392 ETH
- Owner receives: 0.0008 ETH
- Bonds: credited separately and withdrawn with `Collect`

**What to show:**

- MetaMask transaction confirmation
- Ticket quantity and cost
- Downloaded secret backup
- TicketBought event
- Transaction visible in Ganache

---

# 5. Live demo: reveal and finalize

## Reveal phase

Each wallet reveals exactly once.

- The contract checks the wallet, round, commitment, and secret.
- A valid reveal credits the wallet's one 0.02 ETH bond.
- The UI separately shows revealed wallets and participating wallets.

## Successful result

The contract requires:

1. Reveal deadline not yet? It may finalize early once every wallet has revealed.
2. At least two distinct wallets participated.
3. Every participating wallet revealed.
4. The round is still open.

If these conditions hold:

- One paid ticket slot is selected.
- The wallet owning that slot wins 98% of the pot.
- The owner receives 2%.
- Winner and owner balances become withdrawable credits.

**What to show:** winner address, owner fee, winner credit, and successful withdrawal.

---

# 6. Cancellation and refund

A round cancels if it has fewer than two wallets or a wallet does not reveal.

```mermaid
flowchart LR
  A[Reveal deadline passed] --> B[Finalize round]
  B --> C{All wallets revealed?}
  C -->|Yes| D[Settle prize and fee]
  C -->|No| E[Cancel round]
  E --> F[Wallet claims ticket refund]
  F --> G[Collect available credit]
```

For one wallet that did not reveal:

- Ticket payment is refunded
- That wallet's reveal bond is forfeited
- The owner receives the bond
- No draw fee is charged

**Important:** passing a deadline does not immediately change the on-chain round. Anyone must call `Finalize round`.

---

# 7. Fairness, security, and guarantees

## What the system improves

- Rules execute without an operator changing the payout
- Commitments are domain-bound
- Each paid ticket has equal weight
- All successful and cancelled outcomes use explicit contract branches
- Pull payments reduce transfer and reentrancy risks
- Credits are cleared before external ETH transfers

## Known limitations

```mermaid
quadrantChart
  title Risk versus impact
  x-axis Lower impact --> Higher impact
  y-axis Less likely --> More likely
  Secret withheld: [0.75, 0.65]
  Shared or predictable secret: [0.70, 0.35]
  One person controls many wallets: [0.65, 0.75]
  Lost browser secret backup: [0.40, 0.45]
  Recipient rejects payment: [0.55, 0.25]
```

- **Last-revealer withholding:** the last participant can calculate the potential result and remain silent, causing cancellation.
- **Sybil participation:** different wallets do not prove that they belong to different people.
- **Private secret storage:** browser localStorage and exported backups can be lost or exposed.
- **No completed-round guarantee:** bonds discourage denial of service but cannot guarantee participation.
- **No production VRF:** block data is not used as the sole source of randomness.

## Production direction

For a real deployment, replace the classroom commit-reveal entropy model with a verified VRF or threshold-randomness protocol with:

- Explicit request and fulfillment rules
- Timeout handling
- Funded oracle fees
- Independent security and economic review

---

# 8. Verification and test evidence

## Automated test suite

**15 tests passing (12 contract tests and 3 wallet error tests)**

Coverage includes:

- Successful payout and event accounting
- Empty and single-wallet rounds
- Missing-secret cancellation
- Weighted ticket selection
- Ticket top-ups and one bond per wallet
- Quantity and ticket limits
- Bad payments and changed commitments
- Invalid, copied, repeated, and late reveals
- Failed withdrawals and reentrancy attempts
- Refund claims across multiple rounds

## Measured gas

| Operation | Ganache gas used |
|---|---:|
| Open round | 68,885 |
| Buy one ticket | 162,880 |
| Buy 3 tickets | 207,970 |
| Top up 2 tickets | 86,976 |
| Reveal, first player | 81,533 |
| Reveal, later player | 64,433 |
| Successful finalization | 88,811 |
| Cancelled finalization | 30,939 |
| Withdraw | 46,569 |

Gas used depends on storage state and operation size. The ETH cost is `gasUsed × effectiveGasPrice`, not a fixed ETH fee.

---

# 9. Closing

## Deliverables

- Solidity lottery contract
- Hardhat deployment and automated demo scripts
- Ganache tests and gas measurements
- MetaMask/Vite web interface
- Secret backup and restore workflow
- Project report and live-demo guide

## Final message

FairDraw combines:

- **Public rules**
- **Commit–reveal participation**
- **Weighted ticket ownership**
- **Verifiable settlement**
- **Pull-based withdrawals**
- **Explicit cancellation and refunds**

It demonstrates the core idea of on-chain fairness, while also showing that randomness and availability need careful security analysis.

---

## Quick demo fallback

If MetaMask signing is delayed:

- Explain the live UI, but do not claim that it was actually completed.
- Show `docs/ganache-demo-results.txt` as evidence of a previous automated run.
- Use `docs/test-results.txt` and `docs/gas-results.json` for verification.
- Do not expose private keys or secret backup contents on the projector.
