---
tags: [pye2, teoria, distribuciones-discretas, binomial, poisson, hipergeometrica]
prioridad: alta
frecuencia_examen: "Binomial 6/10 · Poisson 6/10 · Hipergeométrica 4/10"
---

# T01 · Distribuciones discretas especiales

> [!info] ¿Por qué es prioridad?
> En **casi todos** los finales hay al menos una pregunta del tipo *"Refiérete a las condiciones de la distribución X"* o un ejercicio de cálculo de probabilidades con Binomial/Poisson/Hipergeométrica. Además son la base para la aproximación Normal y para la bondad de ajuste.

---

## 0. Notación y redacción de la cátedra *(diapositivas "Distribuciones especiales")*

> [!quote] Del material oficial
> - **Bernoulli:** $X = \begin{cases} 1 & \text{si ocurre } A \\ 0 & \text{si no} \end{cases}$ con $p(x) = p^{x}(1-p)^{1-x}$, $E[X] = p$, $Var(X) = p(1-p)$.
> - **Experimento binomial** (3 condiciones, redacción de las slides): (a) $n$ pruebas Bernoulli con **$n$ fijo**; (b) pruebas **independientes**; (c) probabilidad de éxito **constante** $p$.
> - **Hipergeométrica:** la cátedra llama **$m$** al número de éxitos (otros textos usan $K$): $h(x;N,n,m) = \frac{\binom{m}{x}\binom{N-m}{n-x}}{\binom{N}{n}}$, $E[X] = n\frac{m}{N}$, $Var(X) = \left(\frac{N-n}{N-1}\right) n \frac{m}{N}\left(1-\frac{m}{N}\right)$.
> - **Relación H–B (redacción oficial):** *"Si $n$ es pequeño comparado con $N$, entonces $m/N$ varía muy poco de una prueba a otra y juega un papel similar a $p$ en la binomial. Para poblaciones grandes la Binomial puede pensarse como aproximación de la Hipergeométrica."*
> - **Proceso de Poisson:** sucesión de acontecimientos puntuales que ocupan una porción despreciable en un **medio continuo** (intervalo o región), sin "cadenas" (sin memoria). $\lambda$ = **tasa por unidad de continuo**; para una extensión $t$: $\mu = \lambda t$ y $p(x; \lambda t) = \frac{e^{-\mu}\mu^{x}}{x!}$.
> - **Ejemplos de la cátedra:** cortes de luz, llamadas telefónicas, llegadas de clientes, fallas en rollos, accidentes de tránsito, temblores, pasas de uvas en un budín.

---

## 1. Proceso de Bernoulli y distribución Binomial

**Un ensayo de Bernoulli** produce solo dos resultados: **éxito** (probabilidad $p$) o **fracaso** (probabilidad $q = 1-p$).

### Condiciones para que $X$ sea Binomial $Bi(n, p)$ *(pregunta de examen clásica)*

1. Se realizan **$n$ ensayos fijos** e idénticos (el número de ensayos está determinado de antemano).
2. Cada ensayo tiene **dos resultados posibles**: éxito o fracaso.
3. La probabilidad de éxito **$p$ permanece constante** de un ensayo a otro ($q = 1 - p$).
4. Los ensayos son **independientes** entre sí.

> [!warning] Trampa frecuente en los finales
> Si el experimento es *"tirar un dado hasta que salga un 2"* (NOV23), **NO es Binomial**: el número de ensayos no está fijado, se observa hasta el primer éxito → es una **Geométrica**. La Binomial cuenta **éxitos en $n$ ensayos fijos**; la Geométrica cuenta **ensayos hasta el primer éxito**.

### Función de masa de probabilidad

$$
X \sim Bi(n,p) \qquad b(x;\,n,p) = \binom{n}{x} p^{\,x} (1-p)^{\,n-x}, \qquad x = 0, 1, 2, \dots, n
$$

### Media y varianza

$$
\mu = E[X] = np \qquad \sigma^{2} = Var(X) = npq \qquad \sigma = \sqrt{npq}
$$

### Función acumulada

$$
P(X \le k) = \sum_{x=0}^{k} b(x; n, p) \qquad (\text{tablas de acumulada binomial})
$$

Atajos que conviene memorizar:

- $P(X > k) = 1 - P(X \le k)$
- $P(a \le X \le b) = P(X \le b) - P(X \le a-1)$
- $P(a < X < b) = P(X \le b-1) - P(X \le a)$

![pmf binomial](../IMAGENES/pmf-binomial.png)

> [!info] Captura de la diapositiva oficial (Distribuciones especiales, p. 11)
> ![Binomial resumen](../IMAGENES/diapositivas/distespeciales-p11-binomial.png)

---

## 2. Distribución de Poisson

Modela el **número de ocurrencias de un evento en un intervalo fijo** (tiempo, área, longitud, volumen).

