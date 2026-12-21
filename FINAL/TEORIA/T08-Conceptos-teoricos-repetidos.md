---
tags: [pye2, teoria, definiciones, preguntas-teoricas]
prioridad: alta
frecuencia_examen: "Los ítems de teoría pura ('Refiérete a...') son > 40% de los finales"
---

# T08 · Conceptos teóricos que más se repiten *(respuestas modelo)*

> [!info] Cómo usar esta nota
> Los finales de UCASAL tienen ítems del tipo *"Refiérete a la distribución X"* o *"Define Y"*. Acá están las **respuestas modelo** que la cátedra espera (resúmenes de T01–T07). Estudiá esto junto con [[RESUMEN-EXPRESS|el resumen express]].

---

## Distribuciones

### 👉 "Refiérete a la distribución **Binomial**" *(6/10 finales)*
Modela el **número de éxitos $X$ en $n$ ensayos de Bernoulli independientes**, con probabilidad de éxito $p$ constante.
**Condiciones:** (1) $n$ ensayos fijos; (2) éxito/fracaso; (3) $p$ constante; (4) independencia.
**pmf:** $b(x;n,p)=\binom{n}{x}p^{x}(1-p)^{n-x}$, $x=0..n$. **Momentos:** $\mu=np$, $\sigma^{2}=np(1-p)$.

### 👉 "Refiérete a la distribución de **Poisson**" *(6/10)*
Cuenta el **número de ocurrencias** de un evento en un intervalo fijo (tiempo/área/volumen).
**Condiciones:** (1) ocurrencias independientes; (2) tasa media $\lambda$ constante; (3) prob. de 2+ ocurrencias en un intervalo corto despreciable.
**pmf:** $p(x;\lambda)=\frac{e^{-\lambda}\lambda^{x}}{x!}$. **Momentos:** $E[X]=Var(X)=\lambda$.

### 👉 "Refiérete a la distribución **Hipergeométrica**" *(4/10)*
Número de éxitos en una **muestra de tamaño $n$ sin reemplazo** de una población finita $N$ con $K$ éxitos.
**pmf:** $h(x;N,K,n)=\frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}$. **Momentos:** $\mu=n\frac{K}{N}$, $\sigma^{2}=\frac{N-n}{N-1}n\frac{K}{N}\left(1-\frac{K}{N}\right)$.
*(Las diapositivas de la cátedra llaman **$m$** a los éxitos: $h(x;N,n,m)$ — misma fórmula con $m \equiv K$.)*
**Diferencias con la Binomial:** muestreo sin reemplazo, población finita, la probabilidad cambia entre extracciones.

### 👉 "Refiérete a la distribución **Normal**" *(8/10)* → ver [[T02-Distribucion-Normal-y-Uniforme|T02]]
Distribución continua en forma de campana, $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}$.
**3 propiedades:** simetría respecto de $\mu$ (media=mediana=moda); forma de campana con inflexiones en $\mu\pm\sigma$ y colas asintóticas; $\mu$ ubica el centro y $\sigma$ la dispersión (regla 68-95-99,7).

### 👉 "Refiérete a la **tipificación/estandarización**" *(FA-02)*
Transformación $Z=\frac{X-\mu}{\sigma}$ que lleva cualquier $N(\mu,\sigma^{2})$ a la **estándar** $N(0,1)$, permitiendo usar una única tabla. Inversa: $X=\mu+z\sigma$.

---

## Muestreo y estadísticos

### 👉 "**Muestra aleatoria**" y **m.a.s.** *(JUL24)*
Muestra aleatoria: subconjunto de la población seleccionado **al azar**. Simple: $X_1..X_n$ **i.i.d.** con la distribución de la población. Tamaño $n$ desde $N$ finitos: $\binom{N}{n}$ muestras distintas.

### 👉 "**Media muestral** y **varianza muestral**" *(7/10)*
$\bar X=\frac{1}{n}\sum X_i$: $E[\bar X]=\mu$, $Var(\bar X)=\sigma^{2}/n$; si la población es Normal, $\bar X\sim N(\mu,\sigma^{2}/n)$; si no, el TCL la aproxima a Normal para $n\ge30$.
$S^{2}=\frac{1}{n-1}\sum(X_i-\bar X)^{2}$: $E[S^{2}]=\sigma^{2}$ (insesgada); si la población es Normal, $\frac{(n-1)S^{2}}{\sigma^{2}}\sim\chi^{2}_{(n-1)}$.

