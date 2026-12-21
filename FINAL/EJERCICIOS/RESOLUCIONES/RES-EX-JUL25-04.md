---
id: RES-EX-JUL25-04
tipo: "resolucion"
ejercicio: "[[EX-JUL25-04]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL25-04 · IC para la varianza: supuestos, estimador y deducción

> [!success] Resolución completa · **Enunciado:** [[EX-JUL25-04]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]] · [[T03-Muestreo-y-distribuciones-muestrales|T03]]

*(Igual que [[RES-EX-NOV23-04|NOV23-04]] — repetir esta deducción es uno de los puntos "gratis" del examen.)*

## i) Supuestos

La población debe ser **Normal** $N(\mu,\sigma^{2})$: la distribución muestral de $S^{2}$ solo es $\chi^{2}$ para poblaciones normales.

## ii) Estimador y distribución

**Estimador:** $S^{2} = \frac{1}{n-1}\sum(X_i - \bar X)^{2}$ (insesgado). **Distribución:** $\frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$.

## iii) Deducción

$$P\left(\chi^{2}_{1-\alpha/2} < \frac{(n-1)S^{2}}{\sigma^{2}} < \chi^{2}_{\alpha/2}\right) = 1 - \alpha$$

Despejando $\sigma^{2}$ (los cuantiles se cruzan al invertir):

$$\boxed{\frac{(n-1)s^{2}}{\chi^{2}_{\alpha/2}} \;<\; \sigma^{2} \;<\; \frac{(n-1)s^{2}}{\chi^{2}_{1-\alpha/2}}}$$

---

**Enunciado:** [[EX-JUL25-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
