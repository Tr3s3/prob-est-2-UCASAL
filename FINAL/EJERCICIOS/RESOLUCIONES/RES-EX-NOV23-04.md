---
id: RES-EX-NOV23-04
tipo: "resolucion"
ejercicio: "[[EX-NOV23-04]]"
tags: [pye2, resolucion]
---

# RES-EX-NOV23-04 · IC para la varianza: supuestos, estimador y deducción

> [!success] Resolución completa · **Enunciado:** [[EX-NOV23-04]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]] · [[T03-Muestreo-y-distribuciones-muestrales|T03]]

## i) Supuestos sobre la población

La población debe ser **Normal** $N(\mu,\sigma^{2})$. ¿Por qué? porque el estadístico que se usa proviene de la distribución **muestral de $S^{2}$**, que solo sigue una $\chi^{2}$ si la población es normal (con poblaciones no normales el IC pierde validez).

## ii) Estimador y distribución

**Estimador:** la varianza muestral $S^{2} = \frac{1}{n-1}\sum (X_i - \bar X)^{2}$ (insesgado: $E[S^{2}] = \sigma^{2}$).

**Distribución:** $\chi^{2} = \frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$ con $\nu = n-1$ grados de libertad.

## iii) Deducción del IC del $(1-\alpha)100\%$

1. Tomo los valores críticos de la $\chi^{2}_{(n-1)}$ que dejan $\alpha/2$ en cada cola: $\chi^{2}_{1-\alpha/2}$ (cola izquierda) y $\chi^{2}_{\alpha/2}$ (cola derecha).

$$P\left(\chi^{2}_{1-\alpha/2} < \frac{(n-1)S^{2}}{\sigma^{2}} < \chi^{2}_{\alpha/2}\right) = 1 - \alpha$$

2. Despejo $\sigma^{2}$: dividiendo y tomando recíprocos **se cruzan los cuantiles**:

$$P\left(\frac{(n-1)S^{2}}{\chi^{2}_{\alpha/2}} < \sigma^{2} < \frac{(n-1)S^{2}}{\chi^{2}_{1-\alpha/2}}\right) = 1 - \alpha$$

3. **IC:**

$$\boxed{\;\frac{(n-1)s^{2}}{\chi^{2}_{\alpha/2}} < \sigma^{2} < \frac{(n-1)s^{2}}{\chi^{2}_{1-\alpha/2}}\;}$$

> [!warning] El detalle que confunde
> El valor $\chi^{2}_{\alpha/2}$ (mayor de los dos, más área a su derecha) queda **abajo** de la fracción, y el de la cola izquierda queda **arriba**. Dibujar la $\chi^{2}$ ayuda a no cruzarlos mal. Para el IC del **desvío** $\sigma$, simplemente sacar raíz cuadrada a ambos extremos.

---

**Enunciado:** [[EX-NOV23-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
