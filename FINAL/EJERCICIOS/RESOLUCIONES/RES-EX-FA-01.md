---
id: RES-EX-FA-01
tipo: "resolucion"
ejercicio: "[[EX-FA-01]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-01 · Binomial + clasificación de situaciones

> [!success] Resolución completa · **Enunciado:** [[EX-FA-01]] · **Teoría:** [[T01-Distribuciones-discretas|T01]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## i) Distribución binomial

**Respuesta modelo.** Un experimento de Bernoulli produce dos resultados: éxito (probabilidad $p$) o fracaso ($q=1-p$). La v.a. **Binomial** $X = Bi(n,p)$ cuenta los **éxitos en $n$ ensayos independientes** con $p$ constante.

**Condiciones:** (1) $n$ ensayos fijos; (2) cada ensayo: éxito/fracaso; (3) $p$ constante entre ensayos; (4) independencia.

$$b(x; n, p) = \binom{n}{x}p^{x}(1-p)^{n-x}, \quad x = 0,1,\dots,n \qquad \mu = np, \quad \sigma^{2} = np(1-p)$$

## ii) Clasificación de las situaciones

**a)** *Número de individuos atendidos en urgencias un día cualquiera* → es un **conteo de ocurrencias en un intervalo de tiempo fijo** (un día), con ocurrencias independientes y tasa media estable → **variable discreta** con distribución **Poisson** $Po(\lambda)$ (λ = promedio de pacientes por día).

**b)** *Distribución de frenada* (tiempos o distancias de frenada de un vehículo) → es una **medición continua** (puede tomar cualquier valor en un intervalo) → **variable continua**, típicamente modelada con la **distribución Normal** $N(\mu, \sigma^{2})$ (o Uniforme si se conoce solo el rango).

> [!tip] Regla de oro para el examen: **conteo de eventos en tiempo/área → Poisson; medición continua → Normal; éxitos en n intentos → Binomial**.

---

**Enunciado:** [[EX-FA-01]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
