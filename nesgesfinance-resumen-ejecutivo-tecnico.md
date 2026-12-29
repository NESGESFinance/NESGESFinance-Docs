# Resumen Ejecutivo y Técnico Integrado: NESGESFinance Ecosystem — Arquitectura Legal-Tech, Infraestructura Bitcoin y Tokenización RWA

## Resumen Ejecutivo

**NESGESFinance Ecosystem** (Núcleo Estratégico y de Gestión para Ecosistemas Sostenibles, Financieros, Tecnológicos y Tokenizados) articula una infraestructura de ingeniería *legal-tech* anclada directamente sobre **Bitcoin (Layer 1 y Layer 2)** para conectar activos del mundo real (*Real World Assets* — RWA) en los sectores de vivienda sostenible, energía limpia y economía circular con trazabilidad criptográfica inmutable. Frente a los esquemas convencionales basados en máquinas virtuales complejas (EVM) y puentes multicadena vulnerables, el ecosistema subordina toda representación digital a la existencia física verificable, la auditoría técnica y la estructuración jurídica previa del proyecto subyacente bajo la doctrina de **Coherencia Ontológica**.

En el plano societario, la operación se sostiene mediante una **arquitectura dual transfronteriza** integrada por **NESGESFINANCE ECOSYSTEM S.A.S. Sociedad de Beneficio e Interés Colectivo** en la República del Ecuador y **NESGESFinance Ecosystem S.A.S. LLC** en Nuevo México, Estados Unidos, bajo la dirección y supervisión de cumplimiento de **Joan Santiago Ramírez Almeida** (junto a **Ezequiel Gaxiola Islas Sr** en la estructura *Manager-Managed* estadounidense). Cada iniciativa productiva se encapsula en un **Vehículo de Propósito Especial (SPV)** tipo LLC independiente, aislando riesgos contables, fiscales y legales frente a la matriz y al resto del portafolio.

En su arquitectura digital definitiva, el ecosistema opera un **Modelo de Tres Activos Especializados** articulados en torno al **Indexador de NESGESFinance**: la Rune **`NGF•BTC•AM`** (`#208,645`) como único *Utility Token* de acceso y coordinación; el Ordinal BRC-20 **`NGF$1`** (`#128277089`, protegido con `self_mint: true`) como *Security Token* de **respaldo de valor** vinculado a cada Ordinal de proyecto tokenizado en su SPV; y el Ordinal BRC-20 **`NGF$`** (`#128277099`, `5,930,000,000` unidades) como *Security Token* desplegado por su mayor suministro en **Capa 2 (Taproot Assets y Lightning Network)** y en pares **SWAP con *stablecoins* y BTC** (por ejemplo, `NGF$/OUSD`, `NGF$/USD1` y `NGF$/BTC`), además de interoperabilidad EVM. Todo el entorno se respalda en 61 repositorios auditables en GitHub, el motor determinista `NESGESFinanceTrust`, un servicio universal de registro documental en formato Markdown (`.md`) y validación **KYC/AML inmutable en Mempool** con privacidad por diseño.

---

## 1. Doctrina de Coherencia Ontológica y Resolución de Fricciones RWA

La tesis institucional de NESGESFinance Ecosystem parte de un diagnóstico sobre tres fallas estructurales que impiden la adopción confiable de los activos del mundo real en mercados digitales: la opacidad en el seguimiento de obra y producción, la fragilidad técnica de contratos inteligentes complejos y puentes externos, y la desconexión jurídica entre el registro digital y la propiedad física exigible. Para resolver estas barreras, el ecosistema reemplaza la emisión especulativa por una arquitectura donde la ingeniería criptográfica y el derecho societario operan de forma sincronizada.

La siguiente matriz contrasta las fricciones identificadas en modelos convencionales frente a la solución estructural implementada por el ecosistema.

