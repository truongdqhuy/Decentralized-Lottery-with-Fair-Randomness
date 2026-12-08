# FairDraw: 10-minute presentation

## Decentralized Lottery with Fair Randomness

**Project 10 · Team 7**
Trương Đức Quốc Huy · Trần Bảo Duy

**Presentation length:** 10 minutes · **Slides:** 8
**Project stack:** Solidity 0.8.24 · Hardhat · Ganache · ethers.js 6 · Vite · MetaMask

Use the bold bullets as slide content and the notes as the spoken explanation. Keep the diagrams and demo visuals simple; do not put private keys or secret backups on screen. This is an educational local-chain prototype. Use Ganache test ETH only.

## Run of show

| Time | Slide | Presenter |
|---|---|---|
| 0:00–0:45 | 1. FairDraw at a glance | Huy |
| 0:45–1:45 | 2. The trust problem | Huy |
| 1:45–3:00 | 3. Rules and architecture | Huy |
| 3:00–4:30 | 4. Commit–reveal randomness | Huy |
| 4:30–5:45 | 5. Settlement and refunds | Duy |
| 5:45–7:00 | 6. Walk through a round | Duy |
| 7:00–9:15 | 7. Evidence and limitations | Duy |
| 9:15–10:00 | 8. Takeaways | Both |
| **Total** |  | **10:00** |

---

## Slide 1 — FairDraw at a glance

**Time:** 0:00–0:45 · **Presenter:** Huy

### On the slide

- **A lottery whose rules and settlement are enforced by a smart contract**
- Players buy weighted tickets, commit a private secret, then reveal it
- The contract selects a ticket and credits the winner and owner
- Project 10 · Team 7

### Speaker notes

“FairDraw is a small Ethereum lottery prototype. Instead of asking an operator to privately pick a winner and report the result, participants can inspect the contract’s rules and round data. We’ll show how ticket ownership, secret reveals, payouts, and cancellation fit together—and where this design still has limitations.”

### Visual

Show the web app or a simple flow: **Players → Lottery contract → Verifiable result**.

---

## Slide 2 — The trust problem

**Time:** 0:45–1:45 · **Presenter:** Huy

### On the slide

- Can players verify that entries and the winning result follow published rules?
- Can an operator change the result or withhold a payout?
- A public ledger makes round state and contract actions inspectable
- **Goal:** automate the rules; make successful and cancelled outcomes explicit

### Speaker notes

“A lottery needs more than a random-looking number: players need confidence that entries were recorded, the selection followed the rules, and funds were handled as promised. A blockchain makes transactions and contract state public, while the contract encodes the payout logic. That does not automatically make randomness perfect or prevent someone from refusing to reveal—that is why the protocol and its limitations both matter.”

### Visual

Contrast an opaque organizer-selected result with a public contract flow. Avoid claiming that blockchain alone guarantees fairness.

---

## Slide 3 — Rules and architecture

**Time:** 1:45–3:00 · **Presenter:** Huy

### On the slide

| Rule | Default |
|---|---:|
| Ticket | 0.01 ETH |
| Reveal bond | 0.02 ETH per wallet per round |
| Successful-round split | 98% winner · 2% owner |
| Limits | 100 tickets per wallet · 1,000 per round · 100 wallets |
| Minimum successful participation | Two wallets; every participant reveals |

- **Owner:** may open a round
- **Anyone:** may buy tickets, reveal, finalize, claim an eligible refund, or withdraw their credits
- **Flow:** Commit → Reveal → Settle or Cancel → Withdraw

### Speaker notes

“The ticket price and bond are separate. A player pays one bond on their first purchase in a round; later ticket top-ups reuse the original commitment and do not require another bond. Ticket slots are weighted equally, so buying more tickets gives a wallet more chances. The owner can open rounds but does not choose the winner or control other users’ withdrawals.”

### Visual

