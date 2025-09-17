# BitFlow Protocol

**Advanced DeFi Lending Infrastructure on Stacks**

BitFlow Protocol is a next-generation decentralized lending protocol built on **Stacks**, enabling Bitcoin holders to become active DeFi participants. By leveraging **STX-collateralized borrowing**, intelligent risk management, and automated protection systems, BitFlow unlocks liquidity while preserving security and capital efficiency.

---

## 🚀 System Overview

BitFlow Protocol is designed to bridge **Bitcoin’s security and liquidity** with **DeFi innovation**.
It provides a **trustless lending market** where users can deposit STX as collateral, borrow STX-backed liquidity, and maintain their positions under robust, algorithmically enforced risk parameters.

**Core Features:**

* **STX Collateralized Borrowing** – Borrow against STX deposits while retaining exposure.
* **Dynamic Risk Management** – Adaptive collateral ratios and liquidation thresholds.
* **Automated Liquidations** – Ensures solvency and stability via permissionless liquidation.
* **Protocol Governance** – Adjustable parameters (collateral ratio, liquidation threshold, protocol fees).
* **Institutional-Grade Security** – Conservative defaults with extensibility for compliance-focused integrations.

---

## ⚙️ Contract Architecture

The protocol is structured into the following logical modules:

### 1. **Constants & Risk Parameters**

Defines global bounds for risk, fees, and system errors:

* `MAX-COLLATERAL-RATIO`, `MIN-COLLATERAL-RATIO`
* `MAX-PROTOCOL-FEE`
* Error codes for predictable failure handling

### 2. **State Variables**

Tracks protocol-wide metrics and risk controls:

* `total-deposits`, `total-borrows`
* `minimum-collateral-ratio`, `liquidation-threshold`, `protocol-fee`

### 3. **Data Structures**

* **loans** – Maps loan IDs to detailed loan metadata
* **user-positions** – Tracks per-user collateral, borrow totals, and loan counts

### 4. **Core Operations**

* **Deposit** – Lock STX as collateral
* **Borrow** – Draw liquidity against deposited STX
* **Repay** – Reduce debt obligations
* **Withdraw** – Reclaim collateral (maintaining required ratios)

### 5. **Liquidation Engine**

* Permissionless liquidation of **undercollateralized accounts**
* Transfers collateral to liquidators while reducing protocol exposure

### 6. **Governance / Admin Functions**

* Update **minimum collateral ratio**
* Update **liquidation threshold**
* Update **protocol fees**

---

## 🔄 Data Flow

```mermaid
flowchart TD
  User[User Wallet] -->|Deposit STX| Contract[(BitFlow Protocol)]
  Contract -->|Update| UserPositions[User Position Record]
  User -->|Borrow STX| Contract
  Contract -->|Checks Collateral Ratio| Risk[Risk Engine]
  Risk -->|Approve/Reject| Contract
  User -->|Repay Loan| Contract
  User -->|Withdraw Collateral| Contract
  Liquidator[External Liquidator] -->|Trigger Liquidation| Contract
  Contract -->|Transfers Collateral| Liquidator
```

---

## 📊 Protocol Safety

* **Conservative Defaults**:

  * `minimum-collateral-ratio = 150%`
  * `liquidation-threshold = 130%`
  * `protocol-fee = 1%`

* **Failsafe Error Codes**: Prevent invalid operations with explicit error signaling.

* **Permissionless Liquidation**: Maintains solvency under adverse market conditions.

---

## 📖 Query Functions

* `get-user-position (user)` → Returns collateral, borrowed amounts, and active loan count.
* `get-protocol-stats` → Returns protocol-wide metrics including deposits, borrows, ratios, and fees.

---

## 🛠 Deployment & Usage

1. Deploy the Clarity contract on the **Stacks blockchain**.
2. Users interact via wallets or dApps to:

   * Deposit STX (`deposit`)
   * Borrow STX (`borrow amount`)
   * Repay debt (`repay amount`)
   * Withdraw collateral (`withdraw amount`)
   * Trigger liquidation (`liquidate user`)

---

## 📌 Roadmap

* Interest accrual per block with dynamic rates
* Multi-asset collateral support (future extension)
* DAO-based governance for parameter updates
* BTC-pegged stablecoin borrowing

---

## 🧑‍💻 Tech Stack

* **Smart Contract Language**: [Clarity](https://docs.stacks.co/docs/write-smart-contracts/clarity-overview)
* **Blockchain**: [Stacks](https://stacks.co) (settles to Bitcoin for security)
* **Protocol Design**: DeFi-inspired, adapted for Bitcoin-native ecosystem

---

## 📂 Repository Structure

```
/contracts
  bitflow.clar      # Main lending protocol smart contract
/tests
  test-bitflow.clar # Unit tests for protocol logic
README.md
```

---

## 📜 License

MIT License. Open for community contribution, audit, and extension.
