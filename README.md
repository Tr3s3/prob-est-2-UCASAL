# 🎓 Probabilidad y Estadística II — Vault de estudio para el FINAL (UCASAL)

Vault de **Obsidian** con formato LaTeX para preparar el final de *Probabilidad y Estadística II* (Facultad de Ingeniería, Universidad Católica de Salta).

Construido a partir de **10 exámenes finales anteriores** y los **trabajos prácticos** de la cátedra: identifica los ejercicios que más se repiten, prioriza la teoría y las fórmulas clave, y resuelve cada ejercicio paso a paso.

## 🚀 Cómo usarlo

1. Abrí **Obsidian** → *Open folder as vault* → seleccioná este repositorio (o la carpeta `FINAL/`).
2. Empezá por **`FINAL/00-Inicio.md`** (mapa de navegación y plan de repaso).
3. Navegá con los wiki-links `[[...]]` — todo está interconectado.

> Las fórmulas usan la notación LaTeX del visor de Obsidian (`$inline$` / `$$bloque$$`). En GitHub se ven como texto: para la experiencia completa usá Obsidian.

## 📂 Estructura

```
FINAL/
├── 00-Inicio.md                     ← mapa de navegación + plan de repaso
├── 01-Mapa-del-examen.md            ← análisis de frecuencias de los 10 finales
├── 02-Prioridades-y-errores-comunes.md
├── RESUMEN-EXPRESS.md               ← chuleta de fórmulas
├── EJERCICIOS/
│   ├── 00-Indice-de-ejercicios.md   ← frecuencia por tipo + acceso rápido
│   ├── 01-Recopilatorio.md          ← los 51 enunciados en un solo archivo
│   ├── ITEMS/EX-<EXAMEN>-<nn>.md    ← 51 enunciados (uno por archivo)
│   ├── RESOLUCIONES/RES-EX-...md    ← 51 resoluciones paso a paso
│   └── FUENTES-EXAMENES/            ← fotos originales de los finales
└── TEORIA/
    ├── M1-Variables-aleatorias/       ← T10 conceptos + T01 discretas + T02 Normal/Uniforme
    ├── M2-Muestreo/                   ← T03 distribuciones muestrales (χ², t, F)
    ├── M3-Estimacion/                 ← T04 Casos I–VI de IC + T09 tablas
    ├── M4-Tests-de-hipotesis/         ← T05 tests (8 pasos) + T06 bondad de ajuste
    ├── M5-Series-de-tiempo/           ← T07
    ├── T08-Conceptos-teoricos-repetidos.md
    ├── IMAGENES/                      ← figuras generadas
    │   └── diapositivas/              ← capturas de diapositivas incrustadas en las notas
    ├── FUENTES-DIAPOSITIVAS/          ← material teórico oficial (MCA + diapositivas)
    ├── FUENTES-LIBRO/                 ← Walpole caps. 5/6/8/9/10 + apuntes UBA
    └── FUENTES-TP/                    ← PDFs de los trabajos prácticos
```

## 🔑 Convenciones

- **IDs estables**: `EX-DIC24-01` = Ejercicio 1 del final del 27-12-2024; su resolución es `RES-EX-DIC24-01`.
- **Frontmatter YAML** (`tags`, `prioridad`, `frecuencia_examen`) compatible con **Dataview**.
- **Nombres de archivo sin espacios** para que ningún link se rompa.
- Cada ejercicio cita la foto original en `EJERCICIOS/FUENTES-EXAMENES/`.

## 📊 Lo que más se repite (según los 10 finales)

1. 🟣 **Bondad de ajuste χ²** (8/10 finales)
2. Condiciones de Binomial/Poisson/Hipergeométrica y propiedades de la Normal (9/10 y 8/10)
3. Media/varianza muestral y distribuciones muestrales (9/10)
4. Tests de hipótesis: errores, α/β, p-valor, salidas de software (8/10)
5. **IC de diferencia de medias** (6/10)
6. Series de tiempo (4/10 — teórico puro)

Ver el detalle completo en [`FINAL/01-Mapa-del-examen.md`](FINAL/01-Mapa-del-examen.md).
