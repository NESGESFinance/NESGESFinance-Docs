# Standard Documentary Registration and Backup Template (`.md`) — NESGESFinance Indexer

> **Purpose:** Standard Markdown (`.md`) format for the **Universal Documentary Registration and Backup Service** integrated into the **NESGESFinance Ecosystem Indexer** (open expansion of Phase 5 on Bitcoin Layer 1). Suitable for enterprises, projects, micro-enterprises, RWA SPVs, and the general public.

---

## 1. Registration Metadata and Identification

| Field | Value / Specification |
| :--- | :--- |
| **Document / Record Title** | `[Full name of the legal document or activity log]` |
| **Record Type** | `[Legal Document / Contract / Minutes / Activity Log / Phase 5 SPV Dossier]` |
| **Entity, Project, or Holder** | `[Legal entity name, SPV LLC, micro-enterprise, or individual]` |
| **Vertical (if applicable to RWA)** | `[RedenHousesGlobal / RedenHousesEnergy / RedenHousesPlasGas / Not applicable — General Use]` |
| **Applicable Jurisdiction** | `[E.g., Ecuador / New Mexico, U.S. / Other]` |
| **Issuance Date and Time (UTC)** | `[YYYY-MM-DDTHH:MM:SSZ]` |
| **Evidence Level (9-Level Taxonomy)** | `[E.g., VERIFIED_ONCHAIN / VERIFIED_OFFCHAIN / CONTROLLED_STRUCTURING]` |
| **Document Version** | `[v1.0]` |

---

## 2. Indexer Access and Compliance Verification

*   **Mandatory access and funding asset:** `NGF•BTC•AM` (`Rune #208,645` — sole ecosystem *Utility Token* for unlocking the Indexer and funding the platform wallet).
*   **Mempool KYC/AML validation:** `[Confirm: New wallet + first incoming BTC transfer from a regulated centralized exchange, with no personal data captured in Mempool]`
*   **Institutional compliance (if applicable to SPV / enterprise):** `[KYC/KYB (UBO) · KYT Monitoring · OFAC/UN/EU Lists · Ecuador LOPDP]`
*   **Issuing / non-custodial Bitcoin address (SegWit / Taproot):** `[bc1q... / bc1p...]`

---

## 3. Cryptographic Anchoring and Bitcoin L1 Indexing

*   **Anchoring network:** Bitcoin Mainnet (Layer 1)
*   **Inscription mechanism:** `[OP_RETURN output (SHA-256 hash) / Ordinals Taproot witness (P2TR with Schnorr signature)]`
*   **SHA-256 hash of the original `.md` file:** `[Insert 64-character hexadecimal SHA-256 hash]`
*   **SHA-256 hash of notarized annexes (if applicable):** `[Insert hash or "Not applicable"]`
*   **Bitcoin L1 TXID (post-confirmation):** `[Insert verifiable TXID on nesgesfinance.tech / nesgesfinancemempool.space]`
*   **Ordinal Inscription ID (if applicable):** `[Insert Inscription ID or "Not applicable"]`
*   **Processing and Integrity:** Indexed in five stages by **`NESGESFinanceTrust`** (Bitcoin Core RPC/ZMQ + Esplora REST API, MariaDB persistence, and Redis cache) and cryptographically integrated via **`NGFSystem`**.

---

## 4. Asset Linking (RWA / SPV Projects Only — Omit for General Use)

*(If the record corresponds to a physical project ring-fenced in an independent SPV, complete this section; for general corporate or individual records, state "Not applicable".)*

*   **Independent SPV LLC:** `[Legal name of the SPV and jurisdiction]`
*   **Value Backing per SPV (`NGF$1`):** `BRC-20 #128277089` (`self_mint: true`) — Linked Allocation / Ordinal: `[Details audited from the issuing treasury]`
*   **L2 / Lightning / SWAP Layer (`NGF$`):** `BRC-20 #128277099` — `[Settlement details or applicable SWAP pair: NGF$/OUSD, NGF$/USD1, NGF$/BTC, or "Not applicable"]`
*   **7-Phase Protocol Compliance:** `[Confirm approval of Phases 1 through 4 prior to Phase 5]`

---

## 5. Body of the Document or Activity Log

### 5.1 Purpose and Scope
`[Accurately describe the legal, administrative, or operational purpose of the registered document or activity.]`

### 5.2 Verifiable Facts, Obligations, or Evidence
1. `[Item 1: Objective description, dates, amounts, or verifiable deliverables.]`
2. `[Item 2: Contractual terms, technical metrics, or executed milestones.]`
3. `[Item 3: References to minutes, invoices, certificates, or physical/off-chain backing.]`

### 5.3 Declaration of Coherence and Truthfulness
The declaring holder or representative states that the information contained in this `.md` file faithfully corresponds to the facts, physical documents, and verifiable records described herein, assuming legal responsibility for its accuracy under the applicable jurisdiction.

---

## 6. Cryptographic Signature, Public Verification, and Legal Notice

*   **Cryptographic signature (`NGFSystem` / Holder Wallet):** `[Insert signature or verification reference]`
*   **Official explorers for public audit:**
    *   `https://nesgesfinance.tech`
    *   `https://nesgesfinancemempool.space`
    *   `https://nesgesfinancemempool.exchange`
*   **Official anti-phishing channels:** `https://nesgesfinance.org` · `https://github.com/NESGESFinance` · `info@nesgesfinance.org` · `alianzas@nesgesfinance.org` · `info.nesgesfinance@gmail.com`

> **Regulatory Notice:** `NGF•BTC•AM` (`Rune #208,645`) operates exclusively as a technical instrument for utility, access, and coordination within the NESGESFinance Indexer; it does not constitute a security, equity share, debt instrument, dividend, or promise of return or liquidity. Registration in `.md` format provides cryptographic traceability and temporal immutability on Bitcoin L1, without replacing on its own the notarial or regulatory formalities required by each jurisdiction.
