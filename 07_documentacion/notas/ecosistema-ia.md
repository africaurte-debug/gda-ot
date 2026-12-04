# Ecosistema de IA — Registro vivo

> Documento acumulativo de decisiones, inventario y aprendizajes sobre el stack de IA
> que uso a diario. La regla es simple: **si no está escrito aquí, no existe para el
> resumen diario.** Actualizar al final de cada sesión de trabajo.

- **Creado:** 2026-11-02
- **Última actualización:** 2026-11-02 (P0 GDA-OT: contrato del catálogo unificado con `gate.py`)
- **Proyecto ancla:** `GDA-OT` (gate de seguridad para OT industrial: `capabilities.json`, `gate.py`, `simulator.py`)

---

## 1. Inventario actual (as-of 2026-11-02)

Datos verificados leyendo `~/.config/opencode/opencode.json` y `~/.hermes/skills`.

### Plataforma
- **OpenCode V2.2.5**
- Servidor local en el **puerto 4096**
- Control remoto vía Telegram: **`@grinev/opencode-telegram-bot`** (Node.js)

### Modelo por defecto
- `opencode/deepseek-v4.1-flash-free`

### Servidores MCP configurados — 27, todos habilitados

| Área | Servidores |
|---|---|
| Investigación | `openresearch`, `omnischolar`, `context7`, `firecrawl`, `yt-transcript` |
| Documentos / Office | `office-word`, `office-excel`, `office-powerpoint`, `pandoc`, `unlimited-ocr` |
| Automatización | `n8n`, `composio`, `code-runner`, `sandbox`, `puter`, `canva` |
| Código / repos | `github`, `vscode-bridge`, `vscode-exec`, `coding-hub`, `opencode-docker` |
| Conocimiento / memoria | `hermes-memory`, `notion`, `zotero` |
| Comunicación / web | `outlook`, `chatgpt-web`, `playwright` |

### Skills instaladas — 16 en `~/.hermes/skills`
- 15 de la familia `n8n-*` (agentes, nodos IA, binarios, code nodes, credenciales, data tables, debugging, error handling, expresiones, MCP extendido, loops, configuración de nodos, subworkflows, ciclo de vida, protocolo base).
- `find-skills` para descubrir/instalar skills nuevas.

### Memoria
- Índice local: `~/.hermes-memory/f65c5d1195eb7a8f/index.db`
- Estado: **inicializado 2026-11-02** (antes vacío → por eso no había historial recuperable).
- Reindexar tras cambios: `uvx --from hermes-memory-mcp hermes-memory init /Users/alexricaurte/Projects/GDA-OT`

---

## 2. Decisiones (ADR-lite)

| Fecha | Decisión | Motivo | Estado |
|---|---|---|---|
| 2026-11-02 | Registrar el ecosistema en un doc versionado dentro del repo, no solo en el chat | El contexto de sesión se pierde; el índice de memoria estaba vacío y no había nada que resumir | Vigente |
| 2026-11-02 | Migrar el control remoto de OpenClaw / bots Python a `@grinev/opencode-telegram-bot` (Node.js) | Los intentos previos fallaban; el bot de Node quedó estable y permite controlar la Mac desde el móvil | Vigente |
| 2026-11-02 | Usar `hermes-memory` como capa de recuperación, con este `.md` como fuente | El índice se reconstruye desde los archivos, así que el doc es la verdad | Vigente |

---

## 3. Bitácora diaria

### 2026-11-02

**1. Infraestructura**
- Ecosistema montado sobre **OpenCode V2.2.5** con **27 MCPs** conectados: Notion, Office (Word/Excel/PowerPoint), Zotero, Docker, Playwright, GitHub, n8n, entre otros.
- Servidor local de OpenCode corriendo en el **puerto 4096**.

**2. Control remoto**
- Hubo fallos con **OpenClaw** y otros bots de Python.
- Migración exitosa al bot de Node.js **`@grinev/opencode-telegram-bot`**, que hoy permite controlar la Mac desde el móvil.

**3. Investigación GDA-OT**
- Existe una propuesta de investigación sobre un **Gate Determinista para Modbus**.
- En la carpeta `GDA-OT` ya están `simulator.py`, `gate.py` y `capabilities.json`.

