# 📜 BitChamber DAO

**Bitcoin-native community treasury with democratic capital allocation.**

BitChamber DAO is an on-chain governance and treasury protocol built on the Stacks blockchain, leveraging Bitcoin finality. The contract enables STX holders to stake tokens, gain governance rights, propose funding distributions, vote on community proposals, and execute fund disbursements securely and transparently.

---

## 🏗️ System Overview

BitChamber DAO is a **community-driven capital allocation system** designed to democratize financial governance over pooled funds. It follows these key principles:

- **Permissionless Participation**: Anyone can deposit STX, receive governance tokens, and participate in voting.
- **Stake-to-Govern**: Governance tokens are minted 1:1 with STX deposits and burned upon withdrawal.
- **Time-Locked Deposits**: Deposits are locked for a defined period, ensuring vote integrity.
- **Transparent Proposals**: Proposals define target recipients, requested funds, and durations.
- **Weighted Voting**: Governance power is proportional to deposited STX.
- **Secure Execution**: Only passed proposals can be executed, and funds are disbursed through the contract securely.

---

## 🔐 Contract Architecture

The contract is written in **Clarity**, the smart contract language for the Stacks blockchain.

### Key Components

| Component              | Purpose                                                                 |
|------------------------|-------------------------------------------------------------------------|
| `deposit`              | Allows users to deposit STX and mint governance tokens (1:1).           |
| `withdraw`             | Burns tokens and allows STX withdrawal after lock period.               |
| `create-proposal`      | Allows token holders to propose fund disbursements.                     |
| `vote`                 | Lets token holders vote on proposals (one vote per user per proposal).  |
| `execute-proposal`     | Executes proposals that have passed after expiration.                   |
| `initialize`           | One-time setup by contract owner to activate protocol.                  |

### Access Control

- `contract-owner` is the deployer of the contract (using `tx-sender`).
- Critical operations (e.g., `initialize`) are restricted to the contract owner.

---

## 🗃️ State & Storage

### Global State Variables

| Variable             | Type      | Description                                      |
|----------------------|-----------|--------------------------------------------------|
| `initialized`        | `bool`    | Indicates if the contract has been initialized.  |
| `total-supply`       | `uint`    | Total governance tokens in circulation.         |
| `proposal-count`     | `uint`    | Number of proposals created.                    |
| `last-rebalance`     | `uint`    | Reserved for reward calculations (unused here). |

### Economic Parameters

- `minimum-deposit`: `u1000000` (1 STX in microSTX)
- `lock-period`: `u1440` (~10 days in blocks)

### Maps & Records

- `balances`: Token balances of depositors.
- `deposits`: Stores each user's locked deposit info.
- `proposals`: All governance proposals with metadata.
- `votes`: Tracks if a user has already voted on a proposal.

---

## 🔄 Proposal Lifecycle

1. **Deposit STX**
   - User deposits ≥ 1 STX.
   - Tokens minted 1:1 and locked for ~10 days.

2. **Create Proposal**
   - Requires non-zero token balance.
   - Includes target address, amount, and description.
   - Duration must be between 1 and 14 days.

3. **Vote**
   - Token holders vote once per proposal.
   - Votes are weighted by current token balance.

4. **Execution**
   - After proposal expires.
   - Requires more YES than NO votes.
   - Transfers funds to target if contract has balance.

---

## 🧾 Error Handling

All major actions return structured Clarity errors. Some key error codes include:

| Code      | Meaning                        |
|-----------|--------------------------------|
| `err u100` | Only contract owner can call   |
| `err u103` | Insufficient balance           |
| `err u106` | Proposal not found             |
| `err u108` | Already voted                  |
| `err u110` | Lock period not over           |
| `err u112` | Invalid proposal duration      |

---

## 🧠 Security Mechanisms

- **Time-Locks**: Withdrawals are restricted during the lock period.
- **One-Vote Enforcement**: Users can only vote once per proposal.
- **Immutable Execution**: Only successful, expired proposals can be executed.
- **Proposal Validation**: Input sanitization for all critical fields (amount, duration, recipient).

---

## 📈 Governance Parameters

| Parameter            | Value        | Notes                            |
|----------------------|--------------|----------------------------------|
| `minimum-deposit`    | `u1000000`   | 1 STX                            |
| `lock-period`        | `u1440`      | ~10 days                         |
| `minimum-duration`   | `u144`       | ~1 day (10min blocks)           |
| `maximum-duration`   | `u20160`     | ~14 days                         |

---

## 🔍 Read-Only Functions

- `get-balance`: Returns token balance.
- `get-total-supply`: Total governance tokens minted.
- `get-proposal`: Returns full proposal details.
- `get-deposit-info`: Returns a user’s deposit metadata.
- `get-vote`: Shows how a user voted on a proposal.

---

## ✅ Deployment Notes

- Contract must be explicitly initialized by the owner before use.
- `stx-transfer?` is used for secure transfers.
- Funds are stored in the contract’s own vault (`as-contract` address).
- The contract does **not** include a rewards system or automatic staking APY—yet.

---

## 🧩 Extensibility Ideas

- Integrate a reward mechanism (`last-reward-block` already present).
- Proposal execution delay / time-lock for extra security.
- Upgrade to multi-token support or DAO membership tiers.
- Add proposal cancellation or quorum requirements.

---

## 📜 License

MIT License © 2025 BitChamber DAO Contributors
