# Política de Cumplimiento KYC/AML en Mempool, Protección de Datos (LOPDP) y Lineamientos Tributarios (SRI)

**Supervisión Transfronteriza:** Joan Santiago Ramírez Almeida (Representante Legal S.A.S. B.I.C. / Manager S.A.S. LLC) y Ezequiel Gaxiola Islas Sr (Organizer / Manager S.A.S. LLC)  
**Ámbito:** Indexador de NESGESFinance, Launchpad RWA y SPVs independientes

---

## 1. Verificación KYC/AML Inmutable en Mempool (Privacidad por Diseño)

En la capa de acceso del **Indexador de NESGESFinance**, el ecosistema implementa una validación automatizada con privacidad por diseño directamente sobre la Mempool de Bitcoin. Antes de habilitar la interacción de una billetera en plataforma, el sistema exige comprobar de manera verificable dos condiciones:

1. **Billetera de creación reciente:** La dirección no debe presentar historial previo no trazable incompatible con el perfil de ingreso.
2. **Primer fondeo desde exchange centralizado regulado:** La primera transferencia entrante de BTC hacia dicha billetera debe provenir obligatoriamente de un *exchange* centralizado sujeto a controles KYC/AML regulados.

Al validar el origen regulado de los fondos directamente en la Mempool de Bitcoin, el ecosistema evita capturar, replicar o almacenar documentos de identidad sensibles en servidores en esa capa inicial, reduciendo la superficie de exposición de datos personales.

---

## 2. Controles Institucionales Complementarios y LOPDP

Para participantes del **Launchpad RWA**, promotores de proyectos en las tres verticales (`RedenHousesGlobal`, `RedenHousesEnergy`, `RedenHousesPlasGas`) y estructuración de **SPVs**, la verificación en Mempool se complementa con controles institucionales obligatorios:

- **KYC / KYB (UBO):** Verificación de identidad de personas naturales y debida diligencia societaria de personas jurídicas, incluyendo la identificación obligatoria del **Beneficiario Final (UBO)**.
- **Monitoreo *On-Chain* (KYT):** Análisis continuo de trazabilidad transaccional para prevenir lavado de activos y financiamiento ilícito.
- **Listas de Sanciones Internacionales:** Filtrado automatizado frente a listas de la **OFAC**, la **ONU** y la **Unión Europea (UE)**.
- **Protección de Datos (LOPDP):** Todo tratamiento de información personal realizado desde la jurisdicción ecuatoriana se rige estrictamente por la **Ley Orgánica de Protección de Datos Personales (LOPDP)** de la República del Ecuador.

---

## 3. Lineamientos Tributarios para Operadores en Ecuador (SRI)

Sin perjuicio de la asesoría contable o tributaria independiente que cada participante deba contratar, toda operación ejecutada desde Ecuador con activos del ecosistema (`NGF•BTC•AM`, `NGF$`, `NGF$1` o liquidaciones trimestrales en satoshis) debe mantener un respaldo documental completo para declaraciones ante el **Servicio de Rentas Internas (SRI)** que incluya:

1. **Valoración en USD** al momento exacto de cada adquisición, intercambio (SWAP) o recepción de distribución trimestral.
2. **Capital aportado y costo base** debidamente documentado.
3. **Comisiones de minería (*network fees*)** pagadas en Bitcoin L1 o L2 asociadas a cada movimiento, para determinar con exactitud la base de ganancias de capital o ingresos gravables conforme a la normativa vigente.