Show a four-step lifecycle arrow. Point out that the 2% fee applies to successful ticket sales, not cancelled rounds.

---

## Slide 4 — Commit–reveal randomness

**Time:** 3:00–4:30 · **Presenter:** Huy

### On the slide

1. **Commit:** each wallet submits a hash with its ticket purchase
2. **Reveal:** each wallet later reveals its private 32-byte secret
3. **Verify:** the contract recomputes the commitment
4. **Combine:** valid reveals contribute to the round entropy
5. **Select:** the final hash maps to one paid ticket slot

```text
commitment = keccak256(contract, chain, round, wallet, secret)
entropy    = XOR of keccak256(wallet, secret) for valid reveals
winner     = ticketOwners[finalHash modulo totalTickets]
```

### Speaker notes

“The commitment binds a secret to this contract, chain, round, and wallet. That makes a reveal difficult to copy into another context, and it lets the contract check that the secret matches the earlier commitment. Each valid reveal contributes to an XOR accumulator; XOR makes the combined value independent of reveal order. The selected index addresses an array with one entry per paid ticket, which is how ticket quantity becomes winning weight.”

“A commitment is not a guarantee that a player will reveal. If someone withholds a secret, the round can be cancelled rather than drawing from selectively incomplete reveals.”

### Visual

Animate **secret → commitment hash → later reveal → verified contribution**. Do not display actual demo secrets.

---

## Slide 5 — Settlement and refunds

**Time:** 4:30–5:45 · **Presenter:** Duy

### On the slide

- **Successful round:** at least two participating wallets and all have revealed
- **Winner:** 98% of ticket sales · **Owner:** 2% fee
- **Cancelled round:** fewer than two wallets or at least one missing reveal
- **Refund:** each ticket buyer can claim all their ticket payments
- **Bond:** credited after a valid reveal; a missing revealer’s bond is forfeited when a refund is claimed
- Credits are withdrawn separately using pull payments

### Speaker notes

“For example, with two 0.01 ETH tickets, the ticket pot is 0.02 ETH. The winner is credited 0.0196 ETH and the owner 0.0004 ETH; reveal bonds are accounted for separately. If a round cancels, ticket buyers claim their full ticket payments and there is no ticket-sale fee. A non-revealer’s bond is credited to the owner when that player claims a refund. Credits are not sent as part of settlement: each account withdraws its own balance later.”

“Anyone can finalize after the reveal deadline. If at least two wallets have all revealed, the contract also permits early finalization.”

### Visual

Use two branches: **all reveal → prize + fee credits** and **missing reveal / too few wallets → cancellation + ticket refunds**.

---

## Slide 6 — Walk through a round

**Time:** 5:45–7:00 · **Presenter:** Duy

### On the slide

1. Owner opens a round with commit and reveal windows
2. Two wallets buy tickets; each saves its own secret backup
3. Both wallets reveal before the deadline
4. Anyone finalizes; show the selected wallet and credited balances
5. Each account collects its available credits

- UI: Vite + ethers.js + MetaMask
- Local chain: Ganache · Contract events and round data are inspectable

### Speaker notes

“Here is the player experience. The owner opens a round, then each player buys tickets from a separate wallet and keeps their secret backup private. During Reveal, each wallet submits its secret once for all of its tickets. After a successful finalization, the page shows the winner and credits; the winner and owner can collect those credits. We can also inspect the transactions and emitted events in Ganache.”

For a live demo, use a prepared local round or captured transaction evidence so the presentation does not depend on waiting for real-time deadlines. If showing a previous run, identify it as captured evidence rather than a live MetaMask transaction.

### Visual

Show the app’s round state, two wallet entries, reveal status, and final result. Keep MetaMask keys and secret backup contents off screen.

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

**12 tests passing**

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

Gas depends on storage state and operation size. It is the result of `gasUsed × effectiveGasPrice`, not a fixed ETH fee.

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
