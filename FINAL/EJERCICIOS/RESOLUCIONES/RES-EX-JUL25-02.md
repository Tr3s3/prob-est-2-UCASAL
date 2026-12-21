---
id: RES-EX-JUL25-02
tipo: "resolucion"
ejercicio: "[[EX-JUL25-02]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL25-02 · Muestra aleatoria, m.a.s. y número de muestras

> [!success] Resolución completa · **Enunciado:** [[EX-JUL25-02]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Muestra aleatoria

Una **muestra aleatoria** es un subconjunto de individuos/observaciones **seleccionado al azar** de la población: cada elemento tiene la misma probabilidad de ser elegido y la selección no está sesgada.

## b) Muestra aleatoria simple desde una población finita

Se toma una **m.a.s.** ($X_1, \dots, X_n$ **independientes e idénticamente distribuidas**) de modo que **cada subconjunto de $n$ elementos tenga la misma probabilidad** de ser seleccionado: $P(\text{cada muestra}) = \frac{1}{\binom{N}{n}}$. Equivale a extraer **con reemplazo** (o sin reemplazo cuando $N$ es muy grande respecto de $n$).

## c) Número de m.a.s. distintas

El número de muestras aleatorias simples distintas de tamaño $n$ seleccionables de una población finita de tamaño $N$ es el **coeficiente binomial**:

$$\binom{N}{n} = \frac{N!}{n!\,(N-n)!}$$

---

**Enunciado:** [[EX-JUL25-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
