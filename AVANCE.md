# Informe de plausibilidad — avance al cierre de la fase

> Estado: *screening* completado sobre un pool de 28 referencias. Todos los grados son **provisionales** hasta la ingesta de los papers. Este informe es el insumo para aceptar (o ajustar) la idea antes de continuar.

## La idea en una línea

Un capa económica (post-procesamiento) que convierte predicciones de fallas en decisiones de inversión CAPEX/OPEX para una distribuidora regulada por la CREG, combinando **SPO+/DFF** (optimización enfocada en la decisión) con **Safe RL**, y priorizando el catálogo contractual sobre la **frontera de Pareto** (SAIDI/SAIFI vs. presupuesto).

## Base de literatura

- **28** referencias, **7** familias: *decision-focused learning* (7), *reliability-index investment* (5), *rl maintenance planning* (4), *safe reinforcement learning* (3), *vegetation outage prediction* (3), *extreme-weather resilience* (3), *aging-asset replacement* (3).
- El mapa visual está en `sota-pool/atlas.html`; los registros y abstracts en `sota-pool/candidates.json`.

## Afirmaciones graduadas (provisional)

| # | Afirmación | Grado | Evidencia |
|---|---|---|---|
| 1 | Los modelos predictivos operan desacoplados del costo de la decisión | **conocido** | *"do not account for how the predictions will be used in the downstream optimization problem"* — SPO (`10.1287/mnsc.2020.3922`) |
| 2 | SAIDI/SAIFI como objetivos de la decisión de inversión | **conocido** | *"minimize distribution system reliability metrics: … SAIDI … SAIFI"* — `10.1109/oajpe.2021.3062330` |
| 3 | Priorización sobre la frontera de Pareto confiabilidad↔presupuesto | **conocido** | *"used to obtain Pareto's optimal frontier"* — `10.1049/iet-gtd.2010.0666` |
| 4 | Superar la barrera de costos no derivables | **conocido** | *"non-differentiable or black-box"* + DFL `— 10.1609/aaai.v39i25.34891` |
| 5 | Safe RL con restricciones/presupuesto en la red | **conocido** | *"safety budgets … in real time"* — `2306.00603` |
| 6 | La **integración** (SPO+/DFF + Safe RL como post-procesamiento del catálogo contractual CREG, con los tres vectores de riesgo en la pérdida) | **novedoso (silencio) con tensión de vecindad** | Ningún abstract enuncia el compuesto; vecinos que ya acoplan partes: `10.1016/j.apenergy.2025.126803` (forecast + CPO para mantenimiento) y `2507.19458` (DRL jerárquico con presupuesto) |

**Lectura:** las piezas están publicadas; lo nuevo es la **integración + el dominio regulatorio** (CREG, catálogo contractual, los tres vectores de CRITAIR). La novedad debe delimitarse con filo o se lee como incremental.

## Referencias priorizadas para la ingesta

1. `10.1287/mnsc.2020.3922` — Smart "Predict, then Optimize" (SPO/SPO+), *Management Science* (2021).
2. `10.1609/aaai.v39i25.34891` — DFF: Decision-Focused Fine-Tuning, *AAAI* (2025).
3. `10.1109/TPWRS.2025.3597806` — Decision-Focused Learning for Power Systems, *IEEE TPWRS* (2025). *(Sin PDF directo en el registro; buscar preprint.)*
4. `10.1016/j.apenergy.2025.126803` — Safe RL (CPO) para mantenimiento prescriptivo en distribución, *Applied Energy* (2025).
5. `10.1016/j.apenergy.2023.122556` — Gestión de activos multiobjetivo con SAIDI/SAIFI y presupuesto, *Applied Energy* (2024).

## Próxima decisión

Antes de puntuar el tipo de contribución: ¿el aporte es un **post-procesador** sobre las predicciones de CRITAIR, o un **re-entrenamiento end-to-end** con DFF/SPO+? Son dos papers distintos y cambian el tipo de contribución.
