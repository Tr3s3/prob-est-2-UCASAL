---
id: RES-EX-FB-01
tipo: "resolucion"
ejercicio: "[[EX-FB-01]]"
tags: [pye2, resolucion]
---

# RES-EX-FB-01 · Distribuciones de Poisson y Normal

> [!success] Resolución completa · **Enunciado:** [[EX-FB-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## A) Distribución de Poisson

Modela el **número de ocurrencias** de un evento en un intervalo fijo (tiempo, área, volumen). **Condiciones:** ocurrencias independientes; tasa media $\lambda$ constante por unidad de intervalo; probabilidad de más de una ocurrencia en un subintervalo muy corto despreciable.

$$p(x; \lambda) = \frac{e^{-\lambda}\lambda^{x}}{x!}, \quad x = 0,1,2,\dots \qquad E[X] = Var(X) = \lambda$$

Si la tasa es $\lambda$ por unidad y el intervalo tiene longitud $t$, usar $\lambda t$.

## B) Distribución Normal

Distribución **continua** en forma de campana, $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}}$, $-\infty < x < \infty$.

**Propiedades:** (1) simétrica respecto de $\mu$ (media = mediana = moda); (2) forma de campana, inflexiones en $\mu\pm\sigma$, colas asintóticas, $P(X=k)=0$; (3) $\mu$ ubica el centro y $\sigma$ la dispersión (68,3% en $\mu\pm\sigma$, 95,4% en $\mu\pm2\sigma$, 99,7% en $\mu\pm3\sigma$); (4) toda combinación lineal de normales independientes es Normal; (5) se tipifica: $Z = \frac{X-\mu}{\sigma} \sim N(0,1)$.

---

**Enunciado:** [[EX-FB-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