| Fricción del Mercado RWA | Riesgo en Modelos Convencionales | Resolución en NESGESFinance Ecosystem |
| :--- | :--- | :--- |
| Opacidad y asimetría de información | Registros digitales sin respaldo físico auditable ni trazabilidad continua del activo. | Coherencia Ontológica (*Estructura Ex Ante*): correspondencia indivisible entre el expediente físico auditado *off-chain* y su anclaje criptográfico verificable *on-chain*. |
| Fragilidad de contratos externos | Dependencia de máquinas virtuales complejas (EVM) en capa base y puentes vulnerables con riesgos de reentrada. | Anclaje nativo en Bitcoin L1/L2 sobre el modelo UTXO y *Proof-of-Work*, reservando la compatibilidad EVM/Wrap exclusivamente para el Indexador y la interoperabilidad de liquidez de `NGF$`. |
| Desconexión jurídica y contagio | Tokens indiferenciados desconectados de vehículos legales reales, generando ambigüedad regulatoria y riesgo cruzado. | Gobernanza societaria dual (Ecuador B.I.C. y EE. UU. LLC), separación estricta en tres activos especializados y encapsulamiento de cada proyecto en un SPV independiente. |

Esta convergencia se rige por la doctrina de **Coherencia Ontológica**, que prohíbe crear valor económico de la nada y obliga a definir jurídica y materialmente qué es cada activo antes de programar su circulación digital. Sus cuatro reglas invariantes quedan vinculadas al mandato estatutario de **Beneficio e Interés Colectivo (B.I.C.)** y al lema corporativo *«Y a tu prójimo como a ti mismo»*:

1. **Primacía de la realidad física:** Los proyectos habitacionales, energéticos y de economía circular existen materialmente y superan auditorías previas antes de recibir cualquier atestación digital.
2. **Inmutabilidad y seguridad UTXO:** El estado probatorio primario reside en Bitcoin Mainnet (con más de 15 años de operación continua y 99,98 % de disponibilidad histórica), grabando *hashes* SHA-256 en salidas `OP_RETURN` y testigos Taproot (`P2TR` con firmas Schnorr).
3. **Transparencia radical:** Exposición pública de identificadores de transacción (TXID), suministros de Runes, inscripciones BRC-20, contratos notariados, exploradores propios y repositorios de ingeniería abiertos.
4. **Delimitación funcional estricta:** Separación taxativa entre el único instrumento técnico de utilidad (`NGF•BTC•AM`), el *Security Token* de respaldo de valor patrimonial por proyecto (`NGF$1`) y el *Security Token* de despliegue en L2, Lightning y pares SWAP (`NGF$`).

> «Principio rector: definir qué es jurídicamente y físicamente cada activo antes de programar cómo circula digitalmente.»

---

## 2. Arquitectura Tecnológica de Cinco Capas e Indexador Multiprotocolo

Para impedir que contingencias técnicas, operativas o regulatorias de un nivel contaminen al resto de la plataforma, la infraestructura tecnológica separa sus responsabilidades en cinco capas integradas que abarcan desde el blindaje societario hasta la gobernanza progresiva.

La tabla siguiente detalla la función principal y los componentes actualizados de cada una de las cinco capas del ecosistema.

| Capa del Ecosistema | Función Principal | Componentes Técnicos y Jurídicos Vigentes |
| :--- | :--- | :--- |
| Capa 1 · Institucional Dual | Respaldo jurídico transfronterizo y mandato B.I.C. | NESGESFINANCE ECOSYSTEM S.A.S. B.I.C. (Ecuador) y NESGESFinance Ecosystem S.A.S. LLC (Nuevo México, EE. UU.). |
| Capa 2 · Tecnológica Base | Inmutabilidad en L1, escalabilidad en L2 e interoperabilidad | Bitcoin Mainnet (`OP_RETURN`, Ordinals/BRC-20 sobre Taproot `P2TR`, firmas Schnorr), Bitcoin Core (RPC/ZMQ), Esplora REST API, Lightning Network, Taproot Assets e Indexador multiprotocolo. |
| Capa 3 · Modelo de Tres Activos | Desacoplamiento funcional de utilidad, respaldo RWA y liquidez L2/SWAP | `NGF•BTC•AM` (Rune `#208,645` — único *Utility Token*), `NGF$1` (BRC-20 `#128277089` — *Security* de respaldo de valor por SPV) y `NGF$` (BRC-20 `#128277099` — *Security* L2, Lightning y SWAP). |
| Capa 4 · Proyectos (SPVs) | Encapsulamiento patrimonial autónomo | Vehículos de Propósito Especial (LLCs independientes) con contabilidad, reglamento, contratos, auditoría física y billetera dedicada por proyecto. |
| Capa 5 · Gobernanza | Participación consultiva, vinculante y descentralización progresiva | Motor `NGFSystem` (voto consultivo general con `NGF•BTC•AM` y voto vinculante por SPV), firma criptográfica, cifrado documental y transición planificada hacia DAO (2029–2030). |

