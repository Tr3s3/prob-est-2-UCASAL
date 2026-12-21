---
id: RES-EX-JUL25-03
tipo: "resolucion"
ejercicio: "[[EX-JUL25-03]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL25-03 · Distribuciones de la media, varianza y proporción muestral

> [!success] Resolución completa · **Enunciado:** [[EX-JUL25-03]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Distribución de la media muestral

$\bar X = \frac{1}{n}\sum_{i=1}^{n}X_i$. Si la población es $N(\mu,\sigma^{2})$:

$$E[\bar X] = \mu \qquad Var(\bar X) = \frac{\sigma^{2}}{n} \qquad \bar X \sim N\left(\mu, \frac{\sigma^{2}}{n}\right)$$

Si la población **no** es normal, el **TCL** garantiza $\bar X \dot\sim N(\mu, \sigma^{2}/n)$ para $n \ge 30$. $\bar X$ es **insesgada** y su precisión crece con $n$ (error estándar $\sigma/\sqrt n$).

## b) Distribución de la varianza muestral

$S^{2} = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \bar X)^{2}$; $E[S^{2}] = \sigma^{2}$ (insesgada). Si la población es Normal:

$$\chi^{2} = \frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$$

con $\nu = n-1$ grados de libertad. De ahí se derivan el IC de $\sigma^{2}$ y los tests de varianza.

## c) Distribución de la proporción muestral

$\hat p = \frac{X}{n}$ con $X \sim Bi(n,p)$:

$$E[\hat p] = p \qquad Var(\hat p) = \frac{p(1-p)}{n}$$

Si $np \ge 5$ y $n(1-p) \ge 5$:

$$\hat p \;\dot\sim\; N\left(p, \frac{p(1-p)}{n}\right)$$

Es la base de los IC y tests para proporciones.

---

**Enunciado:** [[EX-JUL25-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
