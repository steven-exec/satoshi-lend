# 📖 SatoshiLend – Decentralized Bitcoin-Collateralized Stablecoin Protocol

**SatoshiLend** is a next-generation DeFi lending protocol built on the **Stacks blockchain**, enabling Bitcoin holders to unlock liquidity without selling their BTC. By depositing Bitcoin as collateral, users can mint a **USD-pegged stablecoin** and maintain long-term BTC exposure while accessing instant liquidity.

This protocol is fully decentralized, governed by smart contracts written in **Clarity**, and powered by Bitcoin via the Stacks Layer-2 network.

---

## 🚀 System Overview

SatoshiLend allows users to:

1. **Deposit BTC as Collateral** – Lock Bitcoin into the protocol to secure borrowing.
2. **Mint Stablecoins** – Borrow against BTC collateral in the form of USD-pegged tokens (`stable-usd`).
3. **Maintain Collateral Health** – Positions must stay above a **150% collateral ratio**.
4. **Automated Liquidation** – Positions falling below the **120% threshold** are liquidated to protect solvency.
5. **Repay & Withdraw** – Borrowers can repay their stablecoin debt to reclaim collateral.

The protocol integrates a **real-time price oracle**, accrues **dynamic interest per block**, and enforces **liquidation penalties** to ensure system stability.

---

## ⚙️ Key Features

* **Over-Collateralization**: Minimum **150% collateral ratio** required.
* **Liquidation Engine**: Positions below **120%** can be liquidated with a **10% penalty**.
* **Stablecoin Minting**: USD-pegged fungible token (`stable-usd`) issued via smart contract.
* **Interest Accrual**: Debt grows dynamically at \~**10% APR** (0.0005% per block).
* **Oracle Integration**: Real-time BTC/USD pricing with expiry safeguards.
* **Governance**: Protocol owner (upgradeable) with administrative controls.
* **Pause Mechanism**: Global safety switch in case of emergencies.

---

## 🏗️ Contract Architecture

### **Core Components**

1. **Error Codes**
   Predefined constants for robust error handling (`ERR-INSUFFICIENT-COLLATERAL`, `ERR-POSITION-NOT-FOUND`, etc.).

2. **Protocol Parameters**

   * Collateral ratio: `150%`
   * Liquidation threshold: `120%`
   * Liquidation penalty: `10%`
   * Minimum loan: `100 stablecoins`
   * Interest rate: `0.0005% per block`

3. **Global State Variables**

   * `total-debt`, `total-collateral`, `stability-fee`
   * `btc-price-in-usd` (from oracle)
   * `protocol-owner`, `protocol-paused`

4. **User Positions**

   * Stored in `positions` map: `{collateral, debt, last-update-block}`

5. **Stablecoin**

   * Fungible token: `stable-usd`

---

## 🔄 Data Flow

```mermaid
flowchart TD

A[User deposits BTC] --> B[Protocol checks BTC/USD price]
B -->|>= 150% collateral ratio| C[Mint stable-usd to user]
C --> D[Debt + Collateral tracked in position]

D --> E[Accrue Interest per Block]
E --> F[Check Collateral Ratio]

F -->|>= 120%| G[Position remains active]
F -->|< 120%| H[Liquidation triggered]
H --> I[Debt repaid by liquidator + penalty]
I --> J[Collateral redistributed, position closed]

K[User repays debt] --> L[Debt reduced]
L -->|Debt = 0| M[Withdraw full collateral]
```

---

## 🔐 Core Functions

### **User Functions**

* `create-position (btc-amount stable-amount)` → Open a loan and mint stablecoins.
* `add-collateral (btc-amount)` → Increase collateral.
* `repay-debt (amount)` → Repay part or all of the debt.
* `withdraw-collateral (btc-amount)` → Withdraw collateral (if safe).
* `liquidate-position (user)` → Liquidate unsafe positions.

### **Admin Functions**

* `set-protocol-owner` → Update contract owner.
* `pause-protocol` → Pause/unpause system operations.
* `update-btc-price` → Update BTC/USD oracle price.
* `set-current-time` → Update system time (for testing).

### **Read-Only Functions**

* `get-current-price` → Return latest BTC price or error.
* `get-position` → Return user’s position data.
* `get-collateralization-ratio` → Calculate current ratio.
* `get-protocol-stats` → Return system-wide stats.

---

## 📊 Example Position Lifecycle

1. **User deposits 1 BTC** (worth \$30,000).
2. **User borrows 15,000 stablecoins** (150% ratio).
3. If BTC drops to **\$20,000**, collateral value = \$20,000 → Ratio = 133% (still safe).
4. If BTC drops further to **\$18,000**, ratio = 120% → Eligible for liquidation.
5. Liquidator repays debt → Seizes collateral with 10% bonus.

---

## ✅ Security Considerations

* Protocol can be paused by owner in case of oracle failure or emergency.
* Oracle price data expires after 24h to prevent stale valuations.
* Liquidation penalty incentivizes third-party actors to maintain solvency.
* Over-collateralization ensures protocol stability even under volatility.

---

## 📦 Deployment

* **Language**: [Clarity](https://docs.stacks.co/docs/write-smart-contracts/clarity-overview)
* **Network**: Stacks Blockchain (Bitcoin Layer-2)
* **Token**: `stable-usd` fungible token (8 decimals)

---

## 🛠️ Future Enhancements

* Multi-collateral support (STX, sBTC, wrapped BTC).
* Decentralized price oracle network.
* Governance DAO for parameter tuning.
* Cross-chain liquidity integrations.

---

🔥 **SatoshiLend** bridges Bitcoin’s sound money with decentralized finance, giving BTC holders true liquidity without sacrificing their long-term position.
