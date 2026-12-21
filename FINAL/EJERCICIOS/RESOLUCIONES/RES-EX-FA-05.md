---
id: RES-EX-FA-05
tipo: "resolucion"
ejercicio: "[[EX-FA-05]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-05 · Test de la media (tubos) + errores + p-valor

> [!success] Resolución completa · **Enunciado:** [[EX-FA-05]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]]

## Planteo

**Datos:** $n = 100$, $\bar x = 1570$ h, $s = 120$ h, $\alpha = 0,05$. Se afirma $\mu = 1600$ h.

**i) Hipótesis:**

$$H_0: \mu = 1600 \text{ h} \qquad H_1: \mu \neq 1600 \text{ h} \quad \text{(bilateral)}$$

**ii) Errores en el contexto del problema:**

- **Error tipo I:** concluir que la duración media **no es** 1600 h (rechazar $H_0$) cuando en realidad **sí es** 1600 h. Su probabilidad es $\alpha = 0,05$.
- **Error tipo II:** **no** rechazar $H_0$ (decir que es 1600 h) cuando la duración media real **no es** 1600 h. Su probabilidad es $\beta$.

## Desarrollo completo del test (más allá de "sólo plantear")

Como $n = 100$ es grande ($\sigma$ desconocida, se usa $s$; con $n$ grande $t \approx z$):

$$z = \frac{\bar x - \mu_0}{s/\sqrt n} = \frac{1570 - 1600}{120/\sqrt{100}} = \frac{-30}{12} = -2,5$$

**Valor p (bilateral):** $p = 2\,P(Z < -2,5) = 2(0,0062) = 0,0124$.

**Decisión:** $0,0124 < 0,05$ → **se rechaza $H_0$**: hay evidencia de que la duración media **no es** 1600 horas (la muestra sugiere que es menor).

## b) Si se rechaza $H_0$

El único error posible al rechazar $H_0$ es el **error tipo I**, cuya probabilidad está acotada por el nivel de significación usado: **$\alpha = 0,05$**.

## c) Significado del valor p

El **valor p** es la probabilidad de obtener, **suponiendo verdadera $H_0$**, un resultado de la muestra **tan o más extremo** que el observado. Cuanto más chico es, más incompatibles son los datos con $H_0$. Regla: **p-valor $\le \alpha$ ⇒ rechazar $H_0$**. También puede leerse como "el nivel de significancia más bajo en el que el resultado sería significativo".

---

**Enunciado:** [[EX-FA-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
