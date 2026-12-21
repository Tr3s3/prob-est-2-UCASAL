---
id: RES-EX-NOV22-02
tipo: "resolucion"
ejercicio: "[[EX-NOV22-02]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV22-02 · Total y transformación de la media muestral

> [!success] Resolución completa · **Enunciado:** [[EX-NOV22-02]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T02-Distribucion-Normal-y-Uniforme|T02]]

## Datos

$X \sim N(2, 9)$: media $\mu = 2$, **varianza** $\sigma^{2} = 9$ (es decir $\sigma = 3$), muestra $n = 20$.

## a) Distribución del total $T = \sum_{i=1}^{20} X_i$

Si la población es Normal, toda combinación lineal de las $X_i$ es Normal:

$$E[T] = n\mu = 20 \cdot 2 = 40 \qquad Var(T) = n\sigma^{2} = 20 \cdot 9 = 180$$

$$\boxed{T \sim N(40; 180)}$$

## b) Distribución de $2 - \bar X$

Primero: $\bar X \sim N\left(\mu, \frac{\sigma^{2}}{n}\right) = N\left(2; \frac{9}{20}\right) = N(2; 0,45)$.

Transformación lineal $Y = 2 - \bar X = (-1)\bar X + 2$:

$$E[Y] = 2 - E[\bar X] = 2 - 2 = 0 \qquad Var(Y) = (-1)^{2}Var(\bar X) = 0,45$$

$$\boxed{2 - \bar X \sim N(0; 0,45)}$$

## c) $P(T < 53,4164)$ en términos de $\Phi$

Tipificando con $T \sim N(40; 180)$, $\sigma_T = \sqrt{180} = 13,4164$:

$$P(T < 53,4164) = P\left(Z < \frac{53,4164 - 40}{\sqrt{180}}\right) = P\left(Z < \frac{13,4164}{13,4164}\right) = P(Z < 1) = \Phi(1)$$

$$\boxed{P(T < 53,4164) = \Phi(1) = 0,8413}$$

> [!tip] El enunciado está "diseñado": el numerador da exactamente $\sqrt{180}$. Si tu $z$ no da un número redondo, revisá si tomaste 9 como varianza o como desvío.

---

**Enunciado:** [[EX-NOV22-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