### 2.1. El Indexador de NESGESFinance, Registro `.md` y Stack Abierto

El **Indexador de NESGESFinance** actúa como el núcleo central de orquestación del ecosistema. Desbloqueado exclusivamente mediante `NGF•BTC•AM`, el Indexador integra soporte multiprotocolo para **Ordinals, Runes, BRC-20, Lightning Network, Taproot Assets, EVM y Wrap**, permitiendo que las liquidaciones de alta velocidad y la telemetría operativa cursen por Capa 2 sin congestionar la capa base de Bitcoin.

Dentro de esta plataforma se habilita además un **servicio universal de registro y respaldo documental en formato Markdown (`.md`)**, abierto a empresas, proyectos, microempresas y público general para inscribir, respaldar y verificar documentos legales o registros de actividades directamente sobre Bitcoin. Toda la ingeniería subyacente se publica de forma auditable a través de **61 repositorios en GitHub** (`github.com/NESGESFinance`), articulados en cuatro módulos principales:

* **`NESGESFinanceTrust`:** Motor *backend* determinista escrito en TypeScript que conecta con nodos propios de Bitcoin Core (RPC/ZMQ) y Esplora para procesar cada bloque en cinco etapas (`block.receive`, validación estructural, enriquecimiento técnico UTXO/Taproot/RBF, auditoría de tarifas/CPFP e indexación), con caché en **Redis** y persistencia relacional en **MariaDB**.
* **`UASI-v5` (v5.5.0):** Capa de orquestación fiduciaria mediante APIs RESTful (`/api/v5/...`) y WebSockets para la comunicación de eventos en tiempo real.
* **`NGFSystem`:** Motor de gobernanza colegiada encargado del registro criptográfico de votaciones y la integridad documental.
* **`Core Explorer & Analytics`:** Exploradores propios accesibles en `nesgesfinance.tech`, `nesgesfinancemempool.space` y `nesgesfinancemempool.exchange` para monitoreo de mempool, bloques, tarifas de red, minería, red Lightning y detección anti-MEV.

Esta arquitectura multiprotocolo sirve de soporte directo a los tres instrumentos digitales especializados que estructuran las operaciones dentro del ecosistema.

---

## 3. Modelo Definitivo de Tres Activos Especializados (`NGF•BTC•AM`, `NGF$1` y `NGF$`)

Con las inscripciones verificadas *on-chain* el 18 de diciembre de 2026 desde la dirección Taproot **`bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`**, el ecosistema consolida su **Modelo Definitivo de Tres Activos Especializados**. Esta arquitectura delimita de forma estricta la utilidad técnica de acceso frente al respaldo de valor de cada proyecto y al instrumento desplegado en Capa 2 y pares SWAP.

La siguiente ficha técnica resume los parámetros *on-chain*, estándares y roles funcionales verificados de los tres activos vigentes.

| Activo / Ticker | Protocolo e Identificador On-Chain | Suministro y Emisión | Rol Funcional en el Ecosistema |
| :--- | :--- | :--- | :--- |
| `NGF•BTC•AM` | Rune `#208,645` (ID `923867:120`, Bloque `923,867` · 16/11/2025) | 5,930,000,000 unidades (0 decimales, 100 % *premine*, *no mintable*, *no burnable*) | Único *Utility Token* («La Llave»): desbloquea el Indexador, fondea la billetera de plataforma y otorga voto consultivo general. |
| `NGF$1` | Ordinal BRC-20 `#128277089` (Bloque `980,729` · 18/12/2026, 8:31:18 p.m.) | 593,000,000 unidades (18 decimales, protegido con `self_mint: true` por `bc1ptur3...jy3q99`) | *Security Token* de respaldo de valor RWA: se vincula y respalda el valor de cada Ordinal de proyecto tokenizado dentro de su SPV. |
| `NGF$` | Ordinal BRC-20 `#128277099` (Bloque `980,730` · 18/12/2026, 8:33:32 p.m.) | 5,930,000,000 unidades (18 decimales, límite por *mint* 5,930,000,000, despliegue estándar) | *Security* de despliegue L2 y SWAP: por su mayor suministro opera en L2 (Taproot Assets y Lightning), en pares SWAP con *stablecoins* y BTC (`NGF$/OUSD`, `NGF$/USD1`, `NGF$/BTC`) y en redes EVM. |

