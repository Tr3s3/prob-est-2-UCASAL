---
tags: [pye2, chuleta, resumen, formulas]
---

# ⚡ RESUMEN EXPRESS — chuleta de fórmulas

> [!tip] Última hora
> Todo lo que necesitás a la vista. Detalle y deducciones en [[T09-Tablas-y-valores-criticos|T09]] y [[00-Indice-de-teoria|la teoría]].

---

## 🔵 Distribuciones discretas

$$
\textbf{Binomial } Bi(n,p): \quad b(x;n,p)=\binom{n}{x}p^{x}(1-p)^{n-x}, \quad \mu=np,\ \ \sigma^{2}=np(1-p)
$$

$$
\textbf{Poisson } Po(\lambda): \quad p(x;\lambda)=\frac{e^{-\lambda}\lambda^{x}}{x!}, \quad \mu=\sigma^{2}=\lambda \quad (\text{usar } \lambda t)
$$

$$
\textbf{Hipergeométrica } h(N,K,n): \quad \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}, \quad \mu=n\frac{K}{N}, \ \ \sigma^{2}=\frac{N-n}{N-1}n\frac{K}{N}\Big(1-\frac{K}{N}\Big)
$$

Aproximaciones: $Po(np) \approx Bi$ si $n\ge20, p\le0,05$ · $N(np, npq) \approx Bi$ si $np\ge5, nq\ge5$ · $Bi(n, K/N) \approx h$ si $N \ge 10n$.

## 🟣 Normal y uniforme

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}} \qquad \boxed{z=\frac{x-\mu}{\sigma}} \qquad x=\mu+z\sigma
$$

3 propiedades: simetría en $\mu$ (media=mediana=moda) · campana con inflexiones en $\mu\pm\sigma$, colas asintóticas · $\mu$ centra, $\sigma$ estira (68,3% / 95,4% / 99,7%).

$$
U(A,B): \quad f(x)=\frac{1}{B-A}, \qquad \mu=\frac{A+B}{2}, \qquad \sigma^{2}=\frac{(B-A)^{2}}{12}
$$

## 🟢 Muestreo

$$
E[\bar X]=\mu \qquad Var(\bar X)=\frac{\sigma^{2}}{n} \qquad T=\sum X_i: \ E[T]=n\mu,\ Var(T)=n\sigma^{2}
$$

$$
\bar X \dot\sim N\Big(\mu, \frac{\sigma^{2}}{n}\Big)\ (n\ge30 \text{ o población Normal}) \qquad
\frac{(n-1)S^{2}}{\sigma^{2}} \sim \chi^{2}_{(n-1)} \qquad
\frac{\bar X-\mu}{S/\sqrt n} \sim t_{(n-1)}
$$

$$
\hat p = \frac{x}{n}: \quad E[\hat p]=p, \quad Var(\hat p)=\frac{p(1-p)}{n} \quad (\dot\sim N \text{ si } np\ge5,\ nq\ge5)
$$

TCL: $Z = \dfrac{\bar X - \mu}{\sigma/\sqrt n} \to N(0,1)$ cuando $n \to \infty$.

## 🟡 Intervalos de confianza

$$
\mu,\ \sigma \text{ conocida}: \quad \bar x \pm z_{\alpha/2}\frac{\sigma}{\sqrt n} \qquad\qquad
\mu,\ \sigma \text{ desconocida}: \quad \bar x \pm t_{\alpha/2,\, n-1}\frac{s}{\sqrt n}
$$

$$
\mu_1-\mu_2 \ (\sigma_1^2=\sigma_2^2): \quad (\bar x_1-\bar x_2) \pm t_{\alpha/2,\, n_1+n_2-2}\sqrt{s_p^{2}\Big(\frac{1}{n_1}+\frac{1}{n_2}\Big)}
$$

$$
s_p^{2}=\frac{(n_1-1)s_1^{2}+(n_2-1)s_2^{2}}{n_1+n_2-2}
$$

