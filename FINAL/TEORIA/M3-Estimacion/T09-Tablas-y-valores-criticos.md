---
tags: [pye2, teoria, tablas, valores-criticos]
prioridad: alta
---

# T09 · Tablas y valores críticos de uso recurrente

> [!tip] En el examen
> Permiten llevar tablas/hoja de fórmulas según el final (varios traen "considere las tablas"). Estos valores son los que **se repiten una y otra vez** en las resoluciones de la cátedra.

---

## 1. Normal estándar $Z$ — valores críticos más usados

| Confianza $1-\alpha$ | $\alpha$ | $\alpha/2$ | $z_{\alpha/2}$ |
|---|---|---|---|
| 90% | 0,10 | 0,05 | **1,645** |
| 95% | 0,05 | 0,025 | **1,96** |
| 96% | 0,04 | 0,02 | **2,055** |
| 98% | 0,02 | 0,01 | **2,33** |
| 99% | 0,01 | 0,005 | **2,575** |

Unilaterales: $z_{0,05} = 1,645$; $z_{0,025} = 1,96$; $z_{0,01} = 2,33$; $z_{0,005} = 2,575$.

Lectura de tabla: $\Phi(z) = P(Z \le z)$. Propiedades: $P(Z<-z)=1-\Phi(z)$; $P(Z>z)=1-\Phi(z)$; $P(a<Z<b)=\Phi(b)-\Phi(a)$.

---

## 2. Valores frecuentes de $t$ (cola derecha: $P(T_\nu > t_{\alpha,\nu}) = \alpha$)

| $\nu \backslash \alpha$ | 0,05 | 0,025 | 0,01 | 0,005 |
|---|---|---|---|---|
| 1 | 6,314 | 12,706 | 31,821 | 63,657 |
| 5 | 2,015 | 2,571 | 3,365 | 4,032 |
| 7 | 1,895 | 2,365 | 2,998 | **3,499** |
| 8 | 1,860 | **2,306** | 2,896 | 3,355 |
| 9 | 1,833 | 2,262 | 2,821 | **3,250** |
| 10 | 1,812 | 2,228 | 2,764 | 3,169 |
| 14 | 1,761 | **2,145** | 2,624 | 2,977 |
| 15 | 1,753 | 2,131 | 2,602 | 2,947 |
| 18 | 1,734 | 2,101 | 2,552 | 2,878 |
| 22 | 1,717 | **2,074** | 2,508 | 2,819 |
| 24 | 1,711 | 2,064 | 2,492 | 2,797 |
| 29 | 1,699 | 2,045 | 2,462 | 2,756 |
| $\infty$ | 1,645 | 1,960 | 2,326 | 2,576 |

Simetría: $t_{1-\alpha,\nu} = -t_{\alpha,\nu}$. Si la tabla da cola **izquierda**, restar de 1.

---

## 3. Chi-cuadrado $\chi^{2}$ (cola derecha: $P(\chi^{2}_\nu > \chi^{2}_{\alpha,\nu}) = \alpha$)

| $\nu \backslash \alpha$ | 0,99 | 0,975 | 0,95 | 0,05 | 0,025 | 0,01 |
|---|---|---|---|---|---|---|
| 1 | 0,00016 | 0,00098 | 0,0039 | **3,841** | 5,024 | 6,635 |
| 2 | 0,020 | 0,051 | 0,103 | 5,991 | 7,378 | 9,210 |
| 3 | 0,115 | 0,216 | 0,352 | 7,815 | 9,348 | 11,345 |
| 4 | 0,297 | 0,484 | 0,711 | 9,488 | 11,143 | 13,277 |
| 5 | 0,554 | 0,831 | 1,145 | 11,070 | 12,833 | **15,086** |
| 6 | 0,872 | 1,237 | 1,635 | 12,592 | 14,449 | 16,812 |
| 10 | 2,558 | 3,247 | 3,940 | 18,307 | 20,483 | 23,209 |
| 15 | 5,229 | 6,262 | 7,261 | 24,996 | 27,488 | 30,578 |
| 16 | 5,812 | 6,908 | 7,962 | 26,296 | 28,845 | 32,000 |

Usos: IC de $\sigma^{2}$ (colas $\alpha/2$) y bondad de ajuste (cola $\alpha$, $\nu = k-1-m$).

---

## 4. F de Fisher–Snedecor (valores que aparecen en la cátedra)

- $f_{0,05}(7, 15) = 2,71$
- $f_{0,05}(24, 19) = 2,11$
- Propiedad: $f_{1-\alpha}(\nu_1,\nu_2) = \dfrac{1}{f_{\alpha}(\nu_2,\nu_1)}$ → $f_{0,95}(19,24) = \frac{1}{2,11} = 0,47$.

---

## 5. Índice de fórmulas del examen *(mini-chuleta)*

| Necesidad | Fórmula |
|---|---|
| Tipificar | $z = \frac{x-\mu}{\sigma}$ |
| Binomial | $b(x;n,p)=\binom{n}{x}p^x(1-p)^{n-x}$; $\mu=np$; $\sigma^2=npq$ |
| Poisson | $p(x;\lambda)=\frac{e^{-\lambda}\lambda^x}{x!}$; $\mu=\sigma^2=\lambda$; usar $\lambda t$ |
| Hipergeométrica | $h(x;N,K,n)=\frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}$; $\mu=n\frac{K}{N}$ |
| Media muestral | $E[\bar X]=\mu$; $Var(\bar X)=\frac{\sigma^2}{n}$; $\bar X \dot\sim N(\mu,\sigma^2/n)$ |
| Varianza muestral | $\frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{(n-1)}$ |
| Proporción | $\hat p = x/n$; $Var = \frac{pq}{n}$ |
| IC $\mu$ ($\sigma$ conocida) | $\bar x \pm z_{\alpha/2}\frac{\sigma}{\sqrt n}$ |
| IC $\mu$ ($\sigma$ desconocida) | $\bar x \pm t_{\alpha/2, n-1}\frac{s}{\sqrt n}$ |
| IC $\mu_1-\mu_2$ (pool) | $(\bar x_1-\bar x_2) \pm t_{\alpha/2, n_1+n_2-2}\sqrt{s_p^2(\frac{1}{n_1}+\frac{1}{n_2})}$ |
| $s_p^2$ | $\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$ |
| IC $\sigma^2$ | $\frac{(n-1)s^2}{\chi^2_{\alpha/2}} < \sigma^2 < \frac{(n-1)s^2}{\chi^2_{1-\alpha/2}}$ |
| IC $p$ | $\hat p \pm z_{\alpha/2}\sqrt{\frac{\hat p\hat q}{n}}$ |
| Tamaño de muestra (media) | $n = \left(\frac{z_{\alpha/2}\sigma}{E}\right)^2$ |
| Tamaño de muestra (prop.) | $n = \frac{z_{\alpha/2}^2 \hat p\hat q}{E^2}$; sin datos: $n = \frac{z^2}{4E^2}$ |
| Test $\mu$ ($\sigma$ desconocida) | $t = \frac{\bar x - \mu_0}{s/\sqrt n}$ |
| Test $p$ | $z = \frac{\hat p - p_0}{\sqrt{p_0q_0/n}}$ |
| Bondad de ajuste | $\chi^2 = \sum \frac{(o_i-e_i)^2}{e_i}$; $\nu = k-1-m$ |

---

## 🔗 Navegación
- Versión extendida: [[RESUMEN-EXPRESS|RESUMEN EXPRESS]]
- Volver: [[00-Indice-de-teoria|Índice de teoría]] · [[00-Inicio|Inicio]]
