---
id: RES-EX-JUN25-05
tipo: "resolucion"
ejercicio: "[[EX-JUN25-05]]"
tags: [pye2, resolucion]
---

# RES-EX-JUN25-05 · Bondad de ajuste (ejemplo) + serie de tiempos

> [!success] Resolución completa · **Enunciado:** [[EX-JUN25-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]] · [[T07-Series-de-tiempo|T07]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Bondad de ajuste + ejemplo del procedimiento

**Definición:** test $\chi^{2}$ que compara frecuencias observadas $o_i$ con esperadas $e_i = np_i$ bajo una distribución/proporciones teóricas:

$$\chi^{2} = \sum_{i=1}^{k}\frac{(o_i-e_i)^{2}}{e_i}, \qquad \nu = k - 1 - m, \qquad e_i \ge 5$$

**Pasos:** (1) $H_0$: los datos siguen la distribución teórica; $H_1$: no. (2) Fijar $\alpha$. (3) Calcular $e_i = np_i$. (4) Verificar $e_i \ge 5$ (agrupar si no). (5) Calcular $\chi^{2}$. (6) Comparar con $\chi^{2}_{\alpha,\nu}$ o calcular el p-valor. (7) Decidir y concluir.

**Ejemplo (moneda lanzada 100 veces: 63 caras, 37 cruces, $\alpha = 0,05$):**
$H_0: p = 0,5$; $e_i = 50$ cada una. $\chi^{2} = \frac{(63-50)^{2}}{50} + \frac{(37-50)^{2}}{50} = \frac{169+169}{50} = 6,76$. $\nu = 1$; $\chi^{2}_{0,05;1} = 3,841$; p-valor $\approx 0,009$. Como $6,76 > 3,841$ → **rechazar $H_0$**: la moneda no está balanceada.

## b) Serie de tiempos

**Definición:** secuencia $\{Y_t\}$ de observaciones ordenadas en el tiempo, para describir, explicar y **predecir**. **Ejemplos:** (1) ventas mensuales de una empresa; (2) temperatura diaria; (3) demanda eléctrica horaria. **Componentes:** tendencia ($T_t$), estacionalidad ($E_t$), ciclicidad ($C_t$) y componente irregular/ruido ($R_t$). Ver [[T07-Series-de-tiempo|T07]].

---

**Enunciado:** [[EX-JUN25-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
