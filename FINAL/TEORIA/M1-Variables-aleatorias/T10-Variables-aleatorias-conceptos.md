---
tags: [pye2, teoria, variables-aleatorias, conceptos, pmf, densidad]
prioridad: alta
fuentes: "MCA-Variables-aleatorias-discretas.pdf · MCA-Variables-aleatorias-continuas.pdf"
---

# T10 · Variables aleatorias: conceptos base *(material MCA)*

> [!info] Por qué existe esta nota
> Sintetiza el material de cátedra *"Variables aleatorias discretas/continuas"* (MCA-2020): la **definición formal de v.a.**, la **función de probabilidades** y la **función de densidad** con sus propiedades, y el concepto de **uniformidad**. Es el andamiaje sobre el que se construyen [[T01-Distribuciones-discretas|T01]] y [[T02-Distribucion-Normal-y-Uniforme|T02]].

---

## 1. Variable aleatoria

Sea un experimento aleatorio $\varepsilon$ con espacio muestral $S$. Se llama **variable aleatoria** $X$ a una **función** con dominio $S$ e imagen en $\mathbb{R}$:

$$X: S \rightarrow \mathbb{R}$$

que asigna a cada resultado $s \in S$ un número real $X(s) = x$. El conjunto de valores que toma $X$ se llama **recorrido** $R_X$.

**Motivación:** tener un espacio muestral **numérico** permite operar con conjuntos de números reales. *Ejemplo (cátedra):* "lanzar un dado hasta que sale 3" tiene $S = \{E, FE, FFE, \dots\}$ (no numérico), pero si $X$ = nº de intentos, $R_X = \{1, 2, 3, \dots\}$.

**Clasificación:**

| Tipo de $R_X$ | Variable |
|---|---|
| Finito o infinito **numerable** | **Discreta** |
| Infinito **no numerable** (intervalos) | **Continua** |

> [!tip] Regla práctica
> Si los valores se **cuentan** → discreta. Si se **miden** → continua.

---

## 2. Variable discreta: función de probabilidades

**Definición:** dada $X$ discreta, su **función de probabilidades** $p(x)$ asigna a cada número real la probabilidad de que ocurra:

$$p(x) = P(X = x)$$

(también llamada función de masa o de cuantía). **Propiedades:**

1. $p(x) \ge 0$ para todo $x \in \mathbb{R}$
2. $\displaystyle\sum_{x \in R_X} p(x) = 1$
3. $P(X \in A) = \displaystyle\sum_{x \in A \cap R_X} p(x)$ ← *la que permite calcular cualquier probabilidad*

> [!warning] Notación $p$ vs $P$
> $p(x)$ es el **valor de la función**; $P(X = x)$ es la **probabilidad del suceso**. No confundir la $p$ de la función con la $p$ de "probabilidad de éxito".

**Representación gráfica:** barras verticales en los puntos de $R_X$ (estrictamente, la función está en los puntos superiores de cada barra).

> [!info] Captura de la diapositiva oficial (MCA · v.a. discretas, p. 5)
> ![Función de probabilidad puntual](../IMAGENES/diapositivas/MCA-discretas-p5-pmf.png)

**Ejemplo completo con tabla** *(MCA p. 7)* — la pmf de una v.a. se escribe como tabla de valores y probabilidades (y 0 para el resto):

> [!example] Tabla de probabilidades de una v.a. discreta
> ![Tabla pmf desarrollada](../IMAGENES/diapositivas/MCA-discretas-p7-tabla-pmf.png)

---

## 3. Variable continua: función de densidad

**Definición:** dada $X$ continua, su **función de densidad** $f(x)$ es una función de valores reales con:

1. $f(x) \ge 0$ para todo $x \in \mathbb{R}$
2. $\displaystyle\int_{-\infty}^{\infty} f(x)\,dx = 1$ *(el área total bajo la curva es 1)*
3. $P(X \in A) = \displaystyle\int_{A} f(x)\,dx$ *(la probabilidad es un **área**)*

