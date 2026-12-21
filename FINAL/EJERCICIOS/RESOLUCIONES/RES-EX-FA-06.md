---
id: RES-EX-FA-06
tipo: "resolucion"
ejercicio: "[[EX-FA-06]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-06 · Series de tiempo: definición, componentes y modelos

> [!success] Resolución completa · **Enunciado:** [[EX-FA-06]] · **Teoría:** [[T07-Series-de-tiempo|T07]]

## a) Definición y ejemplos

Una **serie de tiempo** es una secuencia de observaciones $\{Y_t\}$ de una variable, **ordenadas en el tiempo** (intervalos sucesivos, usualmente equidistantes), para analizar su estructura y predecir valores futuros.

**3 ejemplos de distintos campos:**
1. **Economía:** ventas mensuales de una empresa.
2. **Medio ambiente:** temperatura media diaria de una ciudad.
3. **Salud:** número diario de internaciones en un hospital.

## b) Componentes que detecta el gráfico

Graficar $Y_t$ vs $t$ (primer paso del análisis) permite ver:
- **Tendencia** ($T_t$): movimiento sostenido a largo plazo (creciente/decreciente).
- **Estacionalidad** ($E_t$): oscilaciones periódicas regulares (patrón que se repite cada cierto periodo).
- **Ciclicidad** ($C_t$): oscilaciones periódicas irregulares (ciclos de duración variable).
- **Componente irregular o ruido** ($R_t$): variaciones aleatorias impredecibles.

## c) Modelos clásicos

**Aditivo:** $Y_t = T_t + E_t + C_t + R_t$ — las componentes se suman; la amplitud de las oscilaciones estacionales es **constante**.

**Multiplicativo:** $Y_t = T_t \cdot E_t \cdot C_t \cdot R_t$ — las componentes se multiplican; la amplitud estacional **crece con el nivel** de la serie.

*Regla práctica:* picos estacionales de igual altura → aditivo; picos que crecen con la serie → multiplicativo.

---

**Enunciado:** [[EX-FA-06]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
