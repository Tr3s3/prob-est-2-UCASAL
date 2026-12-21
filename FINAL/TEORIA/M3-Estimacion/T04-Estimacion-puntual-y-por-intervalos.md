---
tags: [pye2, teoria, estimacion, intervalos-de-confianza, casos]
prioridad: alta
frecuencia_examen: "IC de diferencia de medias 6/10 · IC de la media 3/10 · IC de la varianza 3/10"
fuentes: "MCA-Estimacion-por-intervalos.pdf · Diapositivas-Intervalos-de-confianza-1/2.pdf"
---

# T04 · Estimación puntual y por intervalos

> [!info] ¿Por qué es prioridad?
> Casi todos los finales piden **"Detalle la construcción de un intervalo de confianza para la diferencia de medias"** (6 de 10). Esta nota sigue la organización de la cátedra: **Casos I–VI** para la media, la proporción y la varianza, más la construcción para **diferencia de medias** (independientes y apareadas).

---

## 1. Estimación puntual *(ítem teórico: FB-03)*

Sea $\theta$ un parámetro poblacional, un **estimador** es un estadístico $\hat\theta = T(X_1, \dots, X_n)$ que lo aproxima; su **valor concreto** es la **estimación**.

**Tabla parámetro ↔ estimador (de las diapositivas):**

| Parámetro | Estimador | Estimación |
|---|---|---|
| $\mu$ | $\bar X$ | $\bar x$ |
| $p$ | $\hat p = X/n$ | $\hat p$ |
| $\sigma^{2}$ | $S^{2}$ | $s^{2}$ |

**Propiedades de los estimadores:** (1) **insesgadez** $E[\hat\theta] = \theta$ (sesgo $b = E[\hat\theta] - \theta$); (2) **consistencia** ($\hat\theta \to \theta$ al crecer $n$); (3) **eficiencia** (varianza mínima). *Dato de la cátedra: $\bar X$ es insesgada; la varianza muestral dividida por $n$ es **sesgada**, por eso $S^{2}$ divide por $n-1$.*

**Métodos de construcción:** máxima verosimilitud, momentos, mínimos cuadrados.

## 2. Estimación por intervalos: idea general

Un **intervalo de confianza (IC)** del $(1-\alpha)100\%$ es un intervalo aleatorio $\theta_L < \theta < \theta_U$ tal que

$$P(\theta_L < \theta < \theta_U) = 1 - \alpha$$

- **$1-\alpha$ = nivel o grado de confianza**; **$\alpha$ = significancia (riesgo)**.
- Requiere conocer la **distribución muestral del estimador** (distribución teórica + error estándar).
- La **amplitud** mide la **precisión**: menor amplitud ⇒ mayor precisión (depende de $\sigma_{\bar X}$ y de $n$).
- **Error estándar del estimador** = su desviación estándar (p. ej. $\text{e.e.}(\bar X) = \sigma/\sqrt n$); el IC se escribe $\bar x \pm z_{\alpha/2}\,\text{e.e.}(\bar X)$ — ver §7.
- *"Noticia buena y mala"* (cátedra): buena — la técnica acierta en el $100(1-\alpha)\%$ de los casos; mala — no sabemos si acertó en el nuestro. El parámetro es **fijo**; el intervalo es lo aleatorio.

![Intervalo de confianza](../IMAGENES/intervalo-confianza-media.png)

---

## 3. 🔵 Casos I–VI para la media $\\mu$, la proporción $p$ y la varianza $\\sigma^{2}$ *(organización oficial)*

| Caso | Población | Parámetro | ¿Varianza? | ¿$n$? | Estadístico | IC |
|---|---|---|---|---|---|---|
| **I** | Normal | $\mu$ | **conocida** $\sigma^{2}$ | cualquiera | $Z$ | $\bar x \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$ |
| **II** | Normal | $\mu$ | desconocida | **pequeño** ($n<30$) | $t_{(n-1)}$ | $\bar x \pm t_{\alpha/2}\dfrac{s}{\sqrt n}$ |
| **III** | No normal | $\mu$ | conocida | **grande** ($n\ge30$, TCL) | $Z$ | $\bar x \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$ |
| **IV** | No normal | $\mu$ | desconocida | **grande** | $Z$ | $\bar x \pm z_{\alpha/2}\dfrac{s}{\sqrt n}$ |
| **V** | Bernoulli | $p$ | — | grande | $Z$ | $\hat p \pm z_{\alpha/2}\sqrt{\dfrac{\hat p\hat q}{n}}$ |
| **VI** | Normal | $\sigma^{2}$ | — | cualquiera | $\chi^{2}_{(n-1)}$ | $\dfrac{(n-1)s^{2}}{\chi^{2}_{\alpha/2}} < \sigma^{2} < \dfrac{(n-1)s^{2}}{\chi^{2}_{1-\alpha/2}}$ |

> [!tip] Atajo de decisión
> Si la población es **Normal** y $n < 30$ → **t** (Caso II). Cualquier otra combinación con $n \ge 30$ → **z** (Casos I, III, IV).