### 3.1. `NGF•BTC•AM`: Único *Utility Token*, Regla Editorial y Tokenómica v5.0

Grabado en el bloque `923,867` mediante la transacción `4c0b2416f3dd122025f89a62d7ff265fcee8d00e0fabd874669617cf85437c82`, **`NGF•BTC•AM`** constituye la llave técnica indispensable para acceder al Indexador de NESGESFinance, fondear la billetera operativa dentro de la plataforma y participar en votaciones consultivas generales. Su diseño indivisible y de suministro fijo impide cualquier inflación o quema posterior.

> «Regla Legal y Editorial Inquebrantable: NGF•BTC•AM se comunica exclusivamente como instrumento técnico de utilidad, coordinación y acceso. Bajo ninguna circunstancia otorga derechos económicos automáticos ni puede presentarse como valor negociable (security), acción, deuda, dividendo o promesa de rentabilidad o liquidez.»

La distribución declarada de los 5,930,000,000 de unidades en la versión `v5.0` se estructura en ocho tramos operativos, con un bloqueo (*vesting*) de tres años sobre la reserva estratégica.

| Tramo de Asignación | Porcentaje | Unidades `NGF•BTC•AM` | Propósito Operativo |
| :--- | :--- | :--- | :--- |
| Reserva Estratégica | 30 % | 1,779,000,000 | Estabilidad del ecosistema, alianzas y contingencias (*vesting* de 3 años) |
| Proyectos Productivos | 25 % | 1,482,500,000 | Incentivos operativos para proyectos RWA de impacto económico real |
| Sociales y Ambientales | 15 % | 889,500,000 | Iniciativas sin fines de lucro bajo el mandato estatutario B.I.C. |
| Alianzas y Gobernanza | 10 % | 593,000,000 | Socios estratégicos y transición futura hacia gobernanza DAO |
| Tesorería Operativa | 10 % | 593,000,000 | Operaciones diarias, mantenimiento e infraestructura técnica |
| Comunidad | 5 % | 296,500,000 | Recompensas de adopción, pruebas técnicas e incentivos comunitarios |
| Equipo Fundador | 4 % | 237,200,000 | Retención y alineación de largo plazo del equipo *core* |
| Fondo Operativo | 1 % | 59,300,000 | Gastos administrativos y gestión corriente |

### 3.2. `NGF$1`: *Security Token* de Respaldo de Valor a Proyectos RWA

Desplegado el 18 de diciembre de 2026 a las 8:31:18 p.m. (con transferencia interna *Send* registrada a las 11:00:10 p.m.) en el bloque `980,729` con el identificador `27b53d7ae382bd17c21fe49272a783bcb281cf2275171ebd3bc0b04e854935cbi0` (`109` bytes JSON, valor de salida `5,930` sats) y protegido nativamente mediante **`"self_mint":"true"`**, **`NGF$1`** asegura que ninguna entidad externa pueda acuñar unidades fuera del control de la dirección emisora `bc1ptur3s5amrqcn93r8k9rhrdjm5fmvukgdt63tjjgxrvkwmyqswqcsjy3q99`.

Dentro del ecosistema, `NGF$1` cumple el rol de *Security Token* de **respaldo de valor** destinado a vincularse con cada proyecto real estructurado y respaldar el valor de cada **Ordinal** emitido dentro de su correspondiente SPV. Al alojar la referencia documental notariada en Bitcoin L1 y custodiarse por proyecto en billeteras dedicadas, garantiza que los derechos económicos pertenezcan únicamente a participantes verificados (KYC/AML y *whitelist*) sobre ese SPV específico.

Las distribuciones económicas derivadas de la operación física del SPV se liquidan trimestralmente en satoshis hacia billeteras no custodiales verificadas, tomando *snapshots* a las 23:59 UTC los días 31 de marzo, 30 de junio, 30 de septiembre y 31 de diciembre, conforme a la fórmula determinista $R = (I_{net} - C_{rep}) \times P$, donde $I_{net}$ corresponde a los ingresos netos auditados *off-chain*, $C_{rep}$ a la reserva de reposición del activo físico y $P$ al porcentaje de participación asignado según el reglamento del SPV.