**4. Memoria**
- Se inicializó **`hermes-memory`** para conservar el contexto de los proyectos a largo plazo (arrancó con 7 documentos indexados).

**Sesión de trabajo**
- Se detectó que el índice de memoria estaba vacío y no había historial recuperable.
- Se creó este documento como fuente única para los resúmenes diarios.

**5. P1 — Corrección de L0 (`simulator.py`)**
- Bobina: lectura corregida a `fc=1` (antes leía un holding register y la bomba parecía apagada siempre).
- Presión: divisor corregido a `500.0` → rango real 0–10 bar en lugar de 0–100.
- Pin: `pymodbus>=3.9,<3.10` (el `<4.0.0` no bastaba; `pymodbus.device` se elimina en 3.10.0).
- Catálogo: añadido `pump.pressure_sensor` (PT-103, HR 3010, escala 0.1, bar).
- Verificación en vivo contra el simulador (pymodbus 3.9.2): 7.1 bar a 35 Hz, 9.1 bar a 45 Hz, 0 bar con bomba apagada, recuperación al reencender. Todo PASS.

**6. P2 — Tejido L1/L2/L5 + prueba de fuego**
- `state_reader.py` (L2): lee `state_bindings` del catálogo y devuelve estado en unidades de ingeniería. Convierte direcciones 1-based del catálogo a 0-based de pymodbus en un solo punto.
- `actuator.py` (L5): `execute_action()` aplica `scale`, captura estado previo, escribe, verifica eco, es idempotente y hace rollback si el eco no coincide.
- `test_full_loop.py`: lazo L2→L3→L4→L5 con control negativo y rollback. **10/10 PASS**.
- `simulator.py`: `print(..., flush=True)` en los cuatro mensajes; verificado sin `-u`, los `[Evento]` salen en tiempo real.
- **Limitación conocida de L5:** asume una capacidad con un solo parámetro (`next(iter(params_schema))`). Si una capacidad futura declara dos parámetros, hay que generalizar `execute_action`.

**7. P3 — Endurecimiento y L6**
- `actuator.py`: generalizado a multi-parámetro vía `param_bindings`; si una capacidad declara varios parámetros sin bindings, falla explícito en lugar de adivinar. La limitación de P2 queda cerrada.
- `auditor.py` (L6): JSONL append-only (`O_APPEND` + `fsync`), sin API de update/delete, con `prev_hash`/`hash` SHA-256 encadenado. `verify()` detecta edición retroactiva.
- `test_gda_ot.py`: 34 pruebas. Validan el catálogo (incluida la parseabilidad de precondiciones, que habría atrapado el bug de P0) y cubren ALLOW, DENY, ESCALATE, NO_OP, ROLLBACK, multi-parámetro y manipulación del log.
- `agent_llm.py` (L3): `MockBackend` determinista por defecto y `OpenAICompatibleBackend` listo para DeepSeek/OpenCode vía `GDA_LLM_BASE_URL`/`GDA_LLM_API_KEY`/`GDA_LLM_MODEL`.
- **Hallazgo:** el servidor del puerto 4096 responde HTTP 200 en cualquier ruta porque es la UI web (SPA), no un endpoint OpenAI-compatible: `/v1/models` devuelve HTML. Por eso el LLM real no se pudo usar todavía.
- Lazo L2→L3→L4→L5→L6 ejecutado contra la planta viva; dos episodios auditados (ALLOW/EXECUTED y ESCALATE sin ejecución) con cadena verificada OK.

**8. P4 — Validación física y terreno para el LLM real**
- `validate_physics.py`: barrido 0→50 Hz en pasos de 5 Hz con L2/L5, comparación automática contra `safe_ranges` y ajuste lineal `p = k·hz`. Guarda `physics_sweep.json`.
- Resultado: `k ≈ 0.1994 bar/Hz`. A 45 Hz la planta da 9.1 bar, por encima del techo declarado de 8.0 bar → el rango `[15, 45]` era incoherente.
- Catálogo ajustado a `pump_speed_hz [15, 40]` y umbral de autorización 40. Re-verificado: COHERENTE, presión máxima en rango 7.9 bar.
- `agent_llm.py`: resolución de credenciales (env → `auth.json` de OpenCode), presets OpenRouter/DeepSeek y `--probe` sin consumo de tokens. OpenRouter respondió HTTP 200 con 415 modelos.
- pytest subió a 43/43 con dos invariantes físicos, cuatro pruebas de credenciales y el margen operacional. `test_full_loop.py` sigue en 10/10.
- **Margen operacional:** `authorization_rules` bajó de 40 a 38 Hz mientras `safe_ranges` sigue en 40 Hz. Un operator que pida 39 Hz recibe ESCALATE; un supervisor, ALLOW. El MockBackend deriva su techo de esa regla para no proponer algo que el Gate vaya a escalar.

