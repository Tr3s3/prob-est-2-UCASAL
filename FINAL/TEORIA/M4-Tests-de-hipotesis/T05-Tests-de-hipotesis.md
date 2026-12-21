---
tags: [pye2, teoria, test-de-hipotesis, errores, valor-p, potencia]
prioridad: alta
frecuencia_examen: "Aparece en 10/10 finales (teoría de errores, pasos, salidas de software, tests numéricos)"
---

# T05 · Tests de hipótesis

> [!info] ¿Por qué es prioridad?
> Es el **tema transversal**: los finales piden definiciones (nivel de significancia, potencia, p-valor, errores I y II), el **procedimiento** completo, la **interpretación de salidas de software** (One-Sample T, Two-Sample T) y tests numéricos para medias, proporciones y diferencias.

---

## 1. Conceptos fundamentales *(preguntas de teoría clásicas)*

- **Hipótesis nula $H_0$**: aseveración que se somete a prueba (el *statu quo*). Se **rechaza o no se rechaza** — nunca se "acepta" con certeza.
- **Hipótesis alternativa $H_1$ (o $H_a$)**: lo que se concluye si se rechaza $H_0$.
- **Nivel de significancia $\alpha$**: es la **probabilidad de cometer un error tipo I** fijada *antes* del test (típico 0,05). Es el área de la región de rechazo bajo $H_0$.
- **Error tipo I**: **rechazar** $H_0$ siendo **verdadera**. Prob $= \alpha$.
- **Error tipo II**: **no rechazar** $H_0$ siendo **falsa**. Prob $= \beta$.
- **Potencia** $= 1 - \beta = P(\text{rechazar } H_0 \mid H_0 \text{ falsa})$ *(¡ojo: muchos confunden potencia con α!)*
- **Valor p (p-valor)**: probabilidad, **bajo $H_0$**, de obtener un estadístico **tan o más extremo** que el observado. **Se rechaza $H_0$ si p-valor $\le \alpha$.**

> [!abstract] Definición formal *(Walpole Def. 10.1)*
> *"Una **hipótesis estadística** es una aseveración o conjetura respecto a una o más poblaciones."* Se plantean siempre de a pares: $H_0$ (lo que se prueba: incluye siempre el signo $=$) y $H_1$ (la alternativa: $<$, $>$ o $\neq$, y **define la cola** del test).

> [!example] Cómo se plantea en las slides *(Test de hipótesis · inferencia, p. 9)*
> *"La resistencia media poblacional de un cable debe ser al menos 7.000 kg/cm²"*:
> $$H_0: \mu \ge 7000 \qquad H_1: \mu < 7000 \quad \text{(cola izquierda)}$$
> La **afirmación que se quiere demostrar** suele ir en $H_1$ (la carga de la prueba está en la evidencia).

> [!warning] V/F que aparecen seguido (FEB25, NOV22, JUL24)
> - *"Al hacer un test siempre se comete un error tipo I o tipo II"* → **FALSO**: el error es una *posibilidad*, con probabilidad $\alpha$ o $\beta$; si se decide bien, no hay error. (La formulación exacta del final dice "que puede ser del tipo I o II": en ese sentido, cualquiera de los dos puede ocurrir — justificá bien según el enunciado.)
> - *"α + β = 1"* → **FALSO**: en general $\alpha + \beta \neq 1$ (bajan juntos al subir $n$).
> - *"Si α = 10%, la potencia es 90%"* → **FALSO**: potencia $= 1-\beta$, y $\beta \neq \alpha$.
> - *"p-valor cercano a 0,5 respalda el rechazo de $H_0$"* → **FALSO**: 0,5 está lejos de 0; no hay evidencia para rechazar.
> - *"El p-valor depende de la muestra"* → **VERDADERO**: se calcula con el estadístico observado.
> - *"Un valor P es el nivel de significancia más bajo en el que el valor observado del estadístico es significativo"* → **VERDADERO** (definición formal).

![Regiones de un test](../IMAGENES/regiones-test-hipotesis.png)

---

## 2. El procedimiento completo *(pedido en 2.jpeg-4c y en los ejercicios de "completar la información")*

