---
id: RES-EX-JUL24-02
tipo: "resolucion"
ejercicio: "[[EX-JUL24-02]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL24-02 · Hallar a con Bi(10; 0,3) y N(16; 25) + combinación lineal

> [!success] Resolución completa · **Enunciado:** [[EX-JUL24-02]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T03-Muestreo-y-distribuciones-muestrales|T03]]

## a1) $P(X > a) = 0,6172$ con $X \sim Bi(10; 0,3)$

Trabajo con la acumulada: $P(X > a) = 1 - P(X \le a) = 0,6172 \Rightarrow P(X \le a) = 0,3828$.

Busco en la tabla de acumulada binomial $Bi(10; 0,3)$:

- $P(X \le 0) = 0,0282$
- $P(X \le 1) = 0,1493$
- $P(X \le 2) = 0,3828$ ✓

$$\boxed{a = 2}$$

*Gráfico:* barras de $b(x;10,0,3)$ para $x = 0..10$, con la cola $x = 3, \dots, 10$ sombreada (área 0,6172).

## a2) $P(X < 1) + P(X \ge 3) = a$ con $X \sim N(16; 25)$ (varianza 25 → $\sigma = 5$)

- $P(X < 1) = P\left(Z < \frac{1-16}{5}\right) = P(Z < -3) = 0,00135$
- $P(X \ge 3) = P\left(Z \ge \frac{3-16}{5}\right) = P(Z \ge -2,6) = 1 - 0,00466 = 0,99534$

$$a = 0,00135 + 0,99534 = \mathbf{0,9967}$$

*Gráfico:* campana en 16; sombrear la cola izquierda hasta $x = 1$ y todo desde $x = 3$ (prácticamente toda la curva: las dos "cortes" están cerca de 3 desvíos).

## b) Combinación lineal de 3 v.a. normales independientes

Si $Y = a_1X_1 + a_2X_2 + a_3X_3$ con $X_i \sim N(\mu_i, \sigma_i^{2})$ independientes (i.i.d. si todos iguales):

$$E[Y] = \sum_{i=1}^{3} a_i\mu_i = a_1\mu_1 + a_2\mu_2 + a_3\mu_3$$

$$Var(Y) = \sum_{i=1}^{3} a_i^{2}\sigma_i^{2} = a_1^{2}\sigma_1^{2} + a_2^{2}\sigma_2^{2} + a_3^{2}\sigma_3^{2}$$

(además, $Y$ también es Normal: $Y \sim N\big(\sum a_i\mu_i,\ \sum a_i^{2}\sigma_i^{2}\big)$).

---

**Enunciado:** [[EX-JUL24-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