### Condiciones para que $X$ sea Poisson $Po(\lambda)$ *(pregunta de examen clásica)*

1. Se cuenta el **número de ocurrencias** de un evento en un **intervalo continuo** (tiempo, área, etc.).
2. Las ocurrencias son **independientes** entre sí (la ocurrencia de una no altera la de otra).
3. La **tasa media $\lambda$ es constante** por unidad de intervalo.
4. La probabilidad de **más de una ocurrencia en un intervalo muy corto es despreciable**.

### Función de masa y momentos

$$
X \sim Po(\lambda) \qquad p(x;\, \lambda) = \frac{e^{-\lambda}\lambda^{x}}{x!}, \qquad x = 0, 1, 2, \dots
$$

$$
\mu = E[X] = \lambda \qquad \sigma^{2} = Var(X) = \lambda \qquad (\text{¡media = varianza!})
$$

### El truco del intervalo (¡muy usado en los finales!)

Si la tasa es $\lambda$ **por unidad** y el problema da un intervalo de longitud $t$:

$$
\lambda t = \lambda \cdot t \quad \text{es el parámetro que se usa}
$$

*Ejemplo:* 6 pulsos por minuto ($\lambda = 6$), preguntan por 30 segundos $\Rightarrow$ usar $Po(6 \times 0,5) = Po(3)$.

![pmf poisson](../IMAGENES/pmf-poisson.png)

> [!info] Captura de la diapositiva oficial (Distribuciones especiales, p. 27)
> ![Poisson](../IMAGENES/diapositivas/distespeciales-p27-poisson.png)

---

## 3. Distribución Hipergeométrica

Muestreo **sin reemplazo** de un lote finito: se extraen $n$ elementos de una población de $N$, de los cuales $K$ son "éxitos".

### Condiciones *(pregunta de examen clásica)*

1. La población tiene **$N$ elementos finitos**, de los cuales **$K$ son éxitos** y $N-K$ fracasos.
2. Se extrae una **muestra de tamaño $n$ sin reemplazo**.
3. La variable $X$ = **número de éxitos en la muestra**.
4. El orden no importa; la probabilidad **cambia de extracción en extracción** (por eso no es Binomial).

### Función de masa y momentos

$$
X \sim h(N, K, n) \qquad h(x;\,N,K,n) = \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}, \qquad x = 0,1,\dots,\min(n,K)
$$

$$
\mu = E[X] = n\,\frac{K}{N} \qquad \sigma^{2} = Var(X) = \left(\frac{N-n}{N-1}\right) n\,\frac{K}{N}\left(1-\frac{K}{N}\right)
$$

El factor $\dfrac{N-n}{N-1}$ se llama **corrección por población finita**.

> [!info] Captura de la diapositiva oficial (Distribuciones especiales, p. 18)
> ![Hipergeométrica](../IMAGENES/diapositivas/DE-p18-hipergeometrica-pmf.png)

![pmf hipergeometrica](../IMAGENES/pmf-hipergeometrica.png)

> [!example] Ejemplo desarrollado: la urna de las slides *(Distribuciones especiales, pp. 12–16)*
> Urna con **8 bolas blancas y 12 verdes** ($N = 20$, $K = 8$, $p = 8/20 = 2/5$). Se extraen $n = 6$ bolas y $X$ = nº de blancas.
> - **Con reemplazo** (o "la urna es muy grande"): cada extracción es independiente con $p = 2/5$ → $X \sim Bi(6,\, 0{,}4)$. Por ejemplo $P(X = 2) = \binom{6}{2}(0{,}4)^{2}(0{,}6)^{4} \approx 0{,}311$.
> - **Sin reemplazo**: la probabilidad cambia en cada extracción → $X \sim h(20, 8, 6)$, con $P(X=2) = \dfrac{\binom{8}{2}\binom{12}{4}}{\binom{20}{6}}$.
>
> **Moraleja de examen:** la palabra *"con/sin reemplazo"* decide la distribución.

---

## 4. Binomial vs. Hipergeométrica *(comparación que piden explícitamente)*

| | **Binomial** | **Hipergeométrica** |
|---|---|---|
| Muestreo | Con reemplazo (o población infinita/muy grande) | **Sin** reemplazo, población **finita** $N$ |
| Probabilidad $p$ | **Constante** entre ensayos | **Cambia** en cada extracción |
| Parámetros | $n$, $p$ | $N$, $K$, $n$ |
| $E[X]$ | $np$ | $n\,K/N$ |
| $Var(X)$ | $npq$ | $\frac{N-n}{N-1}\,npq$ (¡menor!) |

---

## 5. Aproximaciones entre distribuciones *(suelen pedir "las condiciones de la aproximación")*

### 5.1 Poisson aproxima a la Binomial

Cuando $n$ es **grande**, $p$ es **chico** y $\mu = np$ es **moderado** (valores típicos: $n \ge 20$, $p \le 0,05$):