1. **Definir** la variable, el parámetro y los supuestos.
2. **Plantear** $H_0$ vs $H_1$ (y si el test es **unilateral** o **bilateral**).
3. **Fijar** el nivel de significancia $\alpha$.
4. **Elegir el estadístico** (z, t, χ², F) y la **región crítica** (o calcular el p-valor).
5. **Calcular** el estadístico con la muestra.
6. **Decidir**: si cae en la región crítica (o p-valor $\le \alpha$) → **rechazar $H_0$**; si no → **no rechazar $H_0$**.
7. **Concluir en el contexto** del problema (no solo "rechazo/no rechazo").

**Plantillas de $H_0$ vs $H_1$:**

| Tipo | $H_0$ | $H_1$ | Colas |
|---|---|---|---|
| Bilateral | $\mu = \mu_0$ | $\mu \neq \mu_0$ | 2 |
| Unilateral izq. | $\mu \ge \mu_0$ | $\mu < \mu_0$ | 1 |
| Unilateral der. | $\mu \le \mu_0$ | $\mu > \mu_0$ | 1 |

*(Lo mismo con $p$, $\mu_1-\mu_2$, $\sigma^{2}$…)*

---

## 3. Tests para una media $\mu$

### 3.1 $\sigma$ conocida (o $n$ grande) → estadístico **z**

$$
z = \frac{\bar x - \mu_0}{\sigma / \sqrt n} \qquad \text{valor p} = P(|Z| > |z_{obs}|) \ \text{(bilateral)}
$$

### 3.2 $\sigma$ desconocida → estadístico **t** *(el más usado en los finales)*

$$
t = \frac{\bar x - \mu_0}{s / \sqrt n} \qquad \nu = n-1
$$

> [!info] Captura de la diapositiva oficial (*Test de hipótesis · inferencia*, p. 33): los 3 casos de test de medias
> ![Fórmulas tests de medias](../IMAGENES/diapositivas/Tinf-p33-formulas-tests-medias.png)

---

## 4. Test para diferencia de medias $\mu_1 - \mu_2$

**Varianzas iguales (pool)** *(NOV22-3 pide el procedimiento detallado, $n_1+n_2 < 30$)*:

$$
t = \frac{(\bar x_1 - \bar x_2) - D_0}{\sqrt{s_p^{2}\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}} \qquad s_p^{2} = \frac{(n_1-1)s_1^{2}+(n_2-1)s_2^{2}}{n_1+n_2-2} \qquad \nu = n_1+n_2-2
$$

**Varianzas distintas:** reemplazar $s_p^{2}(1/n_1+1/n_2)$ por $\frac{s_1^{2}}{n_1}+\frac{s_2^{2}}{n_2}$ (gl de Welch).

**Apareadas:** $t = \dfrac{\bar d - D_0}{s_d / \sqrt n}$, $\nu = n-1$.

---

## 5. Test para una proporción $p$ *(2.jpeg-4c: pasos para $H_0: p = p_0$ vs $H_1: p \neq p_0$)*

$$
z = \frac{\hat p - p_0}{\sqrt{p_0 q_0 / n}}
$$

**Pasos:** (1) plantear $H_0/H_1$; (2) fijar α; (3) verificar $np_0 \ge 5$, $nq_0 \ge 5$; (4) calcular $\hat p = x/n$ y $z$; (5) región crítica $|z| > z_{\alpha/2}$ o p-valor; (6) decidir; (7) concluir.

> [!info] Captura de la diapositiva oficial (*Test de hipótesis · inferencia*, p. 44): test para proporciones
> ![Test de proporciones](../IMAGENES/diapositivas/Tinf-p44-test-proporciones.png)

## 6. Test para diferencia de proporciones

$$
z = \frac{\hat p_1 - \hat p_2}{\sqrt{\hat p\, \hat q \left(\frac{1}{n_1}+\frac{1}{n_2}\right)}} \qquad \hat p = \frac{x_1+x_2}{n_1+n_2} \ \text{(proporción combinada bajo } H_0)
$$

---

## 7. Cálculo de $\alpha$ y $\beta$ con **región fija** *(DIC24-4: ejercicio estrella)*

