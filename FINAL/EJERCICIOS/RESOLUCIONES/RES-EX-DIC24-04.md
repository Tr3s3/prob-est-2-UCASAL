---
id: RES-EX-DIC24-04
tipo: "resolucion"
ejercicio: "[[EX-DIC24-04]]"
tags: [pye2, resolucion]
---

# RES-EX-DIC24-04 · Test de proporción con región fija: α y β con Binomial exacta

> [!success] Resolución completa · **Enunciado:** [[EX-DIC24-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]] · [[T01-Distribuciones-discretas|T01]]

## Planteo

$n = 15$, $H_0: p = 0,6$ vs $H_1: p \neq 0,6$. **Región de aceptación dada:** $6 \le X \le 12$ (con $X$ = nº de graduados). Región de rechazo: $X \le 5$ ó $X \ge 13$. Bajo cada hipótesis, $X \sim Bi(15, p)$.

## a) $\alpha$ suponiendo $p = 0,6$ (verdadera)

$\alpha = P(\text{rechazar } H_0 \mid H_0 \text{ verdadera}) = P(X \le 5 \mid p = 0,6) + P(X \ge 13 \mid p = 0,6)$.

Con la fórmula binomial $b(x; 15, 0,6) = \binom{15}{x}(0,6)^x (0,4)^{15-x}$:

- $P(X \le 5) = \sum_{x=0}^{5} b(x) = 0,0338$
- $P(X \ge 13) = 1 - P(X \le 12) = 0,0271$

$$\boxed{\alpha = 0,0609}$$

(≈ 6 %, cerca del 5 % habitual.)

## b) $\beta$ para $p = 0,5$ y $p = 0,7$

$\beta = P(\text{no rechazar } H_0 \mid H_0 \text{ falsa}) = P(6 \le X \le 12 \mid p)$.

**Con $p = 0,5$:** $\beta = P(X \le 12) - P(X \le 5) = 0,9963 - 0,1509 = \mathbf{0,8454}$

**Con $p = 0,7$:** $\beta = P(X \le 12) - P(X \le 5) = 0,8732 - 0,0037 = \mathbf{0,8695}$

*Potencias:* $1 - \beta(0,5) = 0,1546$; $1 - \beta(0,7) = 0,1305$.

## c) ¿Es un buen procedimiento?

**Análisis:** el nivel $\alpha \approx 0,0609$ es razonable (próximo a 0,05). Sin embargo los $\beta$ son **altos** (0,8454 y 0,8695): la **potencia es baja** — con solo 15 individuos el test detecta mal desviaciones moderadas respecto de $p = 0,6$. Mejoraría **aumentando $n$** (manteniendo la región en términos de proporciones). Además, con $p \neq 0,5$ la binomial es asimétrica y es difícil ajustar $\alpha$ exactamente al 5 % con una región de este tipo.

**Respuesta:** *es un procedimiento aceptable en su nivel pero **de baja potencia**; para un buen test convendría una muestra mayor.*

---

**Enunciado:** [[EX-DIC24-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
