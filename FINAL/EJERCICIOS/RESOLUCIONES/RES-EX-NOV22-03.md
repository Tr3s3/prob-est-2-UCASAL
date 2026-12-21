---
id: RES-EX-NOV22-03
tipo: "resolucion"
ejercicio: "[[EX-NOV22-03]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV22-03 · Test de diferencia de medias (varianzas iguales, muestras pequeñas)

> [!success] Resolución completa · **Enunciado:** [[EX-NOV22-03]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## Procedimiento detallado

**Objetivo:** testear $H_0: \mu_1 = \mu_2$ (no hay diferencias) vs $H_1: \mu_1 \neq \mu_2$ (medias distintas) para dos poblaciones normales con varianzas **desconocidas pero supuestas iguales**, con $n_1 + n_2 \ll 30$ (muestras pequeñas ⇒ estadístico **t**).

1. **Supuestos:** ambas poblaciones **normales**; muestras **independientes**; $\sigma_1^{2} = \sigma_2^{2}$ (varianzas iguales). Con muestras pequeñas la normalidad es esencial.
2. **Hipótesis y nivel:** $H_0: \mu_1 - \mu_2 = 0$; $H_1: \mu_1 - \mu_2 \neq 0$; fijar $\alpha$.
3. **Estadísticos muestrales:** $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$.
4. **Varianza combinada (pool):**

$$s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1 + n_2 - 2}$$

5. **Estadístico de prueba:**

$$t = \frac{(\bar x_1 - \bar x_2) - 0}{\sqrt{s_p^{2}\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} \qquad \nu = n_1 + n_2 - 2$$

6. **Región crítica / p-valor:** bilateral → rechazar si $|t| > t_{\alpha/2,\,\nu}$; p-valor $= 2P(T_{\nu} > |t_{obs}|)$.
7. **Decisión y conclusión:** si se rechaza $H_0$ → hay evidencia de diferencia entre las medias; si no → no se detecta diferencia.

**Equivalencia con IC:** se rechaza $H_0$ si el **cero no pertenece** al IC de $(1-\alpha)$ para $\mu_1 - \mu_2$:
$(\bar x_1 - \bar x_2) \pm t_{\alpha/2,\nu}\sqrt{s_p^2(1/n_1+1/n_2)}$.

---

**Enunciado:** [[EX-NOV22-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