### 3.3. `NGF$`: *Security Token* de Despliegue en Capa 2, Lightning Network y SWAP

Desplegado el 18 de diciembre de 2026 a las 8:33:32 p.m. en el bloque `980,730` con el identificador de inscripción `1e40729c9182dba8eb24a6d34662812fcaa7f1cfe6a985910d0e41bc8850a475i0` (`91` bytes JSON, valor de salida `5,930` sats) y un suministro máximo de `5,930,000,000` unidades (`18` decimales), **`NGF$`** se destina —precisamente por su mayor capacidad de suministro— al **despliegue en Capa 2 (Taproot Assets y Lightning Network)** y a la operabilidad en pares **SWAP con *stablecoins* y BTC** (por ejemplo, **`NGF$/OUSD`**, **`NGF$/USD1`** y **`NGF$/BTC`**), además de puentes de liquidez en redes **EVM** compatibles (como Merlin Chain con MerlinSwap o Bitlayer con bitCow y Macaron) a través del soporte multiprotocolo del Indexador.

En términos de control operativo, dado que el JSON de despliegue estándar de `NGF$` no incluye la bandera `self_mint`, la contabilidad del Indexador y de los canales L2/SWAP valida exclusivamente las inscripciones y asignaciones auditadas desde la tesorería emisora.

La operación coordinada de estos tres instrumentos descansa sobre una estructura societaria dual diseñada para proteger legalmente cada vehículo de proyecto.

---

## 4. Gobernanza Societaria Dual y Aislamiento Patrimonial en SPVs

La sostenibilidad jurídica de NESGESFinance Ecosystem descansa en la separación operativa entre la entidad encargada de la originación territorial y el impacto socioambiental en Latinoamérica, y la entidad titular de la propiedad intelectual e infraestructura internacional en Estados Unidos.

La siguiente tabla compara los atributos registrales, el liderazgo y el rol estratégico de ambas personas jurídicas.

| Atributo Registral | Entidad 01 · República del Ecuador | Entidad 02 · Nuevo México, EE. UU. |
| :--- | :--- | :--- |
| Razón Social | NESGESFINANCE ECOSYSTEM S.A.S. Sociedad de Beneficio e Interés Colectivo | NESGESFinance Ecosystem S.A.S. LLC |
| Tipo Societario y Marco | Sociedad por Acciones Simplificada (S.A.S.) B.I.C. · Ley de Compañías / SCVS | Domestic Limited Liability Company (LLC) · NMSA 1978, Cap. 53, Art. 19 |
| Identificadores Oficiales | RUC `1091799299001` · Registro SCVS N.º `232937` | Entity ID `0008086872` · File `#3168825` |
| Registro y Vigencia | 12 de septiembre de 2025 (Trámite `2025.1.98357`) | Efectiva 5 de marzo de 2026 (Aprobada 9 de marzo de 2026 · Perpetua) |
| Domicilio y Agente | Ibarra, Provincia de Imbabura, República del Ecuador | 1500 S Apache Rd, Buckeye, AZ 85326 · Agente: United States Corporation Agents, Inc. (Albuquerque, NM) |
| Dirección y Cumplimiento | **Joan Santiago Ramírez Almeida** (Fundador, Gerente General, Representante Legal y Supervisión de Cumplimiento Transfronterizo) | Estructura *Manager-Managed*: **Ezequiel Gaxiola Islas Sr** (Organizer y Manager) y **Joan Santiago Ramírez Almeida Sr** (Manager) |
| Rol Estratégico | Coordinación tecnológica local, alianzas territoriales, *due diligence off-chain* y cumplimiento del mandato socioambiental B.I.C. | Propiedad intelectual, *compliance* internacional, infraestructura transfronteriza, canales globales y matriz de emisión / SPV |

Ninguna de las dos entidades matrices retiene propiedad directa sobre los activos inmobiliarios, energéticos o productivos de terceros. Cada proyecto estructurado se encapsula en un **Vehículo de Propósito Especial (SPV)** independiente con reglamento propio y billetera dedicada, asegurando que cualquier contingencia financiera, fiscal o litigiosa quede confinada dentro de ese SPV específico sin contagio hacia el resto del ecosistema. Este blindaje societario habilita el despliegue ordenado de las verticales productivas y su protocolo de evaluación.

