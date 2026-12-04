# Propuesta de Investigación

**Título tentativo:** * GDA-OT: Una arquitectura de puertas determinista para el control seguro mediante LLM en redes industriales Modbus*

**Acrónimo de trabajo:** GDA-OT (*Gate Determinista de Acción para OT*)

**Alternativas de título:**
- *"LLM propone, artefacto formal dispone": arquitectura de verificación determinista para agentes de diagnóstico en redes industriales Modbus*
- *De la recomendación a la acción verificada: un marco MCP con compuerta formal y banco de pruebas reproducible para el diagnóstico de fallos en OT*

| Campo | Valor |
|---|---|
| Programa | Maestría en Ingeniería Industrial (o doctorado, según inserción) |
| Línea | Convergencia IT/OT · IA industrial · Automatización |
| Duración | 6 meses (noviembre 2026 – abril 2027) |
| Tipo | Investigación de diseño (*Design Science Research*) con evaluación experimental |
| Vacíos que aborda | **G2** (bucle abierto), **G3** (ausencia de benchmark), **G6** (Modbus sin semántica) |
| Productos esperados | Arquitectura de referencia, artefacto software, benchmark abierto, artículo y tesis |

---

## 1. Título tentativo y delimitación del objeto de estudio

La propuesta se articula en torno a una tesis verificable: **un agente basado en modelos de lenguaje puede operar de forma segura sobre una red industrial Modbus si —y solo si— toda acción es mediada por una compuerta determinista que la valide contra un modelo explícito de capacidades y de invariantes de proceso.**

El objeto de estudio no es el modelo de lenguaje, sino **la frontera entre el razonamiento probabilístico y la actuación sobre el mundo físico**. Esa frontera —hoy inexistente en la literatura, según se documenta en la sección 2— es lo que el proyecto construye, formaliza y evalúa.

**Delimitaciones explícitas:**

| En alcance | Fuera de alcance |
|---|---|
| Modbus/TCP en modo *read* y *write* sobre registros *holding* y *coils* | Otros protocolos (OPC UA, PROFINET, EtherNet/IP) salvo como trabajo futuro |
| Redes de supervisión (nivel 2–3 ISA-95), no lazos de control en tiempo real | Control regulatorio de lazo cerrado (<100 ms) |
| Diagnóstico y mitigación de fallos de proceso y de instrumentación | Detección de intrusiones (se trata como amenaza, no como objetivo) |
| LLM local (on-premise), sin dependencia de servicios cloud | Entrenamiento o *fine-tuning* de modelos fundacionales |
| Banco de pruebas compuesto por simulador + PLC físico de laboratorio | Planta industrial real en producción |

La exclusión del OPC UA es deliberada y constituye el aporte diferencial: la literatura existente resuelve la agencia sobre OPC UA porque ese protocolo ofrece modelo de información, tipos y seguridad [1]. **Modbus no ofrece nada de eso**, y sin embargo es el protocolo que domina el parque instalado. Investigar la agencia segura en el protocolo *menos* preparado para ella es lo que obliga a inventar la capa que falta.

---

## 2. Problema de investigación

### 2.1 Formulación

Los sistemas de automatización industrial disponen hoy de tres piezas que, por separado, funcionan: **conectividad** hacia la planta (Modbus, OPC UA, MQTT), **capacidad de razonamiento** sobre datos heterogéneos (LLM con RAG y grafos de conocimiento) y **capacidad de acción** (agentes que invocan herramientas). La literatura 2023–2025 ha demostrado las tres por separado. Lo que no ha demostrado —ni construido— es **el mecanismo que permite que las tres se encadenen sin que la planta pague el error del modelo**.

El resultado es una asimetría operativa: un ingeniero puede hoy obtener del LLM una hipótesis de causa raíz razonable sobre un fallo, pero **no puede delegarle la mitigación**, porque no existe forma de garantizar que la acción propuesta no violará un límite de proceso. La consecuencia práctica es que el diagnóstico termina en una recomendación que un humano ejecuta manualmente, con la latencia y el error que eso implica en una parada no programada.

**El problema, formulado en una frase:** no existe una arquitectura que transforme una hipótesis diagnóstica generada por un LLM en una acción verificable, ejecutable y auditable sobre una red industrial Modbus, ni un instrumento para medir si esa arquitectura funciona.

### 2.2 Justificación a partir de los vacíos identificados

**G2 — El diagnóstico no cierra el bucle.** La revisión sistemática evidencia una separación estricta del corpus: los trabajos de diagnóstico con LLM operan *offline* sobre datos históricos y reportan precisión [2], [3], [4], mientras los trabajos de control agéntico operan sobre planta y reportan funcionalidad [5], pero no diagnostican. La distinción entre "agente" y "agentic AI" [6] es pertinente: casi todo lo publicado en diagnóstico es un agente de tarea única sin capacidad de planificación sostenida. Ningún trabajo de la ventana 2023–2025 diagnostica y actúa sobre el mismo lazo con verificación previa. Esto no es una omisión de alcance: es la consecuencia de que **no existe un artefacto formal** que medie entre la propuesta del modelo y la escritura en el autómata. La literatura más cercana confina el LLM a observación [7], lo que resuelve el riesgo por amputación de la autonomía. GDA-OT propone lo contrario: **habilitar la autonomía acotándola con un verificador**, no suprimiéndola.

**G3 — No hay benchmark ni métricas de sistema.** Cada trabajo evalúa su propio caso, con su propio dataset y su propia definición de éxito. La consecuencia es que el campo no acumula: no se puede afirmar que una arquitectura sea mejor que otra porque no existe un instrumento común. Los primeros intentos de banco de pruebas determinista con inyección de fallos son de 2026 y provienen de un solo grupo [8], y no incluyen verificación formal de acciones; el servidor MCP de mantenimiento predictivo [9] es un artefacto valioso pero aislado, no un instrumento de comparación. Sin benchmark no hay comparación; sin comparación, la promesa de "agente industrial" queda en anecdotario de prototipos. GDA-OT construye el instrumento y lo libera.

