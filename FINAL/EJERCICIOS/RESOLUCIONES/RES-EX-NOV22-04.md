---
id: RES-EX-NOV22-04
tipo: "resolucion"
ejercicio: "[[EX-NOV22-04]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV22-04 · Verdadero o Falso (IC, errores, muestras, valor P)

> [!success] Resolución completa · **Enunciado:** [[EX-NOV22-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## a) *"Si el cero no pertenece al IC... se rechaza la Hipótesis nula de que la media es nula."*

**VERDADERO.** Un IC para $\mu$ (o para $\mu_1-\mu_2$) que **no contiene al cero** es incompatible, al nivel $1-\alpha$, con la hipótesis de que el parámetro vale cero: se rechaza $H_0$ (equivalente a un test bilateral de nivel $\alpha$). *(Ojo con la letra "nivel de confianza $\alpha$": lo correcto es nivel de confianza $1-\alpha$; el fondo del enunciado es correcto.)*

## b) *"Se comete error tipo II cuando se rechaza una hipótesis que debería haber sido aceptada."*

**FALSO.** Rechazar $H_0$ siendo **verdadera** es error **tipo I**. El error **tipo II** es **no rechazar** $H_0$ siendo **falsa**.

## c) *"No es lo mismo comparar dos muestras independientes que apareadas."*

**VERDADERO.** En muestras **independientes** se comparan dos medias con $s_p$ (gl $n_1+n_2-2$). En muestras **apareadas** (mismos sujetos/unidades bajo dos condiciones) se trabajan las **diferencias** $d_i$, y el test/IC usa $\bar d$, $s_d$ con $n-1$ gl: la correlación entre pares reduce la variabilidad y **no** usar el diseño apareado pierde potencia.

## d) *"Un valor P es el nivel de significancia más bajo en el que el valor observado del estadístico de prueba es significativo."*

**VERDADERO.** Es la definición formal del p-valor: si p-valor $= p^*$, el resultado es significativo para todo $\alpha \ge p^*$ y no lo es para $\alpha < p^*$.

---

**Enunciado:** [[EX-NOV22-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