$$
\mu_1-\mu_2 \ (\sigma_1^2\neq\sigma_2^2): \quad (\bar x_1-\bar x_2) \pm t_{\alpha/2,\,\nu}\sqrt{\frac{s_1^{2}}{n_1}+\frac{s_2^{2}}{n_2}} \qquad \text{(Apareadas: } \bar d \pm t_{\alpha/2,\,n-1}\frac{s_d}{\sqrt n}\text{)}
$$

$$
p: \quad \hat p \pm z_{\alpha/2}\sqrt{\frac{\hat p\hat q}{n}} \qquad\qquad
p_1-p_2: \quad (\hat p_1-\hat p_2) \pm z_{\alpha/2}\sqrt{\frac{\hat p_1\hat q_1}{n_1}+\frac{\hat p_2\hat q_2}{n_2}}
$$

$$
\sigma^{2}: \quad \frac{(n-1)s^{2}}{\chi^{2}_{\alpha/2}} \;<\; \sigma^{2} \;<\; \frac{(n-1)s^{2}}{\chi^{2}_{1-\alpha/2}}
$$

$$
\textbf{Tamaño de muestra:} \quad n = \left(\frac{z_{\alpha/2}\,\sigma}{E}\right)^{2} \qquad n = \frac{z_{\alpha/2}^{2}\,\hat p\hat q}{E^{2}} \ \ \Big(\text{sin datos: } \frac{z_{\alpha/2}^{2}}{4E^{2}}\Big)
$$

## 🔴 Tests de hipótesis

$$
z = \frac{\bar x-\mu_0}{\sigma/\sqrt n} \qquad t = \frac{\bar x-\mu_0}{s/\sqrt n} \qquad z_{prop} = \frac{\hat p - p_0}{\sqrt{p_0q_0/n}}
$$

$$
t_{dif} = \frac{(\bar x_1-\bar x_2)-D_0}{\sqrt{s_p^{2}(1/n_1+1/n_2)}} \qquad z_{dif\,p} = \frac{\hat p_1-\hat p_2}{\sqrt{\hat p\hat q(1/n_1+1/n_2)}}, \ \ \hat p = \frac{x_1+x_2}{n_1+n_2}
$$

| Concepto | Fórmula/idea |
|---|---|
| Error tipo I | Rechazar $H_0$ verdadera: prob $=\alpha$ |
| Error tipo II | No rechazar $H_0$ falsa: prob $=\beta$ |
| Potencia | $1-\beta$ |
| p-valor | $P(\text{estadístico tan extremo} \mid H_0)$; rechaza si p-valor $\le \alpha$ |
| Decisión | $z_{obs}$ o $t_{obs}$ en región crítica $\Rightarrow$ rechazar $H_0$ |

## 🟠 Bondad de ajuste

$$
\chi^{2} = \sum_{i=1}^{k}\frac{(o_i-e_i)^{2}}{e_i}, \qquad e_i = n\,p_i, \qquad \nu = k-1-m, \qquad e_i \ge 5
$$

$H_0$: los datos siguen la distribución teórica. Rechazar si $\chi^{2}_{obs} > \chi^{2}_{\alpha,\nu}$.

## ⚪ Series de tiempo

Definición: secuencia $\{Y_t\}$ ordenada en el tiempo. Componentes: **tendencia, estacionalidad, ciclicidad, irregular**.
Modelos: **aditivo** $Y_t = T_t + E_t + C_t + R_t$ · **multiplicativo** $Y_t = T_t \cdot E_t \cdot C_t \cdot R_t$.
Tendencia: **medias móviles** y **mínimos cuadrados**.

## 📌 Valores críticos "de todos los días"

$$
z_{0,05}=1,645 \quad z_{0,025}=1,96 \quad z_{0,01}=2,33 \quad z_{0,005}=2,575
$$

---

Volver: [[00-Inicio|Inicio]] · Tablas completas: [[T09-Tablas-y-valores-criticos|T09]]