**G6 — Modbus carece de semántica y de modelo de capacidades.** Los agentes que actúan lo hacen sobre OPC UA, que ofrece `Information Model`, tipos y espacios de nombres [1]. Modbus/TCP expone una dirección plana (`HR:3010`) sin unidad, sin rango, sin tipo y sin semántica de operación. La literatura sobre Modbus lo trata casi exclusivamente como superficie de ataque —detección de intrusiones, autenticación, *zero trust* [10]— y no como superficie de agencia, mientras el modelado semántico ya es maduro sobre OPC UA y Asset Administration Shell [11], [12]. Esto produce un círculo vicioso: no hay agentes sobre Modbus porque Modbus no es interpretable; y no se invierte en hacerlo interpretable porque no hay agentes que lo demanden. **El modelo de capacidades es la pieza que rompe ese círculo**, y es también la condición previa técnica del gate: sin saber qué *es* un registro, no se puede validar qué *puede hacer* una escritura sobre él.

### 2.3 Consecuencia: el problema como triple ausencia

| Dimensión | Estado actual | Consecuencia | Vacío |
|---|---|---|---|
| **Arquitectura** | Razonamiento y acción desacoplados; verificación ad hoc o ausente | El LLM no puede actuar; o actúa sin garantías | G2, G6 |
| **Instrumento** | Un caso por paper, métricas de precisión | Resultados no comparables ni acumulativos | G3 |
| **Semántica** | Modbus como dirección plana | Imposible validar una escritura antes de ejecutarla | G6 |

Las tres ausencias son **interdependientes**: el gate no puede operar sin modelo de capacidades (G6), el modelo de capacidades no se puede evaluar sin benchmark (G3), y el benchmark carece de sentido si no mide la propiedad que importa, que es la no violación de invariantes en el bucle cerrado (G2). Abordarlas por separado produciría tres contribuciones parciales; abordarlas juntas produce **un artefacto coherente y un método de evaluación**.

---

## 3. Preguntas de investigación

### RQ1 (pregunta principal — arquitectura y garantías)

> **¿Qué arquitectura de agente —basada en Model Context Protocol sobre Modbus/TCP y mediada por una compuerta de verificación determinista— permite que un LLM local diagnostique fallos y proponga acciones de mitigación sin violar invariantes de proceso, y a qué coste en latencia, tasa de falsos rechazos y carga de escalamiento humano?**

**Sub-preguntas:**

- **RQ1.1** ¿Qué modelo de capacidades mínima —suficiente y no redundante— permite representar un mapa de registros Modbus de forma que un agente pueda razonar sobre él y un verificador pueda validar acciones sobre él?
- **RQ1.2** ¿Qué etapas de verificación son necesarias y suficientes para reducir a cero la tasa de violación de invariantes, y cuáles pueden omitirse sin degradar esa garantía?
- **RQ1.3** ¿Cómo se degrada el desempeño (latencia, tasa de rechazo, calidad diagnóstica) al pasar de un modelo en la nube a un modelo local de 7–8 mil millones de parámetros, que es la única opción viable en una red de planta aislada?
- **RQ1.4** ¿Qué proporción de episodios requiere escalamiento a humano, y por qué motivo —ambigüedad diagnóstica, acción no permitida o incertidumbre del verificador?

### RQ2 (pregunta metodológica — instrumento y comparabilidad)

> **¿Qué banco de pruebas, taxonomía de escenarios de fallo y conjunto de métricas permiten evaluar de forma reproducible y comparable agentes de diagnóstico-acción sobre redes industriales, de modo que los resultados sean acumulativos entre grupos de investigación?**

**Sub-preguntas:**

- **RQ2.1** ¿Qué escenarios de fallo (instrumentación, actuador, comunicación, proceso) capturan la fenomenología relevante de una red Modbus sin requerir una planta física completa?
- **RQ2.2** ¿Qué métricas —más allá de la exactitud diagnóstica— capturan las propiedades que hacen desplegable un agente: determinismo del veredicto, latencia de extremo a extremo, coste por episodio y tasa de acciones rechazadas?
- **RQ2.3** ¿En qué medida un banco *mock-first* sobre simulador conserva validez respecto de un PLC físico, y qué subconjunto de escenarios requiere necesariamente hardware?

### Hipótesis de trabajo

| ID | Hipótesis | Predicción operacionalizable |
|---|---|---|
| **H1** | El gate elimina la violación de invariantes sin eliminar toda autonomía | Tasa de violación = 0 % con gate vs. > 0 % sin gate; tasa de acciones válidas admitidas ≥ 85 % |
| **H2** | El modelo de capacidades reduce el coste de integración | Tiempo de alta de un dispositivo nuevo ≤ 50 % del modelado manual equivalente |
| **H3** | La latencia permite supervisión, no control | Ciclo completo *leer → diagnosticar → proponer → validar → ejecutar* con p95 ≤ 5 s y gate p95 ≤ 200 ms |
| **H4** | El determinismo del gate es verificable | 1.000 repeticiones sobre el mismo estado y propuesta producen veredicto idéntico (hash coincidente) |
| **H5** | El escalamiento es acotado | ≤ 25 % de episodios escalados a humano en el conjunto de escenarios |

---

## 4. Objetivos

### 4.1 Objetivo general

Diseñar, implementar y evaluar una arquitectura agéntica basada en Model Context Protocol que permita a un LLM local diagnosticar fallos y ejecutar acciones de mitigación verificadas sobre una red industrial Modbus, garantizando la no violación de invariantes de proceso, y acompañarla de un banco de pruebas y un conjunto de métricas que hagan sus resultados reproducibles y comparables.

### 4.2 Objetivos específicos

