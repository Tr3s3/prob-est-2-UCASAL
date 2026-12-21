# 📚 Índice de teoría · Probabilidad y Estadística II (UCASAL)

Organización en **módulos** siguiendo el material oficial de la cátedra. Recorrido sugerido: **M1 → M2 → M3 → M4**, con **M5** (series de tiempo) y las notas transversales al final. Cada nota cierra con una tabla de **🎯 Práctica dirigida** que vincula cada concepto con los ejercicios del banco (`EJERCICIOS/ITEMS`) y los TPs resueltos (`TEORIA/FUENTES-TP/`).

---

## 🗂️ M1 · Variables aleatorias

| Nota | Contenido | Fuente oficial |
|---|---|---|
| [[T10-Variables-aleatorias-conceptos\|T10 · Conceptos de v.a.]] | Definición y recorrido; pmf y densidad con propiedades; **FDA $F(x)$**; **esperanza, varianza y momentos** (con ejemplo resuelto); uniformidad | `MCA-Variables-aleatorias-discretas/continuas.pdf` + apuntes UBA |
| [[T01-Distribuciones-discretas\|T01 · Distribuciones discretas]] | Binomial, Poisson, Hipergeométrica: condiciones, pmf, momentos, aproximaciones, notación de la cátedra; **multinomial** (Walpole cap. 5) | `Diapositivas-Distribuciones-especiales-2020.pdf` + Walpole cap. 5 |
| [[T02-Distribucion-Normal-y-Uniforme\|T02 · Normal y Uniforme]] | Propiedades, tipificación, probabilidades, percentiles, uniforme; **exponencial y gamma** (Walpole cap. 6) | Ídem + TPs + Walpole cap. 6 |

## 🗂️ M2 · Muestreo y distribuciones muestrales

| Nota | Contenido | Fuente oficial |
|---|---|---|
| [[T03-Muestreo-y-distribuciones-muestrales\|T03 · Muestreo]] | Población/muestra/estadístico; $\bar X$, $S^2$, $\hat p$, total; TCL; $\chi^2$, $t$, $F$ (con momentos y ejemplo de la enumeración) | `Diapositivas-Distribuciones-del-muestreo.pdf` + Walpole cap. 8 |

## 🗂️ M3 · Estimación

| Nota | Contenido | Fuente oficial |
|---|---|---|
| [[T04-Estimacion-puntual-y-por-intervalos\|T04 · Estimación e IC]] | **Estimadores: insesgadez, eficiencia, momentos y MVE** (con demostración de $S^2$); **Casos I–VI** de IC con deducciones; diferencia de medias (pool, Welch, apareadas); **tamaño de muestra**; **predicción y tolerancia** | `MCA-Estimacion-por-intervalos.pdf` + `Diapositivas-Intervalos-de-confianza-1/2.pdf` + Walpole cap. 9 |
| [[T09-Tablas-y-valores-criticos\|T09 · Tablas y valores críticos]] | $z$, $t$, $\chi^2$, $F$ + mini-chuleta | TPs y finales |

## 🗂️ M4 · Tests de hipótesis

| Nota | Contenido | Fuente oficial |
|---|---|---|
| [[T05-Tests-de-hipotesis\|T05 · Tests]] | H0/H1 (Def. Walpole), errores, α/β/potencia, p-valor; **8 pasos oficiales**; tests de media, proporción, diferencia y **varianza**; **2 ejemplos desarrollados de α/β** (vacuna Walpole + región fija); valor P a fondo; salidas de software | `Diapositivas-Test-de-hipotesis-1/2/inferencia.pdf` + Walpole cap. 10 |
| [[T06-Bondad-de-ajuste-chi-cuadrado\|T06 · Bondad de ajuste χ²]] | Procedimiento completo + casos de los finales (8/10 finales) | TPs + finales |

## 🗂️ M5 · Series de tiempo

| Nota | Contenido | Fuente oficial |
|---|---|---|
| [[T07-Series-de-tiempo\|T07 · Series de tiempo]] | Definición, componentes, modelos aditivo/multiplicativo, tendencia | Finales (4/10) |

## 📌 Notas transversales

- [[T08-Conceptos-teoricos-repetidos|T08 · Conceptos teóricos repetidos]] — respuestas modelo para los *"Refiérete a..."* de los finales.

---

## 🖼️ IMAGENES

- **`IMAGENES/`** — figuras generadas: `curva-normal-tipificacion.png`, `regiones-test-hipotesis.png`, `intervalo-confianza-media.png`, `pmf-binomial/poisson/hipergeometrica.png`, `dist-media-muestral.png`, `componentes-serie-temporal.png`.
- **`IMAGENES/diapositivas/`** — **29 capturas de las diapositivas oficiales** ya incrustadas en las notas: pmf, densidad y tabla de probabilidades (MCA); binomial, Poisson, hipergeométrica, combinaciones lineales y regla 68-95-99; parámetros/estimadores, verosimilitud, $S^2$ insesgado y parámetros fijos; distribuciones muestrales, TLC, $\chi^2$, $t$ vs Normal, $F$; Casos I–VI, resumen IC y diferencia de medias; región crítica, 8 pasos, tabla de decisiones, fórmulas de tests y P-value, test de proporciones, $\beta$ con curvas, test de varianza.

> [!tip] Para agregar tus diapositivas
> Copiá las capturas a `TEORIA/IMAGENES/diapositivas/` (ej: `clase03-tcl.png`) e insertalas con ``![[clase03-tcl.png]]`` o ``![alias](../IMAGENES/diapositivas/clase03-tcl.png)`` (desde las notas de los módulos).

## 📄 Fuentes (PDFs originales)

- **`FUENTES-DIAPOSITIVAS/`** — material teórico de la cátedra (MCA y diapositivas 2012–2020): variables aleatorias discretas/continuas, distribuciones especiales, distribuciones del muestreo, estimación por IC, intervalos de confianza 1 y 2, tests de hipótesis 1, 2 e inferencia.
- **`FUENTES-LIBRO/`** — **Walpole caps. 5, 6, 8, 9 y 10** (discretas especiales, continuas especiales, distribuciones en el muestreo, estimación, pruebas de hipótesis) + apuntes UBA (*Variable aleatoria discreta*, Exactas; *Variables aleatorias continuas*, FCEyN). 📌 **Ojo:** hay finales que copian **literalmente** ejercicios de Walpole (DIC24-04 = Walpole 10.6) — repasar los ejercicios de estos caps.
- **`FUENTES-TP/`** — los 10 trabajos prácticos con resoluciones (TP1 Distribuciones especiales · TP2/TP3 Muestreo · TP3/TP4 Intervalos de confianza · TP5 Tests).

---

Volver: [[00-Inicio|Inicio]]
