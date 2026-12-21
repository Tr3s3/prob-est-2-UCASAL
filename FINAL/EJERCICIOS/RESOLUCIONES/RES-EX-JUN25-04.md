---
id: RES-EX-JUN25-04
tipo: "resolucion"
ejercicio: "[[EX-JUN25-04]]"
tags: [pye2, resolucion]
---

# RES-EX-JUN25-04 · Salida Two-Sample T: decidir y redefinir hipótesis

> [!success] Resolución completa · **Enunciado:** [[EX-JUN25-04]] · **Teoría:** [[T05-Tests-de-hipotesis|T05]]

## Datos de la salida

$n_1 = n_2 = 20$; $\bar y_1 = 50,19$, $s_1 = 1,71$; $\bar y_2 = 52,52$, $s_2 = 2,48$; diferencia estimada $\bar y_1 - \bar y_2 = -2,33341$; IC 95 % $= (-3,69547;\ -0,97135)$; $t_{obs} = -3,47$; p-valor $= 0,001$; $df = 38$; $s_p = 2,1277$.

## a) ¿Se rechaza $H_0$ al 5 %?

**Sí.** El test es $H_0: \mu_1 - \mu_2 = 0$ vs $H_1: \mu_1 - \mu_2 \neq 0$, y el **p-valor $= 0,001 \le 0,05$** → se rechaza $H_0$. *(Confirmaciones: $|t| = 3,47 > t_{0,025;38} \approx 2,024$; y el IC 95 % $(-3,70;\ -0,97)$ **no contiene el cero**.)* Hay evidencia de que las medias difieren (en particular, $\mu_1 < \mu_2$).

## b) ¿Una o dos colas?

**De dos colas (bilateral):** la salida indica *"T-Test of difference = 0 (vs not =)"*.

## c) $H_0: \mu_1 - \mu_2 = 2$ vs $H_1: \mu_1 - \mu_2 > 2$

Error estándar de la diferencia (del $s_p$ de la salida):

$$SE = s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}} = 2,1277\sqrt{\frac{2}{20}} = 0.6728$$

*(Verificación con el IC: margen $= -0,97135 - (-2,33341) = 1,36206 = t_{0,025;38} \cdot SE$.)*

Nuevo estadístico bajo $H_0: D_0 = 2$:

$$t = \frac{(\bar y_1 - \bar y_2) - 2}{SE} = \frac{-2,33341 - 2}{0.6728} = -6.44$$

Como el test es **unilateral derecho** y $t_{obs} = -6.44$ es muy **negativo** (la diferencia observada es $-2,33$, muy por debajo de $+2$), el p-valor $= P(T_{38} > -6.44) \approx 1$.

**Decisión: NO se rechaza $H_0$** (mucho menos al 5 %). Los datos muestran una diferencia **negativa**; no hay evidencia alguna de que $\mu_1 - \mu_2 > 2$.

> [!tip] Atajo con el IC
> El IC 95 % de $\mu_1 - \mu_2$ es $(-3,70; -0,97)$: está **enteramente por debajo de 2**, por lo que $2$ no es un valor plausible para la diferencia → no se sostiene "$> 2$".

---

**Enunciado:** [[EX-JUN25-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
