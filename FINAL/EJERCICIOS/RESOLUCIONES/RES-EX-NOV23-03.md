---
id: RES-EX-NOV23-03
tipo: "resolucion"
ejercicio: "[[EX-NOV23-03]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV23-03 · Esperanzas y varianzas de transformaciones

> [!success] Resolución completa · **Enunciado:** [[EX-NOV23-03]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T02-Distribucion-Normal-y-Uniforme|T02]]

## a) $E\left[\left(\frac{X-\mu}{\sigma}\right)^{2}\right]$

Notar que $Z = \frac{X-\mu}{\sigma} \sim N(0,1)$: $E[Z] = 0$, $Var(Z) = 1$. Entonces

$$E[Z^{2}] = Var(Z) + (E[Z])^{2} = 1 + 0 = \mathbf{1}$$

## b) $Var[aX + b]$

$$Var(aX + b) = a^{2}Var(X) = \mathbf{a^{2}\sigma^{2}}$$

*(la constante $b$ no aporta variabilidad; el factor $a$ se eleva al cuadrado.)*

## c) $E[T]$ y $Var\left[\frac{T}{n}\right]$ con $T = \sum_{i=1}^{n} X_i$

$$E[T] = \sum_{i=1}^{n} E[X_i] = \mathbf{n\mu}$$

$$Var\left(\frac{T}{n}\right) = \frac{1}{n^{2}}Var(T) = \frac{1}{n^{2}}\cdot n\sigma^{2} = \frac{\sigma^{2}}{n}$$

*(Obs: $\frac{T}{n} = \bar X$, y recuperamos $Var(\bar X) = \frac{\sigma^{2}}{n}$; además $T \sim N(n\mu,\ n\sigma^{2})$.)*

---

**Enunciado:** [[EX-NOV23-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
