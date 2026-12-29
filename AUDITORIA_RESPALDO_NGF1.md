# Especificación Técnica y Auditoría de Respaldo de Valor de `NGF$1`

**Activo:** `NGF$1` · **Protocolo:** Ordinal BRC-20 (Bitcoin Layer 1)  
**Inscripción:** `#128277089` · **Bloque Génesis:** `980,729` (18 de diciembre de 2026, 20:31:18; *Send* registrado a las 23:00:10)  
**Inscription ID:** `27b53d7ae382bd17c21fe49272a783bcb281cf2275171ebd3bc0b04e854935cbi0`  
**Dirección Emisora Exclusiva:** `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`

---

## 1. Parámetros Verificados On-Chain y Control `self_mint`

- **JSON de despliegue:** `{"p":"brc-20","op":"deploy","tick":"NGF$1","lim":"593000000","max":"593000000","self_mint":"true","dec":"18"}`
- **Suministro máximo / límite:** `593,000,000` unidades (`18` decimales) · **Output value:** `5,930 sats`.
- **Protección nativa `self_mint: true`:** Garantiza criptográficamente a nivel de protocolo BRC-20 que ninguna dirección externa pueda acuñar unidades adicionales fuera del control exclusivo de la dirección padre `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`.

---

## 2. Rol Funcional: Respaldo de Valor RWA por SPV

`NGF$1` actúa como el ***Security Token* de respaldo de valor** vinculado a cada Ordinal de proyecto tokenizado dentro de su respectivo **Vehículo de Propósito Especial (SPV)** independiente (`RedenHousesGlobal`, `RedenHousesEnergy` o `RedenHousesPlasGas`):

1. **Coherencia Ontológica (*Ex Ante*):** Ninguna unidad de `NGF$1` vinculada a un proyecto se habilita sin haber completado previamente las Fases 1 a 4 del protocolo operativo (preevaluación, *Due Diligence* técnica/financiera/jurídica, constitución de LLC SPV independiente y definición de vía de oferta).
2. **Anclaje Documental (Fase 5):** El *hash* **SHA-256** de los contratos notariados, reglamentos operativos y *scripts* del SPV se inscribe en Bitcoin Layer 1 mediante Ordinal Taproot vinculado a `NGF$1`, complementado con el respaldo documental en formato `.md` en el Indexador.
3. **Aislamiento Patrimonial:** Cada SPV mantiene contabilidad, contratos y billetera dedicada, confinando cualquier contingencia operativa o litigio dentro del propio SPV sin contaminar a las entidades matrices ni a otros proyectos.

---

## 3. Mecánica de Distribución Trimestral y Gobernanza Vinculante

Los derechos económicos derivados de los proyectos físicos pertenecen exclusivamente a los participantes verificados (**KYC/AML en Mempool**, **KYC/KYB/KYT** y *whitelist*) que mantengan `NGF$1` asignado al SPV correspondiente:

- **Cortes (*Snapshots*):** Cuatro cortes trimestrales fijos cada año a las **23:59 UTC** los días **31 de marzo, 30 de junio, 30 de septiembre y 31 de diciembre**.
- **Fórmula determinista de liquidación en satoshis:**

$$R = (I_{net} - C_{rep}) \times P$$

Donde:
- $R$: Rendimiento final en satoshis distribuido hacia billeteras no custodiales verificadas.
- $I_{net}$: Ingresos netos del proyecto auditados *off-chain*.
- $C_{rep}$: Reserva de reposición devuelta al SPV para mantenimiento y conservación del activo físico.
- $P$: Porcentaje de participación asignado conforme al reglamento del SPV.

- **Voto vinculante en SPV:** A diferencia del voto consultivo general otorgado por `NGF•BTC•AM`, la tenencia verificada de `NGF$1` en un SPV confiere voto vinculante en `NGFSystem` sobre decisiones críticas de ese vehículo específico.
- **Estado de auditoría pública:** El detalle de respaldo por proyecto y los informes de auditoría externa se publican oficialmente en `https://nesgesfinance.org` conforme cada SPV completa su Fase 6 de aprobación.
