# BitCore Capital Protocol

**Bitcoin-Centric Lending Ecosystem**
*Unlock liquidity without sacrificing your Bitcoin position.*

---

## Overview

**BitCore Capital** is an innovative decentralized finance (DeFi) protocol built on **Stacks Layer 2**, leveraging Bitcoin’s proof-of-work security guarantees. The protocol enables Bitcoin holders to access liquidity while maintaining long-term exposure to Bitcoin’s appreciation.

By combining **native Bitcoin collateralization** with **programmable Clarity smart contracts**, BitCore Capital introduces a **secure, transparent, and non-custodial lending marketplace** for the Bitcoin economy.

---

## Key Features

* **Native Bitcoin Integration** – BTC used directly as collateral (no wrapping).
* **Autonomous Risk Management** – Real-time monitoring of collateral-to-loan ratios.
* **Liquidation Engine** – Automatic liquidation of undercollateralized positions.
* **Transparent Interest Model** – Competitive rates with on-chain accrual.
* **Self-Custody by Design** – Users maintain full control of collateral lifecycle.
* **PoX Security Model** – Inherits Bitcoin-grade security via Stacks Proof-of-Transfer.

---

## System Overview

At its core, BitCore Capital enables users to **deposit BTC as collateral** and borrow STX liquidity against it. The system continuously monitors risk metrics and ensures solvency through enforced collateralization and automated liquidation.

### Actors

* **Borrowers**: Lock Bitcoin collateral and request loans in STX.
* **Protocol**: Enforces collateral ratios, interest accrual, and liquidation.
* **Owner / Admin**: Maintains oracle feeds and risk parameters.

### Core Flows

1. **Collateral Deposit** – Users lock BTC into the system.
2. **Loan Origination** – Borrowers request STX loans against BTC collateral.
3. **Interest Accrual** – Loan obligations grow over time based on block heights.
4. **Repayment** – Borrower repays principal + interest to reclaim collateral.
5. **Liquidation** – Under-collateralized positions are liquidated automatically.

---

## Contract Architecture

The protocol is implemented in a single Clarity contract.

### Constants

* **Error Codes** – Unified error handling for all operations.
* **Risk Parameters** – Default collateral ratio (150%), liquidation threshold (120%), protocol fee rate (1%).
* **Supported Assets** – Currently `"BTC"` and `"STX"`.

### Data Variables

* `platform-initialized` – Protocol readiness state.
* `minimum-collateral-ratio` – Loan safety requirement (default 150%).
* `liquidation-threshold` – Trigger for liquidation (default 120%).
* `total-btc-locked`, `total-loans-issued` – Analytics metrics.

### Data Maps

* **`loans`** – Registry of loan records.
* **`user-loans`** – Mapping of users to active loans.
* **`collateral-prices`** – Oracle price feed registry.

### Key Functions

#### Private Utilities

* **`calculate-collateral-ratio`** – Determines real-time collateral safety.
* **`calculate-interest`** – Block-based interest accrual engine.
* **`check-liquidation`** – Monitors loans and triggers liquidation.

#### Public (Owner/Admin)

* `initialize-platform` – Bootstraps protocol state.
* `update-collateral-ratio` – Adjusts required collateralization.
* `update-liquidation-threshold` – Adjusts liquidation trigger point.
* `update-price-feed` – Updates oracle price feeds for assets.

#### Public (User-Facing)

* `deposit-collateral` – Deposits BTC collateral.
* `request-loan` – Requests loan issuance against BTC collateral.
* `repay-loan` – Repays principal + interest and releases collateral.

#### Read-Only Queries

* `get-loan-details` – Returns details of a specific loan.
* `get-user-loans` – Returns all active loans for a user.
* `get-platform-stats` – Dashboard view of system metrics.
* `get-valid-assets` – Returns supported asset symbols.

---

## Data Flow

```mermaid
flowchart TD
    A[User Deposits BTC] --> B[Collateral Recorded in State]
    B --> C[Loan Request]
    C -->|Check Collateral Ratio| D[Loan Approved?]
    D -- Yes --> E[Loan Issued in STX]
    D -- No --> F[Reject Request]

    E --> G[Interest Accrual per Block]
    G --> H[Repayment or Liquidation]

    H -->|Repay Loan| I[Collateral Released]
    H -->|Undercollateralized| J[Automatic Liquidation]
```

---

## Security Model

* **Bitcoin Security**: All protocol logic inherits security from Bitcoin through the Stacks **Proof-of-Transfer (PoX)** consensus.
* **Non-Custodial Design**: Users remain in control of their BTC and cannot be rugged by protocol operators.
* **Automated Risk Controls**: Collateral ratios and liquidation rules are enforced on-chain without centralized discretion.

---

## Example Usage

1. **Initialize the platform** (admin only):

```clarity
(contract-call? .bitcore initialize-platform)
```

2. **Deposit collateral**:

```clarity
(contract-call? .bitcore deposit-collateral u100000) ;; deposit 0.001 BTC in sats
```

3. **Request loan**:

```clarity
(contract-call? .bitcore request-loan u100000 u5000) ;; collateralize 0.001 BTC, request 5000 STX
```

4. **Repay loan**:

```clarity
(contract-call? .bitcore repay-loan u1 u5050) ;; repay loan id 1 with interest
```

---

## Future Extensions

* Multi-asset collateral support (e.g., stablecoins).
* Variable interest rate models.
* DAO-based governance for risk parameters.
* Integration with cross-chain Bitcoin bridging protocols.

---

## License

This protocol is released under the **MIT License**, open for community-driven development and audit contributions.
