---
tags: [pye2, guia, mapa-del-examen]
---

# 📈 Mapa del examen · qué se repite en los 10 finales

## 1. Los 10 finales analizados (códigos del vault)

| Código | Fecha impresa | Fuente | Formato destacado |
|---|---|---|---|
| **FA** | sin fecha (Cátedra) | `Final-Catedra-sf.jpeg` | 6 ejercicios teóricos-numéricos (15/15/15/15/20/20) |
| **FB** | sin fecha (Dominguez Cescato) | `Final-DominguezCescato-sf.jpeg` | 6 ejercicios, casi todo teoría + V/F (15/20/15/15/10/25) |
| **NOV22** | 30-11-2022 | `Final-2022-11-30-...jpeg` | 5 ejercicios de 20 pts (teoría + cálculo + V/F) |
| **FEB23** | 22-02-2023 | `Final-2023-02-22-...jpeg` | 5 ejercicios de 20 pts (trae salida One-Sample T) |
| **NOV23** | 29-11-2023 (Ext) | `Final-2023-11-29-...jpeg` | 5 ejercicios de 20 pts (con "completar: Tipo de test…") |
| **JUL24** | 24-07-2024 | `Final-2024-07-24-...jpeg` | 5 ejercicios de 20 pts (V/F + bondad de ajuste) |
| **DIC24** | 27-12-2024 | `Final-2024-12-27-...jpeg` | 5 ejercicios (incluye α/β con binomial + χ²) |
| **FEB25** | 12-02-2025 | `Final-2025-02-12-...jpeg` | 4 ejercicios de 20 pts (V/F largo + bondad Poisson) |
| **JUN25** | 2-7-25 (foto "Junio2025") | `Final-2025-06-...jpeg` | 5 secciones A–E (20 c/u; trae salida Two-Sample T) |
| **JUL25** | sin fecha visible (foto "Julio2025") | `Final-2025-07-02-...jpeg` | 5 ejercicios de 20 pts (m.a.s., IC varianza, colores) |

> [!note] Aclaración de fechas
> Los archivos `Junio2025.jpeg` (fecha impresa **2-7-25**) y `Julio2025.jpeg` son exámenes **distintos** entre sí y del `Julio2024`. Se conservaron los nombres de archivo originales para poder trazarlos.

---

## 2. 🔥 Frecuencia por tipo de ejercicio (n sobre 10 finales)

| Frecuencia | Tipo de ejercicio | Aparece en |
|---|---|---|
| **9/10** | Condiciones/definiciones de Binomial, Poisson o Hipergeométrica | FA, FB, DIC24, FEB23, NOV22, NOV23, JUL24, JUN25, JUL25 |
| **9/10** | Media muestral, varianza muestral, total o combinaciones lineales | FA, FB, DIC24, FEB23, FEB25, NOV22, NOV23, JUN25, JUL25 |
| **8/10** | Normal: 3 propiedades / tipificación / gráficos de probabilidades | FA, FB, DIC24, FEB23, NOV23, JUL24, JUN25, JUL25 |
| **8/10** | Tests de hipótesis: errores I/II, α, β, potencia, p-valor, pasos | FA, FB, DIC24, FEB23, FEB25, NOV22, JUL24, JUN25 |
| **8/10** | **Bondad de ajuste χ²** (¡el ejercicio numérico rey!) | FEB23, DIC24, FEB25, JUL24, NOV22, NOV23, JUN25, JUL25 |
| **6/10** | **IC (o test) de diferencia de medias** | DIC24, FEB23, FEB25, NOV22, JUL24, JUN25 |
| **4/10** | Series de tiempo (definición, componentes, modelos, tendencia) | FA, FB, FEB23, JUN25 |
| **4/10** | Verdadero/Falso con justificación | FB, NOV22, FEB25, JUL24 |
| **3/10** | Teoría de χ² y/o t de Student | FB, FEB23, JUN25 |
| **3/10** | Representar gráficamente probabilidades (campana sombreada) | DIC24, NOV23, JUL25 |
| **2/10** | IC de la media (σ conocida) — con **deducción** | FA, FB |
| **2/10** | IC de la **varianza** (deducción completa) | NOV23, JUL25 (¡idénticos!) |
| **2/10** | Interpretar **salida de software** (One-Sample / Two-Sample T) | FEB23, JUN25 |
| **1/10** | TCL enunciado explícito / t-Student / estimación puntual | FA, FB |
| **1/10** | Muestra aleatoria y m.a.s. (definición + combinatoria) | JUL25 |
| **1/10** | Test con región fija + α y β con Binomial exacta | DIC24 |

---

## 3. Estructura típica de un final

- **4–6 ejercicios**, casi siempre **20 puntos cada uno** (los finales "de cátedra" FA/FB reparten 15/20).
- **Primer bloque**: teoría de distribuciones (*"Refiérete a…"*, condiciones, propiedades).
- **Segundo bloque**: muestreo (media/varianza muestral, TCL, χ², t).
- **Tercer bloque**: inferencia — **intervalo de confianza** (deducción o aplicación) y **test de hipótesis** (a veces con salida de software o V/F).
- **Cierre**: **bondad de ajuste** (ejercicio con tabla de frecuencias) y/o **series de tiempo** (teórico).
- Varios finales piden **completar una planilla**: *Tipo de test · Hipótesis nula · Hipótesis alternativa · Estadístico del test · El valor p · Decisión del test*. → Armarla siempre suma puntos.

## 4. Mapa rápido: tema → dónde estudiarlo

| Tema | Teoría | Ejercicios tipo |
|---|---|---|
| Condiciones de distribuciones | [[T01-Distribuciones-discretas\|T01]] | [[EX-DIC24-01]], [[EX-NOV22-01]] |
| Normal y tipificación | [[T02-Distribucion-Normal-y-Uniforme\|T02]] | [[EX-DIC24-02]], [[EX-FA-02]] |
| Distribuciones muestrales | [[T03-Muestreo-y-distribuciones-muestrales\|T03]] | [[EX-NOV22-02]], [[EX-FEB25-01]] |
| IC diferencia de medias | [[T04-Estimacion-puntual-y-por-intervalos\|T04]] | [[EX-FEB23-03]], [[EX-DIC24-03]] |
| IC de la varianza | [[T04-Estimacion-puntual-y-por-intervalos\|T04]] §8 | [[EX-JUL25-04]] (= [[EX-NOV23-04]]) |
| Tests + salidas software | [[T05-Tests-de-hipotesis\|T05]] | [[EX-FEB23-04]], [[EX-JUN25-04]] |
| α y β con región fija | [[T05-Tests-de-hipotesis\|T05]] §7 | [[EX-DIC24-04]] |
| Bondad de ajuste | [[T06-Bondad-de-ajuste-chi-cuadrado\|T06]] | [[EX-JUL24-05]], [[EX-FEB25-04]] |
| Series de tiempo | [[T07-Series-de-tiempo\|T07]] | [[EX-FA-06]], [[EX-FB-06]] |

---

Volver: [[00-Inicio|Inicio]] · Siguiente: [[02-Prioridades-y-errores-comunes|Prioridades y errores comunes]]
