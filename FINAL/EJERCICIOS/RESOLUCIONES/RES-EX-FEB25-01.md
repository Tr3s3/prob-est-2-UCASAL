---
id: RES-EX-FEB25-01
tipo: "resolucion"
ejercicio: "[[EX-FEB25-01]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB25-01 · Distribución del total y de la varianza muestral

> [!success] Resolución completa · **Enunciado:** [[EX-FEB25-01]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## A) Total de una muestra aleatoria

Sea $X_1, \dots, X_n$ m.a.s. de una población $N(\mu, \sigma^{2})$ y $T = \sum_{i=1}^{n} X_i$ (el **total** de la muestra):

$$E[T] = n\mu \qquad Var(T) = n\sigma^{2}$$

Como suma de normales independientes, $T$ es Normal:

$$\boxed{T \sim N(n\mu;\ n\sigma^{2})}$$

*(Caso particular: $\bar X = T/n \sim N(\mu; \sigma^{2}/n)$.)*

## B) Varianza muestral

$S^{2} = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \bar X)^{2}$ es el estimador **insesgado** de $\sigma^{2}$: $E[S^{2}] = \sigma^{2}$.

La **v.a. asociada** a la varianza muestral para poblaciones normales es:

$$\chi^{2} = \frac{(n-1)S^{2}}{\sigma^{2}} = \frac{\sum (X_i - \bar X)^{2}}{\sigma^{2}} \;\sim\; \chi^{2}_{(n-1)}$$

con $\nu = n - 1$ grados de libertad. (Momentos de la $\chi^{2}$: $E = \nu$, $Var = 2\nu$; de ahí $Var(S^{2}) = \frac{2\sigma^{4}}{n-1}$.)

---

**Enunciado:** [[EX-FEB25-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