En particular: $P(a < X \le b) = \int_a^b f(x)\,dx$.

### Consecuencias clave *(caen en los finales)*

- **La densidad NO es una probabilidad**: puede superar 1; la probabilidad se obtiene **integrando**.
- $P(X = a) = \int_a^a f(x)\,dx = 0$ para **todo** punto aislado.
- Por lo tanto, para continuas: $P(a < X < b) = P(a \le X \le b) = P(a \le X < b) = P(a < X \le b)$.
- Un suceso **posible** (no vacío) puede tener probabilidad 0: la recíproca de "$P(\emptyset) = 0$" **no** es válida.

> [!info] Captura de la diapositiva oficial (MCA · v.a. continuas, p. 1)
> ![Función de densidad](../IMAGENES/diapositivas/MCA-continuas-p1-densidad.png)

---

## 4. Función de distribución acumulada (F(x))

La **FDA** $F(x)$ resume "cuánta probabilidad se acumula hasta $x$". Aparece en los finales (p. ej. completar una tabla de $F(x)$) y es la llave para cuantiles.

**Discreta** *(apuntes Exactas-UBA)*:

$$F(x) = P(X \le x) = \sum_{\substack{y \in R_X \\ y \le x}} p(y)$$

**Continua** *(apuntes FCEyN-UBA)*:

$$F(x) = P(X \le x) = \int_{-\infty}^{x} f(t)\,dt \qquad \Longrightarrow \qquad P(a \le X \le b) = F(b) - F(a)$$

**Propiedades** (válidas para ambos tipos):

1. $0 \le F(x) \le 1$ para todo $x \in \mathbb{R}$
2. $F$ es **monótona no decreciente**
3. $\displaystyle\lim_{x \to -\infty} F(x) = 0$ y $\displaystyle\lim_{x \to +\infty} F(x) = 1$
4. Discreta: $F$ es **continua a derecha** y **salta** en cada $x$ del recorrido; el salto es la probabilidad puntual:

$$p(x_i) = F(x_i) - F(x_i^{-})$$

5. Continua: $F$ es continua y $F'(x) = f(x)$ donde la densidad es continua.

> [!tip] Lectura intuitiva de la densidad *(apuntes FCEyN-UBA)*
> Para $x_0$ donde $f$ es continua: $P(x_0 - h \le X \le x_0 + h) \approx f(x_0)\cdot 2h$. O sea, $f(x_1) < f(x_2)$ significa que los valores **cerca de $x_2$ son más probables** que los cercanos a $x_1$ (misma ventana).

---

## 5. Esperanza, varianza y momentos *(base para todo lo que sigue)*

La **esperanza** $E(X)$ (o *valor esperado / media*) es el "centro de gravedad" de la distribución: el promedio que daría $X$ si repitiéramos el experimento infinitas veces.

**Discreta:** $\displaystyle E(X) = \sum_{x \in R_X} x\, p(x)$ · **Continua:** $\displaystyle E(X) = \int_{-\infty}^{\infty} x\, f(x)\,dx$

**Esperanza de una función** $g(X)$: $E[g(X)] = \sum g(x)\,p(x)$ o $\int g(x)f(x)\,dx$. En particular $E(X^{2}) = \sum x^{2}p(x)$.

> [!example] Ejemplo desarrollado *(apuntes Exactas-UBA)*
> 20.000 clientes de TV satelital contratan de 1 a 5 paquetes: 37,5% toma 1, 27,5% toma 2, 17,5% toma 3, 10% toma 4 y 7,5% toma 5. El número promedio de paquetes es
> $$E(X) = 1(0{,}375) + 2(0{,}275) + 3(0{,}175) + 4(0{,}10) + 5(0{,}075) = 2{,}25$$

**Varianza y desvío estándar:**

$$Var(X) = E\big[(X-\mu)^{2}\big] = E(X^{2}) - [E(X)]^{2}, \qquad \sigma = \sqrt{Var(X)}$$

**Propiedades (caen en los finales):**

