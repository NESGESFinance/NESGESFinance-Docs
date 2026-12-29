# Custodia No Custodial, Multisig 3/5 y Taxonomía de Evidencia de 9 Niveles

**Aplica a:** Toda la infraestructura de custodia, publicación técnica y reportes de auditoría de **NESGESFinance Ecosystem**  
**Referencia de Publicación Oficial:** `https://nesgesfinance.org`

---

## 1. Modelo Operativo No Custodial

En su operación estándar (Fase Alfa y operación regular), **NESGESFinance Ecosystem** opera bajo un **modelo estrictamente no custodial** compatible con estándares nativos **SegWit** y **Taproot (P2TR)** sobre Bitcoin:

- La plataforma **no solicita ni almacena claves privadas** de los participantes.
- Las distribuciones trimestrales en satoshis y la gestión de activos se ejecutan directamente hacia billeteras controladas por cada usuario o SPV verificado.
- Cada participante asume la responsabilidad exclusiva sobre la custodia, respaldo de frases semilla y seguridad operativa de sus propias claves privadas.

---

## 2. Esquema Institucional Multisig 3/5 (BIP-174 / PSBT)

Para la custodia colegiada de reservas institucionales y tesorerías de SPVs, la arquitectura define un esquema multifirma nativo de Bitcoin (**3 de 5 firmantes independientes** mediante transacciones parcialmente firmadas **BIP-174 / PSBT**):

| Rol del Firmante | Ámbito de Control | Estado Actual |
| :--- | :--- | :--- |
| **Firmante 1** | Dirección Operativa — S.A.S. B.I.C. (Ecuador) | En estructuración controlada |
| **Firmante 2** | Administración — S.A.S. LLC (Nuevo México, EE. UU.) | En estructuración controlada |
| **Firmante 3** | Custodia Técnica Core (`NESGESFinanceTrust`) | En estructuración controlada |
| **Firmante 4** | Cumplimiento y Auditoría Independiente | En estructuración controlada |
| **Firmante 5** | Respaldo Colegiado de Contingencia | En estructuración controlada |

> **Advertencia Obligatoria de Seguridad:** El esquema **Multisig 3/5** se encuentra actualmente en fase de estructuración controlada y catalogado como **`UNVERIFIED`** dentro de la Taxonomía de Evidencia de 9 Niveles. **Ningún participante debe enviar fondos bajo supuesto de custodia multifirma activa** hasta que el descriptor público auditado sea publicado oficialmente en `https://nesgesfinance.org`.

---

## 3. Taxonomía Oficial de Evidencia de 9 Niveles

Todo componente técnico, contrato, parámetro de token o hito de custodia del ecosistema debe clasificarse de forma transparente según su nivel verificable de evidencia:

| Nivel | Clasificación | Criterio de Verificación |
| :---: | :--- | :--- |
| **1** | `VERIFIED_ONCHAIN` | Verificado directamente en Bitcoin Mainnet mediante TXID, bloque, salida `OP_RETURN` o inscripción Ordinal/BRC-20/Rune (ej. `NGF•BTC•AM`, `NGF$`, `NGF$1`). |
| **2** | `VERIFIED_SOURCE` | Verificado en el código fuente público auditable dentro de los 61 repositorios en `github.com/NESGESFinance`. |
| **3** | `VERIFIED_BUILD` | Verificado mediante compilación reproducible e integridad de artefactos de software. |
| **4** | `VERIFIED_RUNTIME` | Verificado en ejecución activa sobre nodos propios de Bitcoin Core, Esplora, `NESGESFinanceTrust` y `UASI-v5`. |
| **5** | `DOCUMENTED` | Respaldado formalmente en documentación institucional, escrituras notariadas o registros societarios (SCVS Ecuador / Nuevo México LLC). |
| **6** | `DECLARED` | Declarado en lineamientos de gobernanza o tokenómica oficial (ej. tramos con *vesting* declarados en v5.0). |
| **7** | `SIMULATED` | Probado en entornos de simulación o redes de prueba (*testnet*) sin despliegue definitivo en producción. |
| **8** | `UNVERIFIED` | En fase de estructuración controlada o pendiente de auditoría externa y publicación oficial (estado actual del **Multisig 3/5**). |
| **9** | `CONTRADICTED` | Información obsoleta, superada o contradicha por registros *on-chain* o societarios vigentes (ej. tickers transitorios previos). |
