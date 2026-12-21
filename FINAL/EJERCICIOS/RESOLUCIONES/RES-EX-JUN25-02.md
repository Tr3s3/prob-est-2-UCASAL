---
id: RES-EX-JUN25-02
tipo: "resolucion"
ejercicio: "[[EX-JUN25-02]]"
tags: [pye2, resolucion]
---

# RES-EX-JUN25-02 · Media muestral, varianza muestral y Chi cuadrado

> [!success] Resolución completa · **Enunciado:** [[EX-JUN25-02]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## B-1) Media muestral y varianza muestral

**Media muestral:** $\bar X = \frac{1}{n}\sum_{i=1}^{n}X_i$. Valor esperado $E[\bar X] = \mu$ (insesgada); varianza $Var(\bar X) = \frac{\sigma^{2}}{n}$. Si la población es Normal, $\bar X \sim N(\mu, \sigma^{2}/n)$; si no, se aproxima a Normal para $n \ge 30$ (TCL).

**Varianza muestral:** $S^{2} = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \bar X)^{2}$. $E[S^{2}] = \sigma^{2}$ (insesgada); con población Normal, $\frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$.

## B-2) Distribución Chi cuadrado

$\chi^{2} = \sum_{i=1}^{\nu} Z_i^{2}$ con $Z_i$ i.i.d. $N(0,1)$: **$\nu$ grados de libertad**. Propiedades: siempre $\ge 0$; asimétrica a la derecha (más simétrica al crecer $\nu$); $E = \nu$; $Var = 2\nu$. Uso: varianzas muestrales, IC de $\sigma^{2}$ y bondad de ajuste.

---

**Enunciado:** [[EX-JUN25-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