1. $E(aX + b) = a\,E(X) + b$ · $Var(aX + b) = a^{2}\,Var(X)$
2. Si $X, Y$ **independientes**: $E(X + Y) = E(X) + E(Y)$ y $Var(X + Y) = Var(X) + Var(Y)$
3. **Combinaciones lineales** *(DIC24-02, JUL24-02)* con $X_i$ independientes:

$$E\!\left[\sum a_i X_i\right] = \sum a_i \mu_i, \qquad Var\!\left[\sum a_i X_i\right] = \sum a_i^{2}\sigma_i^{2}$$

4. Si $X \sim N(\mu, \sigma^{2})$, toda combinación lineal $Y = aX + b$ sigue siendo **Normal**: $Y \sim N(a\mu + b,\; a^{2}\sigma^{2})$ *(ver [[T02-Distribucion-Normal-y-Uniforme|T02]] §3)*.

**Momentos:** el momento $k$-ésimo es $E(X^{k})$; el momento **central** $r$-ésimo es $\mu_r = E[(X - \mu)^{r}]$. Así $\mu_1 = 0$, $\mu_2 = Var(X)$ *(útil si piden "calcular momentos" como en T03)*.

---

## 6. Uniformidad

- **Discreta uniforme:** todos los puntos del recorrido tienen la **misma** probabilidad (dado justo: $p(x) = 1/6$).
- **Continua uniforme:** la **densidad es constante** sobre un intervalo $(a, b)$: todo entorno de igual amplitud tiene igual probabilidad.

$$f(x) = \begin{cases} k, & a < x < b \\ 0, & \text{c.o.c.} \end{cases} \qquad \int_a^b k\,dx = 1 \;\Rightarrow\; k = \frac{1}{b-a}$$

$$U(a,b): \quad f(x) = \frac{1}{b-a}, \qquad \mu = \frac{a+b}{2}, \qquad \sigma^{2} = \frac{(b-a)^{2}}{12}$$

*Ejemplo de la cátedra: "elegir al azar un punto del intervalo (a,b)" = elegir $X$ con densidad constante $1/(b-a)$.*

---

## 7. Ejemplos clásicos del material (resumen)

| Experimento | v.a. $X$ | Tipo | Recorrido |
|---|---|---|---|
| Lanzar 3 monedas: nº de caras | $X$ | Discreta | $\{0,1,2,3\}$ |
| Lanzar 2 dados: suma | $Y$ | Discreta | $\{2,\dots,12\}$ |
| Dados hasta que los 3 sean iguales: nº de lanzamientos | $Z$ | Discreta (infinita) | $\{1,2,3,\dots\}$ — tipo **Geométrica** |
| Dardo al blanco: distancia al centro | $T$ | Continua | $[0, r]$ |
| Tiempo de vida de un artefacto | $Y$ | Continua | $(0, \infty)$ |

## 🎯 Práctica dirigida

| Concepto | Ejercicios del banco | Práctica extra (TP) |
|---|---|---|
| pmf, densidad, propiedades | [[EX-FA-01]], [[EX-NOV23-01]] | TP1 (resuelto) ej. de pmf |
| Esperanza, varianza, momentos | [[EX-NOV23-03]], [[EX-DIC24-02]], [[EX-JUL24-02]] | TP1 (resuelto) ej. de momentos |
| Función de distribución $F(x)$ | (base para todos los cálculos) | TP1 (resuelto) |

---

## 🔗 Navegación

- Continúa: [[T01-Distribuciones-discretas|T01 · Distribuciones discretas]] → [[T02-Distribucion-Normal-y-Uniforme|T02 · Normal y Uniforme]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]

**Fuentes:** apuntes MCA-2020 (v.a. discretas/continuas) · apuntes *Variable aleatoria discreta* (Exactas-UBA, Bianco–Martínez) · apuntes *Variables aleatorias continuas* (FCEyN-UBA, García Ben) — ver `TEORIA/FUENTES-LIBRO/` y `TEORIA/FUENTES-DIAPOSITIVAS/`.