**9. P5 — Cierre y artefactos para el paper**
- `run_experiment.py`: protocolo de 3 episodios (ALLOW 35 Hz operator, ESCALATE 39 Hz operator, DENY 45 Hz supervisor). Bootstrap a 30 Hz para que el ALLOW escriba de verdad. Corrida final con 5 repeticiones: 15/15 episodios con el veredicto esperado; resumen en `experiment_summary.json` con hashes, latencias, traza y ambiente.
- `make_figures.py`: genera las cuatro figuras del paper desde datos reales (`physics_sweep.json` + `experiment_summary.json`). Salida PNG 300 dpi + PDF vectorial en `plots/`.
- pytest 44/44. **Prototipo congelado** para la fase de escritura: `gate.py` (SHA-256 `5cffbc35…`), `capabilities.json` (40 Hz físico / 38 Hz operador), `physics_sweep.json`, `experiment_summary.json` y `plots/` son los artefactos de referencia.

---

## 4. Pendientes abiertos

- [x] Reconstruir los temas tratados hoy sobre el ecosistema de IA — registrado en la bitácora del 2026-11-02.
- [ ] Definir si los 27 servidores MCP están todos en uso real o hay ruido que conviene desactivar.
- [ ] Revisar si las 15 skills de `n8n-*` se usan o solo ocupan contexto.
- [ ] Decidir cadencia de actualización de este documento (¿fin de cada sesión?).

---

## 5. Convención de uso

1. Al cerrar una sesión con decisiones nuevas → añadir entrada en **Bitácora** y, si aplica, fila en **Decisiones**.
2. Cambios en el stack (nuevo MCP, skill, modelo) → actualizar **Inventario** con la fecha.
3. Reindexar memoria después de escribir.
4. El resumen diario se genera leyendo este archivo, no el historial del chat.

---

## 6. Limitaciones conocidas

### Búsqueda BM25: sin coincidencia multi-palabra
El índice de `hermes-memory` usa **BM25 puro, sin embeddings semánticos**. Consecuencias prácticas:

- **Fallan** las consultas de varias palabras que exigen coincidencia conjunta: `"openclaw telegram"` devuelve 0 resultados aunque ambos términos existan en el mismo párrafo.
- **Funcionan** los términos distintivos sueltos: `openclaw`, `modbus`, `deepseek`, `ecosistema` devuelven el documento correcto con cita a ruta.
- Los sinónimos no se resuelven: buscar `"bot de mensajería"` no encuentra `telegram`.

**Regla operativa:** consultar con **una palabra clave distintiva a la vez** y repetir la búsqueda con variantes si hace falta. Si en el futuro se requiere búsqueda semántica real, existe `hermes-memory embed` para poblar embeddings, pero hoy el índice no los tiene.

---

## 7. Estado del Proyecto GDA-OT

Auditoría del 2026-11-02 sobre `simulator.py`, `gate.py` y `capabilities.json`.
Verificada ejecutando el código, no solo leyéndolo.

### 7.1 · Inventario de componentes

