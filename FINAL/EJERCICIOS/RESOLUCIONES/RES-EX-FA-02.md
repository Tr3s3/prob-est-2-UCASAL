---
id: RES-EX-FA-02
tipo: "resolucion"
ejercicio: "[[EX-FA-02]]"
tags: [pye2, resolucion]
---

# RES-EX-FA-02 · Normal, tipificación y comparación de estudiantes

> [!success] Resolución completa · **Enunciado:** [[EX-FA-02]] · **Teoría:** [[T02-Distribucion-Normal-y-Uniforme|T02]] · [[T08-Conceptos-teoricos-repetidos|T08]]

## i) Distribución normal

Ver respuesta modelo completa en [[T02-Distribucion-Normal-y-Uniforme|T02]]: $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}}$; simétrica en $\mu$; forma de campana con inflexiones en $\mu\pm\sigma$; determinada por $(\mu,\sigma^{2})$; regla 68-95-99,7.

## ii) Tipificación

Toda $X \sim N(\mu,\sigma^{2})$ se **estandariza** con $Z = \dfrac{X-\mu}{\sigma} \sim N(0,1)$: así cualquier probabilidad se lee de la tabla de $Z$, y valores de distintas poblaciones se hacen **comparables**.

## iii) Problema de la beca

La calificación "cruda" no es comparable entre sistemas distintos: hay que **tipificar**.

**Estudiante A:** $x_A = 8$, $N(6; 1)$ → $\sigma_A = 1$ (la varianza 1 y el desvío 1 coinciden):

$$z_A = \frac{8 - 6}{1} = 2$$

**Estudiante B:** $x_B = 80$, $N(70; 10)$ → tomando $\sigma_B = 10$ (lectura natural para calificaciones 0–100):

$$z_B = \frac{80 - 70}{10} = 1$$

**Conclusión:** $z_A = 2 > z_B = 1$: el **estudiante A** está 2 desvíos por encima de su grupo, mientras que B está solo 1 desvío por encima del suyo → **A tiene mejor rendimiento relativo** y debe recibir la beca.

> [!warning] Notación
> Si en $N(70; 10)$ el "10" fuera la **varianza** ($\sigma_B = \sqrt{10} \approx 3,16$), entonces $z_B \approx 3,16$ y ganaría **B**. En el examen: aclará siempre qué interpretaste ($\sigma$ o $\sigma^{2}$) — ambas respuestas son válidas si están justificadas. La lectura $\sigma = 10$ es la habitual para este problema tipo.

---

**Enunciado:** [[EX-FA-02]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
