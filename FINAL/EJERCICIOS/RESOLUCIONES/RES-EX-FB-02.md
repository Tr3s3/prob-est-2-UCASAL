---
id: RES-EX-FB-02
tipo: "resolucion"
ejercicio: "[[EX-FB-02]]"
tags: [pye2, resolucion]
---

# RES-EX-FB-02 · t de Student, media muestral y TCL

> [!success] Resolución completa · **Enunciado:** [[EX-FB-02]] · **Teoría:** [[T03-Muestreo-y-distribuciones-muestrales|T03]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## a) Distribución *t* de Student

Si $X_1,\dots,X_n$ son i.i.d. $N(\mu,\sigma^{2})$, entonces

$$T = \frac{\bar X - \mu}{S/\sqrt{n}} \sim t_{(n-1)}$$

Formalmente $T = Z / \sqrt{\chi^{2}_{\nu}/\nu}$ con $\nu = n-1$ grados de libertad. **Propiedades:** simétrica respecto de 0; tipo campana con **colas más pesadas** que la Normal; a medida que $\nu$ crece tiende a $N(0,1)$. **Uso:** estimación y tests de medias con $\sigma$ desconocida (sobre todo muestras pequeñas). Su tabla da $t_{\alpha,\nu}$ con área $\alpha$ a la derecha; $t_{1-\alpha} = -t_{\alpha}$.

## b) Valor esperado y varianza de la media muestral

$$\bar X = \frac{1}{n}\sum_{i=1}^{n}X_i \qquad E[\bar X] = \mu \qquad Var(\bar X) = \frac{\sigma^{2}}{n}$$

$\bar X$ es **insesgado** para $\mu$ y su dispersión **disminuye con $n$** (error estándar $\sigma/\sqrt n$).

## c) Teorema Central del Límite

Si $X_1,\dots,X_n$ es m.a.s. de una población con media $\mu$ y varianza finita $\sigma^{2}$, cuando $n \to \infty$ la distribución de $Z = \dfrac{\bar X - \mu}{\sigma/\sqrt{n}}$ tiende a $N(0,1)$. Prácticamente: para $n \ge 30$, $\bar X \dot\sim N(\mu, \sigma^{2}/n)$.

---

**Enunciado:** [[EX-FB-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