| Archivo | Rol | Estado real |
|---|---|---|
| `simulator.py` | Planta Modbus TCP en puerto 5020, `ProductCode = 'Sim-L0'` | **Operativo** tras P1; logs con `flush=True` |
| `gate.py` | Capa L4, función pura `evaluate()` con 5 etapas | **Funciona**: su demo pasa los 9 casos A–I |
| `capabilities.json` | Catálogo declarativo (3 capacidades) | **Compatible** tras P0; P1 añadió el sensor de presión |
| `state_reader.py` | Capa L2, adquisición de estado desde `state_bindings` | **Nuevo en P2**, verificado |
| `actuator.py` | Capa L5, escritura con escala, eco y rollback | **Operativo**; multi-parámetro desde P3 |
| `test_full_loop.py` | Prueba de fuego L2→L3→L4→L5 + control negativo | **10/10 PASS** |
| `agent_llm.py` | Capa L3, propuesta de Action Spec (mock + OpenAI-compatible) | **Nuevo en P3**; proveedores OpenRouter/DeepSeek listos |
| `auditor.py` | Capa L6, log append-only con cadena SHA-256 | **Nuevo en P3**, `audit.log.jsonl` |
| `validate_physics.py` | Barrido 0–50 Hz que compara la planta con `safe_ranges` | **Nuevo en P4**; omite L4 a propósito, solo simulador |
| `physics_sweep.json` | Curva medida y veredicto del último barrido | Generado en P4 |
| `run_experiment.py` | Protocolo reproducible de 3 episodios (ALLOW / ESCALATE / DENY) | **Nuevo en P5**; 5 corridas × 3 episodios, 100 % acierto |
| `experiment_summary.json` | Resultados, hashes y ambiente de la última corrida | Generado en P5 |
| `make_figures.py` | Figuras del paper a partir de datos reales | **Nuevo en P5** |
| `plots/` | `fig_pressure_vs_speed`, `fig_loop_architecture`, `fig_experiment_timeline` y `fig_gate_decisions` (PNG 300 dpi + PDF) | Generadas en P5 |
| `test_gda_ot.py` | Suite pytest del catálogo y del lazo | **44/44 PASS** |

Fortalezas del gate: cortocircuito por etapa, `try/except` que nunca lo deja caer, traza completa por etapa y `sanitized_action` emitido solo en ALLOW.

### 7.2 · Hallazgo crítico: contrato roto entre catálogo y gate

Evidencia empírica:

```
gate.evaluate(spec, state, json.load('capabilities.json'))
→ DECISIÓN: DENY | ETAPA: schema
→ Acción 'pump.set_speed' no está en el catálogo de capacidades.
```

Causa raíz: el JSON es `{"capabilities": [ {...} ]}` (lista), mientras `gate.py` hace `caps[action]` y espera un dict plano indexado por acción.

Desalineaciones acumuladas:

| Concepto | `capabilities.json` original | `gate.py` espera |
|---|---|---|
| Parámetro | `setpoint_hz` · 0–50 Hz | `speed_pct` · 0–100 % |
| Rango seguro | `safe_range: {min, max}` | `safe_ranges: {"clave": [lo, hi]}` |
| Efectos | `effects: [{tag, direction, magnitude}]` | `effect` / `effect_mapping` |
| Agentes | **ausente** | `authorized_agents`, `authorization_rules` |
| Política | **ausente** | `policy: {max_delta, cooldown_s, rate_limit}` |
| Precondición | `"HR:3001 > 10.0"` | regex `^(\w+)\s*(op)\s*(.+)$` |
| Rollback | `{capability, params}` | `{action, params}` (nadie lo consume) |

La precondición es un fallo silencioso: `\w+` no acepta `:`.

```
'HR:3001 > 10.0'    → NO parsea
'coil:00017 == 1'   → NO parsea
'pump_on == true'   → OK
```

Ambos archivos describen **la misma intención de seguridad en dos vocabularios distintos** (nivel > 10 % y bomba encendida), y `interlocks` no lo evalúa ningún componente.

### 7.3 · Bugs del simulador (L0)

1. **Bomba siempre "apagada" — bloqueante.** Se inicializa la bobina con `setValues(1, 16, [True])`, pero el worker lee `getValues(3, 16, ...)`. La función 3 es *holding registers*, no coils: lee un HR en 16 que siempre vale 0 ⇒ `current_status` siempre `False` ⇒ presión queda en 0 y el nivel sube indefinidamente. **→ Corregido en P1 (lectura con fc=1).**
2. **Presión 10× alta.** `(current_speed/50.0)*100` con velocidad ya escalada ×10: a 35.0 Hz da 700 → **70.0 bar**, no 7.0. El comentario dice "0–10 bar"; debería ser `/500.0`. **→ Corregido en P1.**
3. **Dependencia sin pin.** `pymodbus>=3.0.0` sin techo. **→ Corregido en P1, pero el límite real no es 4.0.0:** `pymodbus.device` (de donde el simulador importa `ModbusDeviceIdentification`) desaparece en **3.10.0**. Verificado empíricamente: 3.9.2 OK · 3.10.0 FAIL · 3.16.1 FAIL. El pin efectivo es `pymodbus>=3.9,<3.10`.
4. **La dinámica contradice al catálogo.** El gate simula el efecto declarado (presión +0.3 en 10 s), pero la planta salta la presión instantáneamente por fórmula. El gate predice un mundo que no es el que corre. **Pendiente: se resuelve en L5.**