$$
b(x;\,n,p) \;\approx\; p(x;\, \lambda = np)
$$

### 5.2 Normal aproxima a la Binomial *(aparece en DIC24)*

Cuando $n$ es **grande** y $np \ge 5$, $nq \ge 5$ (algunos textos: $np \ge 5$ y $n(1-p) \ge 5$):

$$
X \sim Bi(n,p) \;\approx\; N\!\big(np,\; npq\big)
$$

> [!tip] Corrección por continuidad
> Al aproximar una discreta por una continua: $P(X \le k) \approx P\!\left(Z \le \frac{k+0,5 - np}{\sqrt{npq}}\right)$. En los finales de UCASAL suelen pedir solo el planteo de las **condiciones**, pero si calculan, usan la corrección.

### 5.3 Binomial aproxima a la Hipergeométrica *(aparece en JUL24)*

Cuando la población es **muy grande respecto de la muestra** (criterio habitual: $N \ge 10\,n$) y $p = K/N$ permanece constante, el muestreo sin reemplazo "se comporta" como con reemplazo:

$$
h(x;\,N,K,n) \;\approx\; b\!\left(x;\, n,\, p = \tfrac{K}{N}\right)
$$

---

## 6. Cómo identificar la distribución en un enunciado *(clave para los finales)*

| Pista en el enunciado | Distribución |
|---|---|
| "$n$ intentos, cuenta **cuántos éxitos**", con reemplazo o lote muy grande | **Binomial** |
| Lote **finito** con $N$ y $K$ conocidos, extracción **sin reemplazo** | **Hipergeométrica** |
| Cuenta eventos por **tiempo/área/volumen** ("clientes por hora", "defectos por m²") | **Poisson** |
| "Hasta que ocurra el **primer** éxito" | Geométrica (**no** Binomial) |
| Medición **continua** (pesos, tiempos, diámetros) | **Normal** (o Uniforme) |

---

## 7. Multinomial y otras discretas *(Walpole cap. 5 — material nuevo)*

**Distribución multinomial** — generalización de la binomial a $k > 2$ resultados por ensayo. Si cada ensayo tiene $k$ resultados $E_1,\dots,E_k$ con probabilidades $p_1,\dots,p_k$ ($\sum p_i = 1$), y en $n$ ensayos independientes $E_i$ ocurre $x_i$ veces ($\sum x_i = n$):

$$f(x_1, x_2, \dots, x_k;\, p_1, p_2, \dots, p_k,\, n) = \frac{n!}{x_1!\, x_2!\, \cdots\, x_k!}\; p_1^{x_1}\, p_2^{x_2}\, \cdots\, p_k^{x_k}$$

*Ejemplos:* clasificar productos (ligero / pesado / aceptable), palos de una baraja al extraer con reemplazo. Con $k = 2$ se reduce a la **binomial**.

**Otras menciones del material (Walpole):**

- **Binomial negativa** (Walpole §5.4): número de ensayos hasta la $r$-ésima aparición de un éxito — generaliza la **Geométrica** ($r = 1$).
- **Aproximación Binomial → Hipergeométrica** (Walpole §5.3): cuando $N$ es grande y se muestrea una fracción pequeña, la hipergeométrica $H(N,K,n)$ se aproxima bien por $Bi(n,\, K/N)$ (el muestreo "se comporta" como con reemplazo).

## 🎯 Práctica dirigida

| Distribución | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| Binomial (condiciones + cálculos) | [[EX-DIC24-01]], [[EX-FA-01]], [[EX-NOV22-01]], [[EX-JUL24-01]], [[EX-FEB23-01]], [[EX-JUL25-01]] | TP1 (resuelto) ej. 1–6 |
| Poisson (+ truco del intervalo) | [[EX-FB-01]], [[EX-NOV23-01]], [[EX-DIC24-01]], [[EX-NOV22-01]], [[EX-FEB25-04]] | TP1 (resuelto) ej. de Poisson |
| Hipergeométrica | [[EX-JUN25-01]], [[EX-JUL24-01]], [[EX-NOV22-01]] | TP1 (resuelto) ej. de urnas |
| Aproximaciones entre distribuciones | [[EX-DIC24-01]], [[EX-JUL24-01]] | TP1 (resuelto) |

---

## 🔗 Navegación

- Práctica: [[00-Indice-de-ejercicios|Índice de ejercicios]] · Resoluciones: [[RES-EX-DIC24-01]] (condiciones de las 3 discretas)
- Siguiente tema: [[T02-Distribucion-Normal-y-Uniforme|T02 · Normal y Uniforme]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** diapositivas MCA *Distribuciones especiales* 2020 · Walpole cap. 5 (*Variables discretas especiales*) — ver `TEORIA/FUENTES-DIAPOSITIVAS/` y `TEORIA/FUENTES-LIBRO/`.
