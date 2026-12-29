# Guía Práctica del Participante (Launchpad RWA) y Checklist de Auditoría de Fase 2 — NESGESFinance Ecosystem

Este documento reúne los dos instrumentos operativos esenciales para la participación y evaluación de proyectos dentro del **Indexador de NESGESFinance Ecosystem** sobre Bitcoin (Layer 1 y Layer 2). Su estructura combina la guía paso a paso para participantes verificados en el **Launchpad RWA** y la matriz de control de **Fase 2 (*Due Diligence* Integral *Off-Chain*)** que exige la doctrina de **Coherencia Ontológica** antes de constituir cualquier Vehículo de Propósito Especial (SPV).

> **Nota de alineación técnica:** En las ediciones documentales previas cargadas en el repositorio, `NGF$` figuraba como respaldo por SPV y `NGF$1` como capa estable. Conforme a la actualización operativa vigente del ecosistema, **`NGF$1`** (`BRC-20 #128277089`, `self_mint: true`) asume el rol de **respaldo de valor por SPV**, mientras que **`NGF$`** (`BRC-20 #128277099`, `5,930,000,000` unidades) se destina al **despliegue en Capa 2 (Taproot Assets y Lightning Network) y pares SWAP** con *stablecoins* y BTC (por ejemplo, `NGF$/OUSD`, `NGF$/USD1` y `NGF$/BTC`).

---

## 1. Guía Práctica de Usuario: Participación Paso a Paso en el Launchpad RWA

La participación en proyectos físicos reales tokenizados requiere observar reglas estrictas de seguridad, verificación de canales y delimitación regulatoria antes de ejecutar cualquier interacción en el Indexador.

### 1.1 Reglas Previas de Seguridad, Custodia y Delimitación Legal

Todo participante debe verificar la autenticidad del entorno y comprender el alcance técnico de cada activo antes de iniciar el proceso de registro.

*   **Canales oficiales anti-phishing:** Operar exclusivamente mediante los dominios verificados `https://nesgesfinance.org`, `https://nesgesfinance.tech`, `https://nesgesfinancemempool.space`, `https://nesgesfinancemempool.exchange`, el repositorio `https://github.com/NESGESFinance` y los correos institucionales `info@nesgesfinance.org`, `alianzas@nesgesfinance.org` e `info.nesgesfinance@gmail.com`.
*   **Modelo no custodial y Fase Alfa:** La plataforma opera en Fase Alfa bajo un esquema **no custodial** compatible con estándares nativos **SegWit** y **Taproot** sin solicitar claves privadas. El usuario conserva la responsabilidad exclusiva sobre sus llaves y debe contemplar la variabilidad de tarifas y congestión de la mempool en Bitcoin L1/L2. El esquema institucional **Multisig 3/5** (BIP-174 / PSBT entre cinco firmantes aislados) permanece en fase de estructuración controlada (`UNVERIFIED` en la taxonomía de evidencia), por lo que no debe asumirse como activo hasta la publicación oficial de su descriptor auditado en `nesgesfinance.org`.
*   **Delimitación de `NGF•BTC•AM`:** La Rune `NGF•BTC•AM` (`#208,645`) funciona exclusivamente como instrumento técnico de utilidad, acceso al Indexador, fondeo de billetera en plataforma y voto consultivo general. No constituye un valor negociable (*security*), acción, deuda, dividendo ni promesa de rentabilidad o liquidez.

### 1.2 Ruta Secuencial de Ocho Pasos para el Participante

El ciclo completo de participación dentro del Indexador sigue una secuencia lineal desde la validación en Mempool hasta el ejercicio de gobernanza vinculante en el SPV.

1.  **Verificación en Mempool (Privacidad por diseño):** Crear una **billetera Bitcoin nueva** (SegWit o Taproot) y ejecutar la **primera transferencia entrante de BTC obligatoriamente desde un *exchange* centralizado regulado**. El Indexador comprueba ambas condiciones directamente en la Mempool sin capturar documentos personales en esa capa, en apego a la Ley Orgánica de Protección de Datos Personales (**LOPDP**) de Ecuador.
2.  **Ingreso a *Whitelist* (Cumplimiento institucional):** Completar los controles complementarios de **KYC/KYB** (incluyendo identificación del beneficiario final — **UBO** cuando aplique), monitoreo *on-chain* **KYT** y filtrado contra listas **OFAC, ONU y UE** para obtener la habilitación formal en la *whitelist*.
3.  **Acceso al Indexador y fondeo con `NGF•BTC•AM`:** Emplear la Rune `NGF•BTC•AM` (`#208,645`, suministro fijo de `5,930,000,000` unidades indivisibles) para desbloquear el acceso al Indexador y fondear obligatoriamente la billetera operativa en la plataforma.
4.  **Revisión del expediente del SPV:** Seleccionar el proyecto dentro de las tres verticales productivas —`RedenHousesGlobal` (vivienda sostenible), `RedenHousesEnergy` (generación energética limpia) o `RedenHousesPlasGas` (economía circular)— y revisar su expediente técnico-jurídico, auditorías y el **reglamento propio de su SPV LLC independiente**, confirmando que haya completado el protocolo de siete fases y su respaldo documental en Bitcoin L1 y en formato `.md`.
5.  **Vinculación de respaldo (`NGF$1`) y operación L2 / SWAP (`NGF$`):** Vincular la participación del proyecto al activo `NGF$1` (`BRC-20 #128277089`, `593,000,000` unidades con `self_mint: true`), asignado al Ordinal del proyecto en su billetera dedicada de SPV. Para liquidaciones de baja latencia en **Taproot Assets / Lightning Network**, interoperabilidad EVM o pares **SWAP** con *stablecoins* y BTC (`NGF$/OUSD`, `NGF$/USD1` y `NGF$/BTC`), utilizar `NGF$` (`BRC-20 #128277099`, `5,930,000,000` unidades), validando únicamente las asignaciones auditadas desde la tesorería emisora.
6.  **Registro en *snapshots* trimestrales:** Mantener los saldos verificados en la billetera habilitada en las cuatro fechas de corte anuales fijas: **31 de marzo, 30 de junio, 30 de septiembre y 31 de diciembre a las 23:59 UTC**.
7.  **Recepción de distribuciones en satoshis y control tributario:** Recibir las liquidaciones trimestrales en **satoshis** directamente en la billetera no custodial verificada, calculadas según el reglamento del SPV mediante la fórmula determinista:

