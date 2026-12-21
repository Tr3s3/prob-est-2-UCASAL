---
id: RES-EX-JUL25-01
tipo: "resolucion"
ejercicio: "[[EX-JUL25-01]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL25-01 · Condiciones Binomial + gráficos con N(4; 1) + propiedades Normal

> [!success] Resolución completa · **Enunciado:** [[EX-JUL25-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Condiciones de la Binomial

1. **$n$ ensayos fijos** e idénticos.
2. Cada ensayo: **éxito o fracaso**.
3. Probabilidad de éxito **$p$ constante** ($q = 1 - p$).
4. Ensayos **independientes**.

$b(x;n,p) = \binom{n}{x}p^{x}(1-p)^{n-x}$; $\mu = np$; $\sigma^{2} = npq$.

## b) Probabilidades con $X \sim N(4; 1)$ (media 4, desvío estándar 1)

**b1)** $P(X = 5) = 0$ (v.a. continua: el área de un punto es nula — ¡la altura de la curva en 5 **no** es la probabilidad!).

**b2)** $P(X < 4) + P(X \ge 5)$:

- $P(X < 4) = P\left(Z < \frac{4-4}{1}\right) = P(Z < 0) = 0,5$
- $P(X \ge 5) = P\left(Z \ge \frac{5-4}{1}\right) = P(Z \ge 1) = 1 - 0,8413 = 0,1587$

$$\text{Total} = 0,5 + 0,1587 = \mathbf{0,6587}$$

*Gráfico:* campana centrada en 4; sombrear la mitad izquierda ($x < 4$) y la cola desde $x = 5$.

## c) Tres propiedades de la Normal

1. Simetría respecto de $\mu$ (media = mediana = moda).
2. Forma de campana con inflexiones en $\mu \pm \sigma$ y colas asintóticas.
3. $\mu$ desplaza el centro, $\sigma$ la dispersión (regla 68,3 / 95,4 / 99,7 %).

---

**Enunciado:** [[EX-JUL25-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