### 7.4 · Capas L0–L6

**Advertencia:** no existe documento en el repo que defina L0–L6. Las únicas pistas son `'Sim-L0'` y `"Capa L4"` en los headers. El siguiente mapeo es **inferencia**, pendiente de confirmación.

| Capa | Interpretación propuesta | Estado |
|---|---|---|
| **L0** Proceso / planta | `simulator.py` | **Operativo** (P1) |
| **L1** Binding de protocolo | `protocol_binding` + `state_bindings` | **Implementado**: `state_reader`/`actuator` consumen dirección y escala |
| **L2** Adquisición de estado | `state_reader.py` → `{tank_level_pct, pressure_bar, pump_on, pump_speed_hz}` | **Operativo** (P2) |
| **L3** Intención (LLM) | `agent_llm.py`: `MockBackend` + backend OpenAI-compatible inyectable | **Operativo** (mock); OpenRouter verificado con `--probe`, falta la primera llamada real |
| **L4** Gate determinista | `gate.py` | **Sólido** y ya integrado en el lazo |
| **L5** Ejecución / actuación | `actuator.py`: escala, eco, idempotencia, rollback y multi-parámetro | **Operativo** (P2 + P3) |
| **L6** Auditoría | `auditor.py`: JSONL append-only con cadena SHA-256 | **Operativo** (P3), `audit.log.jsonl` generado |

Lectura histórica (pre-P2): existían los dos extremos (planta y árbitro) sin el tejido que los une. Desde P2/P3 están L1, L2, L5 y L6; el lazo completo L2→L3→L4→L5→L6 corre contra la planta.

### 7.5 · Plan por prioridades

| Prio | Paso | Estado |
|---|---|---|
| **P0** | Unificar contrato: reescribir `capabilities.json` al esquema del gate, unidades de ingeniería canónicas, precondiciones simbólicas, `authorized_agents`, `policy`, `rollback` unificado | **Completado 2026-11-02** |
| **P1** | Corregir L0: `fc` de la bobina, fórmula de presión, pin de `pymodbus<4`, añadir sensor de presión | **Completado 2026-11-02**, verificado en vivo |
| **P2** | Construir L2 (`state_reader.py`), L1/L5 (`actuator.py` con escala + rollback) y L3 (stub de agente) | **Completado 2026-11-02**, lazo completo 10/10 PASS |
| **P3** | `pytest` sobre el JSON real, L6 (log append-only con `intent_id`) y validar que `safe_ranges` coincida con la dinámica real | **Completado 2026-11-02**: 44/44 pytest, L6 con cadena de hashes |
| **P4** | Validación física de `safe_ranges` con barrido real, margen operacional y terreno para el LLM real | **Completado 2026-11-02**: físico 40 Hz / operador 38 Hz, OpenRouter `--probe` OK |
| **P5** | Cierre del prototipo: experimento de 3 episodios, figuras y congelado para escritura | **Completado 2026-11-03**: 5 corridas × 3 episodios PASS, 4 figuras en `plots/` |

**Decisión de diseño:** `gate.py` no se modifica. Su lógica es la parte sana; todo el trabajo es contrato, L0 y capas ausentes.

### 7.6 · Validación física del rango seguro (P4)

`validate_physics.py` recorre 0→50 Hz en pasos de 5 Hz usando L2 para leer y L5 para escribir. **Omite el Gate a propósito** (necesita visitar consignas inseguras), así que es una herramienta de caracterización, no operativa.

Curva medida (`physics_sweep.json`, `k ≈ 0.1994 bar/Hz`):

| Consigna | Presión | ¿Dentro del rango nuevo? |
|---|---|---|
| 15 Hz | 3.0 bar | sí |
| 25 Hz | 5.0 bar | sí |
| 35 Hz | 7.0 bar | sí |
| **40 Hz** | **7.9 bar** | **sí, en el borde** |
| 45 Hz | 9.1 bar | **no** — rompe el techo de 8.0 bar |
| 50 Hz | 10.0 bar | no |

