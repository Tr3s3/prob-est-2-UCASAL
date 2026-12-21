---
id: RES-EX-FB-04
tipo: "resolucion"
ejercicio: "[[EX-FB-04]]"
tags: [pye2, resolucion]
---

# RES-EX-FB-04 · Nivel de significancia, potencia y pasos del test de p

> [!success] Resolución completa · **Enunciado:** [[EX-FB-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Nivel de significancia

Es la **probabilidad $\alpha$ de rechazar $H_0$ siendo verdadera** (cometer un error tipo I), fijada **antes** de la prueba. Define el tamaño de la región crítica (típico: 0,05).

## b) Potencia de una prueba

Es $1 - \beta = P(\text{rechazar } H_0 \mid H_0 \text{ es falsa})$: la capacidad del test de **detectar** que $H_0$ es falsa. Crece con el tamaño de muestra y con la distancia entre $H_0$ y el valor real.

## c) Pasos para $H_0: p = p_0$ vs $H_1: p \neq p_0$

1. **Hipótesis:** $H_0: p = p_0$; $H_1: p \neq p_0$ (bilateral).
2. **Nivel:** fijar $\alpha$.
3. **Supuestos:** $n p_0 \ge 5$ y $n(1-p_0) \ge 5$ (aproximación Normal de $\hat p$).
4. **Estadístico:** $z = \dfrac{\hat p - p_0}{\sqrt{p_0(1-p_0)/n}}$ con $\hat p = x/n$.
5. **Región crítica:** rechazar si $|z| > z_{\alpha/2}$; o bien calcular el **p-valor** $= 2P(Z > |z_{obs}|)$.
6. **Decisión:** rechazar/no rechazar $H_0$ según el criterio.
7. **Conclusión** en el contexto del problema.

---

**Enunciado:** [[EX-FB-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
