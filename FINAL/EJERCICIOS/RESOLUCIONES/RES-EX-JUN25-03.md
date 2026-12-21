---
id: RES-EX-JUN25-03
tipo: "resolucion"
ejercicio: "[[EX-JUN25-03]]"
tags: [pye2, resolucion]
---

# RES-EX-JUN25-03 · IC diferencia de medias (varianzas desconocidas, muestras grandes)

> [!success] Resolución completa · **Enunciado:** [[EX-JUN25-03]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## Construcción (muestras grandes)

**Situación:** dos poblaciones normales con varianzas **desconocidas**, muestras **grandes** ($n_1, n_2$ grandes).

1. Estadísticos: $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$ (con $n$ grandes, $s_i \approx \sigma_i$).
2. El estimador de la varianza de la diferencia es $\frac{s_1^{2}}{n_1} + \frac{s_2^{2}}{n_2}$.
3. Por TCL, el estadístico

$$Z = \frac{(\bar X_1 - \bar X_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^{2}}{n_1} + \frac{s_2^{2}}{n_2}}} \;\dot\sim\; N(0,1)$$

4. Con $z_{\alpha/2}$ y despejando $\mu_1 - \mu_2$:

$$\boxed{(\bar x_1 - \bar x_2) \;\pm\; z_{\alpha/2}\sqrt{\frac{s_1^{2}}{n_1} + \frac{s_2^{2}}{n_2}}}$$

*(Si se prefiere, se puede usar $t$ con los grados de libertad de Welch — con muestras grandes $t \approx z$.)*

5. **Interpretación:** cero fuera del intervalo ⇒ diferencia significativa al nivel $(1-\alpha)$; cero dentro ⇒ no se detecta diferencia.

---

**Enunciado:** [[EX-JUN25-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
