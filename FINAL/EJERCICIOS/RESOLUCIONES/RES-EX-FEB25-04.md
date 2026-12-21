---
id: RES-EX-FEB25-04
tipo: "resolucion"
ejercicio: "[[EX-FEB25-04]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB25-04 · Bondad de ajuste: accidentes por día ~ Poisson

> [!success] Resolución completa · **Enunciado:** [[EX-FEB25-04]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]] · [[T01-Distribuciones-discretas|T01]]

## Planilla de calificación

| Campo | Contenido |
|---|---|
| **Tipo de test** | Bondad de ajuste $\chi^{2}$ (frecuencias vs Poisson) |
| **Hipótesis nula** | $H_0$: el nº de accidentes por día sigue una distribución **Poisson** |
| **Hipótesis alternativa** | $H_1$: no sigue una distribución Poisson |
| **Estadístico del test** | $\chi^{2} = \sum \frac{(o_i-e_i)^{2}}{e_i}$; $\nu = k-1-m$ |
| **El valor p** | $P(\chi^{2}_{2} > \chi^{2}_{obs}) \approx 0,1162$ |
| **Decisión del test** | **No rechazar** $H_0$ al nivel 0,05 |

## Desarrollo del procedimiento total

**1. Datos:** $n = 80$ días. Observadas: 34, 25, 11, 7, 3 (la última celda se interpreta como **"4 o más"**).

**2. Estimación del parámetro:** la Poisson tiene un solo parámetro; se lo estima con la media muestral (**esto resta 1 grado de libertad**):

$$\hat\lambda = \bar x = \frac{0(34) + 1(25) + 2(11) + 3(7) + 4(3)}{80} = \frac{80}{80} = 1$$

**3. Frecuencias esperadas:** $e_i = 80 \cdot P(X = i)$ con $X \sim Po(1)$:

| Accidentes | $o_i$ | $P(X=i)$ | $e_i$ |
|---|---|---|---|
| 0 | 34 | 0,3679 | 29,43 |
| 1 | 25 | 0,3679 | 29,43 |
| 2 | 11 | 0,1839 | 14,72 |
| 3 | 7 | 0,0613 | 4.91 |
| 4+ | 3 | 0,0190 | 1.52 |

**4. Supuesto $e_i \ge 5$:** las dos últimas celdas no lo cumplen → **agrupar** "3" y "4 o más": $o = 10$, $e = 6,42$.

**5. Estadístico:**

$$\chi^{2} = \frac{(34-29,43)^{2}}{29,43} + \frac{(25-29,43)^{2}}{29,43} + \frac{(11-14,72)^{2}}{14,72} + \frac{(10-6,42)^{2}}{6,42} = 4,305$$

**6. Grados de libertad:** $\nu = k - 1 - m = 4 - 1 - 1 = 2$ (4 celdas tras agrupar, **1 parámetro estimado**). Valor crítico: $\chi^{2}_{0,05;\,2} = 5,991$.

**7. Decisión:** 4,30 < 5,991; **p-valor $\approx 0,1162 > 0,05$** → **no se rechaza $H_0$**.

**Conclusión:** los datos **sí apoyan** la creencia de que el número de accidentes por día sigue una distribución Poisson (con $\lambda \approx 1$ accidente/día).

---

**Enunciado:** [[EX-FEB25-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
