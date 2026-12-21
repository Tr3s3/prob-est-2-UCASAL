---
id: RES-EX-FEB23-02
tipo: "resolucion"
ejercicio: "[[EX-FEB23-02]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB23-02 · Media muestral, varianza muestral y Chi cuadrado

> [!success] Resolución completa · **Enunciado:** [[EX-FEB23-02]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Media muestral y varianza muestral

**Media muestral:** $\bar X = \frac{1}{n}\sum_{i=1}^{n}X_i$; $E[\bar X] = \mu$ (insesgada); $Var(\bar X) = \frac{\sigma^{2}}{n}$. Si la población es Normal, $\bar X \sim N(\mu, \sigma^{2}/n)$ exactamente; si no, el TCL la aproxima a Normal para $n \ge 30$.

**Varianza muestral:** $S^{2} = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \bar X)^{2}$; $E[S^{2}] = \sigma^{2}$ (insesgada). Si la población es Normal: $\frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$.

## b) Distribución Chi cuadrado

Si $Z_1,\dots,Z_\nu$ son i.i.d. $N(0,1)$, entonces $\chi^{2} = \sum_{i=1}^{\nu}Z_i^{2}$ tiene distribución **Chi-cuadrado con $\nu$ grados de libertad**.

- Siempre $\ge 0$, **asimétrica a la derecha** (se vuelve más simétrica al crecer $\nu$).
- $E[\chi^{2}] = \nu$; $Var(\chi^{2}) = 2\nu$.
- Usos: distribución de $S^{2}$, IC de $\sigma^{2}$ y **bondad de ajuste**. Su tabla da $\chi^{2}_{\alpha,\nu}$ con área $\alpha$ a la derecha.

---

**Enunciado:** [[EX-FEB23-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
