---
id: RES-EX-FEB25-03
tipo: "resolucion"
ejercicio: "[[EX-FEB25-03]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB25-03 · Verdadero o Falso (varianzas, p-valor, errores, potencia)

> [!success] Resolución completa · **Enunciado:** [[EX-FEB25-03]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) *"Para una prueba de la igualdad de 2 varianzas una hipótesis nula válida es $\sigma_1^{2} - \sigma_2^{2} = 0$."*

**VERDADERO.** $\sigma_1^{2} - \sigma_2^{2} = 0$ es equivalente a $\sigma_1^{2} = \sigma_2^{2}$ (igualdad de varianzas).

## b) *"El p-valor es una probabilidad que se obtiene a partir del valor que el estadístico toma en la muestra."*

**VERDADERO.** Es $P(\text{resultado tan extremo como el observado} \mid H_0)$, calculado con el estadístico muestral.

## c) *"Ambos tipos de errores están relacionados tal que la suma de sus probabilidades es 1."*

**FALSO.** $\alpha + \beta \neq 1$ en general (ambos bajan al aumentar $n$).

## d) *"Si el nivel de significación es del 10 %, la potencia de una prueba es del 90 %."*

**FALSO.** Potencia $= 1 - \beta$, y $\beta \neq \alpha$. Confunden $\beta$ con $\alpha$.

## e) *"Con un p-valor cercano a 0,5, los datos respaldan el rechazo de la hipótesis nula."*

**FALSO.** Un p-valor de 0,5 es **grande** ($\gg \alpha = 0,05$): los datos son compatibles con $H_0$ → **no** se rechaza.

---

**Enunciado:** [[EX-FEB25-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
