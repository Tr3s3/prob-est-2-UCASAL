---
id: RES-EX-JUL24-04
tipo: "resolucion"
ejercicio: "[[EX-JUL24-04]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL24-04 · Verdadero o Falso (región de no rechazo, p-valor, potencia, colas)

> [!success] Resolución completa · **Enunciado:** [[EX-JUL24-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) *"Región de no rechazo es el conjunto de los valores del estadístico de contraste que nos lleva a aceptar $H_0$."*

**VERDADERO** (en la terminología de la cátedra). Es el complemento de la región crítica: valores del estadístico para los cuales **no se rechaza** $H_0$. *(La letra "aceptar" es informal: técnicamente se "no rechaza", pero la idea del enunciado es correcta.)*

## b) *"El p-valor depende de la muestra."*

**VERDADERO.** Se calcula a partir del estadístico **observado** en la muestra: si la muestra cambia, cambian $\bar x$, $s$ y por ende el p-valor.

## c) *"La potencia de un test es la probabilidad de rechazar la hipótesis nula cuando es cierta."*

**FALSO.** Rechazar $H_0$ **cuando es cierta** es el error **tipo I** (probabilidad $\alpha$). La **potencia** es la probabilidad de rechazar $H_0$ **cuando es falsa** ($1 - \beta$).

## d) *"Si la hipótesis alternativa da lugar a una región crítica a ambos lados del valor del parámetro, diremos que el test es bilateral o de dos colas."*

**VERDADERO.** Es la definición de test **bilateral** ($H_1: \mu \neq \mu_0$): la región crítica se reparte en las dos colas ($\alpha/2$ en cada una).

---

**Enunciado:** [[EX-JUL24-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
