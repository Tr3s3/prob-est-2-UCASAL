---
tags: [pye2, teoria, muestreo, distribuciones-muestrales, tcl, chi-cuadrado, t-student]
prioridad: alta
frecuencia_examen: "Media/varianza muestral 7/10 · χ² y t aparecen siempre como herramienta"
---

# T03 · Muestreo y distribuciones muestrales

> [!info] ¿Por qué es prioridad?
> En los finales hay ítems **teóricos** repetidos (*"media muestral y varianza muestral"*, *"distribución chi cuadrado"*, *"t de Student"*, *"TCL"*) y **ejercicios numéricos** que directamente usan estas distribuciones. Es la bisagra entre probabilidad e inferencia.

---

## 1. Conceptos de muestreo *(JUL24 los pregunta literalmente)*

- **Población**: el conjunto completo de individuos/mediciones de interés.
- **Muestra**: subconjunto de observaciones de la población.
- **Muestra aleatoria simple (m.a.s.)**: $X_1, X_2, \dots, X_n$ **independientes e idénticamente distribuidas** (i.i.d.), cada una con la misma distribución que la población. Se toma con **reemplazo** (o desde población suficientemente grande).
- **Número de m.a.s. distintas** de tamaño $n$ desde una población finita de tamaño $N$: $\displaystyle\binom{N}{n}$.
- **Parámetro** (poblacional, desconocido): $\mu$, $\sigma^{2}$, $p$…
- **Estadístico**: función de la muestra, **sin parámetros desconocidos**: $\bar X$, $S^{2}$, $\hat p$.
- **Distribución muestral**: distribución de probabilidad de un estadístico.

> [!warning] Concepto que puntúa *(V/F y desarrollo)*: parámetro ≠ estadístico
> **Los parámetros poblacionales son FIJOS** (valores desconocidos, no aleatorios: $\mu$, $\sigma^2$, $p$). **Los estadísticos/estimadores son variables aleatorias** ($\bar X$, $S^2$, $\hat P$) porque cambian de muestra en muestra. *"La media muestral es una variable aleatoria; la media poblacional no lo es"* → VERDADERO.

> [!info] Captura de la diapositiva oficial (*Intervalos de confianza 1*, p. 18)
> ![Parámetros fijos](../IMAGENES/diapositivas/IC1-p18-parametros-fijos.png)

---

## 2. Distribución de la media muestral $\bar X$

$$
\bar X = \frac{1}{n}\sum_{i=1}^{n} X_i
$$

**Valor esperado y varianza** *(los piden como ítem teórico)*:

$$
E[\bar X] = \mu \qquad Var(\bar X) = \frac{\sigma^{2}}{n} \qquad \sigma_{\bar X} = \frac{\sigma}{\sqrt n}
$$

> $\bar X$ es un **estimador insesgado** de $\mu$: su esperanza es $\mu$ para todo $n$.

**Distribución:**

- Si la población es **Normal** $N(\mu, \sigma^{2})$ → $\bar X \sim N\!\left(\mu, \frac{\sigma^{2}}{n}\right)$ **exactamente** (¡para cualquier $n$!).
- Si la población **no** es Normal → aproximación Normal válida por TCL para $n$ grande ($n \ge 30$).

![Distribución de la media muestral](../IMAGENES/dist-media-muestral.png)

> [!info] Captura de la diapositiva oficial (Distribuciones del muestreo, p. 6)
> ![Distribución muestral de la media](../IMAGENES/diapositivas/distmuestreo-p6-media-muestral.png)

### Distribución del **total** de la muestra $T = \sum X_i$ *(FEB25 y NOV22 la piden)*

$$
E[T] = n\mu \qquad Var(T) = n\sigma^{2} \qquad T \sim N(n\mu,\; n\sigma^{2}) \ \text{(si la población es Normal)}
$$

### Valor esperado de combinaciones *(NOV23, DIC24)*

$$
E\!\left[\sum a_i X_i\right] = \sum a_i \mu_i \qquad Var\!\left(\sum a_i X_i\right) = \sum a_i^{2}\sigma_i^{2} \ \ (X_i \text{ indep.})
$$

---

## 3. Distribución de la varianza muestral $S^{2}$ y la $\chi^{2}$

$$
S^{2} = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \bar X)^{2} \qquad E[S^{2}] = \sigma^{2} \ \text{(insesgada)}
$$

**¿Por qué $n-1$ y no $n$?** *(Walpole Teorema 8.1 + Ejemplo 9.1)* — porque al usar $\bar X$ en lugar de $\mu$ "perdemos" un grado de libertad; con $n-1$ el estimador queda **insesgado**. La identidad clave de la demostración es:

$$\sum_{i=1}^{n}(X_i - \bar X)^{2} = \sum_{i=1}^{n}(X_i - \mu)^{2} - n(\bar X - \mu)^{2}$$

