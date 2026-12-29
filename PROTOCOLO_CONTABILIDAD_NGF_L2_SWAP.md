# Protocolo de Contabilidad, L2 y Pares SWAP de `NGF$`

**Activo:** `NGF$` · **Protocolo:** Ordinal BRC-20 (Bitcoin Layer 1)  
**Inscripción:** `#128277099` · **Bloque Génesis:** `980,730` (18 de diciembre de 2026, 20:33:32)  
**Inscription ID:** `1e40729c9182dba8eb24a6d34662812fcaa7f1cfe6a985910d0e41bc8850a475i0`  
**Dirección Emisora:** `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`

---

## 1. Parámetros Verificados On-Chain

- **JSON de despliegue:** `{"p":"brc-20","op":"deploy","tick":"NGF$","lim":"5930000000","max":"5930000000","dec":"18"}`
- **Suministro máximo / límite por mint:** `5,930,000,000` unidades (`18` decimales).
- **Rol en el ecosistema:** ***Security* de Despliegue en Capa 2, Lightning Network y SWAP.** Por su mayor volumen de suministro (`5,930,000,000`), `NGF$` es el instrumento destinado a operar en L2 y mercados de intercambio frente a *stablecoins* y BTC.

---

## 2. Control Contable de Emisión en el Indexador

Conforme al registro verificado en UniScan, el JSON de despliegue estándar de `NGF$` (`#128277099`) **no incluye la bandera `"self_mint":"true"`**. Para proteger la integridad contable frente a inscripciones externas no autorizadas, el protocolo operativo establece:

1. **Validación exclusiva desde tesorería emisora:** El backend determinista `NESGESFinanceTrust` y el **Indexador de NESGESFinance** solo reconocen y contabilizan como válidas dentro de la plataforma las inscripciones `mint` y `transfer` originadas y auditadas desde la dirección Taproot oficial `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`.
2. **Trazabilidad en MariaDB y Redis:** Toda asignación hacia canales de liquidez o billeteras verificadas queda registrada en las cinco etapas de procesamiento de bloques (`block.receive`, validación estructural, enriquecimiento UTXO/Taproot/RBF, auditoría de tarifas/CPFP e indexación).
3. **Separación de roles:** `NGF$` no sustituye a `NGF•BTC•AM` como llave de acceso al Indexador ni reemplaza a `NGF$1` como respaldo patrimonial directo por SPV.

---

## 3. Despliegue en Capa 2, Lightning Network y Pares SWAP

Aprovechando la orquestación multiprotocolo del Indexador de NESGESFinance (Ordinals, Runes, BRC-20, Lightning Network, Taproot Assets, EVM y Wrap), `NGF$` habilita las siguientes vías operativas:

- **Capa 2 (Taproot Assets y Lightning Network):** Liquidación de baja latencia, pagos operativos con comisiones mínimas y telemetría de flujos sin congestionar Bitcoin Layer 1.
- **Pares SWAP con *Stablecoins* y BTC:** Intercambio y provisión de liquidez en pares dedicados tales como **`NGF$/OUSD`**, **`NGF$/USD1`** y **`NGF$/BTC`**, tanto mediante libros de órdenes PSBT y módulos BRC-20 Swap en L1 como a través de puentes controlados en redes EVM compatibles (como Merlin Chain, Bitlayer o rollups BVM) exclusivamente dentro del Indexador.
- **Registro fiscal (Ecuador):** Toda operación realizada desde Ecuador con `NGF$` en pares SWAP o L2 debe conservar el registro del valor equivalente en USD, capital aportado y comisiones de minería para respaldar declaraciones ante el Servicio de Rentas Internas (**SRI**).