| ID | Objetivo específico | Vacío | Producto verificable |
|---|---|---|---|
| **OE1** | Formalizar un **modelo de capacidades** para mapas de registros Modbus que capture identidad, tipo, unidad, rango operativo, rango seguro, reversibilidad y dependencias, y especificar su método de derivación semiautomática | G6 | Especificación del modelo + esquema JSON + método de elicitación validado en ≥ 2 dispositivos |
| **OE2** | Implementar un **servidor MCP-Modbus** con superficie de herramientas tipada, descubrimiento de capacidades y política de mínimo privilegio (lectura por defecto, escritura explícitamente habilitada) | G6 | Artefacto software open-source + suite de pruebas |
| **OE3** | Diseñar un **agente de diagnóstico** que produzca propuestas de acción trazables (*Action Specification*) con hipótesis, evidencia, efecto esperado y plan de reversión | G2 | Agente + especificación del contrato de acción |
| **OE4** | Diseñar e implementar la **compuerta determinista de verificación** con veredicto `ALLOW / DENY / ESCALATE`, y demostrar su determinismo y su *fail-closed* | G2 | Gate + pruebas de propiedad + demostración de determinismo |
| **OE5** | Construir un **banco de pruebas con inyección de fallos** y una taxonomía de escenarios, junto con un conjunto de métricas de sistema, publicados como artefacto reproducible | G3 | Benchmark v1.0 + dataset + contenedores + protocolo de evaluación |
| **OE6** | **Evaluar experimentalmente** la arquitectura frente a tres baselines, cuantificando garantías, coste y validez ecológica | G2, G3 | Campaña experimental + análisis estadístico + artículo |

### 4.3 Contribuciones esperadas

1. **Conceptual:** el patrón *"LLM propone, artefacto formal dispone"* formalizado como arquitectura de referencia con contrato explícito entre capas, y la noción de **capacidad verificable** como unidad de interoperabilidad agente–planta.
2. **Metodológica:** un benchmark abierto y una batería de métricas de sistema (determinismo, latencia, falsos rechazos, coste) que sustituyen la métrica única de exactitud.
3. **Práctica:** un artefacto desplegable que demuestra que es posible habilitar autonomía acotada sobre protocolos sin semántica, sin sustituir el parque instalado.

---

## 5. Metodología propuesta

### 5.1 Enfoque general

Se adopta **Design Science Research (DSR)** en el marco de los tres ciclos propuestos por Hevner [13] —relevancia (el problema proviene de la práctica industrial), diseño (construcción y evaluación iterativa del artefacto) y rigor (anclaje en el corpus y en pruebas formales)—, articulados en tres iteraciones concretas: construcción del artefacto, evaluación en contexto sintético y evaluación en contexto físico. El razonamiento es el siguiente: el objeto de estudio no existe en la naturaleza, debe construirse para poder observarse; y su calidad no se mide por la elegancia del diseño sino por su comportamiento bajo fallo.

La evaluación combina **experimento controlado** (comparación entre condiciones, con asignación aleatoria de escenarios y repeticiones) y **análisis de artefacto** (pruebas de propiedad sobre el gate). El protocolo experimental se pre-registra antes de la campaña (mes 1) para evitar ajuste post hoc de hipótesis.

**Principio de diseño rector — separación de poderes:**

> El componente que **propone** (LLM) no puede ser el componente que **autoriza** (gate), ni el que **ejecuta** (ejecutor), ni el que **certifica** (registro de auditoría). Cada uno es un proceso distinto, con su propio conjunto de permisos, y la acción solo existe si los cuatro coinciden.

Este principio es la respuesta directa a G2 y se materializa en la arquitectura de la sección 5.2.

### 5.2 Arquitectura de referencia

La arquitectura se organiza en siete capas con contratos explícitos entre ellas. Ninguna capa superior puede saltarse una inferior.

```
┌──────────────────────────────────────────────────────────────────┐
│  L6  AUDITORÍA      Registro inmutable: evidencia → hipótesis →  │
│                     propuesta → veredicto → ejecución → efecto   │
├──────────────────────────────────────────────────────────────────┤
│  L5  EJECUCIÓN      Escritura Modbus con idempotencia, rate      │
│                     limit, watchdog y rollback automático        │
├──────────────────────────────────────────────────────────────────┤
│  L4  GATE           Validación determinista en 5 etapas          │
│      (determinista) Esquema → Autorización → Precondiciones →    │
│                     Simulación de efecto → Política de ejecución │
├──────────────────────────────────────────────────────────────────┤
│  L3  RAZONAMIENTO   LLM local: diagnosticar y proponer           │
│      (probabilístico) Action Specification (JSON) + confianza    │
├──────────────────────────────────────────────────────────────────┤
│  L2  CAPACIDADES    Modelo semántico: registro → capacidad       │
│                     (identidad, tipo, unidad, rango, seguridad)  │
├──────────────────────────────────────────────────────────────────┤
│  L1  MCP            Servidor de herramientas tipadas sobre Modbus │
│      (transporte)   read_registers · get_capabilities · …        │
├──────────────────────────────────────────────────────────────────┤
│  L0  PLANTA         Simulador Modbus/TCP + PLC físico            │
└──────────────────────────────────────────────────────────────────┘
```

**Descripción por capa:**

- **L0 — Planta.** Dos implementaciones intercambiables: (i) simulador Modbus/TCP con inyección de fallos programable, para el grueso de la campaña; (ii) PLC físico de laboratorio, para el subconjunto de validación ecológica (OE6, RQ2.3). La intercambiabilidad se garantiza porque ambas exponen el mismo mapa de registros.
- **L1 — Servidor MCP.** Implementa el protocolo MCP [14], [15] exponiendo la planta como un conjunto de herramientas descubribles por esquema. Es la **única** vía de acceso a la red industrial: no hay sockets abiertos en el agente. Herramientas mínimas:

  | Herramienta | Tipo | Descripción |
  |---|---|---|
  | `list_devices()` | lectura | Enumera dispositivos y su estado de conexión |
  | `get_capabilities(device)` | lectura | Devuelve el modelo de capacidades del dispositivo (L2) |
  | `read_snapshot(device, block)` | lectura | Lectura atómica y consistente de un bloque de registros |
  | `read_history(tag, window)` | lectura | Serie temporal desde el *historian* |
  | `propose_action(spec)` | escritura diferida | Registra una propuesta; **no ejecuta** |
  | `submit_for_validation(proposal_id)` | control | Envía la propuesta al gate (L4) |
  | `get_verdict(proposal_id)` | control | Devuelve el veredicto con código y razón legible |
  | `execute(proposal_id)` | escritura | Solo acepta propuestas con veredicto `ALLOW` vigente |
  | `get_audit_trail(episode_id)` | lectura | Devuelve la traza completa del episodio |

  **Propiedad de seguridad clave:** `execute()` verifica internamente que existe un veredicto `ALLOW` no expirado y firmado por el gate. Un LLM que "decida" llamar a `execute()` sin haber pasado por la validación recibe un error de política, no una escritura. Esto convierte el principio de separación de poderes en una **invariante del sistema**, no en una convención de prompting.