---

## 5. Verticales Productivas, Protocolo de 7 Fases y Launchpad RWA

El ecosistema despliega su infraestructura sobre cuatro pilares institucionales —Tecnología (*El Cristal*), Sostenibilidad (*La Naturaleza*), Productivos (*La Energía*) y Gobernanza (*La Justicia*)— materializados en tres verticales productivas activas:

* **`RedenHousesGlobal`:** Infraestructura habitacional sostenible, desarrollo comunitario y trazabilidad documental inmobiliaria.
* **`RedenHousesEnergy`:** Generación energética limpia (plantas fotovoltaicas), eficiencia energética y sostenibilidad territorial.
* **`RedenHousesPlasGas`:** Transformación de plásticos y residuos en recursos energéticos bajo modelos de economía circular verificable.

Antes de cualquier activación digital, todo proyecto real debe completar un **protocolo obligatorio de siete fases** que materializa la Coherencia Ontológica:

1. **Solicitud y preevaluación:** Revisión de viabilidad técnica, territorial y alineación con el propósito B.I.C.
2. **Due Diligence integral:** Auditoría técnica, financiera y jurídica *off-chain* del activo físico y sus promotores.
3. **Constitución del SPV:** Creación de la LLC independiente y apertura de contabilidad separada.
4. **Definición de vía de oferta:** Estructuración regulatoria y contractual aplicable a la jurisdicción del proyecto.
5. **Inscripción en Bitcoin L1:** Anclaje inmutable del *hash* de los documentos notariados y scripts en Bitcoin Mainnet vinculados a `NGF$1` (y respaldo documental en formato `.md` en el Indexador).
6. **Aprobación:** Validación final de cumplimiento KYC/AML, *whitelist* y preparación operativa.
7. **Operación y reportes:** Seguimiento continuo, telemetría L2, reportes trimestrales y gobernanza vinculante en decisiones críticas del SPV.

Una vez aprobado el proyecto, la participación a través del **Launchpad RWA** sigue una secuencia de ocho pasos: verificación de billetera en Mempool, ingreso a *whitelist*, acceso al Indexador con `NGF•BTC•AM`, revisión del expediente del SPV, vinculación de respaldo con `NGF$1` (y uso operativo de `NGF$` en L2, Lightning y pares SWAP cuando corresponda), registro en *snapshots* trimestrales, recepción proporcional de flujos en satoshis hacia billeteras no custodiales y ejercicio de voto vinculante dentro del SPV. Para sostener la integridad de este flujo ante participantes y reguladores, cada etapa queda resguardada por controles de cumplimiento y seguridad criptográfica.

---

## 6. Cumplimiento Normativo, Custodia No Custodial y Tributación

El marco de seguridad y cumplimiento combina privacidad por diseño en capa de acceso, trazabilidad institucional y transparencia sobre el nivel real de madurez de la custodia multifirma.

En la capa de acceso del Indexador, el ecosistema implementa una **verificación KYC/AML inmutable en Mempool** que exige comprobar dos condiciones antes de habilitar la interacción: que la billetera utilizada sea de creación reciente y que su primera transferencia entrante de BTC provenga de un exchange centralizado regulado. Al quedar validado el origen en la Mempool de Bitcoin, el sistema evita capturar o almacenar documentos personales sensibles directamente en servidores en esa etapa, alineándose con la **Ley Orgánica de Protección de Datos Personales (LOPDP)** del Ecuador. Este mecanismo se complementa con debida diligencia **KYC/KYB** (incluyendo identificación de beneficiario final — UBO) para socios y SPVs, monitoreo transaccional **KYT** y filtrado contra listas de sanciones **OFAC, ONU y UE**. En materia tributaria, para operaciones realizadas desde Ecuador con activos del ecosistema, se exige mantener un registro detallado del valor en USD, capital aportado y comisiones de minería pagadas para respaldar las declaraciones ante el **Servicio de Rentas Internas (SRI)**.

