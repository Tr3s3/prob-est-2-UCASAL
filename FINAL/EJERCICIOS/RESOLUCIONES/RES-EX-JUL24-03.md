---
id: RES-EX-JUL24-03
tipo: "resolucion"
ejercicio: "[[EX-JUL24-03]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL24-03 · IC diferencia de medias (varianzas desconocidas iguales)

> [!success] Resolución completa · **Enunciado:** [[EX-JUL24-03]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

*(Es el mismo enunciado que [[RES-EX-FEB23-03|FEB23-03]] y [[RES-EX-FEB25-02|FEB25-02]] — el ejercicio más repetido de la materia.)*

## Construcción detallada

**Situación:** dos poblaciones normales con $\sigma_1^{2} = \sigma_2^{2}$ **desconocidas**, muestras independientes.

1. Calcular $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$.
2. **Varianza combinada:**

$$s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1 + n_2 - 2}$$

3. **Pivote:** $T = \frac{(\bar X_1 - \bar X_2) - (\mu_1-\mu_2)}{\sqrt{s_p^{2}\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}} \sim t_{(n_1+n_2-2)}$
4. Con $t_{\alpha/2}$ de $\nu = n_1+n_2-2$ grados de libertad y despejando $\mu_1 - \mu_2$:

$$(\bar x_1 - \bar x_2) \;\pm\; t_{\alpha/2,\,n_1+n_2-2}\sqrt{s_p^{2}\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}$$

5. **Interpretación:** si el **cero** queda fuera del intervalo → evidencia de diferencia de medias; si queda dentro → no se detecta diferencia.

*Ejemplo aplicado:* ver [[RES-EX-JUN25-04]] (salida Two-Sample T con $s_p = 2,1277$, $\nu = 38$).

---

**Enunciado:** [[EX-JUL24-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
