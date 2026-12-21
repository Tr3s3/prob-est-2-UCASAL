---
tags: [pye2, guia, prioridades, errores-comunes]
---

# 🚨 Prioridades de estudio y errores comunes

## 1. Qué priorizar (orden de estudio con retorno máximo)

| Prioridad | Tema | Por qué |
|---|---|---|
| 🟣 1 | **Bondad de ajuste χ²** ([[T06-Bondad-de-ajuste-chi-cuadrado\|T06]]) | 8/10 finales. Siempre el mismo procedimiento: memorizás UN ejercicio y resolvés todos. |
| 🔴 2 | **IC de diferencia de medias** ([[T04-Estimacion-puntual-y-por-intervalos\|T04]] §5) | 6/10. Piden "detallar la construcción": fórmula pool + interpretación del cero. |
| 🔴 3 | **Condiciones de Binomial/Poisson/Hipergeométrica + 3 propiedades de la Normal** ([[T01-Distribuciones-discretas\|T01]], [[T02-Distribucion-Normal-y-Uniforme\|T02]]) | 9/10 y 8/10. Teoría que se estudia en 1 hora y aparece siempre. |
| 🔴 4 | **Tests: errores I/II, α/β/potencia, p-valor, pasos** ([[T05-Tests-de-hipotesis\|T05]]) | 8/10. También V/F y salidas de software. |
| 🟠 5 | **Media/varianza muestral + TCL + χ² + t** ([[T03-Muestreo-y-distribuciones-muestrales\|T03]]) | 9/10 (como teoría o dentro de ejercicios). |
| 🟠 6 | **Series de tiempo** ([[T07-Series-de-tiempo\|T07]]) | 4/10 pero es **teórico puro**: con la nota T07 lo contestás entero en 10 min de estudio. |
| 🟡 7 | **IC de la varianza** (deducción) | 2/10 pero los dos enunciados son **idénticos**: aprender UNA deducción sirve dos veces. |
| 🟡 8 | Salidas de software (One/Two-Sample T) | 2/10: saber leer `SE Mean`, `T`, `P`, `CI`. |

> [!tip] 📌 Descubrimiento importante: los finales salen del libro de texto
> El ejercicio DIC24-04 es **literalmente el ejercicio 10.6 de Walpole** (incluso los valores de β). Los enunciados se arman con los ejercicios del libro (*Walpole caps. 5, 6, 8, 9 y 10*, en `TEORIA/FUENTES-LIBRO/`). Repasar **esos** ejercicios (especialmente 10.6–10.8 sobre α/β con región fija) es estudiar con examen a la vista. |

## 2. Errores que bajan la nota (¡ojo!)

1. **Confundir $\sigma$ con $\sigma^{2}$** en $N(\mu; 10)$: aclará siempre qué supusiste.
2. **Decir "se acepta $H_0$"** a secas → escribí *"no hay evidencia suficiente para rechazar $H_0$"*.
3. **Potencia = 1 − α** → **NO**: potencia $= 1-\beta$.
4. **α + β = 1** → **NO** (pueden bajar ambos agrandando $n$).
5. En χ²: **grados de libertad incorrectos** ($\nu = k - 1 - m$; si estimaste $\lambda$ o $p$ con la muestra, $m = 1$).
6. En χ²: no verificar **$e_i \ge 5$** (y agrupar celdas si hace falta).
7. En IC de diferencia de medias: **no calcular $s_p^{2}$** o usar $\nu$ incorrecto ($n_1+n_2-2$).
8. Olvidar la **interpretación** final del IC o del test (la pregunta del enunciado, en palabras).
9. En problemas con región de rechazo dada (DIC24): calcular α con $p = p_0$ y β con $p = p_1$ — **no al revés**.
10. No dibujar la campana cuando piden "representar gráficamente" (suman puntos por el gráfico aunque el número salga).
11. En **tamaño de muestra**: redondear **siempre hacia arriba** (si da 34,6 → $n = 35$) — si redondeás al más cercano perdés confianza.
12. En ejercicios con "sin reemplazo" usar **Hipergeométrica**, no Binomial (y viceversa con "con reemplazo").

## 3. Trucos de tiempo de examen

- Los ítems *"Refiérete a..."* → usá las respuestas modelo de [[T08-Conceptos-teoricos-repetidos|T08]] tal cual.
- Si piden **completar la planilla** (Tipo de test, H0, Ha, Estadístico, p-valor, Decisión), completala **primero** aunque después desarrolles: son puntos "gratis" por formato.
- Valores críticos de uso diario: $z_{0,025}=1,96$, $z_{0,005}=2,575$, $t_{0,025, n-1}$, $\chi^{2}_{0,05}$ → [[T09-Tablas-y-valores-criticos|T09]].
- Si te trabás con un cálculo largo: planteá fórmula + reemplazo y **seguí** (evalúan procedimiento).

## 4. Lo que SÍ conviene memorizar de memoria

- pmf y momentos de Binomial, Poisson, Hipergeométrica.
- $E[\bar X] = \mu$; $Var(\bar X) = \sigma^{2}/n$; $\chi^{2} = \frac{(n-1)S^{2}}{\sigma^{2}}$; $T = \frac{\bar X - \mu}{S/\sqrt n}$.
- Los 3 IC más pedidos (media con σ, media con s, diferencia pool) y el de la varianza.
- El estadístico de bondad de ajuste $\chi^{2} = \sum \frac{(o_i-e_i)^{2}}{e_i}$ y sus pasos.
- Tamaño de muestra: $n = \left(\frac{z_{\alpha/2}\,\sigma}{e}\right)^{2}$ (y el análogo para proporciones).
- Definiciones cortas de Walpole: estimador **insesgado** ($E[\hat\Theta]=\theta$), **más eficiente** (menor varianza entre insesgados), **potencia** ($P(\text{rechazar } H_0 \mid H_1 \text{ verdadera}) = 1-\beta$), **valor P** (nivel más bajo de significancia en el que el estadístico observado es significativo).
- Definición de serie de tiempo + 4 componentes + 2 modelos + 2 métodos de tendencia.

---

Volver: [[00-Inicio|Inicio]] · [[01-Mapa-del-examen|Mapa del examen]] · [[RESUMEN-EXPRESS|Resumen express]]
