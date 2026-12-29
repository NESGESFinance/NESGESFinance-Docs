# Participant Practical Guide (RWA Launchpad) & Phase 2 Audit Checklist — NESGESFinance Ecosystem

This document brings together the two core operational instruments for participant onboarding and project evaluation within the **NESGESFinance Ecosystem Indexer** on Bitcoin (Layer 1 and Layer 2). Its structure combines the step-by-step guide for verified participants in the **RWA Launchpad** with the **Phase 2 (Comprehensive Off-Chain Due Diligence)** control matrix required by the **Ontological Coherence** doctrine prior to incorporating any Special Purpose Vehicle (SPV).

> **Technical Alignment Note:** In earlier documentary editions uploaded to the repository, `NGF$` appeared as the SPV backing token and `NGF$1` as the stable layer. Under the current operational update of the ecosystem, **`NGF$1`** (`BRC-20 #128277089`, `self_mint: true`) assumes the role of **value-backing Security Token per SPV**, whereas **`NGF$`** (`BRC-20 #128277099`, `5,930,000,000` units) is designated for **Layer 2 deployment (Taproot Assets and Lightning Network) and SWAP pairs** with stablecoins and BTC (e.g., `NGF$/OUSD`, `NGF$/USD1`, and `NGF$/BTC`).

---

## 1. Participant Practical Guide: Step-by-Step RWA Launchpad Participation

Participating in tokenized real-world physical projects requires observing strict security rules, official channel verification, and regulatory delimitation before executing any interaction in the Indexer.

### 1.1 Prior Security, Custody, and Legal Delimitation Rules

Every participant must verify the authenticity of the operating environment and understand the technical scope of each asset prior to initiating registration.

*   **Official anti-phishing channels:** Operate exclusively through the verified domains `https://nesgesfinance.org`, `https://nesgesfinance.tech`, `https://nesgesfinancemempool.space`, `https://nesgesfinancemempool.exchange`, the repository `https://github.com/NESGESFinance`, and the institutional email addresses `info@nesgesfinance.org`, `alianzas@nesgesfinance.org`, and `info.nesgesfinance@gmail.com`.
*   **Non-custodial model and Alpha Phase:** The platform operates in Alpha Phase under a **non-custodial** architecture compatible with native **SegWit** and **Taproot** standards without requesting private keys. Users retain sole responsibility for their keys and must account for fee variability and mempool congestion on Bitcoin L1/L2. The institutional **3-of-5 Multisig** scheme (BIP-174 / PSBT among five isolated signers) remains in controlled structuring (`UNVERIFIED` under the evidence taxonomy) and must not be assumed active until its audited descriptor is officially published on `nesgesfinance.org`.
*   **Delimitation of `NGF•BTC•AM`:** The `NGF•BTC•AM` Rune (`#208,645`) operates exclusively as a technical utility instrument for Indexer access, platform wallet funding, and general consultative voting. It does not constitute a security, equity share, debt instrument, dividend, or promise of return or liquidity.

### 1.2 Sequential Eight-Step Participant Workflow

The complete participation cycle within the Indexer follows a linear sequence from Mempool validation to binding SPV governance.

1.  **Mempool Verification (Privacy by Design):** Create a **new Bitcoin wallet** (SegWit or Taproot) and execute the **first incoming BTC transfer mandatorily from a regulated centralized exchange**. The Indexer verifies both conditions directly in the Bitcoin Mempool without capturing personal documents at that layer, in compliance with Ecuador's Organic Law on Personal Data Protection (**LOPDP**).
2.  **Whitelist Onboarding (Institutional Compliance):** Complete the complementary **KYC/KYB** controls (including Ultimate Beneficial Owner — **UBO** identification where applicable), on-chain **KYT** monitoring, and screening against **OFAC, UN, and EU** lists to obtain formal whitelist approval.
3.  **Indexer Access and `NGF•BTC•AM` Funding:** Use the `NGF•BTC•AM` Rune (`#208,645`, fixed supply of `5,930,000,000` indivisible units) to unlock access to the Indexer and mandatorily fund the operational wallet on the platform.
4.  **SPV Dossier Review:** Select a project within the three productive verticals—`RedenHousesGlobal` (sustainable housing), `RedenHousesEnergy` (clean energy generation), or `RedenHousesPlasGas` (circular economy)—and review its technical-legal dossier, audits, and the **independent SPV LLC's own operating rules**, confirming completion of the seven-phase protocol and its documentary backup on Bitcoin L1 and in `.md` format.
5.  **Value Backing Linkage (`NGF$1`) and L2 / SWAP Operations (`NGF$`):** Link project participation to `NGF$1` (`BRC-20 #128277089`, `593,000,000` units with `self_mint: true`), assigned to the project's Ordinal in its dedicated SPV wallet. For low-latency settlements on **Taproot Assets / Lightning Network**, EVM interoperability, or **SWAP** pairs with stablecoins and BTC (`NGF$/OUSD`, `NGF$/USD1`, and `NGF$/BTC`), use `NGF$` (`BRC-20 #128277099`, `5,930,000,000` units), validating only balances audited from the issuing treasury.
6.  **Quarterly Snapshots:** Maintain verified balances in the whitelisted wallet on the four fixed annual cutoff dates: **March 31, June 30, September 30, and December 31 at 23:59 UTC**.
7.  **Proportional Satoshi Distributions and Tax Recordkeeping:** Receive quarterly settlements in **satoshis** directly into the verified non-custodial wallet, calculated under the SPV operating rules via the deterministic formula:

$$R = (I_{net} - C_{rep}) \times P$$

In this formula, $I_{net}$ represents off-chain audited net revenues, $C_{rep}$ is the replacement reserve returned to the SPV for maintenance and preservation of the real-world asset, and $P$ is the assigned participation percentage. For operations conducted from Ecuador, participants must maintain records of USD value, contributed capital, and mining fees paid to support tax filings before the Internal Revenue Service (**SRI**).

8.  **Binding Governance Voting in the SPV:** Cast **binding votes** on critical decisions of the specific SPV through cryptographic signatures and encrypted ballots in the **`NGFSystem`** engine, distinct from the general consultative vote associated with `NGF•BTC•AM`.

---

## 2. Audit Checklist: Phase 2 of the 7-Phase Protocol (Comprehensive Off-Chain Due Diligence)

Within the mandatory seven-phase protocol—which precedes independent SPV incorporation (Phase 3), offering pathway definition (Phase 4), and Bitcoin L1 inscription (Phase 5)—**Phase 2** executes the technical, financial, legal, and socio-environmental audit of the physical asset and its sponsors under the Ontological Coherence doctrine.

The following matrix details the seven control dimensions and the documentary evidence criteria required before authorizing a project to advance to Phase 3.

| Audit Dimension | Control Point | Evidence & Backing Criteria |
| :--- | :--- | :--- |
| **1. Ontological Coherence & Physical Reality** | Confirm that the real estate, energy, or circular-economy asset materially exists on the ground prior to any digital representation. | Physical inspection records, verified territorial location, and classification under `RedenHousesGlobal`, `RedenHousesEnergy`, or `RedenHousesPlasGas`. |
| **2. Technical & Operational Audit** | Verify engineering studies, operational capacity, and technical sustainability of the project. | Off-chain technical opinion, Layer 2 operational telemetry projection, and engineering calculation of the replacement reserve ($C_{rep}$) for asset maintenance. |
| **3. Financial & Accounting Audit** | Validate cost structure, projected cash flows, and accounting separability prior to SPV incorporation. | Off-chain auditable net revenue models ($I_{net}$), proposed rules for participation percentage ($P$), and absence of asset commingling with parent entities. |
| **4. Legal & Corporate Audit** | Verify legal title, territorial contracts, permits, and feasibility of ring-fencing into an independent SPV LLC. | Deeds, notarizable contracts, and legal opinion ensuring risk isolation from **NESGESFINANCE ECOSYSTEM S.A.S. B.I.C.** (Ecuador) and **NESGESFinance Ecosystem S.A.S. LLC** (U.S.). |
| **5. Sponsor Due Diligence (KYC/KYB)** | Execute full KYC/KYB screening on project sponsors, legal representatives, and Ultimate Beneficial Owners (UBOs). | Corporate identity verification, screening against **OFAC, UN, and EU** lists, and data handling compliant with Ecuador's **LOPDP**. |
| **6. Socio-Environmental Impact (B.I.C. Mandate)** | Validate statutory alignment with the Collective Benefit and Interest (B.I.C.) mandate and the "Tokenization with Purpose" principle. | Assessment of positive social or environmental impact in sustainable housing, photovoltaic generation, or waste transformation under `RedenHousesPlasGas`. |
| **7. Documentary Readiness for Phase 5** | Structure the auditable dossier for future SHA-256 hashing (`OP_RETURN` / Taproot Ordinals) and `.md` backup. | Dossier classified under the 9-Level Evidence Taxonomy, blocking advancement of any item in `UNVERIFIED` or `CONTRADICTED` status. |

### Phase 2 Gate & Transition to Phase 3

Only projects achieving positive verification across all critical dimensions of the matrix may advance to **Phase 3 (Independent SPV Incorporation)**, where the dedicated LLC, separate accounting, and exclusive wallet for `NGF$1` backing are formalized. Dossiers with pending observations remain locked in off-chain evaluation without RWA Launchpad activation.