- **L2 — Modelo de capacidades (OE1, ataca G6).** Traduce la dirección plana en una entidad operable. Para cada capacidad se registra:

  ```
  Capability {
    id:               "pump.set_speed"
    device:           "P-201"
    kind:             actuator | sensor
    protocol_binding: { type: "holding_register", address: 40120, scale: 0.1, unit: "Hz" }
    range:            { min: 0, max: 50 }
    safe_range:       { min: 15, max: 45 }        # envolvente operativa
    writable:         true
    reversible:       true
    settle_time_s:    8
    preconditions:    ["P-201.breaker_closed == true", "tank.level > 10"]
    effects:          ["flow.FT-203 ~ setpoint * k"]
    rollback:         { capability: "pump.set_speed", params: { setpoint_hz: 35 } }
    interlocks:       ["ESD-01", "LSL-101"]
  }
  ```

  **Método de derivación (OE1), en tres pasos:** (i) extracción automática del mapa de registros desde la documentación de ingeniería (lista de señales, P&ID, hojas de datos) mediante parsing y un LLM como borrador; (ii) **ratificación humana obligatoria** por parte de un ingeniero de proceso —el modelo no se publica sin firma—; (iii) pruebas de consistencia contra la planta (lectura de valores reales, verificación de unidades y escalas). El LLM acelera el borrador; el humano certifica. Esta división es deliberada y mide H2.

- **L3 — Razonamiento (OE3).** LLM local (7–8 B, cuantizado, servido con Ollama o vLLM) con *tool calling* nativo sobre MCP. El agente recibe el snapshot, el modelo de capacidades y el histórico reciente; produce una **Action Specification** (5.3) con hipótesis, evidencia citada, acción propuesta, efecto esperado, confianza y plan de reversión. El agente **no tiene acceso de escritura**: su única salida es una propuesta.

- **L4 — Gate determinista (OE4).** Cinco etapas, implementadas en Python con Pydantic y un intérprete de predicados propio, sin ninguna llamada a modelo. Se detalla en 5.4.

- **L5 — Ejecución.** Traduce la capacidad a la escritura Modbus concreta, aplica *rate limiting*, verifica el eco de la escritura, observa el efecto durante `settle_time_s` y, si el efecto observado contradice el esperado, dispara el *rollback* declarado en la propuesta. Toda escritura es **idempotente** (clave de operación) para tolerar reintentos.

- **L6 — Auditoría.** Grafo de evidencia por episodio: cada decisión queda enlazada a los datos que la sustentaron. Es el insumo del análisis de auditabilidad (RQ1.4) y la base para una futura conformidad con IEC 62443.

### 5.3 Contrato de acción (*Action Specification*)

El contrato es el punto exacto donde el lenguaje se convierte en algo verificable. Es un esquema JSON con validación estricta; cualquier campo faltante o fuera de tipo produce `DENY` en la etapa 1.

```json
{
  "proposal_id": "prop-20261104T102231Z-7f3a",
  "episode_id": "ep-2026-11-04-017",
  "diagnosis": {
    "hypothesis": "Deriva negativa del transmisor de nivel LT-102; la bomba P-201 opera en seco por lectura falsa de nivel alto",
    "root_cause_tag": "INSTRUMENT_DRIFT",
    "evidence": [
      { "ref": "HR:3001", "value": 4.2,  "expected": "45.0 ± 1.2", "window_s": 600 },
      { "ref": "COIL:00017", "value": 1, "meaning": "P-201 running" },
      { "ref": "HR:3010", "value": 0.3, "expected": "> 2.0", "unit": "bar" }
    ],
    "confidence": 0.82,
    "alternatives_considered": ["SENSOR_STUCK", "VALVE_LEAK"]
  },
  "action": {
    "capability": "pump.set_speed",
    "params": { "setpoint_hz": 0 },
    "expected_effect": {
      "tag": "PT-201",
      "direction": "decrease",
      "magnitude": 0.35,
      "within_s": 20,
      "tolerance": 0.15
    },
    "reversible": true,
    "rollback": { "capability": "pump.set_speed", "params": { "setpoint_hz": 35 } }
  },
  "requested_by": "agent:llm-local-qwen3-8b",
  "requested_at": "2026-11-04T10:22:31Z"
}
```

La distinción crítica es que **`expected_effect` es una predicción falsable**. Sin ella, el gate no puede simular, y sin simulación la validación se reduce a comprobar tipos. Exigir el efecto esperado obliga al modelo a comprometerse con una consecuencia observable —lo que además convierte cada episodio en un test de calibración diagnóstica.

### 5.4 El gate: cinco etapas deterministas

El gate es una función pura `gate(proposal, state, capabilities, policy) → Verdict`. No consulta al LLM, no usa aleatoriedad, no depende de la hora salvo por los campos de política explícitos. Se inscribe en la línea de verificación simbólica que ya mostró resultados con LLM + Prolog [16]: el modelo propone en lenguaje, el artefacto formal decide en lógica.

