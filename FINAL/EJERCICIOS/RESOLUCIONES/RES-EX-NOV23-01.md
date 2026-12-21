---
id: RES-EX-NOV23-01
tipo: "resolucion"
ejercicio: "[[EX-NOV23-01]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV23-01 · Poisson + gráficos con variable geométrica

> [!success] Resolución completa · **Enunciado:** [[EX-NOV23-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]]

## a) Condiciones de la distribución Poisson

1. Se cuenta el **número de ocurrencias** de un evento en un **intervalo fijo** (tiempo, área, volumen).
2. Las ocurrencias son **independientes**.
3. La tasa media **$\lambda$ es constante** por unidad de intervalo.
4. La probabilidad de **más de una ocurrencia** en un intervalo muy corto es despreciable.

$p(x;\lambda) = \frac{e^{-\lambda}\lambda^{x}}{x!}$, $E[X] = Var(X) = \lambda$.

## b) Probabilidades con $X$ = "tiradas hasta que sale un 2"

$X$ cuenta **ensayos hasta el primer éxito** (éxito = sacar un 2, $p = 1/6$, $q = 5/6$) → $X$ es **Geométrica**: $P(X = x) = q^{x-1}p$, $x = 1, 2, 3, \dots$

**b1)** $P(X = 2) = q\,p = \frac{5}{6}\cdot\frac{1}{6} = \frac{5}{36} \approx 0,1389$

**b2)** $P(X \le 2) + P(X > 3)$:

- $P(X \le 2) = P(1) + P(2) = \frac{1}{6} + \frac{5}{36} = \frac{11}{36} \approx 0,3056$
- $P(X > 3) = P(X \ge 4) = q^{3} = \left(\frac{5}{6}\right)^{3} = \frac{125}{216} \approx 0,5787$
- **Total:** $\frac{66}{216} + \frac{125}{216} = \frac{191}{216} \approx 0,8843$

**Gráfico:** barras de la pmf geométrica decreciente desde $x = 1$; sombrear las barras $x = 1, 2$ (por $P(X\le2)$) y el sector $x \ge 4$ (cola).

**¿Es Binomial?** **NO.** La Binomial cuenta éxitos en un **número fijo** de ensayos $n$; acá el número de ensayos **no está fijado**: se observa hasta el **primer éxito** → es una **variable Geométrica** (caso particular de la Binomial Negativa).

---

**Enunciado:** [[EX-NOV23-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
