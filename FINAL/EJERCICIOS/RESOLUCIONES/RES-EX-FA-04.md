---
id: RES-EX-FA-04
tipo: "resolucion"
ejercicio: "[[EX-FA-04]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-04 · Características del IC y deducción (σ conocida)

> [!success] Resolución completa · **Enunciado:** [[EX-FA-04]] · **Teoría:** [[T04-Estimacion-puntual-y-por-intervalos|T04]]

## i) Características de un intervalo de confianza

1. Tiene un **nivel de confianza** $(1-\alpha)$ elegido antes (95%, 99%…).
2. Sus **límites** son funciones de la muestra (estadísticos): $(L_1, L_2)$.
3. El **error de muestreo** $E$ es la semi-longitud: $L_2 - L_1 = 2E$.
4. Interpretación correcta: *"con confianza $(1-\alpha)100\%$, el parámetro está contenido en el intervalo"* — la **frecuencia** con que el método acierta es $1-\alpha$ (el parámetro es fijo, el intervalo es el aleatorio).
5. A mayor $n$ o menor $\sigma$, **más corto** (más preciso); a mayor confianza, **más ancho**.

## ii) Deducción del IC para $\mu$ con $\sigma$ conocida

**Supuestos:** población Normal $N(\mu,\sigma^{2})$ (o $n$ grande por TCL), $\sigma^{2}$ **conocida**, m.a.s. de tamaño $n$.

1. La media muestral satisface $\bar X \sim N\left(\mu, \frac{\sigma^{2}}{n}\right)$.
2. Tipificando se obtiene un **pivote** (su distribución no depende de $\mu$):

$$Z = \frac{\bar X - \mu}{\sigma/\sqrt{n}} \sim N(0,1)$$

3. Sea $z_{\alpha/2}$ el valor que deja $\alpha/2$ de área a la derecha. Entonces:

$$P\left(-z_{\alpha/2} < \frac{\bar X - \mu}{\sigma/\sqrt{n}} < z_{\alpha/2}\right) = 1 - \alpha$$

4. Despejamos $\mu$ dentro de la desigualdad (multiplicar por $-\sigma/\sqrt n$ invierte los signos):

$$P\left(\bar X - z_{\alpha/2}\frac{\sigma}{\sqrt n} < \mu < \bar X + z_{\alpha/2}\frac{\sigma}{\sqrt n}\right) = 1 - \alpha$$

5. Reemplazando la muestra observada ($\bar X \to \bar x$):

$$\boxed{\;\bar x - z_{\alpha/2}\frac{\sigma}{\sqrt n} < \mu < \bar x + z_{\alpha/2}\frac{\sigma}{\sqrt n}\;}$$

**Error de muestreo:** $E = z_{\alpha/2}\,\dfrac{\sigma}{\sqrt n}$. **Tamaño de muestra para un error $E$ deseado:** $n = \left(\dfrac{z_{\alpha/2}\,\sigma}{E}\right)^{2}$.

*Ejemplo numérico:* $\bar x = 140$, $\sigma = 10$, $n = 25$, 95% → $z_{0,025} = 1,96$: $140 \pm 1,96 \cdot \frac{10}{5} = 140 \pm 3,92$ → $(136,08;\ 143,92)$.

---

**Enunciado:** [[EX-FA-04]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