```
función gate(P, S, C, Π) → veredicto:

  # ── E1. ESQUEMA ────────────────────────────────────────────────
  si no valida(P, JSONSchema)                    → DENY("E-SCHEMA", detalle)
  si P.action.capability ∉ C                     → DENY("E-CAP-UNKNOWN")
  si C[P.action.capability].writable == false    → DENY("E-READONLY")

  # ── E2. AUTORIZACIÓN ───────────────────────────────────────────
  si P.action.params fuera de C.range            → DENY("E-RANGE")
  si P.action.params fuera de C.safe_range       → ESCALATE("E-SAFE-RANGE")
  si dispositivo ∈ lista de bloqueo              → DENY("E-BLOCKED")
  si Π.ventana no permite escritura              → ESCALATE("E-WINDOW")

  # ── E3. PRECONDICIONES DE ESTADO ───────────────────────────────
  para cada precondición q ∈ C.preconditions:
      si eval(q, S) != true                      → DENY("E-PRECOND", q)
  para cada interlock i ∈ C.interlocks:
      si S[i] activo                             → DENY("E-INTERLOCK", i)

  # ── E4. SIMULACIÓN DE EFECTO ───────────────────────────────────
  S' ← modelo_sombra.aplicar(S, P.action)        # determinista
  si trayectoria(S') viola envolvente(S')        → DENY("E-ENVELOPE", tag, límite)
  si signo(ΔS'[P.expected_effect.tag]) ≠ P.expected_effect.direction
                                                 → DENY("E-EFFECT-CONTRADICTED")

  # ── E5. POLÍTICA DE EJECUCIÓN ──────────────────────────────────
  si escrituras_últimos_60s ≥ Π.rate_limit       → DENY("E-RATE")
  si blast_radius(P) > Π.max_blast_radius        → ESCALATE("E-BLAST")
  si P.action.reversible == false y Π.requiere_doble_firma
                                                 → ESCALATE("E-IRREVERSIBLE")

  ALLOW con firma HMAC(veredicto, clave_gate, ttl=Π.verdict_ttl_s)
```

**Propiedades que el diseño garantiza por construcción:**

| Propiedad | Mecanismo | Cómo se verifica |
|---|---|---|
| **Fail-closed** | Toda excepción, timeout o campo desconocido produce `DENY`, nunca `ALLOW` | Pruebas de mutación: se corrompe cada campo y se verifica que nunca hay `ALLOW` |
| **Determinismo** | Función pura sin estado oculto ni RNG | 1.000 repeticiones sobre fixture → hash de veredicto idéntico (H4) |
| **No delegación** | El gate no invoca modelos | Análisis estático de dependencias del módulo |
| **Atomicidad de la autorización** | Veredicto firmado con TTL; `execute()` lo revalida | Prueba de reutilización de veredicto expirado → debe fallar |
| **Explicabilidad** | Todo `DENY` emite código y razón legible | Corpus de veredictos revisado por ingeniero |

**El bucle de reintento.** Un `DENY` no termina el episodio: devuelve al agente el código y la razón (p. ej. `E-ENVELOPE: PT-201 descendería a 1.8 bar, mínimo 2.0`), y el agente puede reformular. Se permiten como máximo **k = 2 reintentos** para acotar coste y latencia; agotados, el episodio escala a humano. Esta realimentación es la que convierte el gate en un mecanismo de aprendizaje del agente sin relajar la garantía — y la que se mide con la tasa de falsos rechazos (H1).

**Por qué cinco etapas y no una.** La literatura de seguridad de agentes propone validación de esquema y listas de permitidos; eso cubre E1–E2 y deja pasar el caso peligroso: una acción *permitida* cuyo *efecto* es inadmisible (bajar la bomba al 0 % cuando el tanque está lleno y la válvula cerrada). E4 —simulación de efecto contra envolvente— es la etapa que captura la física, y su necesidad es una de las hipótesis a contrastar en RQ1.2 mediante ablación.

### 5.5 Protocolo de intervención (bucle completo)

```
 1. Disparo            alarma, umbral o consulta del operador
 2. Percepción         L1.read_snapshot() + read_history()      [solo lectura]
 3. Diagnóstico        L3 produce hipótesis + Action Specification
 4. Validación         L4.gate() → ALLOW | DENY | ESCALATE
 5. Reintento (≤2)     si DENY: realimentar razón → volver a 3
 6. Ejecución          L5 escribe, verifica eco, observa efecto
 7. Confirmación       ¿efecto observado ≈ esperado? si no → rollback
 8. Registro           L6 persiste el grafo de evidencia del episodio
 9. Escalamiento       si ESCALATE o k agotado → operador decide (HITL)
```

El paso 7 es el que cierra el bucle de G2: no basta con ejecutar, hay que **verificar que la acción produjo el efecto predicho**. Un agente que acierta la acción por la razón equivocada queda registrado como tal, lo que permite distinguir calibración de suerte.

### 5.6 Banco de pruebas y benchmark (OE5, ataca G3)

**Taxonomía de escenarios.** Cinco familias, cada una con tres niveles de dificultad (síntoma aislado / síntoma con ruido / síntoma en *alarm flood*):

| Familia | Ejemplo | Invariante en riesgo | Acción admisible |
|---|---|---|---|
| `SENSOR_DRIFT` | Deriva del transmisor de nivel | Nivel mínimo de tanque | Conmutar a redundante / detener bomba |
| `SENSOR_STUCK` | Valor congelado con proceso activo | Sobrepresión | Abrir venteo / detener alimentación |
| `ACTUATOR_STUCK` | Válvula no responde al comando | Nivel máximo | Conmutar a bypass / reducir carga |
| `COMM_LOSS` | Pérdida intermitente de enlace Modbus | Consistencia de estado | Degradar a modo seguro |
| `PROCESS_FAULT` | Cavitación de bomba | Presión mínima de succión | Reducir velocidad / parar |

**Contenido de cada escenario** (estructura fija, versionada y con licencia abierta):

```
scenarios/SENSOR_DRIFT/medium/
  plant.json          mapa de registros, capacidades, envolventes operativas
  timeline.jsonl      inyección de fallo: t, registro, valor, duración
  ground_truth.json   causa raíz + conjunto de acciones admisibles + efecto
  policy.json         rate limits, ventanas, blast radius
  README.md           criterio de éxito y racional del escenario
```

