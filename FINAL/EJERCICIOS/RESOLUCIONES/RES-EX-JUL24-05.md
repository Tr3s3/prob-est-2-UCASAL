---
id: RES-EX-JUL24-05
tipo: "resolucion"
ejercicio: "[[EX-JUL24-05]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL24-05 · Bondad de ajuste: ¿dado balanceado?

> [!success] Resolución completa · **Enunciado:** [[EX-JUL24-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]]

## Planilla de calificación

| Campo | Contenido |
|---|---|
| **Tipo de test** | Bondad de ajuste $\chi^2$ (uniforme: 6 caras equiprobables) |
| **Hipótesis nula** | $H_0$: el dado es balanceado, $p_i = 1/6$ para cada cara |
| **Hipótesis alternativa** | $H_1$: el dado **no** es balanceado (al menos una cara difiere) |
| **Estadístico del test** | $\chi^{2} = \sum_{i=1}^{6} \frac{(o_i-e_i)^{2}}{e_i}$, $\nu = 6-1 = 5$ |
| **El valor p** | $P(\chi^{2}_{5} > 4,47) \approx 0,4844$ |
| **Decisión del test** | **No rechazar** $H_0$ al nivel 0,01 |

## Desarrollo

$n = 180$ lanzamientos → frecuencias esperadas: $e_i = 180/6 = 30$ para cada cara ($\ge 5$ ✓).

| Cara | $o_i$ | $e_i$ | $o_i - e_i$ | $(o_i-e_i)^2/e_i$ |
|---|---|---|---|---|
| 1 | 28 | 30 | −2 | 0,1333 |
| 2 | 36 | 30 | +6 | 1,2000 |
| 3 | 36 | 30 | +6 | 1,2000 |
| 4 | 30 | 30 | 0 | 0 |
| 5 | 27 | 30 | −3 | 0,3000 |
| 6 | 23 | 30 | −7 | 1,6333 |

$$\chi^{2} = \frac{4 + 36 + 36 + 0 + 9 + 49}{30} = \frac{134}{30} = 4,467$$

**Valor crítico:** $\chi^{2}_{0,01; 5} = 15,086$.

**Decisión:** $4,467 < 15,086$ y p-valor $\approx 0,4844 > 0,01$ → **no se rechaza $H_0$**: no hay evidencia al 1% de que el dado esté desbalanceado; las diferencias observadas son atribuibles al azar.

> [!tip] Conclusión en contexto
> "Con un nivel de significación del 1 %, los datos **no** proporcionan evidencia suficiente para concluir que el dado no sea balanceado." (¡Ojo con el doble negativo: lo correcto NO es decir "el dado está balanceado", sino "no hay evidencia de que no lo esté"!).

---

**Enunciado:** [[EX-JUL24-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