*(Demostración de $E[S^2]=\sigma^2$ en [[T04-Estimacion-puntual-y-por-intervalos|T04]] §1 — pregunta teórica clásica.)*

Si la población es **Normal** con varianza $\sigma^{2}$:

$$
\chi^{2} = \frac{(n-1)\,S^{2}}{\sigma^{2}} = \frac{\sum (X_i - \bar X)^{2}}{\sigma^{2}} \;\sim\; \chi^{2}_{(n-1)}
$$

con $\nu = n - 1$ **grados de libertad**.

### La distribución Chi-cuadrado *(ítem teórico frecuente)*

- **Definición**: si $Z_1,\dots,Z_\nu$ son i.i.d. $N(0,1)$, entonces $\chi^{2} = \sum_{i=1}^{\nu} Z_i^{2}$ sigue una Chi-cuadrado con $\nu$ grados de libertad.
- **Forma**: siempre $\ge 0$, **asimétrica a la derecha**; a medida que crece $\nu$ se vuelve más simétrica.
- **Momentos**: $E[\chi^{2}] = \nu$, $Var(\chi^{2}) = 2\nu$.
- **Uso de la tabla**: $\chi^{2}_{\alpha, \nu}$ = valor que deja área $\alpha$ a la **derecha**.

> [!info] Captura de la diapositiva oficial (Distribuciones del muestreo, p. 22): definición de la $\chi^{2}$
> ![Chi-cuadrado](../IMAGENES/diapositivas/Dm-p22-chi2-def.png)

---

## 4. Teorema Central del Límite (TCL) *(enunciado clásico de examen)*

> Si $X_1, \dots, X_n$ es una **m.a.s.** de una población con media $\mu$ y **varianza finita** $\sigma^{2}$, entonces cuando $n \to \infty$ la distribución de
>
> $$ Z = \frac{\bar X - \mu}{\sigma / \sqrt{n}} $$
>
> tiende a la **Normal estándar** $N(0,1)$.

**Consecuencia práctica:** para $n \ge 30$ (o $n$ chico con población no muy lejana a Normal):

$$
\bar X \;\dot\sim\; N\!\left(\mu, \frac{\sigma^{2}}{n}\right)
$$

**Redacción de Walpole (Teorema 8.2):** la aproximación normal para $\bar X$ es buena si $n \ge 30$ **siempre que la población no sea muy asimétrica**; si $n < 30$, sólo si la población no se aleja mucho de una Normal. *"El tamaño de la muestra $n = 30$ es un lineamiento"* — y si **se sabe** que la población es Normal, la distribución de $\bar X$ es Normal **exacta** para cualquier $n$.

> [!info] Captura de la diapositiva oficial (Distribuciones del muestreo, p. 15)
> ![Teorema del límite central](../IMAGENES/diapositivas/distmuestreo-p15-TLC.png)

---

## 5. Distribución $t$ de Student *(ítem teórico frecuente)*

Si $X_1,\dots,X_n$ son i.i.d. $N(\mu, \sigma^{2})$, entonces

$$
T = \frac{\bar X - \mu}{S / \sqrt{n}} \;\sim\; t_{(n-1)}
$$

- **Definición formal**: $T = \dfrac{Z}{\sqrt{\chi^{2}_\nu / \nu}}$ con $Z \sim N(0,1)$ independiente de $\chi^{2}_\nu$.
- **Propiedades**: simétrica respecto de 0, tipo campana pero con **colas más pesadas** que la Normal; a medida que $\nu$ crece, $t_\nu \to N(0,1)$.
- **Tabla**: $t_{\alpha, \nu}$ deja área $\alpha$ a la derecha; por simetría $t_{1-\alpha} = -t_{\alpha}$.
- **Cuándo usarla**: media (o diferencia de medias) con **$\sigma$ desconocida** y/o muestras **pequeñas**.

> [!info] Captura de la diapositiva oficial (Distribuciones del muestreo, p. 29)
> ![t de Student](../IMAGENES/diapositivas/distmuestreo-p29-t-student.png)

> [!info] Comparación gráfica $t$ vs Normal *(Distribuciones del muestreo, p. 31)*
> ![Normal vs t](../IMAGENES/diapositivas/Dm-p31-normal-vs-t.png)

---

## 6. Distribución $F$ *(aparece en TPs; útil para varianzas)*

Si $S_1^{2}$ y $S_2^{2}$ son varianzas de muestras **independientes** de poblaciones normales con varianzas $\sigma_1^{2}$ y $\sigma_2^{2}$:

$$
F = \frac{S_1^{2}/\sigma_1^{2}}{S_2^{2}/\sigma_2^{2}} \;\sim\; F_{(\nu_1,\, \nu_2)}, \qquad \nu_1 = n_1 - 1,\ \nu_2 = n_2 - 1
$$