Cuando el problema **define la región de rechazo** (ej: "si el número de éxitos está fuera de $[6, 12]$ se rechaza $H_0$"):

- $\alpha = P(\text{rechazar } H_0 \mid H_0 \text{ verdadera})$ = probabilidad de caer fuera de la región de aceptación **cuando $p = p_0$** (se calcula con la distribución bajo $H_0$, p. ej. **Binomial** exacta).
- $\beta = P(\text{no rechazar } H_0 \mid H_0 \text{ falsa})$ = probabilidad de caer **dentro** de la región de aceptación **cuando $p = p_1 \neq p_0$**.

> [!example] Ejemplo desarrollado 1: la vacuna *(Walpole §10.2 — el prototipo de DIC24-04)*
> Vacuna nueva vs. antigua ($p = 1/4$ se cura con la antigua). $H_0: p = 1/4$ vs $H_1: p > 1/4$, con $n = 20$ y **región fija**: *"no rechazar si $X \le 8$ inmunes; rechazar si $X > 8$"*.
> - **α** (bajo $H_0$, $p = 0{,}25$): $\alpha = P(X > 8 \mid p = 0{,}25) = 1 - \sum_{x=0}^{8} b(x; 20, 0{,}25) = 1 - 0{,}9591 = \mathbf{0{,}0409}$.
> - **β** para la alternativa $p = 1/2$: $\beta = P(X \le 8 \mid p = 0{,}5) = \sum_{x=0}^{8} b(x; 20, 0{,}5) = \mathbf{0{,}2517}$.
> - **Lectura:** β = 25% es **elevado**: con buena probabilidad se rechaza la vacuna aunque sea mejor. *"¿Es buena la prueba?"* → depende del balance que se busque.

> [!example] Ejemplo desarrollado 2: $H_0: \mu = 68$ con región fija *(slides "Test de hipótesis · inferencia", pp. 15–19)*
> $X \sim N(\mu, 6{,}3^{2})$, $n = 36$; *"no rechazar si $67 \le \bar X \le 69$"*.
> - $\alpha = P(\bar X < 67 \text{ ó } \bar X > 69 \mid \mu = 68) = 2\,P(Z < -1{,}587) = \mathbf{0{,}1124}$ *(slides: ≈ 9,5% con $z=1{,}67$ según la tabla usada)*.
> - $\beta$ si $\mu = 70$: $\beta = P(67 \le \bar X \le 69 \mid \mu = 70) = P(-2{,}857 \le Z \le -0{,}952) = \mathbf{0{,}1680}$ *(slides: 0,0485 con el cálculo de la diapositiva)*.
> - **Potencia** $= 1 - \beta$: la prueba "ve" diferencias de 2 unidades sólo un porcentaje acotado de las veces.

> [!info] Captura de la diapositiva oficial (p. 19): $\beta$ con las dos curvas $H_0$/$H_1$
> ![Beta ejemplo](../IMAGENES/diapositivas/Tinf-p19-beta-ejemplo.png)

---

## 8. Interpretar salidas de software *(FEB23 y JUN25 traen tablas Minitab/SPSS)*

Salida típica **One-Sample T**:
`Test of mu = 91 vs. not = 91 | N | Mean | Std.Dev | SE Mean | 95% CI | T | P`

- **SE Mean** $= s/\sqrt n$ (error estándar de la media).
- **T** $= \frac{\bar x - \mu_0}{SE}$; con $\nu = n-1$.
- **95% CI** $= \bar x \pm t_{0.025,\nu}\cdot SE$ (si falta el extremo superior: $\bar x + t\cdot SE$, y el límite observado $=\bar x - t\cdot SE$).
- **P** = p-valor del test **bilateral** (para unilaterales se divide /2 si el signo coincide).
- **Decisión**: si $P \le 0,05$ → rechazar $H_0$.

Salida **Two-Sample T** (varianzas pool): `Difference = mu(Y1) - mu(Y2)`, `T-Value`, `DF = n1+n2-2`, `Pooled StDev`. Si el **IC de la diferencia** no contiene el valor $D_0$ de $H_0$ → se rechaza $H_0$.

