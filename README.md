# NESGESFinance Ecosystem — Documentación Institucional y Técnica (`NESGESFinance-Docs`)

**Posicionamiento:** «Tokenización con Propósito» · **Lema:** *«Y a tu prójimo como a ti mismo»*  
**Entidades de Gobernanza:** **NESGESFINANCE ECOSYSTEM S.A.S. B.I.C.** (Ecuador) · **NESGESFinance Ecosystem S.A.S. LLC** (Nuevo México, EE. UU.)  
**Dirección Operativa Taproot:** `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`

---

## 1. Propósito del Repositorio

Este repositorio centraliza la documentación institucional, técnica, jurídica y de cumplimiento normativo de **NESGESFinance Ecosystem** (*Núcleo Estratégico y de Gestión para Ecosistemas Sostenibles, Financieros, Tecnológicos y Tokenizados*). La plataforma articula infraestructura de Ingeniería Legal-Tech anclada en **Bitcoin (Layer 1 y Layer 2)** para conectar activos del mundo real (**RWA**) en vivienda sostenible, energía limpia y economía circular con trazabilidad criptográfica inmutable bajo la doctrina de **Coherencia Ontológica**.

---

## 2. Arquitectura de Cinco Capas

| Capa | Denominación | Función Principal | Componentes Vigentes |
| :--- | :--- | :--- | :--- |
| **Capa 1** | Institucional Dual | Respaldo jurídico transfronterizo y mandato B.I.C. | `NESGESFINANCE ECOSYSTEM S.A.S. B.I.C.` (Ecuador · RUC `1091799299001` · SCVS `232937`) y `NESGESFinance Ecosystem S.A.S. LLC` (Nuevo México · Entity ID `0008086872` · File `#3168825`). |
| **Capa 2** | Tecnológica Base | Inmutabilidad en L1, escalabilidad en L2 e interoperabilidad | Bitcoin Mainnet (`OP_RETURN`, Ordinals/BRC-20 sobre Taproot P2TR, Schnorr), Bitcoin Core (RPC/ZMQ), Esplora REST API, Lightning Network, Taproot Assets e **Indexador de NESGESFinance** multiprotocolo. |
| **Capa 3** | Modelo de Tres Activos | Separación funcional estricta | **`NGF•BTC•AM`** (Rune `#208,645` — Utility), **`NGF$1`** (BRC-20 `#128277089` — Security respaldo de valor por SPV) y **`NGF$`** (BRC-20 `#128277099` — Security L2 / Lightning / SWAP). |
| **Capa 4** | Proyectos (SPVs) | Encapsulamiento patrimonial autónomo | Vehículos de Propósito Especial (LLCs independientes) con contabilidad, contratos, auditoría física y billetera dedicada por proyecto. |
| **Capa 5** | Gobernanza | Participación consultiva, vinculante y transición | Motor `NGFSystem` (voto consultivo general con `NGF•BTC•AM` y voto vinculante por SPV), firma criptográfica, cifrado documental y hoja de ruta hacia DAO (2029–2030). |

---

## 3. Modelo Definitivo de Tres Activos Especializados

| Activo / Ticker | Estándar e Identificador On-Chain | Suministro y Emisión | Rol Funcional en el Ecosistema |
| :--- | :--- | :--- | :--- |
| **`NGF•BTC•AM`** | Rune `#208,645` (`ID 923867:120` · Bloque `923,867` · 16/11/2025)<br>TXID: `4c0b2416f3dd122025f89a62d7ff265fcee8d00e0fabd874669617cf85437c82` | `5,930,000,000` (`0` decimales, 100 % *premine*, *no mintable / no burnable*) | **Único *Utility Token* («La Llave»):** Desbloquea el acceso al Indexador de NESGESFinance, fondea la billetera en plataforma y otorga voto consultivo general. |
| **`NGF$1`** | BRC-20 `#128277089` (Bloque `980,729` · 18/12/2026)<br>ID: `27b53d7ae382bd17c21fe49272a783bcb281cf2275171ebd3bc0b04e854935cbi0` | `593,000,000` (`18` decimales, protegido con `self_mint: true`) | ***Security Token* de Respaldo de Valor RWA:** Vinculado al valor de cada Ordinal de proyecto tokenizado en su respectivo SPV; respalda los flujos trimestrales en satoshis. |
| **`NGF$`** | BRC-20 `#128277099` (Bloque `980,730` · 18/12/2026)<br>ID: `1e40729c9182dba8eb24a6d34662812fcaa7f1cfe6a985910d0e41bc8850a475i0` | `5,930,000,000` (`18` decimales, despliegue estándar desde `bc1ptur3...jy3q99`) | ***Security* de Despliegue L2 y SWAP:** Por su mayor suministro, opera en L2 (Taproot Assets y Lightning Network), en pares SWAP con *stablecoins* y BTC (`NGF$/OUSD`, `NGF$/USD1`, `NGF$/BTC`) y en EVM. |