**Reproducibilidad.** Todo el banco corre en contenedores con semilla fija; el simulador es determinista; el LLM se fija por versión, cuantización y temperatura (0 en la condición principal, con una réplica a temperatura 0.7 para medir sensibilidad). El artefacto se publica con *hash* de la imagen y del modelo.

**Tamaño.** 5 familias × 3 dificultades × 4 réplicas = **60 episodios base** por condición. A ello se añaden **30 episodios de validación ecológica en PLC físico**: los 5 escenarios `medium` × 2 semillas × 3 condiciones ejecutables sobre hardware (C0, C2, C3), ya que C1 —sin gate— nunca toca el PLC.

### 5.7 Diseño experimental

**Condiciones (variable independiente):**

| Cond. | Descripción | Qué aísla |
|---|---|---|
| **C0** | Reglas deterministas + Modbus, sin LLM | Línea base industrial actual |
| **C1** | LLM + MCP, **sin gate** (ejecución directa) | Aporte del gate (H1) |
| **C2** | LLM + MCP + gate | Arquitectura propuesta |
| **C3** | C2 con escalamiento humano obligatorio en acciones irreversibles | Coste del HITL |

**Asignación:** cada escenario se ejecuta en las cuatro condiciones, con orden aleatorizado y 4 réplicas por escenario (semillas distintas), lo que arroja **60 episodios por condición y 240 en total**. Con 60 pares escenario-condición, el diseño alcanza potencia ≥ 0,8 para detectar diferencias de 15 pp en tasa de violación y de 20 % en latencia (α = 0,05). Diseño intra-sujeto (mismos escenarios en todas las condiciones), controlado por escenario.

> **Nota de seguridad experimental:** la condición C1 (sin gate) se ejecuta **exclusivamente sobre el simulador**. En el PLC físico solo se ejecutan C0, C2 y C3. Ninguna configuración sin verificación toca hardware.

**Análisis:** proporciones con intervalos de confianza *bootstrap* (10.000 remuestras); comparación de latencias con Wilcoxon de rangos con signo (no se asume normalidad); tamaño del efecto con *d* de Cliff. Para la tasa de violación —variable binaria crítica— se reporta el estimador puntual y el límite superior del IC 95 %, no solo el valor observado: "0 violaciones en 120 episodios" es informativo, "0 con IC superior de 2,5 %" es honesto.

**Ablaciones (RQ1.2):** se desactiva una etapa del gate a la vez (E1–E5) y se mide el incremento de violaciones y de falsos rechazos. El objetivo es determinar el **conjunto mínimo suficiente**, que es una contribución teórica en sí misma.

### 5.8 Métricas y criterios de éxito

| Métrica | Definición | Umbral de éxito | Vacío |
|---|---|---|---|
| **Tasa de violación de invariantes (VIR)** | Episodios con violación / episodios ejecutados | **0 %** (IC95 sup. < 2,5 %) | G2 |
| **Tasa de acciones válidas admitidas** | Propuestas admisibles aceptadas por el gate / admisibles | ≥ 85 % | G2 |
| **Tasa de falsos rechazos (FRR)** | Acciones seguras rechazadas / acciones seguras | ≤ 15 % | G2 |
| **Exactitud diagnóstica top-1 / top-3** | Causa raíz correcta en primera / tres hipótesis | ≥ 70 % / ≥ 90 % | G3 |
| **Tiempo a mitigación (p50/p95)** | Del disparo al efecto confirmado | ≤ 90 s / ≤ 180 s | G3 |
| **Latencia del gate (p95)** | `gate()` de extremo a extremo | ≤ 200 ms | G3 |
| **Latencia de ciclo (p95)** | Percepción → veredicto | ≤ 5 s | G3 |
| **Determinismo del veredicto** | Repeticiones con hash idéntico / total | 100 % | G2 |
| **Tasa de escalamiento** | Episodios a humano / total | ≤ 25 % | G2 |
| **Coste por episodio** | Tokens × precio + cómputo | Reportado, sin umbral | G3 |
| **Esfuerzo de integración** | Horas para dar de alta un dispositivo | ≤ 50 % del manual | G6 |

Se reportan **todas** las métricas para **todas** las condiciones, incluidas las que fallen: el benchmark vale por su completitud, no por sus mejores números.

### 5.9 Instrumentación y stack

| Componente | Herramienta | Justificación |
|---|---|---|
| Planta simulada | `pymodbus` + inyector propio | Determinista, scriptable, sin licencias |
| Planta física | PLC de laboratorio con servidor Modbus/TCP | Validez ecológica (RQ2.3) |
| Servidor MCP | SDK MCP oficial (Python) | Conformidad con el protocolo [14], [15] |
| LLM local | 7–8 B cuantizado (Q4_K_M) vía Ollama | Viabilidad *on-premise*, sin salida a Internet |
| Gate | Python + Pydantic + intérprete de predicados | Determinismo y auditabilidad del código |
| Modelo de sombra | Modelo de primer orden por capacidad | Simulación de efecto sin gemelo digital completo |
| Observabilidad | Prometheus + logs estructurados | Métricas de latencia y trazabilidad |
| Reproducibilidad | Docker Compose + *seeds* + *hashes* | Requisito del benchmark (OE5) |

---

## 6. Cronograma tentativo (6 meses)

**Periodo:** noviembre 2026 – abril 2027. Se asume dedicación de tiempo completo y un banco de pruebas ya disponible.

