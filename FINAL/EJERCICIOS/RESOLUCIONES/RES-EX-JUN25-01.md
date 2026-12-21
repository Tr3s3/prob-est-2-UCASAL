---
id: RES-EX-JUN25-01
tipo: "resolucion"
ejercicio: "[[EX-JUN25-01]]"
tags: [pye2, resolucion]
---

# RES-EX-JUN25-01 · Condiciones de la Hipergeométrica + 3 propiedades de la Normal

> [!success] Resolución completa · **Enunciado:** [[EX-JUN25-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## A-1) Condiciones de la Hipergeométrica

1. Población **finita**: $N$ elementos, de los cuales $K$ son éxitos y $N-K$ fracasos.
2. Muestra de tamaño $n$ extraída **sin reemplazo**.
3. $X$ = número de éxitos en la muestra.
4. Las extracciones no son independientes: la probabilidad **cambia** de extracción en extracción.

$$h(x;N,K,n) = \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}, \qquad \mu = n\frac{K}{N}, \qquad \sigma^{2} = \frac{N-n}{N-1}\,n\frac{K}{N}\left(1-\frac{K}{N}\right)$$

## A-2) Tres propiedades de la Normal

1. **Simétrica respecto de $\mu$**: media, mediana y moda coinciden; área 0,5 a cada lado.
2. **Forma de campana**: máximo en $\mu$, inflexiones en $\mu \pm \sigma$, colas asintóticas ($P(X = k) = 0$).
3. **$\mu$ centra y $\sigma$ dispersa**: 68,3 % en $\mu \pm \sigma$; 95,4 % en $\mu \pm 2\sigma$; 99,7 % en $\mu \pm 3\sigma$.

---

**Enunciado:** [[EX-JUN25-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
