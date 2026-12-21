---
id: RES-EX-NOV23-05
tipo: "resolucion"
ejercicio: "[[EX-NOV23-05]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV23-05 · Bondad de ajuste con probabilidades dadas (6 resultados)

> [!success] Resolución completa · **Enunciado:** [[EX-NOV23-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]]

## Planilla de calificación

| Campo | Contenido |
|---|---|
| **Tipo de test** | Bondad de ajuste $\chi^{2}$ (frecuencias observadas vs esperadas) |
| **Hipótesis nula** | $H_0$: las probabilidades de los seis resultados son 0,1 · 0,1 · 0,05 · 0,4 · 0,2 · 0,15 |
| **Hipótesis alternativa** | $H_1$: al menos una probabilidad difiere de las dadas |
| **Estadístico del test** | $\chi^{2} = \sum \frac{(o_i-e_i)^{2}}{e_i}$, $\nu = k-1-m = 5$ |
| **El valor p** | $P(\chi^{2}_{5} > \chi^{2}_{obs})$ (ver cálculo) |
| **Decisión del test** | No rechazar $H_0$ (p-valor $> 0,05$) |

## Desarrollo

$n = 40$ repeticiones. Frecuencias esperadas $e_i = 40\,p_i$:

| Celda | $p_i$ | $o_i$ | $e_i$ | $(o_i-e_i)^2/e_i$ |
|---|---|---|---|---|
| 1 | 0,10 | 3 | 4 | 0,25 |
| 2 | 0,10 | 3 | 4 | 0,25 |
| 3 | 0,05 | 5 | 2 | 4,50 |
| 4 | 0,40 | 18 | 16 | 0,25 |
| 5 | 0,20 | 4 | 8 | 2,00 |
| 6 | 0,15 | 7 | 6 | 0,1667 |

**Verificación del supuesto:** la celda 3 tiene $e_3 = 2 < 5$ → hay que **agrupar** celdas contiguas. Uno las celdas 2 y 3 ($p = 0,15$, $o = 8$, $e = 6$):

| Celda agrupada | $o_i$ | $e_i$ | $(o_i-e_i)^2/e_i$ |
|---|---|---|---|
| 1 | 3 | 4 | 0,25 |
| 2+3 | 8 | 6 | 0,6667 |
| 4 | 18 | 16 | 0,25 |
| 5 | 4 | 8 | 2,00 |
| 6 | 7 | 6 | 0,1667 |

$$\chi^{2} = 0,25 + 0,6667 + 0,25 + 2,00 + 0,1667 = \mathbf{3,333}$$

$\nu = 5 - 1 - 0 = 5$ (probabilidades **dadas**, sin estimar parámetros). Valor crítico: $\chi^{2}_{0,05;5} = 11,070$.

**Valor p:** $P(\chi^{2}_{5} > 3,333) \approx 0,649$.

**Decisión:** $3,333 < 11,070$ (p-valor $\approx 0,65 > 0,05$) → **no se rechaza $H_0$**: las frecuencias observadas son compatibles con las probabilidades dadas.

*Sin agrupar daría $\chi^{2} = 7,417$ con $\nu = 5$ y p-valor $\approx 0,19$: la decisión no cambia.*

---

**Enunciado:** [[EX-NOV23-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
