---
id: RES-EX-DIC24-01
tipo: "resolucion"
ejercicio: "[[EX-DIC24-01]]"
tags: [pye2, resolucion]
---

# RES-EX-DIC24-01 · Condiciones de Poisson, Hipergeométrica y Binomial ≈ Normal

> [!success] Resolución completa · **Enunciado:** [[EX-DIC24-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Condiciones para que $X$ tenga distribución Poisson

1. $X$ cuenta **ocurrencias de un evento** en un **intervalo fijo** (tiempo, área, longitud, volumen).
2. Las ocurrencias son **independientes** entre sí.
3. La **tasa media $\lambda$** de ocurrencias es **constante** por unidad de intervalo.
4. La probabilidad de **dos o más ocurrencias** en un intervalo muy corto es despreciable.

$p(x;\lambda) = \frac{e^{-\lambda}\lambda^{x}}{x!}$; $E[X] = Var(X) = \lambda$.

## b) Condiciones para que $X$ tenga distribución Hipergeométrica

1. La población es **finita**: $N$ elementos, de los cuales $K$ son éxitos.
2. Se extrae una **muestra de tamaño $n$ SIN reemplazo**.
3. $X$ = número de **éxitos en la muestra**.
4. Las extracciones **no** son independientes (la probabilidad de éxito cambia en cada extracción).

$h(x;N,K,n) = \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}$; $\mu = n\frac{K}{N}$.

## c) Condiciones para que la Binomial se aproxime por la Normal

Cuando $n$ es **grande** y **$np \ge 5$ y $nq \ge 5$** (con $q = 1-p$):

$$Bi(n,p) \;\approx\; N\big(np,\ npq\big)$$

Tipificando: $Z = \frac{X - np}{\sqrt{npq}} \dot\sim N(0,1)$ (con corrección por continuidad $\pm 0,5$ si se calculan probabilidades).

---

**Enunciado:** [[EX-DIC24-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
