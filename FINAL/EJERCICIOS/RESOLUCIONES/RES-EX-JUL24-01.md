---
id: RES-EX-JUL24-01
tipo: "resolucion"
ejercicio: "[[EX-JUL24-01]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL24-01 · Condiciones Binomial, Hipergeométrica y H ≈ Bi

> [!success] Resolución completa · **Enunciado:** [[EX-JUL24-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Condiciones de la Binomial

(1) $n$ ensayos fijos; (2) cada ensayo: éxito/fracaso; (3) $p$ constante; (4) independencia. $b(x;n,p) = \binom{n}{x}p^{x}(1-p)^{n-x}$; $\mu = np$; $\sigma^{2} = np(1-p)$.

## b) Condiciones de la Hipergeométrica

(1) Población **finita** de $N$ elementos con $K$ éxitos; (2) extracción de una muestra de $n$ **sin reemplazo**; (3) $X$ = éxitos en la muestra; (4) las extracciones **no** son independientes (la probabilidad cambia).

$h(x;N,K,n) = \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}$; $\mu = n\frac{K}{N}$; $\sigma^{2} = \frac{N-n}{N-1}n\frac{K}{N}\left(1-\frac{K}{N}\right)$.

## c) Condición para que la Hipergeométrica se aproxime por la Binomial

Cuando la población es **muy grande respecto de la muestra** —criterio habitual **$N \ge 10\,n$** (el muestreo sin reemplazo "se comporta" como con reemplazo)— y la proporción de éxitos $p = K/N$ se mantiene:

$$h(x;N,K,n) \;\approx\; b\!\left(x;\ n,\ p = \frac{K}{N}\right)$$

---

**Enunciado:** [[EX-JUL24-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