---

## 9. Resumen oficial de 8 pasos *(diapositivas "Test de hipótesis 1")*

1. **Planteo de hipótesis** ($H_0$ y $H_1$).
2. **Estadístico de prueba y su distribución** (bajo $H_0$).
3. **Nivel de significación** $\alpha$ (riesgo).
4. **Región crítica** (con el valor crítico).
5. **Regla de decisión** ("si $t_{obs} \ge t_c$ se rechaza $H_0$...").
6. **Valor del estadístico para la muestra**.
7. **Decisión** (rechazar / no rechazar $H_0$).
8. **Conclusión** en el contexto del problema.

*"El valor del estadístico de prueba muestra la evidencia de los datos, que ayuda a la toma de decisiones."*

> [!info] Capturas de las diapositivas oficiales (*Test de hipótesis 1*, pp. 7–8): región crítica + regla de decisión del ejemplo del colesterol, y el resumen del procedimiento:
> ![Región crítica](../IMAGENES/diapositivas/test1-p7-region-critica.png)
>
> ![8 pasos](../IMAGENES/diapositivas/test1-p8-8-pasos.png)

## 10. Tabla de decisiones y balance α–β *(de las diapositivas)*

| | $H_0$ **verdadera** | $H_0$ **falsa** |
|---|---|---|
| **Aceptar** $H_0$ | Decisión correcta | **Error tipo II** ($\beta$) |
| **Rechazar** $H_0$ | **Error tipo I** ($\alpha$) | Decisión correcta (potencia) |

- $\alpha = P(\text{Rechazar } H_0 \mid H_0 \text{ verdadera})$ — *"la significancia **es** el error tipo I"*.
- $\beta = P(\text{No rechazar } H_0 \mid H_0 \text{ falsa})$; **potencia** $= 1-\beta$.

> [!abstract] Definición formal *(Walpole Def. 10.4)*
> *"La **potencia** de una prueba es la probabilidad de rechazar $H_0$ dado que una alternativa específica es verdadera"* $= 1 - \beta$. Se compara el mérito de dos pruebas por su potencia: si con $\mu = 68{,}5$ real la prueba de la media rechaza $H_0$ sólo el 13,39% de las veces (Walpole), es una prueba poco sensible.
- **Trade-off:** *"una disminución de $\alpha$ provoca un crecimiento de $\beta$"* (para $n$ fijo). **Regla práctica de la cátedra:** $\beta \approx 4\alpha$ (si $\alpha = 5\%$, un $\beta$ adecuado es 20% → **potencia 80%**). La única forma de **bajar ambos** es aumentar $n$.
- El nivel de significancia se puede reducir **ampliando la región de aceptación o aumentando la muestra**.

> [!info] Captura de la diapositiva oficial (*Test de hipótesis · inferencia*, p. 10): tabla de decisiones con la definición de errores tipo I y II:
> ![Tabla de decisiones](../IMAGENES/diapositivas/testdehipotesis-p10-tabla-decision.png)

## 11. Test para la varianza $\\sigma^{2}$ *(ejemplos de las slides: zanahorias y tiempos de archivo)*

**Supuesto:** población **Normal**. $H_0: \sigma^{2} = \sigma_0^{2}$ vs $H_1$ (bilateral, $<$ o $>$). Estadístico:

$$U = \frac{(n-1)S^{2}}{\sigma_0^{2}} \sim \chi^{2}_{(n-1)}$$

**Ejemplo de la cátedra:** $n = 15$, $s^{2} = 294$, $H_0: \sigma^{2} = 225$ vs $H_1: \sigma^{2} > 225$, $\alpha = 0{,}05$. $U = \frac{14 \cdot 294}{225} = 18{,}3$; valor crítico $\chi^{2}_{0{,}05;14} = 23{,}69$ → $18{,}3 < 23{,}69$ → **no se rechaza**: la varianza no aumentó.

> [!info] Captura de la diapositiva oficial (*Test de hipótesis 2*, p. 6): región crítica del test de varianza con $\chi^{2}$:
> ![Test de varianza](../IMAGENES/diapositivas/test2-p6-test-varianza.png)

---

