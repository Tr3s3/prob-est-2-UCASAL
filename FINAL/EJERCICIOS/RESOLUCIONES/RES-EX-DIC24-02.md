---
id: RES-EX-DIC24-02
tipo: "resolucion"
ejercicio: "[[EX-DIC24-02]]"
tags: [pye2, resolucion]
---

# RES-EX-DIC24-02 · Hallar a con N(15; 10) + combinación lineal de 4 normales

> [!success] Resolución completa · **Enunciado:** [[EX-DIC24-02]] · **Teoría:** [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T03-Muestreo-y-distribuciones-muestrales|T03]]

## Datos

$X \sim N(15; 10)$: $\mu = 15$, $\sigma = 10$ (la simetría del problema lo confirma: 0 y 30 están a $\pm 1,5\sigma$).

## a1) $P(0 < X < a) = 0,6247$

Primero: $P(X < 0) = P\left(Z < \frac{0-15}{10}\right) = P(Z < -1,5) = 0,0668$.

Entonces $P(0 < X < a) = P(X < a) - P(X < 0) = 0,6247 \Rightarrow P(X < a) = 0,6247 + 0,0668 = 0,6915$.

Busco $z$ con $\Phi(z) = 0,6915$ → $z = 0,5$.

$$a = \mu + z\sigma = 15 + 0,5(10) = \mathbf{20}$$

*Gráfico:* campana en 15; sombrear entre $x = 0$ y $x = 20$ (área 0,6247).

## a2) $P(X < 0) + P(X \ge 30) = a$

- $P(X < 0) = P(Z < -1,5) = 0,0668$
- $P(X \ge 30) = P\left(Z \ge \frac{30-15}{10}\right) = P(Z \ge 1,5) = 0,0668$

$$a = 0,0668 + 0,0668 = \mathbf{0,1336}$$

*(Las dos colas son simétricas respecto de $\mu = 15$.)*

## b) Combinación lineal de 4 v.a. normales independientes

Si $Y = \sum_{i=1}^{4} a_iX_i$ con $X_i \sim N(\mu_i, \sigma_i^{2})$ independientes:

$$E[Y] = \sum_{i=1}^{4} a_i\mu_i \qquad Var(Y) = \sum_{i=1}^{4} a_i^{2}\sigma_i^{2}$$

(Si son además **idénticamente** distribuidas: $E[Y] = \mu\sum a_i$, $Var(Y) = \sigma^{2}\sum a_i^{2}$.)

---

**Enunciado:** [[EX-DIC24-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
