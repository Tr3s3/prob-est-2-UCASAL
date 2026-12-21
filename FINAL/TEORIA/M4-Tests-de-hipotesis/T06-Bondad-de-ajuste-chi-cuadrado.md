---
tags: [pye2, teoria, bondad-de-ajuste, chi-cuadrado]
prioridad: maxima
frecuencia_examen: "¡7 de 10 finales! El ejercicio numérico más repetido de toda la materia"
---

# T06 · Prueba de bondad de ajuste (χ²)

> [!tip] El ejercicio más repetido
> En **7 de los 10 finales** analizados aparece: dados datos observados en $k$ categorías, **¿se ajustan a una distribución teórica (Poisson, Binomial, uniforme…) o a proporciones dadas?** Siempre piden completar: *Tipo de test, H0, Ha, Estadístico, Valor p, Decisión*.

---

## 1. ¿Para qué sirve?

Compara las **frecuencias observadas** $o_i$ con las **frecuencias esperadas** $e_i$ bajo una distribución teórica (o proporciones hipotéticas). Mide "qué tan lejos" están los datos de lo que predic

### Estadístico de la prueba

$$
\chi^{2} = \sum_{i=1}^{k} \frac{(o_i - e_i)^{2}}{e_i}
$$

donde $k$ = número de categorías/celdas. Bajo $H_0$, $\chi^{2} \;\dot\sim\; \chi^{2}_{(\nu)}$ con

$$
\nu = k - 1 - m
$$

$m$ = número de **parámetros estimados** con los mismos datos (ej: si se estimó $\lambda$ de la muestra para probar Poisson, $m = 1$; si las probabilidades vienen dadas por el enunciado, $m = 0$).

---

## 2. Procedimiento completo *(lo que piden "detallado")*

1. **Plantear las hipótesis:**
   - $H_0$: los datos **siguen** la distribución/proporciones indicadas ($o_i \approx e_i$).
   - $H_1$: los datos **no** siguen esa distribución (al menos una celda difiere).
2. **Fijar** el nivel de significancia $\alpha$ (0,05 típico).
3. **Calcular las frecuencias esperadas:** $e_i = n \cdot p_i$ donde $p_i$ = probabilidad teórica de la celda $i$ (para dado justo: $p_i = 1/6$; para uniforme de $k$ categorías: $p_i = 1/k$; para Poisson: $p_i = P(X = i)$ con $\lambda$ dado o estimado).
4. **Verificar el supuesto:** toda celda con $e_i \ge 5$ (si alguna $e_i < 5$, **agrupar categorías** contiguas).
5. **Calcular** $\chi^{2} = \sum \frac{(o_i - e_i)^{2}}{e_i}$.
6. **Valor crítico o p-valor:** comparar con $\chi^{2}_{\alpha, \nu}$ de la tabla, o calcular $P(\chi^{2}_{(\nu)} > \chi^{2}_{obs})$.
7. **Decidir:** $\chi^{2}_{obs} > \chi^{2}_{\alpha,\nu}$ (o p-valor $\le \alpha$) → **rechazar $H_0$**.
8. **Concluir** en el contexto.

> [!warning] Detalle que puntúa
> El enunciado de DIC24 y NOV23 **pide explícitamente completar**: *Tipo de test · Hipótesis nula · Hipótesis alternativa · Estadístico del test · El valor p · Decisión del test*. Armá esa tablita siempre, aunque no la pidan.

---

## 3. Casos típicos de los finales

| Final | Situación | $p_i$ teóricas | gl |
|---|---|---|---|
| DIC24 | Ausentismo por día (5 días): ¿igual frecuencia? | $1/5$ cada día | $5-1=4$ |
| FEB25 | Accidentes/día con sospecha de **Poisson** | $P(X=i)$ con $\lambda$ estimado | $k-1-1$ |
| JUL24/JUL25 | Colores de autos (6 colores): ¿proporciones idénticas? | $1/6$ cada color | $6-1=5$ |
| JUN25 | Distribución teórica específica | según el caso | $k-1$ |
| NOV23 | 6 resultados con probs. **dadas** (0,1 / 0,1 / 0,05 / 0,4 / 0,2 / 0,15) | las del enunciado | $6-1=5$ |
| JUL24-5 | Dado lanzado 180 veces: ¿balanceado? | $1/6$ | $6-1=5$ |
| NOV22 | ¿La población tiene una distribución teórica específica? | según el caso | $k-1-m$ |

### Truco recurrente: la moneda o el dado "justo"

- Moneda: $p = 0,5$, dos celdas (cara/cruz), $\nu = 1$, $\chi^{2} = \frac{(o_1-e)^2}{e} + \frac{(o_2-e)^2}{e}$.
- Dado: $e_i = n/6$ por cara.

---

## 4. Errores típicos al resolver

1. Usar $\nu = k$ en lugar de $k - 1$ (o olvidar el $-m$ cuando se estimó un parámetro).
2. Olvidar verificar $e_i \ge 5$.
3. Confundir **$o_i$** (datos) con **$e_i$** (teóricos) en la fórmula.
4. Escribir la conclusión como "se acepta $H_0$" sin más: mejor *"no hay evidencia suficiente para rechazar que los datos sigan la distribución X"*.
5. En el test de Poisson, estimar $\lambda$ con $\bar x$ **y no restar el grado de libertad**.

---

## 5. Ejemplo mini (dado de 180 lanzamientos — JUL24)

$H_0$: dado balanceado ($p_i = 1/6$). $H_1$: no balanceado. $e_i = 180/6 = 30$.

$$
\chi^{2} = \frac{(28-30)^2}{30} + \frac{(36-30)^2}{30} + \frac{(36-30)^2}{30} + \frac{(30-30)^2}{30} + \frac{(27-30)^2}{30} + \frac{(23-30)^2}{30} = 4,47
$$

$\chi^{2}_{0,01;\,5} = 15,086$ → $4,47 < 15,086$ → **no rechazar $H_0$** (p-valor ≈ 0,48): el dado es compatible con ser justo.

## 🎯 Práctica dirigida

| Caso | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Dado/moneda justa (uniforme) | [[EX-JUL24-05]], [[EX-NOV23-05]] | TP5 (resuelto) |
| Ajuste a distribución (Poisson, etc.) | [[EX-FEB25-04]], [[EX-DIC24-05]], [[EX-NOV22-05]] | TP2 (resuelto) |
| Salidas de software + series | [[EX-JUN25-05]], [[EX-FEB23-05]], [[EX-JUL25-05]] | — |

---

## 🔗 Navegación

- Práctica: [[RES-EX-DIC24-05]] · [[RES-EX-JUL24-05]] · [[RES-EX-NOV23-05]] · [[RES-EX-FEB25-04]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]
