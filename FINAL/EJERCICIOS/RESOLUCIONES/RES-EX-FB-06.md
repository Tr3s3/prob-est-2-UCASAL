---
id: RES-EX-FB-06
tipo: "resolucion"
ejercicio: "[[EX-FB-06]]"
tags: [pye2, resolucion]
---

# RES-EX-FB-06 · Series de tiempo completo

> [!success] Resolución completa · **Enunciado:** [[EX-FB-06]] · **Teoría:** [[T07-Series-de-tiempo|T07]]

## a) Definición y ejemplos

Serie de tiempo: secuencia $\{Y_t\}$ de observaciones ordenadas en el tiempo (intervalos equidistantes) cuyo análisis permite describir y **predecir**. Ejemplos: (1) ventas mensuales de un comercio; (2) caudal diario de un río; (3) demanda eléctrica horaria.

## b) Componentes que detecta el gráfico

**Tendencia** (movimiento sostenido), **estacionalidad** (ciclos regulares), **ciclicidad** (oscilaciones irregulares) y **componente irregular/ruido**.

## c) Modelos clásicos

- **Aditivo:** $Y_t = T_t + E_t + C_t + R_t$ (componentes se suman; estacionalidad de amplitud constante).
- **Multiplicativo:** $Y_t = T_t \cdot E_t \cdot C_t \cdot R_t$ (se multiplican; la amplitud crece con el nivel de la serie).

## d) Dos métodos para estimar la tendencia

1. **Medias móviles:** promedios de bloques de $k$ observaciones sucesivas que suavizan las oscilaciones: $\hat T_t = \frac{1}{k}\sum_{j=0}^{k-1} Y_{t-j}$.
2. **Mínimos cuadrados:** ajuste de una función de $t$ (recta $a+bt$, parábola, exponencial…) minimizando $\sum (Y_t - \hat T_t)^{2}$.

*(También valen la suavización exponencial y el ajuste polinómico.)*

---

**Enunciado:** [[EX-FB-06]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
