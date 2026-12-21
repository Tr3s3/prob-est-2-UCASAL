---
tags: [pye2, teoria, normal, uniforme, tipificacion]
prioridad: alta
frecuencia_examen: "Normal 8/10 finales (propiedades y/o cálculo de probabilidades)"
---

# T02 · Distribución Normal y Uniforme

> [!info] ¿Por qué es prioridad?
> La Normal es **la distribución más consultada** de la materia: propiedades, tipificación, cálculo de probabilidades con tabla, percentiles y la base de todo lo que viene después (distribuciones muestrales, IC y tests). Casi todos los finales preguntan *"Indica tres propiedades de la distribución Normal"*.

---

## 1. Distribución Normal $N(\mu, \sigma^{2})$

**Función de densidad:**

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}}\; e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}}, \qquad -\infty < x < \infty
$$

donde $\mu = E[X]$ (centro) y $\sigma^{2} = Var(X)$ (dispersión).

> [!warning] Cuidado con la notación
> En los enunciados de UCASAL aparecen dos convenciones: $N(\mu; \sigma^{2})$ y $N(\mu; \sigma)$. *Ej: "X ~ N(15; 10)" del final Dic-24.* Mirá el contexto: si después usan $\sigma = \sqrt{10}$, el segundo número es la **varianza**; si usan 10 directo, es el **desvío**. **Aclará siempre cuál usás.**

### Las 3 propiedades clásicas *(las que piden en el examen)*

1. **Simétrica respecto de $\mu$**: la media, la mediana y la moda coinciden en $\mu$; el área a cada lado de $\mu$ vale $0,5$.
2. **Forma de campana**: $f(x)$ es máxima en $x = \mu$, tiene puntos de inflexión en $\mu \pm \sigma$, y las **colas se acercan asintóticamente** al eje $x$ sin tocarlo ($P(X = k) = 0$ para todo $k$).
3. **Efecto de los parámetros**: $\mu$ **desplaza** la curva (centro) y $\sigma$ **estira o aplana** la dispersión; completamente determinada por $(\mu, \sigma^{2})$.

*(Propiedades extra que suman: el 68,3% del área está en $\mu\pm\sigma$; 95,4% en $\mu\pm2\sigma$; 99,7% en $\mu\pm3\sigma$; toda transformación lineal de una Normal es Normal.)*

![Curva normal y tipificación](../IMAGENES/curva-normal-tipificacion.png)

> [!info] Captura de la diapositiva oficial (Distribuciones especiales, p. 48): tabla de áreas $P(|Z| \le k)$
> ![Regla 68-95-99](../IMAGENES/diapositivas/DE-p48-regla-68-95-99.png)

> [!example] Ejemplo resuelto *(slides, p. 47)*: $X \sim N(5, 4)$ (¡$\mu = 5$, $\sigma^2 = 4$, $\sigma = 2$!), calcular $P(1 < X < 8)$:
> $$P(1 < X < 8) = P\!\left(\frac{1-5}{2} < Z < \frac{8-5}{2}\right) = P(-2 < Z < 1{,}5) = 0{,}4772 + 0{,}4332 = 0{,}9104$$
> *(regla: descomponer el área en la tabla típica de $Z$ desde 0 hasta el valor)*.

---

## 2. Tipificación (estandarización) *(pregunta clásica del final)*

Toda variable $X \sim N(\mu, \sigma^{2})$ se convierte en la **Normal estándar** $Z \sim N(0,1)$ con:

$$
Z = \frac{X - \mu}{\sigma} \qquad \left(\text{y la inversa: } X = \mu + z\,\sigma\right)
$$

**Para qué sirve:** cualquier probabilidad de una Normal se calcula con la **tabla de la Normal estándar**:

$$
P(a < X < b) = P\!\left(\frac{a-\mu}{\sigma} < Z < \frac{b-\mu}{\sigma}\right) = \Phi(z_b) - \Phi(z_a)
$$

Atajos de tabla: $P(Z < z)$ con $z>0$ se lee directo; $P(Z<-z) = 1 - P(Z<z)$; $P(Z>z) = 1-P(Z<z)$.

### El problema de la beca *(FA-02: comparar estudiantes de distintos sistemas)*

Dos calificaciones de **sistemas distintos** no se comparan directamente: hay que **tipificar** cada una y comparar los $z$:

$$
z_A = \frac{x_A - \mu_A}{\sigma_A}, \qquad z_B = \frac{x_B - \mu_B}{\sigma_B}
$$

> El que tenga **mayor $z$** tiene mejor rendimiento **relativo** a su grupo.

### Encontrar percentiles / valores $a$ dados probabilidades

*Ejemplos tipo examen (DIC24, JUL24):* dados $P(X < a) = p$, buscar $z = \Phi^{-1}(p)$ en la tabla y despejar $a = \mu + z\sigma$. Para probabilidades del tipo $P(0 < X < a)$, descomponer: $P(X<a) - P(X<0)$.

---

## 3. Operaciones con v.a. Normales *(aparece en DIC24 y NOV22)*

Si $X_1,\dots,X_k$ son **independientes** con $X_i \sim N(\mu_i, \sigma_i^{2})$ y $a_i$ constantes:

$$
Y = \sum_{i=1}^{k} a_i X_i \;\sim\; N\!\left(\sum a_i\mu_i,\; \sum a_i^{2}\sigma_i^{2}\right)
$$

$$
E[aX + b] = a\,E[X] + b \qquad Var(aX+b) = a^{2} Var(X)
$$

Especiales que suelen pedir (NOV23): para $X\sim N(\mu,\sigma^2)$,