> [!info] Capturas de las diapositivas oficiales
> Resumen de casos y deducción del IC de la varianza (MCA *Estimación por IC*, p. 7):
> ![Resumen Casos I-VI](../IMAGENES/diapositivas/MCA-estimacion-p7-casos-I-VI.png)
>
> Tabla resumen de los 3 casos para la media (*Intervalos de confianza 2*, p. 2):
> ![Resumen IC media](../IMAGENES/diapositivas/intervalos2-p2-resumen-IC.png)

### Caso I — deducción completa *(pedida en FA-04 y FB-03)*

$\bar X \sim N(\mu, \sigma^{2}/n)$ ⇒ el **pivote** $Z = \frac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0,1)$ no depende de $\mu$. Con $z_{\alpha/2}$ (área $\alpha/2$ a la derecha):

$$P\left(-z_{\alpha/2} < \frac{\bar X - \mu}{\sigma/\sqrt n} < z_{\alpha/2}\right) = 1 - \alpha \;\;\xrightarrow{\text{despejar } \mu}\;\; \bar x - z_{\alpha/2}\frac{\sigma}{\sqrt n} < \mu < \bar x + z_{\alpha/2}\frac{\sigma}{\sqrt n}$$

**Error de muestreo y tamaño de muestra:**

$$E = z_{\alpha/2}\frac{\sigma}{\sqrt n} \qquad\qquad n = \left(\frac{z_{\alpha/2}\,\sigma}{E}\right)^{2}$$

*(Para proporciones: $n = \frac{z_{\alpha/2}^{2}\hat p\hat q}{E^{2}}$; sin estimación previa $n = \frac{z_{\alpha/2}^{2}}{4E^{2}}$.)*

### Caso VI — deducción del IC de la varianza *(pedida en NOV23 y JUL25)*

**Supuesto:** población **Normal**. Estimador $S^{2}$ con $\frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)}$. La $\chi^{2}$ **no es simétrica**: hay que tomar dos cuantiles, $\chi^{2}_{1-\alpha/2}$ y $\chi^{2}_{\alpha/2}$:

$$P\left(\chi^{2}_{1-\alpha/2} < \frac{(n-1)S^{2}}{\sigma^{2}} < \chi^{2}_{\alpha/2}\right) = 1-\alpha \;\;\Rightarrow\;\; \frac{(n-1)s^{2}}{\chi^{2}_{\alpha/2}} < \sigma^{2} < \frac{(n-1)s^{2}}{\chi^{2}_{1-\alpha/2}}$$

*(Al invertir la fracción los cuantiles se **cruzan**: el valor más grande de $\chi^{2}$ va abajo. Para $\sigma$, sacar raíz a ambos extremos.)*

---

## 4. 🟣 Diferencia de medias $\\mu_1 - \\mu_2$ *(EL ejercicio más pedido)*

### 4.1 Varianzas desconocidas **iguales** (pool) *(DIC24, FEB23, FEB25, NOV22, JUL24)*

Poblaciones normales independientes, $\sigma_1^{2} = \sigma_2^{2}$. **Varianza combinada:**

$$s_p^{2} = \frac{(n_1-1)s_1^{2} + (n_2-1)s_2^{2}}{n_1 + n_2 - 2} \qquad \Big( (n_1+n_2-2)\,s_p^{2}/\sigma^{2} \sim \chi^{2}_{(n_1+n_2-2)} \Big)$$

$$\boxed{(\bar x_1 - \bar x_2) \;\pm\; t_{\alpha/2,\;n_1+n_2-2}\sqrt{s_p^{2}\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}}$$

**Procedimiento detallado (lo que piden):** (1) supuestos: normalidad, independencia, varianzas iguales — con $n_1+n_2 < 30$ la normalidad es clave; (2) $\bar x_1, \bar x_2, s_1^{2}, s_2^{2}$; (3) $s_p^{2}$; (4) $t_{\alpha/2}$ con $\nu = n_1+n_2-2$; (5) armar el IC; (6) **interpretar**: el **cero** fuera ⇒ diferencia; dentro ⇒ no se detecta.

> [!info] Captura de la diapositiva oficial (*Intervalos de confianza 2*, p. 20)
> ![IC diferencia de medias](../IMAGENES/diapositivas/intervalos2-p20-dif-medias.png)

### 4.2 Varianzas **desconocidas y distintas** (Welch)

$$(\bar x_1 - \bar x_2) \;\pm\; t_{\alpha/2,\;\nu}\sqrt{\frac{s_1^{2}}{n_1}+\frac{s_2^{2}}{n_2}} \qquad \nu = \frac{\left(\frac{s_1^{2}}{n_1}+\frac{s_2^{2}}{n_2}\right)^{2}}{\frac{(s_1^{2}/n_1)^{2}}{n_1-1} + \frac{(s_2^{2}/n_2)^{2}}{n_2-1}}$$

*(Las diapositivas lo escriben con $c_1 = s_1^{2}/n_1$, $c_2 = s_2^{2}/n_2$ y $\nu = \frac{(c_1+c_2)^{2}}{\frac{c_1^{2}}{n_1-1}+\frac{c_2^{2}}{n_2-1}}$: misma fórmula. Con **muestras grandes** se usa $z$ — [[RES-EX-JUN25-03]].)*

