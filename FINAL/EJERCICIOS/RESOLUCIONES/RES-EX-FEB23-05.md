---
id: RES-EX-FEB23-05
tipo: "resolucion"
ejercicio: "[[EX-FEB23-05]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB23-05 · Bondad de ajuste (ejemplo) + serie de tiempos

> [!success] Resolución completa · **Enunciado:** [[EX-FEB23-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]] · [[T07-Series-de-tiempo|T07]]

## a) Prueba de bondad de ajuste + ejemplo del procedimiento total

**Definición:** test $\chi^{2}$ que compara frecuencias **observadas** $o_i$ con **esperadas** $e_i = np_i$ bajo una distribución/proporciones teóricas: $\chi^{2} = \sum\frac{(o_i-e_i)^{2}}{e_i}$, $\nu = k-1-m$.

**Ejemplo completo (dado justo lanzado 180 veces):**
1. $H_0$: el dado es balanceado ($p_i = 1/6$). $H_1$: no lo es. $\alpha = 0,01$.
2. Esperadas: $e_i = 180/6 = 30$ para cada cara (todas $\ge 5$ ✓).
3. Observadas: 28, 36, 36, 30, 27, 23.
4. $\chi^{2} = \frac{(28-30)^2}{30} + \frac{(36-30)^2}{30} + \frac{(36-30)^2}{30} + \frac{(30-30)^2}{30} + \frac{(27-30)^2}{30} + \frac{(23-30)^2}{30} = \frac{4+36+36+0+9+49}{30} = 4,47$.
5. $\nu = 6-1 = 5$; $\chi^{2}_{0,01;5} = 15,086$. Como $4,47 < 15,086$ (p-valor $\approx 0,48 > 0,01$) → **no se rechaza $H_0$**: los datos son compatibles con un dado balanceado.

## b) Serie de tiempos

**Definición:** secuencia de observaciones ordenadas en el tiempo, $\{Y_t\}$, para describir y predecir. **Ejemplos:** ventas mensuales; temperatura diaria; producción semanal. **Componentes:** tendencia, estacionalidad, ciclicidad y componente irregular (ver [[T07-Series-de-tiempo|T07]]).

---

**Enunciado:** [[EX-FEB23-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
