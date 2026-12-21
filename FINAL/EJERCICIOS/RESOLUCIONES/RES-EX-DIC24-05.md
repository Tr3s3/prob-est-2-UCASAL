---
id: RES-EX-DIC24-05
tipo: "resolucion"
ejercicio: "[[EX-DIC24-05]]"
tags: [pye2, resolucion]
---

# RES-EX-DIC24-05 · Bondad de ajuste: ausentismo por día de la semana

> [!success] Resolución completa · **Enunciado:** [[EX-DIC24-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]]

## Planilla de calificación

| Campo | Contenido |
|---|---|
| **Tipo de test** | Bondad de ajuste $\chi^{2}$ (uniforme: 5 días equiprobables) |
| **Hipótesis nula** | $H_0$: los días de mayor ausentismo ocurren con **igual frecuencia** ($p_i = 1/5$) |
| **Hipótesis alternativa** | $H_1$: las frecuencias **no** son iguales |
| **Estadístico del test** | $\chi^{2} = \sum_{i=1}^{5} \frac{(o_i-e_i)^{2}}{e_i}$, $\nu = 5-1 = 4$ |
| **El valor p** | $P(\chi^{2}_{4} > 3,00) \approx 0,5578$ |
| **Decisión del test** | **No rechazar** $H_0$ al nivel 0,05 |

## Desarrollo

$n = 60$ gerentes; bajo $H_0$, esperadas: $e_i = 60/5 = 12$ por día ($\ge 5$ ✓).

| Día | $o_i$ | $e_i$ | $o_i - e_i$ | $(o_i-e_i)^2/e_i$ |
|---|---|---|---|---|
| Lunes | 15 | 12 | +3 | 0,75 |
| Martes | 12 | 12 | 0 | 0 |
| Miércoles | 9 | 12 | −3 | 0,75 |
| Jueves | 9 | 12 | −3 | 0,75 |
| Viernes | 15 | 12 | +3 | 0,75 |

$$\chi^{2} = \frac{9 + 0 + 9 + 9 + 9}{12} = \frac{36}{12} = 3,00$$

**Valor crítico:** $\chi^{2}_{0,05;\,4} = 9,488$. **Decisión:** $3,00 < 9,488$ (p-valor $\approx 0,5578 > 0,05$) → **no se rechaza $H_0$**.

**Conclusión:** no hay evidencia al 5 % de que los días de mayor ausentismo difieran de una distribución uniforme; los picos de lunes/viernes son compatibles con fluctuaciones del azar.

---

**Enunciado:** [[EX-DIC24-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