### 4.3 Muestras **apareadas** (dependientes)

Trabajar con las **diferencias** $d_i = x_i - y_i$ (cada sujeto recibe ambos tratamientos):

$$\bar d = \frac{1}{n}\sum d_i \qquad s_d = \sqrt{\frac{\sum (d_i - \bar d)^{2}}{n-1}} \qquad \bar d \;\pm\; t_{\alpha/2,\;n-1}\frac{s_d}{\sqrt n}$$

Si $\mu_d = 0$ no hay diferencia entre tratamientos. *Ventaja: eliminar la variabilidad entre sujetos.*

---

## 5. IC para proporciones *(Caso V y diferencia $p_1-p_2$)*

$$\hat p \pm z_{\alpha/2}\sqrt{\frac{\hat p \hat q}{n}} \qquad\qquad (\hat p_1 - \hat p_2) \pm z_{\alpha/2}\sqrt{\frac{\hat p_1\hat q_1}{n_1} + \frac{\hat p_2\hat q_2}{n_2}}$$

*(Recordar: $\hat p$ es la **media muestral de una población Bernoulli**; por eso este caso es "varianza desconocida + población no normal" y necesita $n$ grande.)*

---

## 6. Interpretación correcta *(la que puntúa)*

> *"Con un $(1-\alpha)100\%$ de confianza, el parámetro está contenido en el intervalo"* — si repitiéramos el procedimiento muchas veces, el $100(1-\alpha)\%$ de los intervalos construidos contendrían al parámetro. Si el intervalo **no contiene** un valor hipotético (p. ej. el cero), ese valor es **incompatible** con los datos al nivel $1-\alpha$ (equivalente a un test).

---

## 7. Tres tipos de intervalo y error estándar *(Walpole cap. 9 — material nuevo)*

Walpole distingue **tres** preguntas distintas que no conviene mezclar:

| Pregunta | Herramienta | Fórmula clave |
|---|---|---|
| ¿Dónde está el **parámetro** $\mu$? | IC para $\mu$ | $\bar x \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$ |
| ¿Dónde caerá la **próxima observación** $x_0$? | **Intervalo de predicción** | $\bar x \pm z_{\alpha/2}\,\sigma\sqrt{1+\tfrac{1}{n}}$ |
| ¿Dónde cae la **mayoría de la población**? | **Límites de tolerancia** | $\bar x \pm k\,s$ |

**Error estándar (Walpole §9.5):** el error estándar de un estimador es **su desviación estándar**:

$$\text{e.e.}(\bar X) = \frac{\sigma}{\sqrt n}, \qquad \bar x \pm z_{\alpha/2}\;\text{e.e.}(\bar X) = \bar x \pm z_{\alpha/2}\frac{\sigma}{\sqrt n}$$

*El ancho del IC depende de la **calidad del estimador puntual** a través de su error estándar; con $\sigma$ desconocida se usa el error estándar **estimado** $s/\sqrt n$ (y $t$ en vez de $z$). El software llama a ambos "errores estándar".*

**Intervalo de predicción para una observación futura** *(Walpole §9.6)* — para población normal con $\mu$ desconocida. Como $x_0$ y $\bar X$ son independientes:

$$\frac{x_0 - \bar X}{\sigma\sqrt{1 + 1/n}} \sim N(0,1) \qquad \Longrightarrow \qquad \boxed{\;\bar x \;\pm\; z_{\alpha/2}\;\sigma\sqrt{1 + \tfrac{1}{n}}\;}$$

y con $\sigma$ desconocida: $\bar x \pm t_{\alpha/2,\, n-1}\; s\sqrt{1 + \tfrac{1}{n}}$. *Ojo: es **más ancho** que el IC de $\mu$ porque agrega la variación de la observación futura ($\sigma^2 + \sigma^2/n$ en la varianza).*

**Límites de tolerancia** *(Walpole §9.7)* — cubren una **proporción fija** de la población (no una observación puntual). Si $\mu$ y $\sigma$ se conocieran, el límite que cubre el 95% central de las observaciones es $\mu \pm 1{,}96\,\sigma$. En la práctica:

$$\bar x \pm k\, s$$

con factores $k$ **tabulados** según la proporción a cubrir, la confianza deseada y $n$.

---

## 🔗 Navegación

- Práctica: [[RES-EX-FEB23-03]] · [[RES-EX-DIC24-03]] · [[RES-EX-JUL25-04]] · [[RES-EX-FA-04]]
- Siguiente: [[T05-Tests-de-hipotesis|T05 · Tests de hipótesis]] · Tablas: [[T09-Tablas-y-valores-criticos|T09]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** diapositivas MCA *Estimación por IC* e *Intervalos de confianza 2* · Walpole cap. 9 (*Problemas de estimación de una y dos muestras*) — ver `TEORIA/FUENTES-DIAPOSITIVAS/` y `TEORIA/FUENTES-LIBRO/`.
