---
id: RES-EX-FEB23-04
tipo: "resolucion"
ejercicio: "[[EX-FEB23-04]]"
tags: [pye2, resolucion]
---

# RES-EX-FEB23-04 · Salida One-Sample T: completar y decidir

> [!success] Resolución completa · **Enunciado:** [[EX-FEB23-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]]

## Datos de la salida

$H_0: \mu = 91$ vs $H_1: \mu \neq 91$; $n = 25$, $\bar x = 92,5805$, $SE\ Mean = 0,4673$, $T = 3,38$, $P = 0,002$; IC 95% parcial $(91,6160,\ ?)$.

## (a) Valores faltantes y decisión

**Desvío estándar:** $SE = \frac{s}{\sqrt n} \Rightarrow s = SE \cdot \sqrt{25} = 0,4673 \cdot 5 = 2,3365$.

**Extremo superior del IC 95%:** con $\nu = 24$, $t_{0,025;24} = 2,064$:

$$\bar x \pm t \cdot SE = 92,5805 \pm 2,064(0,4673) = 92,5805 \pm 0,9645 \Rightarrow (91,6160;\ \mathbf{93,5450})$$

*(Verificación del extremo inferior: $92,5805 - 0,9645 = 91,616$ ✓ — igual que el de la salida.)*

**Decisión:** p-valor $= 0,002 \le 0,05$ → **se rechaza $H_0$**: la media difiere de 91. *(También: $T = 3,38 > t_{0,025;24} = 2,064$, cae en la región crítica.)*

## (b) ¿Una o dos colas?

**De dos lados (bilateral):** la salida dice *"vs. not = 91"*.

## (c) $H_0: \mu = 90$ vs $H_1: \mu \neq 90$

$$t = \frac{92,5805 - 90}{0,4673} = 5,52$$

Con $\nu = 24$, $|t| = 5,52 \gg 2,064$ → p-valor $< 0,001$ → **se rechaza $H_0$** al 5%.

## (d) IC 99% bilateral para la media

$t_{0,005;24} = 2,797$:

$$92,5805 \pm 2,797(0,4673) = 92,5805 \pm 1,3071 \Rightarrow \mathbf{(91,273;\ 93,888)}$$

## (e) p-valor con $H_1: \mu > 91$

Como el test original es bilateral con $t = +3,38$ en el lado derecho:

$$p_{\text{unilateral}} = \frac{0,002}{2} = \mathbf{0,001}$$

---

**Enunciado:** [[EX-FEB23-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
