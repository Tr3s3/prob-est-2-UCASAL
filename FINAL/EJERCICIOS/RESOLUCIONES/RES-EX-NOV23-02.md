---
id: RES-EX-NOV23-02
tipo: "resolucion"
ejercicio: "[[EX-NOV23-02]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV23-02 · Gráficos con N(2; 1) + propiedades de la Normal

> [!success] Resolución completa · **Enunciado:** [[EX-NOV23-02]] · **Teoría:** [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Probabilidades con $X \sim N(2; 1)$ (media 2, desvío estándar 1)

**a1)** $P(X = 0)$: para una v.a. **continua**, la probabilidad de un punto es el área de una recta:

$$P(X = 0) = 0$$

*(En el gráfico: la campana centrada en 2; la altura en $x = 0$ es $f(0) > 0$, pero el **área** sombreada en un solo punto es nula.)*

**a2)** $P(X < 2) + P(X \ge 4)$:

- $P(X < 2) = P\left(Z < \frac{2-2}{1}\right) = P(Z < 0) = 0,5$
- $P(X \ge 4) = P\left(Z \ge \frac{4-2}{1}\right) = P(Z \ge 2) = 1 - 0,9772 = 0,0228$
- **Total:** $0,5 + 0,0228 = \mathbf{0,5228}$

**Gráfico:** campana en $\mu = 2$; sombrear la mitad izquierda ($x < 2$) y la cola derecha desde $x = 4$.

## b) Tres propiedades de la Normal

1. **Simétrica respecto de $\mu$** (media = mediana = moda; área 0,5 a cada lado).
2. **Forma de campana**: inflexiones en $\mu \pm \sigma$; colas asintóticas; $P(X = k) = 0$.
3. **$\mu$ centra y $\sigma$ dispersa** (68,3% en $\mu\pm\sigma$; 95,4% en $\mu\pm2\sigma$; 99,7% en $\mu\pm3\sigma$).

---

**Enunciado:** [[EX-NOV23-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