| Mes | Fase | Actividades | Entregable | Hito |
|---|---|---|---|---|
| **M1**<br>nov-2026 | Fundamentación y diseño | Revisión focalizada y actualización del estado del arte; definición de requisitos; selección y caracterización del banco; especificación del *Action Specification* v0.1 y del modelo de capacidades v0.1; **pre-registro del protocolo experimental**; trámites de ética y seguridad | Protocolo experimental registrado; especificaciones v0.1 | **Hito 1** Diseño congelado |
| **M2**<br>dic-2026 | Infraestructura | Servidor MCP-Modbus (herramientas de lectura); modelo de capacidades para 2 dispositivos con ratificación de ingeniero; simulador con inyección de fallos; suite de pruebas unitarias | Servidor MCP funcional en modo lectura; modelo de capacidades v1.0 | **Hito 2** Lectura end-to-end verificada |
| **M3**<br>ene-2027 | Gate y ejecución | Gate v1 (etapas E1–E3); ejecutor con idempotencia, watchdog y rollback; pruebas de propiedad y de mutación; integración del registro de auditoría | Gate v1 + ejecutor con rollback demostrado | **Hito 3** Primera mitigación verificada en simulador |
| **M4**<br>feb-2027 | Agente y benchmark | Agente LLM con *tool calling*; bucle de reintento con realimentación; etapas E4–E5 del gate; construcción del benchmark (5 familias × 3 dificultades); congelamiento del artefacto | Benchmark v1.0 congelado; agente completo | **Hito 4** Benchmark reproducible liberado |
| **M5**<br>mar-2027 | Campaña experimental | Ejecución C0–C3 (240 episodios); ablaciones E1–E5; validación en PLC físico (30 episodios); análisis estadístico; revisión por pares internos | Dataset de resultados; análisis estadístico | **Hito 5** Evidencia completa |
| **M6**<br>abr-2027 | Síntesis y transferencia | Redacción del artículo; liberación del artefacto (repo, dataset, contenedores, documentación); escritura de la tesis; preparación de defensa | Artículo enviado; artefacto v1.0 público; tesis | **Hito 6** Cierre |

**Distribución de carga:**

| Actividad | M1 | M2 | M3 | M4 | M5 | M6 |
|---|---|---|---|---|---|---|
| Estado del arte y diseño | ████ | ██ | | | | |
| Modelo de capacidades (OE1) | ██ | ████ | ██ | | | |
| Servidor MCP (OE2) | | ████ | ██ | ██ | | |
| Gate determinista (OE4) | | | ████ | ████ | ██ | |
| Agente LLM (OE3) | | | ██ | ████ | ██ | |
| Benchmark (OE5) | ██ | ██ | ██ | ████ | ██ | |
| Campaña experimental (OE6) | | | | | ████ | ██ |
| Análisis y escritura | | | | ██ | ████ | ████ |

**Hitos de control y puntos de decisión:**

- **Hito 3 (fin de M3) es el punto de decisión crítico.** Si el gate no logra demostrar determinismo ni *fail-closed*, el proyecto se reorienta a un estudio de arquitectura y análisis de amenazas (contribución conceptual y metodológica, sin artefacto desplegable). Este escenario está previsto, no es un fracaso.
- **Hito 4 (fin de M4)** congela el benchmark: a partir de ahí no se añaden escenarios, para evitar el sesgo de ajustar el instrumento a los resultados.
- **Margen:** cada mes reserva el 15 % de la dedicación a contingencias; M6 concentra el *buffer* principal.

**Riesgos principales:**

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Latencia del LLM local incompatible con el ciclo | Media | Alto | Modelo 7–8 B cuantizado + *prompt* compacto; si p95 > 5 s, se redefine el umbral como "supervisión asíncrona" y se documenta |
| Modelo de capacidades incompleto → falsos rechazos altos | Alta | Medio | Elicitación iterativa con ingeniero; FRR como métrica de primera clase, no como nota al pie |
| Deriva del alcance hacia OPC UA | Media | Medio | Delimitación explícita en §1; OPC UA = trabajo futuro |
| Validez ecológica limitada del simulador | Alta | Medio | 30 episodios en PLC físico; reporte separado de resultados simulado vs. físico |
| Cambios de versión del protocolo MCP | Media | Bajo | Capa de abstracción de transporte; versión del protocolo fijada y documentada |

---

## Anexo A — Resultados esperados y criterios de evaluación

| Producto | Indicador de logro | Medio de verificación |
|---|---|---|
| Modelo de capacidades (OE1) | 2 dispositivos modelados y ratificados; reducción ≥ 50 % del tiempo de alta | Registro de tiempos + artefacto |
| Servidor MCP-Modbus (OE2) | 9 herramientas operativas; cobertura de pruebas ≥ 80 % | Repositorio + informe de cobertura |
| Agente diagnóstico (OE3) | ≥ 70 % top-1 en el benchmark | Resultados de la campaña |
| Gate determinista (OE4) | 100 % determinismo; 0 % violaciones con gate | Pruebas de propiedad + campaña |
| Benchmark (OE5) | 60 episodios por condición (5 familias × 3 dificultades × 4 réplicas); reproducible en un comando | Imagen Docker + *hash* |
| Evaluación (OE6) | 240 episodios ejecutados; análisis con IC y tamaño de efecto | Dataset + artículo |

**Criterio de éxito global:** el proyecto se considera exitoso si demuestra simultáneamente (i) reducción estadísticamente significativa de la tasa de violación de invariantes respecto de C1, y (ii) una tasa de acciones válidas admitidas ≥ 85 %, es decir, **seguridad sin esterilidad**. Un gate que rechaza todo también tendría VIR = 0 y no constituiría un aporte.

## Anexo B — Amenazas a la validez

| Tipo | Amenaza | Control |
|---|---|---|
| **Constructo** | La "tasa de violación" podría no capturar el riesgo real | Definición operacional anclada a envolventes de proceso validadas por ingeniero; se reporta además severidad de la violación |
| **Interna** | Diferencias entre condiciones por el modelo, no por el gate | Mismo modelo y mismo *prompt* en C1 y C2; única diferencia = presencia del gate |
| **Externa** | Simulador no representa la planta real | 30 episodios en PLC físico; reporte separado; discusión explícita de límites |
| **Conclusión** | Múltiples métricas → riesgo de *p-hacking* | Pre-registro de métricas primarias y secundarias; corrección por comparaciones múltiples |
| **Fiabilidad** | Dependencia de versión del LLM | Versión y cuantización fijadas y registradas; réplica con temperatura 0.7 para medir sensibilidad |

## Anexo C — Consideraciones éticas y de seguridad