Respecto a la custodia, la plataforma opera bajo un **modelo no custodial** compatible con estándares nativos SegWit y Taproot sin solicitar claves privadas. Por su parte, el esquema institucional **Multisig 3/5** (`BIP-174` / PSBT distribuido entre cinco firmantes aislados: Dirección EC, Administración US, Custodia Técnica Core, Cumplimiento/Auditoría Independiente y Respaldo Colegiado) se encuentra en **fase de estructuración controlada** y catalogado como `UNVERIFIED` dentro de la **taxonomía de evidencia de 9 niveles** del ecosistema (`VERIFIED_ONCHAIN`, `VERIFIED_SOURCE`, `VERIFIED_BUILD`, `VERIFIED_RUNTIME`, `DOCUMENTED`, `DECLARED`, `SIMULATED`, `UNVERIFIED`, `CONTRADICTED`). En consecuencia, ningún participante debe enviar fondos bajo supuesto de custodia multifirma activa hasta que su descriptor auditado sea publicado oficialmente en `nesgesfinance.org`. Este rigor en cumplimiento y evidencia guía la ejecución de la hoja de ruta institucional hasta 2030.

---

## 7. Hoja de Ruta 2025–2030, Identidad de Marca y Canales Verificados

El despliegue institucional sigue una planificación quinquenal dividida en cuatro etapas desde la constitución fundacional hasta la descentralización progresiva.

| Horizonte / Fase | Estado | Hitos Clave del Ecosistema |
| :--- | :--- | :--- |
| 2025 · Fase 1: Fundacional | Completada | Diseño de Coherencia Ontológica; constitución de `NESGESFINANCE ECOSYSTEM S.A.S. B.I.C.` en Ecuador (12/09/2025); *etching* de Rune `NGF•BTC•AM` (`#208,645`, 16/11/2025); base documental institucional. |
| 2026 · Fase 2: Expansión y Alfa | En Curso | Aprobación de `NESGESFinance Ecosystem S.A.S. LLC` en Nuevo México (marzo 2026); despliegue verificado de `NGF$1` (`#128277089`) y `NGF$` (`#128277099`) el 18/12/2026; apertura del Indexador multiprotocolo con registro `.md` y KYC/AML en Mempool; estructuración de Multisig 3/5, Lightning y pares SWAP. |
| 2027–2028 · Fase 3: Consolidación | Planificada | Diversificación de proyectos RWA en `RedenHousesGlobal`, `RedenHousesEnergy` y `RedenHousesPlasGas`; expansión en Latinoamérica; auditorías externas recurrentes y métricas estandarizadas B.I.C. |
| 2029–2030 · Fase 4: Escala Global | Proyectada | Internacionalización del estándar operativo; evolución progresiva hacia gobernanza descentralizada (DAO) y modelo *open-source* replicable. |

### 7.1. Identidad Visual Oficial, Términos Alfa y Canales Anti-Phishing

Toda producción institucional, presentación en Studio o material de prensa bajo el posicionamiento **«Tokenización con Propósito»** integra los dos signos visuales oficiales del ecosistema sobre fondo negro profundo de alto contraste (o blanco limpio en dossiers corporativos): el **logotipo oficial de `NGF•BTC•AM`** (emblema cuadrado metálico negro y plata con acentos cian y magenta superpuesto sobre la «B» dorada de Bitcoin) y el **logotipo oficial de `NESGESFinance Ecosystem`** (isotipo 3D del infinito en dorado, plata y rojo carmesí entrelazado con la «B» dorada enmarcando el distintivo `NGF•BTC•AM`, acompañado de la firma `NESGESFinance ECOSYSTEM SASLLC` y el lema «Tokenización con Propósito»).

En su condición de **Fase Alfa**, NESGESFinance no opera como banco, casa de valores ni custodio fiduciario regulado; la interacción con Bitcoin L1/L2 implica volatilidad de tarifas de red, congestión eventual de mempool y responsabilidad exclusiva del usuario sobre sus claves privadas. Para prevenir suplantaciones (*anti-phishing*), los únicos canales oficiales verificados son el portal institucional `https://nesgesfinance.org`, los exploradores `https://nesgesfinance.tech`, `https://nesgesfinancemempool.space` y `https://nesgesfinancemempool.exchange`, los repositorios en `https://github.com/NESGESFinance`, y los correos corporativos `info@nesgesfinance.org`, `alianzas@nesgesfinance.org` e `info.nesgesfinance@gmail.com`.