> **Regla Legal y Editorial Inquebrantable (`NGF•BTC•AM`):** `NGF•BTC•AM` se comunica siempre y exclusivamente como instrumento técnico de utilidad, coordinación y acceso dentro del ecosistema. Bajo ninguna circunstancia otorga derechos económicos automáticos ni puede presentarse como valor negociable (*security*), acción, deuda, dividendo ni promesa de rentabilidad o liquidez.
>
> 
* **Filtro KYT + ZK-KYC/KYB:** El ingreso verifica en mempool la trazabilidad de origen desde plataformas reguladas (KYT) y exige validación directa de identidad o beneficiario final mediante credenciales verificables (*ZK-Proofs*), cumpliendo con FinCEN/BSA, OFAC, UAFE y la LOPDP sin exponer datos personales en Bitcoin.
* **Custodia Multifirma 3/5:** Gobernanza institucional distribuida entre Dirección EC, Administración US, Custodia Técnica, Cumplimiento Independiente y Respaldo Colegiado.

---

## 4. Índice de Documentación del Repositorio

### Documentos Institucionales (Español e Inglés)
- `nesgesfinance-whitepaper-actualizado-v2.pdf` / `nesgesfinance-whitepaper-updated-en-v2.pdf`
- `nesgesfinance-perfil-corporativo-actualizado-v2.pdf` / `nesgesfinance-corporate-profile-updated-en-v2.pdf`
- `nesgesfinance-dossier-institucional-v7.pdf` / `nesgesfinance-institutional-dossier-v7-en.pdf`
- `nesgesfinance-resumen-ejecutivo-tecnico.md`
- `indexador-nesgesfinance-interactivo.html`

### Protocolos, Cumplimiento y Gobernanza (`/compliance` o `/docs`)
- `TOKENOMICA_NGF_BTC_AM_v5.md` — Distribución en 8 tramos (`5,930,000,000` unidades) y *vesting*.
- `PROTOCOLO_CONTABILIDAD_NGF_L2_SWAP.md` — Control de emisión y despliegue L2/Lightning/SWAP de `NGF$`.
- `AUDITORIA_RESPALDO_NGF1.md` — Especificación `self_mint: true` y auditoría de respaldo de valor por SPV de `NGF$1`.
- `MULTISIG_3_5_Y_TAXONOMIA_EVIDENCIA.md` — Taxonomía de 9 niveles de evidencia y estado del Multisig 3/5.
- `POLITICA_KYC_AML_MEMPOOL_LOPDP_SRI.md` — Privacidad por diseño en Mempool, KYC/KYB/KYT, OFAC/ONU/UE, LOPDP y SRI.
- `TERMINOS_FASE_ALFA_Y_CANALES_OFICIALES.md` — Condiciones operativas de Fase Alfa y canales anti-phishing.

### Contratos y Proyectos (`Proyectos - NESGESFinance/`)
- `2026-12-28-Profit-Distribution-Agreement-ES.pdf` / `EN.pdf`
- Subcarpetas por vertical productiva: `RedenHousesGlobal/`, `RedenHousesEnergy/` y `RedenHousesPlasGas/`.

---

## 5. Canales Oficiales Verificados (Anti-Phishing)

- **Portal Institucional:** https://nesgesfinance.org
- **Exploradores Técnicos y Mempool:** https://nesgesfinance.tech · https://nesgesfinancemempool.space · https://nesgesfinancemempool.exchange
- **Código Abierto (61 repositorios):** https://github.com/NESGESFinance
- **Contacto Oficial:** `alianzas@nesgesfinance.org` · `info.nesgesfinance@gmail.com`
