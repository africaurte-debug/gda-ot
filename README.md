# GDA-OT

Prototipo y evidencia del artículo *GDA-OT: verificación determinista de acciones
propuestas por modelos de lenguaje en una red industrial Modbus/TCP simulada*
(Pontificia Universidad Católica del Ecuador, Sede Manabí).

El modelo de lenguaje propone. La compuerta determinista dispone. Toda propuesta
atraviesa cinco etapas —esquema, autoridad, precondiciones, simulación y
política— y solo un veredicto `ALLOW` produce una escritura en el registro.

## Mapa del repositorio

| Carpeta | Contenido |
|---|---|
| `00_configuracion/` | Catálogo de capacidades (`capabilities.json`, 3 capacidades, 142 líneas) y dependencias |
| `01_simulador/` | Estación de bombeo sobre Modbus/TCP, con curva de presión k = 0,1994 bar/Hz |
| `02_lazo_gdaot/` | `state_reader`, `agent_llm`, `gate`, `actuator` y `auditor` |
| `03_experimentos/` | Campaña de episodios, barrido físico y generación de figuras |
| `04_pruebas/` | 44 pruebas (`pytest`) |
| `05_resultados/` | Bitácora de auditoría encadenada por SHA-256, resumen de métricas y barrido |
| `06_articulo/` | Artículo IEEE (fuente LaTeX, PDF y figuras) |
| `07_documentacion/` | Notas de trabajo, propuesta y plan de titulación |

## Cómo verificar

```bash
python3 -m venv .venv
.venv/bin/pip install -r 00_configuracion/requirements.txt

# 44 pruebas: compuerta, actuador, auditor y lazo completo
.venv/bin/python -m pytest

# Regenerar las figuras a partir de 05_resultados/
.venv/bin/python 03_experimentos/make_figures.py --outdir 06_articulo/paper/figures --dpi 300

# Recompilar el artículo (7 páginas)
cd 06_articulo/paper && pdflatex paper_gda_ot.tex && pdflatex paper_gda_ot.tex
```

La bitácora `05_resultados/audit.log.jsonl` es de solo anexar: cada registro
guarda el hash del anterior, y `auditor.verify()` la recorre desde el inicio para
detectar cualquier edición posterior.

## Datos del piloto

27 registros de auditoría, 15 de 15 veredictos correctos (5/5 por clase),
latencia de decisión entre 0,02 y 0,21 ms, máximo 0,576 ms. El resumen completo
está en `05_resultados/experiment_summary.json`.

## Autores

- Diogo Alejandro Vela Macias — `DVELA9953@pucesm.edu.ec`
- Alex Fernando Ricaurte Segovia — `africaurte@pucesm.edu.ec`

## Uso de inteligencia artificial

Un asistente basado en un modelo de lenguaje grande (DeepSeek V4.1 Flash) tradujo
al inglés un borrador previo del artículo y revisó su gramática y estilo. Los
autores revisaron el texto traducido y asumen la responsabilidad del contenido.