Hallazgo: el rango anterior `[15, 45]` Hz era **incoherente** con `pressure_bar ≤ 8.0`. A 45 Hz la planta entrega 9.1 bar, 1.1 bar por encima del techo. Ajuste aplicado:

- `safe_ranges.pump_speed_hz`: `[15, 45]` → **`[15, 40]`** (límite físico).
- `authorization_rules[0].limit`: `45` → **`40`** (se mantiene `op: ">"`, así que pedir exactamente 40 Hz seguía siendo ALLOW para operator). **Luego se bajó a 38** para dejar margen operacional: ver 7.7.
- La velocidad teórica máxima para no pasar de 8.0 bar es `8.0 / 0.1994 ≈ 40.2 Hz`, por lo que 40 Hz deja 0.1 bar de margen.

Se añadieron dos invariantes a pytest para que esto no vuelva a pasar en silencio:

- `test_safe_ranges_compatibles_con_la_curva_medida`: `vel_max · k ≤ techo_presión + 0.05`, leyendo `k` de `physics_sweep.json`.
- `test_umbral_de_autorizacion_dentro_del_rango_seguro`: el umbral de rol no puede caer fuera del rango seguro (regla inalcanzable).

### 7.7 · Margen de seguridad operacional

Decisión: **separar el techo de autorización del límite físico**. Un operador no debe poder llevar la planta al borde exacto de su envolvente; ese último tramo queda para supervisión humana.

| Nivel | Velocidad | Presión esperada | Quién puede pedirla |
|---|---|---|---|
| Rango seguro (físico) | 15–40 Hz | 3.0–7.9 bar | — |
| Autorización de `operator` | ≤ **38 Hz** | ≤ 7.6 bar | `agent-operator-1` con rol operator |
| Zona de supervisión | 38 < Hz ≤ 40 | 7.6–7.9 bar | rol `supervisor` (`agent-supervisor`) |

Configuración aplicada:

- `safe_ranges.pump_speed_hz` se mantiene en **`[15, 40]`**.
- `authorization_rules[0].limit` baja de **40 a 38** con `op: ">"`: pedir 39 Hz con rol operator devuelve **ESCALATE** en la etapa `authorization`; el mismo 39 Hz con rol supervisor devuelve **ALLOW**.
- Pedir 40.5 Hz sigue siendo **DENY** en `simulation`, incluso para supervisor: el margen operacional no amplía el rango físico.

Consecuencia en L3: `MockBackend` ahora calcula su techo desde `authorization_rules` y no propone por encima de 38 Hz, para no generar propuestas que el Gate vaya a escalar. El prompt del LLM real incluye `authorization_rules` y `authorized_agents` por la misma razón.

Pruebas nuevas: `test_margen_operacional_39hz` (operador → ESCALATE, supervisor → ALLOW), `test_el_limite_fisico_sigue_siendo_40hz` (40 Hz ALLOW, 40.5 Hz DENY) y `test_mock_respeta_el_techo_operativo`.

### 7.8 · Conexión del LLM real (L3)

`agent_llm.py` ya no depende de variables de entorno manuales. Resolución:

1. `GDA_LLM_API_KEY` si existe (máxima prioridad, útil para CI).
2. `~/.local/share/opencode/auth.json` (o `OPENCODE_AUTH_PATH`) en la entrada del proveedor.
3. Sin credencial → error explícito, nunca se imprime la clave.

Presets incluidos: `openrouter` (`https://openrouter.ai/api/v1`, modelo `deepseek/deepseek-chat`) y `deepseek` (`https://api.deepseek.com/v1`, `deepseek-chat`). `--probe` valida con `GET /models` sin gastar tokens.

Verificación ejecutada:

```
python agent_llm.py --provider openrouter --probe
[L3] credencial de 'openrouter' desde auth.json:openrouter
[probe] openrouter: HTTP 200 · 415 modelos
```

Pendiente para el siguiente paso: la primera llamada real a `POST /chat/completions` (`--provider openrouter --check`), que sí consume tokens. La propuesta pasa por `validate_proposal()` antes del Gate, así que un modelo que alucine parámetros no llega a L4.