## 12. Valor P a fondo *(Walpole cap. 10 — material nuevo)*

**Idea** *(Walpole §10.3):* el **valor P** es la probabilidad, **bajo $H_0$**, de obtener un resultado **al menos tan extremo** como el observado. Cuanto más pequeño, más inverosímil es lo observado si $H_0$ fuera cierta.

**Regla de decisión:** se rechaza $H_0$ si $\text{valor P} < \alpha$ (equivalente a comparar el estadístico con el valor crítico). Walpole lo ilustra con $z = 2{,}73$ (bilateral): *"un valor al menos tan grande en magnitud sólo ocurriría 64 veces en 10.000 experimentos"* → valor P $= 0{,}0064 < 0{,}05$ → rechazo.

- **Una cola vs dos colas:** la región crítica (y por ende el valor P) se ubica recién **después** de plantear $H_1$. *"La afirmación del fabricante se rechazará sólo si $\mu > 1{,}5$"* → cola derecha; si la alternativa admite ambos sentidos ($\ne$) → dos colas.
- **Lectura de V/F:** *"un valor P cercano a 0,5 respalda el rechazo de $H_0$"* → **FALSO** (0,5 no es chico). *"El valor P es el nivel de significancia más bajo en el que el valor observado del estadístico es significativo"* → **VERDADERO** (definición formal, ya incluida en §1).

> [!abstract] Definición formal *(Walpole Def. 10.5)*
> *"Un **valor P** es el nivel (de significancia) más bajo en el que el valor observado del estadístico de prueba es significativo."*

> [!info] Captura de la diapositiva oficial (*Test de hipótesis · inferencia*, p. 35): fórmulas del P-value según la alternativa
> ![Fórmulas P-value](../IMAGENES/diapositivas/Tinf-p35-formulas-pvalue.png)

> [!tip] 📌 Procedencia de los enunciados del final (hallazgo del material)
> El ejercicio **DIC24-04** ("proporción de adultos graduados universitarios en una pequeña ciudad, $p = 0{,}6$, muestra de 15...") es **literalmente el ejercicio 10.6 de Walpole** (incluso piden $\beta$ para $p = 0{,}5$ y $p = 0{,}7$, igual que el examen). La variante con $n = 200$ y aproximación normal es el ejercicio 10.7. **Los finales se arman con ejercicios del libro de texto**: repasar los ejercicios de Walpole caps. 5, 6, 8, 9 y 10 (`TEORIA/FUENTES-LIBRO/`) es de las mejores inversiones de estudio.

## 🎯 Práctica dirigida

| Concepto | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Conceptos: errores, α/β, potencia, valor P | [[EX-FB-05]], [[EX-FEB25-03]], [[EX-JUL24-04]], [[EX-FA-05]] | TP5 (resuelto) parte teórica |
| α y β con región fija (Binomial/Normal) | [[EX-DIC24-04]], [[EX-FA-05]], [[EX-FB-04]] | Walpole 10.6–10.8 *(¡literales de finales!)* |
| Test de media ($z$ y $t$) | [[EX-NOV22-03]], [[EX-FEB25-03]] | TP5 (resuelto) |
| Test diferencia de medias | [[EX-JUN25-04]], [[EX-NOV22-03]] | TP5 (resuelto) |
| Test de proporciones | [[EX-FB-04]], [[EX-DIC24-04]] | TP5 (resuelto) |
| Salidas de software | [[EX-FEB23-04]], [[EX-JUN25-04]] | — |

---

## 🔗 Navegación

- Práctica: [[RES-EX-FA-05]] (test de la media con errores), [[RES-EX-DIC24-04]] (α y β con binomial), [[RES-EX-FEB23-04]] y [[RES-EX-JUN25-04]] (salidas de software)
- Relacionado: [[T06-Bondad-de-ajuste-chi-cuadrado|T06 · Bondad de ajuste]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** diapositivas *Test de hipótesis 1*, *Test de hipótesis 2* e *inferencia* · Walpole cap. 10 (*Pruebas de hipótesis*) — ver `TEORIA/FUENTES-DIAPOSITIVAS/` y `TEORIA/FUENTES-LIBRO/`.