$$
E\!\left[\left(\frac{X-\mu}{\sigma}\right)^{2}\right] = E[Z^{2}] = 1 \qquad \text{(pues } E[Z]=0,\; Var(Z)=1\text{)}
$$

> [!info] Captura de la diapositiva oficial (Distribuciones especiales, p. 38): $Y = aX + b$ y sumas de Normales
> ![Combinaciones lineales](../IMAGENES/diapositivas/DE-p38-combinaciones-lineales.png)

---

## 4. Distribución Uniforme continua $U(A, B)$ *(aparece en TPs y algún final)*

$$
f(x; A, B) = \begin{cases} \dfrac{1}{B-A}, & A \le x \le B \\[4pt] 0, & \text{en otro caso} \end{cases}
$$

$$
\mu = \frac{A+B}{2} \qquad \sigma^{2} = \frac{(B-A)^{2}}{12}
$$

Las probabilidades son **áreas de rectángulos**: $P(c < X < d) = \dfrac{d-c}{B-A}$ (con $[c,d] \subseteq [A,B]$).

---

## 5. Checklist para resolver problemas con Normal

1. Identificar $\mu$, $\sigma$ (o $\sigma^2$) — ¡ojo con la notación!
2. Dibujar la curva y sombrear el área pedida (siempre pedir el gráfico suma puntos).
3. Tipificar: $z = \frac{x-\mu}{\sigma}$.
4. Buscar en la tabla de $Z$ (o GeoGebra/calculadora).
5. Interpretar: la probabilidad es un **área**; para cantidades de individuos multiplicar por $N$ total.

---

## 6. Complementos del material de la cátedra

- **Densidad y uniformidad:** ver [[T10-Variables-aleatorias-conceptos|T10]] para las 3 propiedades de la función de densidad, el hecho de que $P(X = a) = 0$ y la derivación de la uniforme $f(x) = \frac{1}{b-a}$ ("elegir al azar un punto de un intervalo" = densidad constante).
- **Notación oficial confirmada:** las diapositivas escriben $X \sim N(\mu, \sigma^{2})$ — el **segundo parámetro es la varianza**. (Igual: mirá cada enunciado; en la cátedra circulan ambas convenciones.)
- **La Normal en las slides:** $f(x) = \frac{1}{\sigma\sqrt{2\pi}}\exp\left[-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}\right]$, con $E[X] = \mu$ y $Var(X) = \sigma^{2}$ como **parámetros** de la distribución.

---

## 7. Exponencial y Gamma *(Walpole cap. 6 — material nuevo)*

Ambas modelan **tiempos de espera / vida útil** (complementan a la Poisson: si los eventos siguen un proceso de Poisson con tasa $\lambda$, el **tiempo entre eventos** es exponencial).

**Distribución gamma** $Gamma(\alpha, \beta)$ — parámetros $\alpha > 0$ (forma) y $\beta > 0$ (escala):

$$f(x;\, \alpha, \beta) = \frac{1}{\beta^{\alpha}\, \Gamma(\alpha)}\; x^{\alpha-1}\, e^{-x/\beta}, \quad x > 0$$

$$\Gamma(\alpha) = \int_0^{\infty} t^{\alpha-1} e^{-t}\,dt, \qquad \Gamma(n) = (n-1)! \;\;(n \in \mathbb{N}), \qquad \Gamma(1/2) = \sqrt{\pi}$$

$$E[X] = \alpha\beta, \qquad Var(X) = \alpha\beta^{2} \quad \text{(Teorema 6.4 de Walpole)}$$

**Distribución exponencial** $Exp(\beta)$ — el caso $\alpha = 1$:

$$f(x;\, \beta) = \frac{1}{\beta}\, e^{-x/\beta}, \quad x > 0 \qquad \Big(\text{con } \lambda = 1/\beta: \; f(x) = \lambda e^{-\lambda x}\Big)$$

$$E[X] = \beta = \frac{1}{\lambda}, \qquad Var(X) = \beta^{2} = \frac{1}{\lambda^{2}}$$

**Relación con Poisson** (Walpole §6.6): si los eventos ocurren a razón $\lambda$ por unidad de tiempo, el tiempo $X$ hasta el **primer** evento satisface:

$$P(X > x) = e^{-\lambda x}, \qquad F(x) = 1 - e^{-\lambda x}$$

*Esto se usa en enunciados tipo "tiempo entre llegadas", "vida útil de un componente", "tiempo de espera en una cola".*

## 🎯 Práctica dirigida

| Concepto | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Probabilidades y tipificación | [[EX-FA-02]], [[EX-JUL25-01]], [[EX-FA-03]] | TP1 (resuelto) ej. de Normal |
| Percentiles / hallar $a$ | [[EX-DIC24-02]], [[EX-FB-01]] | TP1 (resuelto) |
| Combinaciones lineales de Normales | [[EX-JUL24-02]], [[EX-NOV22-02]] | TP3 muestreo (verano) |
| Uniforme | (aparece en TPs) | TP1 (resuelto) |

---

## 🔗 Navegación

- Práctica: [[RES-EX-DIC24-02]] (hallar $a$ con Normal), [[RES-EX-JUL25-01]] (gráficos de probabilidades)
- Siguiente: [[T03-Muestreo-y-distribuciones-muestrales|T03 · Muestreo y distribuciones muestrales]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** diapositivas MCA · Walpole cap. 6 (*Variables continuas especiales*) — ver `TEORIA/FUENTES-DIAPOSITIVAS/` y `TEORIA/FUENTES-LIBRO/`.
