---
id: RES-EX-NOV22-01
tipo: "resolucion"
ejercicio: "[[EX-NOV22-01]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV22-01 · Poisson (definición y momentos) y diferencias Binomial vs Hipergeométrica

> [!success] Resolución completa · **Enunciado:** [[EX-NOV22-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Variable aleatoria Poisson

**Definición:** $X$ es Poisson $Po(\lambda)$ si cuenta el **número de ocurrencias** de un evento en un intervalo fijo (tiempo, área, volumen) con: (1) ocurrencias independientes; (2) tasa media $\lambda$ constante; (3) probabilidad de 2+ ocurrencias en un intervalo corto despreciable.

$$P(X = x) = \frac{e^{-\lambda}\lambda^{x}}{x!}, \qquad x = 0,1,2,\dots$$

**Valor esperado y varianza:**

$$E[X] = \lambda \qquad Var(X) = \lambda$$

**Justificación (esquema):** por definición de esperanza $E[X] = \sum_{x\ge 0} x\frac{e^{-\lambda}\lambda^{x}}{x!} = \lambda e^{-\lambda}\sum_{x \ge 1}\frac{\lambda^{x-1}}{(x-1)!} = \lambda e^{-\lambda}e^{\lambda} = \lambda$. Para la varianza se usa $E[X(X-1)] = \lambda^{2}$ (segundo factorial) y $Var(X) = E[X^{2}] - (E[X])^{2} = \lambda^{2} + \lambda - \lambda^{2} = \lambda$. *Rasgo distintivo: en Poisson la media y la varianza **coinciden**.*

## b) Diferencias entre Binomial e Hipergeométrica

| | **Binomial $Bi(n,p)$** | **Hipergeométrica $h(N,K,n)$** |
|---|---|---|
| Población | Infinita o muy grande | **Finita**, $N$ elementos, $K$ éxitos |
| Muestreo | Con reemplazo (o equivalente) | **Sin** reemplazo |
| Prob. de éxito | **Constante** $p$ | **Cambia** en cada extracción |
| Recuento | Éxitos en $n$ ensayos fijos | Éxitos en la muestra de tamaño $n$ |
| $E[X]$ | $np$ | $n\,K/N$ |
| $Var(X)$ | $npq$ | $\frac{N-n}{N-1}npq$ (menor por la corrección finita) |
| Límite | — | Si $N \ge 10n$, $h \approx Bi(n, K/N)$ |

---

**Enunciado:** [[EX-NOV22-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
