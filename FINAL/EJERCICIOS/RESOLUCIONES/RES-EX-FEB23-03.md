---
id: RES-EX-FEB23-03
tipo: "resolucion"
ejercicio: "[[EX-FEB23-03]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB23-03 · IC diferencia de medias (varianzas desconocidas, muestras pequeñas)

> [!success] Resolución completa · **Enunciado:** [[EX-FEB23-03]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## Construcción detallada

**Situación:** dos poblaciones normales $N(\mu_1,\sigma_1^{2})$ y $N(\mu_2,\sigma_2^{2})$ con $\sigma_1^{2}, \sigma_2^{2}$ **desconocidas**, muestras **pequeñas e independientes** (varianzas supuestas **iguales**, como indica la cátedra).

1. **Estadísticos:** $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$ de m.a.s. de tamaños $n_1, n_2$.
2. **Varianza combinada** (estimador insesgado de la varianza común):

$$s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1 + n_2 - 2}$$

3. **Estadístico pivote:**

$$T = \frac{(\bar X_1 - \bar X_2) - (\mu_1 - \mu_2)}{\sqrt{s_p^{2}\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} \sim t_{(n_1+n_2-2)}$$

4. Con $t_{\alpha/2,\,n_1+n_2-2}$ (área $\alpha/2$ a la derecha): $P(-t_{\alpha/2} < T < t_{\alpha/2}) = 1-\alpha$.
5. **Despejando $\mu_1 - \mu_2$:**

$$\boxed{(\bar x_1 - \bar x_2) - t_{\alpha/2,\,n_1+n_2-2}\sqrt{s_p^{2}\Big(\frac{1}{n_1}+\frac{1}{n_2}\Big)} < \mu_1-\mu_2 < (\bar x_1 - \bar x_2) + t_{\alpha/2,\,n_1+n_2-2}\sqrt{s_p^{2}\Big(\frac{1}{n_1}+\frac{1}{n_2}\Big)}}$$

**Interpretación:** si el intervalo **no contiene el cero**, hay evidencia (al nivel $1-\alpha$) de diferencia entre las medias; si lo contiene, no se detecta diferencia. Si las varianzas **no** pueden suponerse iguales, usar la aproximación de Welch con $\nu = \frac{(s_1^{2}/n_1+s_2^{2}/n_2)^{2}}{\frac{(s_1^{2}/n_1)^{2}}{n_1-1}+\frac{(s_2^{2}/n_2)^{2}}{n_2-1}}$.

---

**Enunciado:** [[EX-FEB23-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
