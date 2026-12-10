# Propuesta de Tesis — Post-procesamiento económico para modelos de predicción de fallas en redes de distribución

**Estado actual:** fase de *plausibilidad* completada (exploración de literatura + *screening*). La propuesta está en borrador inicial (`proposals/`). Aún no hay experimentos ni manuscrito.

## De qué trata

Marco algorítmico de post-procesamiento económico que transforma las predicciones técnicas de fallas en redes de distribución de media tensión en decisiones de inversión **CAPEX/OPEX**. Combina **Decision-Focused Learning (SPO+/DFF)** con **Aprendizaje por Refuerzo Seguro (Safe RL)** para integrar el riesgo de tres vectores operativos —clima extremo, vegetación y envejecimiento de activos— dentro de la pérdida de decisión, superando la barrera de las funciones de costo no derivables. El resultado prioriza las inversiones del catálogo contractual sobre la **frontera de Pareto** (confiabilidad SAIDI/SAIFI vs. presupuesto), evaluándose por *backtesting* con datos de CHEC en el ecosistema CRITAIR.

## Cómo navegar el repositorio

- `proposals/` — **propuesta** (borrador actual: `research-concept-…-r01.md`).
- `sota-pool/` — estado del arte explorado: **28 referencias en 7 familias**. `atlas.html` es un mapa visual interactivo (abrir en el navegador); `candidates.json` contiene los registros con sus abstracts.
- `AVANCE.md` — **informe de plausibilidad**: hallazgos, evidencia citada, referencias priorizadas y próximos pasos.
- `guidance/` — papers de referencia (vacío por ahora).
- `paper/`, `experiments/`, `implementations/` — etapas posteriores (vacías).
- `skills/`, `.papersmith/`, `.claude/`, `.opencode/` — infraestructura del workspace *papersmith*; **no es contenido de investigación**, se puede ignorar para la revisión.

## Próximo paso

Definir la forma del aporte —**post-procesador** sobre las predicciones de CRITAIR vs. **re-entrenamiento end-to-end** con DFF/SPO+— y luego ingestar las cinco referencias priorizadas (ver `AVANCE.md`) para comenzar la redacción formal.

## Nota

Workspace gestionado por `papersmith`. El contenido de investigación viaja en `proposals/` y `sota-pool/`; el resto es andamiaje de la herramienta y se regenera con `smith`.
