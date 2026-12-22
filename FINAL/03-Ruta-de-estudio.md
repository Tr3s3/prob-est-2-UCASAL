---
tags: [pye2, guia, ruta, plan]
---

# 🗺️ Ruta definitiva de estudio · críticos y complementarios

> [!abstract] Cómo usar esta nota
> La ruta tiene **3 etapas**: teoría → práctica crítica → cierre. Los **20 ejercicios críticos** son los de mayor retorno (aparecen en los 10 finales); los **31 complementarios** cierran la cobertura total. Cada ejercicio tiene su resolución `RES-EX-...` paso a paso.

---

## Etapa 1 · Teoría (días 1–4)

| Día | Módulo | Notas | Capturas clave |
|---|---|---|---|
| 1 | M1 · Variables aleatorias | [[T10-Variables-aleatorias-conceptos\|T10]] → [[T01-Distribuciones-discretas\|T01]] → [[T02-Distribucion-Normal-y-Uniforme\|T02]] | pmf, densidad, hipergeométrica, regla 68-95-99 |
| 2 | M2 · Muestreo | [[T03-Muestreo-y-distribuciones-muestrales\|T03]] | TLC, χ², t vs Normal, F, parámetros fijos |
| 3 | M3 · Estimación | [[T04-Estimacion-puntual-y-por-intervalos\|T04]] (+ [[T09-Tablas-y-valores-criticos\|T09]]) | Casos I–VI, verosimilitud, tamaño de muestra |
| 4 | M4 · Tests | [[T05-Tests-de-hipotesis\|T05]] → [[T06-Bondad-de-ajuste-chi-cuadrado\|T06]] | 8 pasos, tabla de decisiones, fórmulas P-value |
| 5 | M5 + transversal | [[T07-Series-de-tiempo\|T07]] → [[T08-Conceptos-teoricos-repetidos\|T08]] | respuestas modelo "Refiérete a…" |

*Estudiar cada nota con su tabla de **🎯 Práctica dirigida** abierta: indica qué ejercicio practica cada concepto.*

---

## Etapa 2 · Ejercicios 🔴 CRÍTICOS (días 5–6) — hacer TODOS

Son los de **mayor frecuencia** en los 10 finales. Orden sugerido por retorno:

| # | Bloque (frecuencia) | Orden de práctica | Teoría |
|---|---|---|---|
| 1 | **Bondad de ajuste χ²** (8/10) | [[EX-JUL24-05]] → [[EX-DIC24-05]] → [[EX-FEB25-04]] → [[EX-NOV23-05]] → [[EX-JUL25-05]] | [[T06-Bondad-de-ajuste-chi-cuadrado\|T06]] |
| 2 | **IC diferencia de medias** (6/10) | [[EX-FEB23-03]] → [[EX-JUN25-03]] → [[EX-JUN25-04]] | [[T04-Estimacion-puntual-y-por-intervalos\|T04]] §4 |
| 3 | **Condiciones de distribuciones** (9/10) | [[EX-DIC24-01]] → [[EX-FEB23-01]] → [[EX-NOV22-01]] | [[T01-Distribuciones-discretas\|T01]] |
| 4 | **Normal + tipificación** (8/10) | [[EX-DIC24-02]] → [[EX-FA-02]] → [[EX-JUL24-02]] | [[T02-Distribucion-Normal-y-Uniforme\|T02]] |
| 5 | **Tests + errores** (8/10) | [[EX-FA-05]] → [[EX-DIC24-04]] → [[EX-FEB23-04]] | [[T05-Tests-de-hipotesis\|T05]] §7 y §12 |
| 6 | **Deducciones pedidas** | [[EX-FA-04]] (IC media) · [[EX-JUL25-04]] (IC varianza — idéntico a [[EX-NOV23-04]]) | [[T04-Estimacion-puntual-y-por-intervalos\|T04]] §3 |
| 7 | **Series de tiempo** (teórico) | [[EX-FB-06]] | [[T07-Series-de-tiempo\|T07]] |

**Total: 20 ejercicios críticos.** *([[EX-DIC24-04]] es literalmente el ejercicio 10.6 de Walpole — ver [[T05-Tests-de-hipotesis|T05]] §12.)*

---

## Etapa 2b · Ejercicios 🟢 COMPLEMENTARIOS — para cerrar 100%

Después de los críticos, completar por bloque (cubre variantes y formatos V/F, software y teoría):

| Bloque | Complementarios | Cuándo |
|---|---|---|
| Condiciones / distribuciones | [[EX-FA-01]] · [[EX-FB-01]] · [[EX-NOV23-01]] · [[EX-JUL24-01]] · [[EX-JUN25-01]] · [[EX-JUL25-01]] | Si fallaste alguno de los críticos del bloque 3 |
| Muestreo y combinaciones | [[EX-FB-02]] · [[EX-FA-03]] · [[EX-NOV22-02]] · [[EX-FEB25-01]] · [[EX-NOV23-03]] · [[EX-JUN25-02]] · [[EX-JUL25-03]] · [[EX-JUL25-02]] | Día 2–3 de práctica |
| Normal (más gráficos) | [[EX-FEB23-01]] · [[EX-NOV23-02]] · [[EX-JUN25-01]] | Si te piden "representar gráficamente" |
| IC (más variantes) | [[EX-DIC24-03]] · [[EX-FEB25-02]] · [[EX-JUL24-03]] · [[EX-NOV22-03]] | Refuerzo del bloque 2 |
| Tests + V/F + proporciones | [[EX-FB-04]] · [[EX-FB-05]] · [[EX-NOV22-04]] · [[EX-JUL24-04]] · [[EX-FEB25-03]] · [[EX-NOV22-03]] | Para formatos de V/F |
| Bondad de ajuste (más) | [[EX-NOV22-05]] · [[EX-FEB23-05]] · [[EX-JUN25-05]] | Variantes con series/software |
| Series de tiempo | [[EX-FA-06]] · [[EX-FEB23-05]] · [[EX-JUN25-05]] | 10 min de teoría con [[T08-Conceptos-teoricos-repetidos\|T08]] |
| Teoría pura (FB) | [[EX-FB-03]] · [[EX-FB-05]] | Repaso general con [[T08-Conceptos-teoricos-repetidos\|T08]] |

---

## Etapa 3 · Cierre (día 7)

1. **[[RESUMEN-EXPRESS|Resumen express]]** — chuleta de fórmulas, leerla entera.
2. **[[02-Prioridades-y-errores-comunes|Prioridades y errores]]** — repasar los 12 errores que bajan la nota.
3. Rehacer **a mano** los 3 ejercicios críticos que más te costaron (sin mirar la resolución).
4. Repasar las **capturas de diapositivas** incrustadas en T01–T06 (tablas de fórmulas y procedimientos).

---

## Resumen visual de la ruta

```
Día 1  ─ T10 → T01 → T02          (distribuciones)
Día 2  ─ T03                       (muestreo)
Día 3  ─ T04 + T09                 (estimación e IC)
Día 4  ─ T05 → T06                 (tests y bondad de ajuste)
Día 5  ─ T07 → T08 + 🔴 críticos 1–4
Día 6  ─ 🔴 críticos 5–7 + 🟢 complementarios débiles
Día 7  ─ RESUMEN-EXPRESS + errores + rehacer 3 críticos
```

---

**Volver:** [[00-Inicio|Inicio]] · [[00-Indice-de-ejercicios|Índice de ejercicios]] · [[00-Indice-de-teoria|Índice de teoría]]