$$R = (I_{net} - C_{rep}) \times P$$

En esta fórmula, $I_{net}$ representa los ingresos netos auditados *off-chain*, $C_{rep}$ la reserva de reposición devuelta al SPV para mantenimiento y conservación del activo real, y $P$ el porcentaje de participación asignado. Para operaciones realizadas desde Ecuador, el participante debe mantener un registro del valor en USD, el capital aportado y las comisiones de minería pagadas para respaldar sus declaraciones ante el Servicio de Rentas Internas (**SRI**).

8.  **Ejercicio de voto vinculante en el SPV:** Emitir **voto vinculante** sobre las decisiones críticas del SPV específico mediante firma criptográfica y votaciones cifradas en el motor **`NGFSystem`**, diferenciado del voto consultivo general asociado a `NGF•BTC•AM`.

---

## 2. Checklist de Auditoría: Fase 2 del Protocolo de 7 Fases (*Due Diligence* Integral *Off-Chain*)

Dentro del protocolo obligatorio de siete fases —que antecede a la constitución del SPV independiente (Fase 3), la definición de la vía de oferta (Fase 4) y la inscripción en Bitcoin L1 (Fase 5)—, la **Fase 2** ejecuta la auditoría técnica, financiera, jurídica y socioambiental del activo físico y sus promotores bajo la doctrina de Coherencia Ontológica.

La siguiente matriz detalla las siete dimensiones de control y los criterios documentales exigibles antes de autorizar el paso de un proyecto a la Fase 3.

| Dimensión de Auditoría | Punto de Control | Criterio de Evidencia y Respaldo |
| :--- | :--- | :--- |
| **1. Coherencia Ontológica y Realidad Física** | Confirmar que el activo inmobiliario, energético o de economía circular existe materialmente en el territorio antes de cualquier representación digital. | Actas de inspección física, ubicación territorial verificada y encuadre en `RedenHousesGlobal`, `RedenHousesEnergy` o `RedenHousesPlasGas`. |
| **2. Auditoría Técnica y Operativa** | Verificar estudios de ingeniería, capacidad operativa y sostenibilidad técnica del proyecto. | Dictamen técnico *off-chain*, proyección de telemetría operativa para Capa 2 y cálculo técnico de la reserva de reposición ($C_{rep}$) destinada al mantenimiento del activo. |
| **3. Auditoría Financiera y Contable** | Validar estructura de costos, flujos proyectados y separabilidad contable previa a la constitución del SPV. | Modelos de ingresos netos auditables *off-chain* ($I_{net}$), reglas propuestas para el porcentaje de participación ($P$) y ausencia de mezcla patrimonial con las entidades matrices. |
| **4. Auditoría Jurídica y Societaria** | Comprobar titularidad legal, contratos territoriales, permisos y viabilidad de encapsulamiento en SPV LLC independiente. | Escrituras, contratos notariables y dictamen legal que garantice el aislamiento de riesgos frente a **NESGESFINANCE ECOSYSTEM S.A.S. B.I.C.** (Ecuador) y **NESGESFinance Ecosystem S.A.S. LLC** (EE. UU.). |
| **5. Debida Diligencia de Promotores (KYC/KYB)** | Ejecutar KYC/KYB completo sobre promotores, representantes legales y beneficiarios finales (UBO). | Verificación de identidad societaria, filtrado contra listas **OFAC, ONU y UE**, y tratamiento de datos conforme a la **LOPDP** de Ecuador. |
| **6. Impacto Socioambiental (Mandato B.I.C.)** | Validar alineación estatutaria con el mandato de Beneficio e Interés Colectivo (B.I.C.) y el principio «Tokenización con Propósito». | Evaluación de impacto social o ambiental positivo en vivienda sostenible, generación fotovoltaica o transformación de residuos en `RedenHousesPlasGas`. |
| **7. Preparación Documental para Fase 5** | Estructurar el expediente auditable para su futura hashificación SHA-256 (`OP_RETURN` / Ordinals Taproot) y respaldo en `.md`. | Expediente clasificado bajo la Taxonomía de Evidencia de 9 Niveles, impidiendo el avance de ítems en estado `UNVERIFIED` o `CONTRADICTED`. |

### Criterio de Cierre de Fase 2 y Tránsito a Fase 3

Únicamente los proyectos que obtengan verificación positiva en todas las dimensiones críticas de la matriz pueden avanzar a la **Fase 3 (Constitución de SPV independiente)**, donde se formaliza la LLC dedicada, su contabilidad separada y su billetera exclusiva para el respaldo en `NGF$1`. Los expedientes con observaciones pendientes permanecen bloqueados en evaluación *off-chain* sin habilitación en el Launchpad RWA.
