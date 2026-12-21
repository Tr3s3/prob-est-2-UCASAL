---
id: RES-EX-FA-03
tipo: "resolucion"
ejercicio: "[[EX-FA-03]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-03 · TCL y v.a. asociadas a la Normal

> [!success] Resolución completa · **Enunciado:** [[EX-FA-03]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## i) Teorema Central del Límite

**Enunciado:** si $X_1, \dots, X_n$ es una m.a.s. de una población con media $\mu$ y varianza **finita** $\sigma^{2}$, entonces cuando $n \to \infty$ la distribución de

$$Z = \frac{\bar X - \mu}{\sigma/\sqrt{n}}$$

tiende a la Normal estándar $N(0,1)$. **Consecuencia práctica:** para $n \ge 30$, $\bar X \dot\sim N(\mu, \sigma^{2}/n)$ aunque la población no sea normal. Es el fundamento de casi toda la inferencia (IC y tests con medias).

## ii) Dos variables aleatorias asociadas a la Normal

1. **Errores de medición** de un instrumento: $X \sim N(0, \sigma^{2})$ (errores aleatorios centrados en cero).
2. **Estaturas (o pesos) de una población**: $X \sim N(\mu, \sigma^{2})$.

**Desarrollo de una (estaturas):** si la estatura de los estudiantes de una facultad se distribuye $N(170; 8^{2})$ en cm, entonces:

- La función de densidad es la campana de Gauss centrada en 170 con desvío 8.
- Probabilidades se calculan tipificando: $P(X < 160) = P\left(Z < \frac{160-170}{8}\right) = P(Z < -1,25)$.
- El 95,4% de los estudiantes mide entre $170 \pm 16$ cm ($\mu \pm 2\sigma$).
- Cualquier promedio de $n$ estaturas sigue $N(170; 64/n)$ (distribución muestral).

---

**Enunciado:** [[EX-FA-03]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