### 👉 "Distribución **Chi cuadrado**" *(5/10)*
Si $Z_i\sim N(0,1)$ i.i.d., $\chi^{2}=\sum_{i=1}^{\nu}Z_i^{2}$ con $\nu$ grados de libertad. Siempre positiva, asimétrica a la derecha, $E[\chi^2]=\nu$, $Var=2\nu$. Se usa para varianzas muestrales y bondad de ajuste.

### 👉 "Distribución **t de Student**" *(2/10 + uso constante)*
$T=\frac{\bar X-\mu}{S/\sqrt n}\sim t_{(n-1)}$. Simétrica, colas más pesadas que la Normal; converge a $N(0,1)$ cuando $n\to\infty$. Se usa con $\sigma$ desconocida.

### 👉 "**Teorema Central del Límite**" *(3/10)*
Si $X_1..X_n$ es m.a.s. de una población con media $\mu$ y varianza finita $\sigma^{2}$, cuando $n\to\infty$ la distribución de $Z=\frac{\bar X-\mu}{\sigma/\sqrt n}$ tiende a $N(0,1)$. ⇒ $\bar X\dot\sim N(\mu,\sigma^{2}/n)$ para $n$ grande.

---

## Estimación e inferencia

### 👉 "**Estimación puntual**" vs "**estimación por intervalos**" *(FB-04)*
Puntual: un único valor ($\bar X$ para $\mu$); por intervalos: un rango $(L_1,L_2)$ con nivel de confianza $(1-\alpha)$ que refleja la incertidumbre muestral.

### 👉 "**Nivel de significancia**" *(FB-05)*
Probabilidad $\alpha$ de **rechazar $H_0$ siendo verdadera** (error tipo I), fijada antes del test. Define el tamaño de la región crítica.

### 👉 "**Potencia** de una prueba" *(FB-05)*
$1-\beta = P(\text{rechazar } H_0 \mid H_0 \text{ falsa})$: capacidad de detectar que $H_0$ es falsa. Crece con $n$.

### 👉 "**Valor p**" *(1.jpeg-5, NOV22)*
Probabilidad de obtener, bajo $H_0$, un estadístico tan extremo como el observado. Si p-valor $\le\alpha$ se rechaza $H_0$. Es "el nivel de significancia más bajo en el que el resultado es significativo".

### 👉 "Pasos para realizar el test $H_0: p = p_0$ vs $H_1: p \neq p_0$" *(FB-05)*
Ver el procedimiento de 7 pasos en [[T05-Tests-de-hipotesis|T05 §2]]; con estadístico $z=\frac{\hat p-p_0}{\sqrt{p_0q_0/n}}$.

### 👉 "**Intervalo de confianza**": características *(FA-04)* y deducciones → [[T04-Estimacion-puntual-y-por-intervalos|T04]]

---

## Series de tiempo

### 👉 "Definí **serie de tiempo**, da 3 ejemplos, describe sus **componentes**" *(4/10)*
→ Respuesta completa en [[T07-Series-de-tiempo|T07]]: definición, ejemplos (economía, medio ambiente, producción), componentes (tendencia, estacionalidad, ciclicidad, irregular), modelos aditivo/multiplicativo, métodos de tendencia (medias móviles, mínimos cuadrados).

---

## Bondad de ajuste

### 👉 "Refiérete a la **prueba de bondad de ajuste**" *(7/10)*
Test $\chi^{2}$ que compara frecuencias observadas $o_i$ con esperadas $e_i = np_i$: $\chi^{2}=\sum\frac{(o_i-e_i)^{2}}{e_i}$, $\nu=k-1-m$. $H_0$: los datos siguen la distribución teórica. Rechaza si $\chi^{2}_{obs}>\chi^{2}_{\alpha,\nu}$. → [[T06-Bondad-de-ajuste-chi-cuadrado|T06]]

---

## 🔗 Navegación
Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]
