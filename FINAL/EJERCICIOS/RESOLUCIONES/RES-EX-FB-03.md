---
id: RES-EX-FB-03
tipo: "resolucion"
ejercicio: "[[EX-FB-03]]"
tags: [pye2, resolucion]
---

# RES-EX-FB-03 · Estimación puntual, por intervalos e IC de la media

> [!success] Resolución completa · **Enunciado:** [[EX-FB-03]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## a) Estimación puntual

Consiste en asignar al parámetro desconocido $\theta$ un **único valor** calculado de la muestra mediante un **estimador** $\hat\theta$ (ej: $\bar X$ para $\mu$). Propiedades deseables: **insesgadez** ($E[\hat\theta]=\theta$), eficiencia (varianza mínima) y consistencia.

## b) Estimación por intervalos

Se construye un rango $(L_1, L_2)$ con nivel de confianza $(1-\alpha)$ que contiene al parámetro con probabilidad $1-\alpha$ en el sentido de la **frecuencia del método**. Ventaja: cuantifica la **incertidumbre** muestral (a diferencia del punto único).

## c) IC para la media de una población normal con varianza conocida

De $Z = \frac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0,1)$ y $P(-z_{\alpha/2} < Z < z_{\alpha/2}) = 1-\alpha$, despejando $\mu$:

$$\bar x - z_{\alpha/2}\frac{\sigma}{\sqrt n} < \mu < \bar x + z_{\alpha/2}\frac{\sigma}{\sqrt n}$$

**Ejemplo:** $\bar x = 23500$ km, $\sigma = 3900$, $n = 100$, 99% ($z_{0,005} = 2,575$): $23500 \pm 2,575 \cdot 390 = 23500 \pm 1004,25$ → $(22495,75;\ 24504,25)$ km.

---

**Enunciado:** [[EX-FB-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
