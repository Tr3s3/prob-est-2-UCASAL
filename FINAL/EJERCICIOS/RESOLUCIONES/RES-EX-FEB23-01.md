---
id: RES-EX-FEB23-01
tipo: "resolucion"
ejercicio: "[[EX-FEB23-01]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB23-01 · Condiciones de la Binomial + 3 propiedades de la Normal

> [!success] Resolución completa · **Enunciado:** [[EX-FEB23-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Condiciones de la Binomial

1. **$n$ ensayos fijos** e idénticos (número de ensayos predeterminado).
2. Cada ensayo tiene **dos resultados**: éxito o fracaso.
3. La probabilidad de éxito **$p$ es constante** entre ensayos ($q = 1-p$).
4. Los ensayos son **independientes**.

$X = $ número de éxitos: $b(x;n,p) = \binom{n}{x}p^{x}(1-p)^{n-x}$, $\mu = np$, $\sigma^{2} = npq$.

## b) Tres propiedades de la Normal

1. **Simétrica respecto de $\mu$**: media, mediana y moda coinciden; cada mitad tiene área 0,5.
2. **Forma de campana**: máximo en $x = \mu$, inflexiones en $\mu \pm \sigma$, colas asintóticas al eje $x$ (para todo $k$, $P(X=k)=0$).
3. **Efecto de parámetros:** $\mu$ desplaza el centro; $\sigma$ controla la dispersión (68,3% del área en $\mu\pm\sigma$; 95,4% en $\mu\pm2\sigma$; 99,7% en $\mu\pm3\sigma$).

---

**Enunciado:** [[EX-FEB23-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
