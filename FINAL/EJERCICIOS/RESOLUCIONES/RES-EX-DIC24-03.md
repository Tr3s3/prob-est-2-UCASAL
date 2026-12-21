---
id: RES-EX-DIC24-03
tipo: "resolucion"
ejercicio: "[[EX-DIC24-03]]"
tags: [pye2, resolucion]
---

# RES-EX-DIC24-03 · IC diferencia de medias (varianzas desconocidas iguales)

> [!success] Resolución completa · **Enunciado:** [[EX-DIC24-03]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

*(Enunciado idéntico a [[RES-EX-JUL24-03|JUL24-03]] y [[RES-EX-FEB25-02|FEB25-02]].)*

## Construcción detallada

1. **Supuestos:** dos poblaciones normales; muestras **independientes**; varianzas **desconocidas pero iguales**.
2. Estadísticos: $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$.
3. **Varianza combinada:** $s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1 + n_2 - 2}$
4. **Pivote t:** $T = \frac{(\bar X_1 - \bar X_2) - (\mu_1 - \mu_2)}{\sqrt{s_p^{2}\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} \sim t_{(n_1+n_2-2)}$
5. Despejando $\mu_1 - \mu_2$:

$$(\bar x_1 - \bar x_2) \;\pm\; t_{\alpha/2,\,n_1+n_2-2}\sqrt{s_p^{2}\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}$$

6. **Interpretación:** el cero fuera del intervalo ⇒ diferencia significativa; el cero dentro ⇒ no se detecta diferencia.

---

**Enunciado:** [[EX-DIC24-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
