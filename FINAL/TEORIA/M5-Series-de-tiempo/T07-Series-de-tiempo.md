---
tags: [pye2, teoria, series-de-tiempo, tendencia, estacionalidad]
prioridad: media-alta
frecuencia_examen: "4/10 finales (siempre teórico: definición, componentes, modelos, tendencia)"
---

# T07 · Series de tiempo

> [!info] Aviso
> Este tema **no aparece en los TPs** pero sí en varios finales (FA-06, FB-06, FEB23-05, JUN25-E). Es **teórico puro**: definición, ejemplos, componentes, modelos clásicos y métodos de tendencia. Con estas respuestas modelo lo resolvés entero.

---

## 1. Definición *(la piden literalmente)*

Una **serie de tiempo** es una secuencia de observaciones de una variable aleatoria **ordenadas en el tiempo**, $\{Y_t\}_{t=1,\dots,n}$, medidas en **intervalos sucesivos** (generalmente equidistantes). El objetivo es **analizar su estructura** para **describir, explicar y predecir** valores futuros.

### 3 ejemplos de distintos campos *(siempre piden "3 ejemplos")*

1. **Economía**: ventas mensuales de una empresa, inflación mensual, precio de un commodity.
2. **Ingeniería/medio ambiente**: temperatura diaria, caudal de un río, consumo eléctrico horario.
3. **Salud/producción**: número diario de internaciones hospitalarias, producción semanal de una línea de montaje, demanda diaria de un producto.

---

## 2. Componentes esenciales *(pregunta clásica: "los que detecta el gráfico")*

El **primer paso** del análisis es **graficar la serie** (diagrama de dispersión $Y_t$ vs $t$): permite ver sus componentes.

| Componente | Qué es | Se ve en el gráfico |
|---|---|---|
| **Tendencia $T_t$** | Movimiento **sostenido** a largo plazo (crece, decrece o es constante) | la "onda larga" que sube o baja |
| **Estacionalidad $E_t$** | Oscilaciones **periódicas y regulares** (mismo patrón cada cierto periodo: meses, trimestres) | picos que se repiten cada N periodos |
| **Ciclicidad $C_t$** | Oscilaciones **periódicas irregulares** (ciclos económicos de duración variable) | ondas de amplitud/periodo variables |
| **Irregular o ruido $R_t$** | Variaciones **aleatorias**, impredecibles (choques, errores) | "ruido" disperso sin patrón |

*(La pregunta de los finales: "Enumere los componentes esenciales de las series que permite detectar el gráfico" → tendencia, estacionalidad, ciclicidad y componente irregular.)*

![Componentes de una serie de tiempo](../IMAGENES/componentes-serie-temporal.png)

---

## 3. Modelos clásicos *(la piden: "los distintos modelos clásicos")*

### Modelo **aditivo**

$$
Y_t = T_t + E_t + C_t + R_t
$$

- Las componentes se **suman**; la variación estacional es **constante en amplitud** independientemente del nivel de la serie.

### Modelo **multiplicativo**

$$
Y_t = T_t \cdot E_t \cdot C_t \cdot R_t
$$

- Las componentes se **multiplican**; la amplitud de la estacionalidad **crece con el nivel** de la serie (típico de ventas con crecimiento).

> [!tip] Cómo elegirlo
> Si los picos estacionales son **iguales** de alto → aditivo. Si los picos **crecen** con la serie → multiplicativo.

---

## 4. Métodos para estimar la tendencia $t$ *(FB-06 pide "2 métodos")*

1. **Medias móviles** (de orden $k$): se promedian bloques de $k$ observaciones sucesivas para suavizar las oscilaciones:
   $$ \hat T_t = \frac{Y_{t} + Y_{t-1} + \dots + Y_{t-k+1}}{k} $$
   (para $k$ par se aplica centrado). Suaviza el ruido y la estacionalidad.
2. **Mínimos cuadrados**: se ajusta una función de $t$ (lineal $\hat T_t = a + bt$, cuadrática, exponencial…) minimizando $\sum (Y_t - \hat T_t)^{2}$. La recta de tendencia lineal sale de resolver:
   $$ b = \frac{n\sum t Y_t - \sum t \sum Y_t}{n\sum t^{2} - (\sum t)^{2}}, \qquad a = \bar Y - b\,\bar t $$

*(También valen: ajuste exponencial, suavización exponencial, regresión polinómica.)*

---

## 5. Guion de respuesta para el examen

> *"Una serie de tiempo es una sucesión de datos ordenados en el tiempo... Ejemplos: (1)... (2)... (3)... El primer paso es graficar la serie, lo que permite detectar sus componentes esenciales: tendencia, estacionalidad, ciclicidad y componente irregular. Los modelos clásicos son el aditivo $Y_t = T_t + E_t + C_t + R_t$ y el multiplicativo $Y_t = T_t \cdot E_t \cdot C_t \cdot R_t$. Para estimar la tendencia se usan medias móviles y mínimos cuadrados."*

## 🎯 Práctica dirigida

| Concepto | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Definición, ejemplos, componentes | [[EX-FA-06]], [[EX-FB-06]] | — |
| Modelos aditivo/multiplicativo | [[EX-FB-06]] | — |
| Tendencia (métodos) | [[EX-FA-06]] | — |
| Bondad de ajuste en series | [[EX-FEB23-05]], [[EX-JUN25-05]] | — |

---

## 🔗 Navegación

- Práctica: [[RES-EX-FA-06]] · [[RES-EX-FB-06]] · [[RES-EX-FEB23-05]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]