**Propiedad de la tabla:** $f_{1-\alpha}(\nu_1, \nu_2) = \dfrac{1}{f_{\alpha}(\nu_2, \nu_1)}$.

> [!info] Captura de la diapositiva oficial (Distribuciones del muestreo, p. 35): definición de la $F$ de Fisher
> ![F de Fisher](../IMAGENES/diapositivas/Dm-p35-F-def.png)

---

## 7. Distribución de la proporción muestral $\hat p$ *(JUL24 la pide detallada)*

$$
\hat p = \frac{X}{n} \qquad E[\hat p] = p \qquad Var(\hat p) = \frac{p(1-p)}{n}
$$

Si $np \ge 5$ y $n(1-p) \ge 5$:

$$
\hat p \;\dot\sim\; N\!\left(p,\; \frac{p(1-p)}{n}\right)
$$

---

## 8. Complementos del material de la cátedra *(diapositivas "Distribuciones del muestreo")*

### El ejemplo de la enumeración (para "sentir" la distribución muestral)

Población $\{1, 2, 3, 4\}$ equiprobable ($\mu = 2{,}5$; $\sigma^{2} = 5/4$). Con las $4^{3} = 64$ muestras de tamaño $n = 3$, la distribución de las medias muestrales tiene $E[\bar X] = 2{,}5 = \mu$ y $Var(\bar X) = 5/12 = \sigma^{2}/3$: **la media muestral "hereda" la media poblacional y reduce la varianza en $n$**.

### TCL — redacción oficial

> *"Dada una población con media $\mu$ y desviación típica $\sigma$ finitas, si seleccionamos al azar muestras aleatorias de tamaño $n$, a medida que $n$ crece la distribución de las medias muestrales se aproxima a una distribución normal"*; la forma límite de $Z = \dfrac{\bar X - \mu}{\sigma/\sqrt n}$ es $N(0,1)$.

### $t$ de Student — datos de color y momentos *(caen en V/F)*

"Student" era el seudónimo de **W. S. Gosset**, estadístico de la cervecería Guinness de Dublín. Si $X \sim N(0,1)$ e $Y \sim \chi^{2}_{n}$ independientes, $t = \frac{X}{\sqrt{Y/n}}$.

$$E[t] = 0 \qquad Var(t) = \frac{n}{n-2} \ (n > 2)$$

Se usa para inferir $\mu$ con $\sigma$ desconocida y **muestra pequeña**; para $n > 30$ el estadístico $t = \frac{\bar x - \mu}{s/\sqrt n}$ se comporta como una normal tipificada.

### $F$ de Fisher — momentos

Si $X \sim \chi^{2}_{n}$, $Y \sim \chi^{2}_{m}$ independientes, $F = \frac{X/n}{Y/m} \sim F_{(n,m)}$:

$$E[F] = \frac{m}{m-2} \ (m>2) \qquad Var(F) = \frac{2m^{2}(n+m-2)}{n(m-2)^{2}(m-4)} \ (m>4)$$

Para varianzas muestrales de poblaciones normales: $\frac{s_x^{2}/\sigma_x^{2}}{s_y^{2}/\sigma_y^{2}} \sim F_{(n-1,\, m-1)}$.

### Función gamma (por si preguntan la densidad de la $\chi^{2}$)

$$\Gamma(\alpha) = \int_{0}^{\infty} y^{\alpha-1}e^{-y}\,dy \qquad f_{\chi^{2}}(y) = \frac{1}{2^{n/2}\Gamma(n/2)}\,y^{\frac{n}{2}-1}e^{-y/2}, \quad y \ge 0$$

## 🎯 Práctica dirigida

| Concepto | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Conceptos de muestreo | [[EX-JUL25-02]] | TP2 (resuelto) |
| Distribución de $ar X$ y total | [[EX-FEB25-01]], [[EX-NOV22-02]], [[EX-FB-02]] | TP2 (resuelto) |
| $S^{2}$ y $\chi^{2}$ | [[EX-FEB23-02]], [[EX-JUN25-02]], [[EX-NOV23-04]] | TP2 (resuelto) |
| TCL | [[EX-FA-03]], [[EX-FB-02]] | TP2 (resuelto) |
| $t$, $F$, $\hat p$ | [[EX-JUL25-03]], [[EX-NOV23-03]] | TP3 muestreo (verano) |

---

## 🔗 Navegación

- Práctica: [[RES-EX-FEB25-01]] (total de la muestra), [[RES-EX-NOV22-02]] ($T$ y $2-\bar X$), [[RES-EX-JUL25-03]] (las tres distribuciones muestrales)
- Siguiente: [[T04-Estimacion-puntual-y-por-intervalos|T04 · Estimación]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** diapositivas MCA *Distribuciones del muestreo* · Walpole cap. 8 (*Distribuciones en el muestreo*) — ver `TEORIA/FUENTES-DIAPOSITIVAS/` y `TEORIA/FUENTES-LIBRO/`.