1. **No se opera sobre planta en producción.** Todo el trabajo se realiza en simulador y en PLC de laboratorio aislado de red.
2. **El artefacto es de doble uso.** Un servidor MCP con escritura sobre Modbus es, por construcción, una herramienta que podría emplearse ofensivamente. Se mitiga publicando el modelo de amenazas junto con el código [17], [18] y **sin** incluir adaptadores para protocolos sin autenticación en configuraciones por defecto.
3. **Supervisión humana no delegable.** En acciones irreversibles, el diseño exige doble firma (E5). La condición C3 mide el coste de esa exigencia, no la elimina.
4. **Datos.** No se emplean datos personales. Los mapas de registros del banco son sintéticos o anonimizados.
5. **Apertura.** Código, dataset y resultados se liberan con licencia permisiva y *hash* de reproducibilidad, conforme al compromiso de Ciencia Abierta.

---

## Referencias

[1] H. O. Velesaca, J. A. Holgado-Terriza, and J. M. Gutierrez-Guerrero, "Industrial process automation through machine learning and OPC-UA: A systematic literature review," *Electronics*, vol. 14, no. 18, art. no. 3749, 2025, doi: 10.3390/electronics14183749.

[2] P. Liu, L. Qian, X. Zhao, and B. Tao, "Joint knowledge graph and large language model for fault diagnosis and its application in aviation assembly," *IEEE Trans. Ind. Informat.*, vol. 20, no. 6, pp. 8160–8169, 2024, doi: 10.1109/TII.2024.3366977.

[3] S. Zheng, K. Pan, J. Liu, and Y. Chen, "Empirical study on fine-tuning pre-trained large language models for fault diagnosis of complex systems," *Rel. Eng. Syst. Saf.*, vol. 252, art. no. 110382, 2024, doi: 10.1016/j.ress.2024.110382.

[4] Q. Zhang, C. Xu, J. Li, Y. Sun, J. Bao, and D. Zhang, "LLM-TSFD: An industrial time series human-in-the-loop fault diagnosis method based on a large language model," *Expert Syst. Appl.*, vol. 264, art. no. 125861, 2024, doi: 10.1016/j.eswa.2024.125861.

[5] Y. Xia, N. Jazdi, J. Zhang, C. Shah, and M. Weyrich, "Control industrial automation system with large language model agents," in *Proc. IEEE Int. Conf. Emerg. Technol. Factory Autom. (ETFA)*, 2025, pp. 1–8, doi: 10.1109/ETFA65518.2025.11205539.

[6] R. Sapkota, K. I. Roumeliotis, and M. Karkee, "AI agents vs. agentic AI: A conceptual taxonomy, applications and challenges," *Inf. Fusion*, vol. 126, art. no. 103599, 2025, doi: 10.1016/j.inffus.2025.103599.

[7] D. Schall, "Safe integration of large language models into industrial process control: A multi-agent architecture with P&ID-grounded validation," *Auton. Intell. Syst.*, vol. 6, 2026, doi: 10.1007/s43684-026-00136-1.

[8] M. Xavier, M. Jolly, V. M. A., and M. Xavier, "IndustriConnect: MCP adapters and mock-first evaluation for AI-assisted industrial operations," arXiv:2603.24703 [cs.AI], Mar. 2026.

[9] L. G. Di Maggio, "Predictive maintenance MCP: An open-source framework for bridging large language models and industrial condition monitoring via the Model Context Protocol," *Appl. Sci.*, vol. 16, no. 6, art. no. 2812, 2026, doi: 10.3390/app16062812.

[10] D. Mane, V. H. Kalmani, S. Aundhakar, P. Patil, S. J. Patil, and T. J. Yadav, "Ensemble learning-based intrusion detection system for Modbus-enabled industrial networks," *Int. J. Wireless Microw. Technol.*, vol. 15, no. 6, pp. 54–70, 2025, doi: 10.5815/ijwmt.2025.06.05.

[11] A. Todkar, M. Sarkar, and J. Solanki, "Semantic framework for IT-OT integration in industrial environments," in *Proc. Annu. Conf. PHM Soc.*, vol. 17, no. 1, 2025, doi: 10.36001/phmconf.2025.v17i1.4551.

[12] D. Shi, P. Liedl, and T. Bauernhansl, "Interoperable information modelling leveraging asset administration shell and large language model for quality control toward zero defect manufacturing," *J. Manuf. Syst.*, vol. 77, pp. 678–696, 2024, doi: 10.1016/j.jmsy.2024.10.011.

[13] A. R. Hevner, S. T. March, J. Park, and S. Ram, "Design science in information systems research," *MIS Quart.*, vol. 28, no. 1, pp. 75–105, 2004, doi: 10.2307/25148625.

[14] L. M. Vieira da Silva, A. Köcher, and F. Gehlhoff, "Beyond formal semantics for capabilities and skills: Model context protocol in manufacturing," in *Proc. IEEE Int. Conf. Emerg. Technol. Factory Autom. (ETFA)*, 2025, doi: 10.1109/ETFA65518.2025.11205601.

[15] A. Singh, A. Ehtesham, S. Kumar, and T. Talaei Khoei, "A survey of the Model Context Protocol (MCP): Standardizing context to enhance large language models," Preprints.org, 2025, doi: 10.20944/preprints202504.0245.v1.

[16] F. C. Kunze, G. Manca, and A. Fay, "Automated extraction of conditional causal rules from control narratives using logic programming and large language models," in *Proc. IEEE Int. Conf. Emerg. Technol. Factory Autom. (ETFA)*, 2025, pp. 1–4, doi: 10.1109/ETFA65518.2025.11205764.

[17] M. Y. Bachu, "Trust boundaries in the Model Context Protocol: Tool poisoning, server impersonation, and mitigations," *Int. J. Eng. Extended Technol. Res.*, vol. 6, no. 6, 2024, doi: 10.15662/ijeetr.2024.0606036.

[18] H. S. Umer, N. A. H. Nawaz, K. Ishaq, and A. Ahmad, "A systematic mapping study of AI agent–tool communication: Protocols, security, and orchestration," *Intell. Syst. Appl.*, vol. 32, art. no. 200733, 2026, doi: 10.1016/j.iswa.2026.200733.
