---
id: RES-EX-FEB25-02
tipo: "resolucion"
ejercicio: "[[EX-FEB25-02]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB25-02 · IC diferencia de medias (varianzas desconocidas iguales)

> [!success] Resolución completa · **Enunciado:** [[EX-FEB25-02]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

*(Igual que [[RES-EX-DIC24-03|DIC24-03]] y [[RES-EX-JUL24-03|JUL24-03]] — el ejercicio estrella.)*

1. **Supuestos:** poblaciones normales, muestras independientes, $\sigma_1^{2} = \sigma_2^{2}$ desconocidas.
2. **Varianza combinada:** $s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1+n_2-2}$.
3. **Pivote:** $T = \frac{(\bar X_1 - \bar X_2) - (\mu_1 - \mu_2)}{\sqrt{s_p^{2}(1/n_1 + 1/n_2)}} \sim t_{(n_1+n_2-2)}$.
4. **IC:** $(\bar x_1 - \bar x_2) \pm t_{\alpha/2,\,n_1+n_2-2}\sqrt{s_p^{2}\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}$.
5. **Interpretación:** ¿el cero está dentro o fuera del intervalo?

---

**Enunciado:** [[EX-FEB25-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
