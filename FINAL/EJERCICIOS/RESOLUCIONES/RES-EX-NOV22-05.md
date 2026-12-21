---
id: RES-EX-NOV22-05
tipo: "resolucion"
ejercicio: "[[EX-NOV22-05]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV22-05 · Prueba para determinar si una población tiene una distribución teórica específica

> [!success] Resolución completa · **Enunciado:** [[EX-NOV22-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## Respuesta modelo (bondad de ajuste)

Es la **prueba $\chi^{2}$ de bondad de ajuste**: contrasta si las frecuencias observadas de una muestra se ajustan a una **distribución teórica específica** (Normal, Poisson, Binomial, uniforme…).

**Procedimiento:**
1. $H_0$: la población **sigue** la distribución $F_0$ especificada. $H_1$: **no** la sigue.
2. Fijar nivel $\alpha$.
3. Dividir el recorrido en $k$ categorías y calcular las frecuencias esperadas $e_i = n\,p_i$ con $p_i = P_{F_0}(\text{celda } i)$ (si un parámetro se estima con la muestra, $m = 1$).
4. Verificar $e_i \ge 5$ (agrupar celdas si no).
5. Estadístico: $\chi^{2} = \sum_{i=1}^{k}\frac{(o_i-e_i)^{2}}{e_i} \sim \chi^{2}_{(\nu)}$, $\nu = k - 1 - m$.
6. Decisión: rechazar $H_0$ si $\chi^{2}_{obs} > \chi^{2}_{\alpha,\nu}$ (o p-valor $\le \alpha$).
7. Conclusión en contexto.

Ver procedimiento completo con ejemplo en [[T06-Bondad-de-ajuste-chi-cuadrado|T06]] y el caso numérico en [[RES-EX-JUL24-05]].

---

**Enunciado:** [[EX-NOV22-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