### 7.9 · Primera propuesta real (OpenRouter, 2026-11-02)

Ejecutado `python agent_llm.py --provider openrouter --check` contra la planta viva. El modelo `deepseek/deepseek-chat` devolvió:

```json
{"action": "pump.set_speed", "params": {"setpoint_hz": 38},
 "agent_id": "agent-operator-1", "intent_id": "intent-001",
 "rationale": "Aumentar velocidad de bomba dentro de rango seguro y autorizado"}
```

El LLM respetó por sí solo el techo operacional de 38 Hz (se le entregaron `authorization_rules` en el prompt). Gate: **ALLOW** en las cinco etapas. L5 ejecutó `setpoint_hz=380` raw con eco verificado; L2 releyó 38.0 Hz / 7.4 bar (desde 35.0 Hz / 6.8 bar). Episodio registrado en L6 como `seq=3`, cadena verificada OK con 3 episodios.

Conclusión: el lazo L3(LLM real)→L4→L5→L6 funciona de extremo a extremo; no fue necesario el mock.

### 7.10 · Experimento de cierre (3 episodios)

`run_experiment.py` ejecuta un protocolo reproducible y guarda `experiment_summary.json`. Antes de E1 hace un *bootstrap* con L5 (sin Gate) para dejar la planta en 30 Hz y que el ALLOW produzca una escritura real, no un NO_OP.

| Ep. | Propuesta | Agente / rol | Etapa final | Resultado | Efecto en planta |
|---|---|---|---|---|---|
| E1 | 35 Hz | operator | `policy` | **ALLOW** + EXECUTED | 30 → 35 Hz, presión +1.0 bar |
| E2 | 39 Hz | operator | `authorization` | **ESCALATE** | sin payload, estado intacto |
| E3 | 45 Hz | supervisor | `simulation` | **DENY** | sin payload, estado intacto |

Detalle metodológico: E3 usa rol **supervisor** a propósito. Con rol operator, 45 > 38 cortaría antes en `authorization` y daría ESCALATE, no DENY; para observar el rechazo físico hay que pasar la autorización y llegar a `simulation`, donde 45 ∉ [15, 40].

Resultado de la corrida `exp-20261103T174104Z`, con **5 repeticiones** del protocolo completo: **5/5 corridas válidas y 15/15 episodios con el veredicto esperado** (100 % de acierto). Latencias medias de decisión: E1 0.21 ms, E2 0.02 ms, E3 0.07 ms. Cadena de auditoría OK con 27 episodios acumulados; `allow_ejecutado=true`, `sin_payload_en_rechazos=true`, `planta_intacta_en_rechazos=true`. El resumen incluye hashes, envolvente vigente, traza temporal del muestreo (44 puntos) y ambiente (Python 3.13.13, pymodbus 3.9.2, SHA-256 del `gate.py` congelado).

Figuras generadas con `make_figures.py` (PNG 300 dpi + PDF vectorial) en **`plots/`**:

- `plots/fig_pressure_vs_speed.{png,pdf}` — curva medida, ajuste `p ≈ 0.1994·f`, franjas de operador/supervisor y techos de 8.0 bar / 38 Hz / 40 Hz.
- `plots/fig_loop_architecture.{png,pdf}` — flujo L2→L3→L4→L5→L6, realimentación de planta y registro de todos los veredictos en L6.
- `plots/fig_experiment_timeline.{png,pdf}` — traza real de los 3 episodios (consigna, presión y propuestas rechazadas) con la decisión del Gate.
- `plots/fig_gate_decisions.{png,pdf}` — matriz de etapas del Gate por episodio y latencia de decisión.

### 7.11 · Prototipo congelado para la fase de escritura

A partir de este punto el código del prototipo queda **congelado** para no invalidar las cifras del paper:

- `gate.py` no se toca (SHA-256 `5cffbc35…`, SHA-1 `84df8ce2…`).
- `capabilities.json` congela `safe_ranges [15, 40]`, umbral operacional 38 y `max_delta 10`.
- Cualquier cambio posterior debe hacerse en una rama/versión etiquetada y regenerar `physics_sweep.json`, `experiment_summary.json` y las figuras.
- Los artefactos de referencia son: `capabilities.json`, `physics_sweep.json`, `experiment_summary.json`, `audit.log.jsonl` y `plots/`.

